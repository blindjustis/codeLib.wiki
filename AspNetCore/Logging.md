# Logging 

Asp.Net core provides a logging abstraction and a basic implementation.

The Logger is configured in Startup, and a logger can be injected into the controller:

```csharp    
    public class HomeController : Controller
    {
        private ILogger log;

        public HomeController(ILogger<HomeController> log)
        {
            this.log = log;
        }
    // ...
    }
```

the logger provides methods like log.LogInformation(...) etc.

Note that the console logger in the `Configure` startup method is usually styled: `loggerFactory.AddConsole(Configuration.GetSection("Logging"));`
The section in the appsettings:

```json
{
  "Logging": {
    "IncludeScopes": true,
    "LogLevel": {
      "Default": "Debug",
      "System": "Information",
      "Microsoft": "Information"
    }
  }
}
```

has the option IncludeScopes which if set to true will print the conneciton id of ech request along with any scoped logging data:

```csharp
using (_logger.BeginScope("Message attached to logs created in the using block"))
{
    //log something

    //log something else
}
```

All of the log output in the above example will  have

    => RequestId:0HKV9C49II9CK RequestPath:/api/todo/0 => TodoApi.Controllers.TodoController.GetById (TodoApi) => Message attached to logs created in the using block
      the thing that was logged

Provided `"IncludeScopes": true`

note that 0HKV9C49II9CK is the request id in this instance.

In azure etc to persist the output of the console log, you can set `stdoutLogEnabled="true" ` in `aspNetCore` of the web.config.

If you are using core 1.1+ an alternative is to use the ` Microsoft.Extensions.Logging.AzureAppServices` package.

You can then add `loggerFactory.AddAzureWebAppDiagnostics();` then, when the application is deployed as an azure service, the logging will obey the settings in the azure
console - potentially logging to a Storage Blob.

you can log call information if you need to

```csharp
       logger.LogInformation($"About to start {context.Request.Method} {context.Request.GetDisplayUrl()} request");
```

you can access teh connection id for logging with `Request.HttpContext.TraceIdentifier`.

The logging service implementation can be replaced.

## Nlog

nuget Package : `NLog.Extensions.Logging`
you also now need `NLog.Web.AspNetCore` to use  `env.ConfigureNLog("nlog.config");`

in console applications: don't add that package and use `loggerFactory.ConfigureNLog("nlog.config");` method instead.

config example 
``` xml
<?xml version="1.0" encoding="utf-8" ?>
<nlog xmlns="http://www.nlog-project.org/schemas/NLog.xsd"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
      autoReload="true"
      internalLogLevel="Warn"
      internalLogFile="c:\temp\internal-nlog.txt">

   <extensions>
     <add assembly="NLog.Web.AspNetCore"/>
   </extensions>

  <!-- define various log targets -->
  <targets>
    <!-- write logs to file -->
    <target xsi:type="File" name="allfile" fileName="c:\temp\nlog-all-${shortdate}.log"
                 layout="${longdate}|${aspnet-traceidentifier}|${logger}|${uppercase:${level}}|${message} ${exception}" />


    <target xsi:type="File" name="ownFile-web" fileName="c:\temp\nlog-own-${shortdate}.log"
             layout="${longdate}|${aspnet-traceidentifier}|${logger}|${uppercase:${level}}|  ${message} ${exception}" />

    <target xsi:type="ColoredConsole" name="c" layout="${longdate} ${uppercase:${level}} ${message} ${exception:format=toString}" />

    <target xsi:type="Null" name="blackhole" />
  </targets>

  <rules>
    <!--All logs, including from Microsoft-->
    <logger name="*" minlevel="Trace" writeTo="allfile" />

    <!--Skip Microsoft logs and so log only own logs-->
    <logger name="Microsoft.*" minlevel="Trace" writeTo="blackhole" final="true" />
    <logger name="*" minlevel="Trace" writeTo="ownFile-web" />
  </rules>
</nlog>
```

Configure in Startup with `using NLog.Extensions.Logging;`

``` csharp
    public Startup(IHostingEnvironment env)
    {
        // rest of the code omitted for brevity
        env.ConfigureNLog("NLog.config");
        // rest of the code omitted for brevity
    }

    public void ConfigureServices(IServiceCollection services)
    {
        // rest of the code omitted for brevity
        services.AddSingleton<IHttpContextAccessor, HttpContextAccessor>();
        // rest of the code omitted for brevity
    }

    public void Configure(IApplicationBuilder app, IHostingEnvironment env, ILoggerFactory loggerFactory)
    {
        loggerFactory.AddConsole(Configuration.GetSection("Logging"));
        loggerFactory.AddDebug();

        //add NLog to ASP.NET Core
        loggerFactory.AddNLog();
        app.AddNLogWeb();
        // rest of the code omitted for brevity

        //...
    }
```

Note that this example adds teh `NLog.Web.AspNetCore` in the config,
adds teh service `services.AddSingleton<IHttpContextAccessor, HttpContextAccessor>();`
in `ConfigureServices` and `app.AddNLogWeb();` in `Configure`

this alows the use of the format option `${aspnet-traceidentifier}` to get the connection id in the log message.

you can also log other context items with `${aspnet-item:variable=name}` where `name` is the key to some value
that is added to the http context e.g. if

```csharp
public class LoggingMiddleware
{
    private readonly ILogger logger;
    private readonly RequestDelegate next;
 
    public LoggingMiddleware(ILogger<LoggingMiddleware> logger, RequestDelegate next)
    {
        this.logger = logger;
        this.next = next;
    }
 
    public async Task Invoke(HttpContext context)
    {
        context.Items["ExtraGuid"] = Guid.NewGuid().ToString();
        await next(context); 
    }
}
```

is added with `app.UseMiddleware<LoggingMiddleware>();` in the startup `Configure` method

you couls put `${aspnet-item:variable=ExtraGuid}` in the nlog.config format, and that data
would come out in every log message. (for example).

## BODY Logging
Here is a logging middleware for capturing teh posted body and the response.

```csharp
    using global::System;
    using Microsoft.AspNetCore.Http;
    using Microsoft.AspNetCore.Http.Extensions;
    using Microsoft.Extensions.Logging;
    using System.IO;
    using System.Threading.Tasks;

    public class LoggingMiddleware
    {
        private readonly ILogger logger;
        private readonly RequestDelegate next;
        private Func<string, Exception, string> _defaultFormatter = (template, exception) => template;

        public LoggingMiddleware(ILogger<LoggingMiddleware> logger, RequestDelegate next)
        {
            this.logger = logger;
            this.next = next;
        }

        public async Task Invoke(HttpContext context)
        {
            var method = context.Request.Method;
            var path = context.Request.Path;
            logger.LogInformation("{method} {path}", method, path);

            // request setup
            var requestBodyStream = new MemoryStream();
            var originalRequestBody = context.Request.Body;

            await context.Request.Body.CopyToAsync(requestBodyStream);
            requestBodyStream.Seek(0, SeekOrigin.Begin);

            var url = UriHelper.GetDisplayUrl(context.Request);
            var requestBodyText = new StreamReader(requestBodyStream).ReadToEnd();
            logger.Log(LogLevel.Information, 1, $"{requestBodyText}", null, _defaultFormatter);

            requestBodyStream.Seek(0, SeekOrigin.Begin);
            context.Request.Body = requestBodyStream;
            // end request setup

            //response setup
            var bodyStream = context.Response.Body;

            var responseBodyStream = new MemoryStream();
            context.Response.Body = responseBodyStream;
            //end response setip

            await next(context);

            //finish response 
            responseBodyStream.Seek(0, SeekOrigin.Begin);
            var responseBody = new StreamReader(responseBodyStream).ReadToEnd();
            logger.Log(LogLevel.Information, 1, $"{responseBody}", null, _defaultFormatter);
            responseBodyStream.Seek(0, SeekOrigin.Begin);
            await responseBodyStream.CopyToAsync(bodyStream);
            // end response finish

            //finish request
            context.Request.Body = originalRequestBody;
            //end fisnish request


        }
    }
```
