# Console Apps

You can add core IOC and Logging to a console app:

add the nugt packages

    Microsoft.Extensions.Logging 
    Microsoft.Extensions.Logging.Console 
    Microsoft.Extensions.DependencyInjection

example use:

```csharp
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;
```

```csharp
    var serviceProvider = new ServiceCollection()
        .AddLogging()
        .AddSingleton<IFooService, FooService>()
        .AddSingleton<IBarService, BarService>()
        .BuildServiceProvider();

    //configure console logging
    serviceProvider
        .GetService<ILoggerFactory>()
        .AddConsole(LogLevel.Debug);

    var logger = serviceProvider.GetService<ILoggerFactory>()
        .CreateLogger<Program>();
    logger.LogDebug("Starting application");

    //do the actual work here
    var bar = serviceProvider.GetService<IBarService>();
    bar.DoSomeRealWork();

    logger.LogDebug("All done!");
```

You can add AutoFac on top of that as well as NLog

## Console appsettings

dependencies :

    "Microsoft.Extensions.Options.ConfigurationExtensions": "1.0.0",
    "Microsoft.Extensions.Configuration.FileExtensions": "1.0.0",
    "Microsoft.Extensions.Configuration.Json": "1.0.0",

and possibly 

    Microsoft.Extensions.Configuration.EnvironmentVariables

to use `.AddEnvironmentVariables();`

to load the configuration in a console app use:

```csharp
using Microsoft.Extensions.Configuration;

private IConfigurationRoot Configuration { get; set; }

// in a suitable startup method:
            var builder = new ConfigurationBuilder();
            builder.SetBasePath(Directory.GetCurrentDirectory());
            builder.AddJsonFile("appsettings.json");
            builder.AddEnvironmentVariables();
            Configuration = builder.Build();
```

and make sure this is set to be copied in it properties i the project UI

## Simple Nlog Example

```csharp
    var services = new ServiceCollection();
    services.AddLogging();

    var serviceProvider = services.BuildServiceProvider();

    var factory = serviceProvider.GetService<ILoggerFactory>();
    factory.AddNLog();
    factory.ConfigureNLog("nlog.config");

    factory.CreateLogger<Program>();
```

Example with everything

```csharp

using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;
using Microsoft.Extensions.Configuration;
using System.IO;
using NLog.Extensions.Logging;
using Autofac;
using Autofac.Extensions.DependencyInjection;
using global::Autofac.Configuration;

    class Program
    {

        public interface ITestSvc { }

        public class TestSvc : ITestSvc { }

        public interface IFooService
        {
            void DoThing(int number);
        }

        public interface IBarService
        {
            void DoSomeRealWork();
        }

        public class BarService : IBarService
        {
            private readonly IFooService _fooService;
            public BarService(IFooService fooService)
            {
                _fooService = fooService;
            }

            public void DoSomeRealWork()
            {
                for (int i = 0; i < 10; i++)
                {
                    _fooService.DoThing(i);
                }
            }
        }

        public class FooService : IFooService
        {
            private readonly ILogger<FooService> _logger;
            public FooService(ILoggerFactory loggerFactory)
            {
                _logger = loggerFactory.CreateLogger<FooService>();
            }

            public void DoThing(int number)
            {
                _logger.LogInformation($"Doing the thing {number}");
            }
        }



        static void Main(string[] args)
        {
            var builder = new ConfigurationBuilder()
               .SetBasePath(Directory.GetCurrentDirectory())
               .AddJsonFile("appsettings.json", optional: true, reloadOnChange: true)
               .AddEnvironmentVariables();

            var configuration = builder.Build();

            var value = configuration["Setting"];

            //setup our DI
            var services = new ServiceCollection()
                .AddLogging()
                .AddSingleton<IFooService, FooService>()    //could add these in autofac, really the ms IOC is for
                .AddSingleton<IBarService, BarService>();   //the interface and the methods to add logging etc.
                // dont call .BuildServiceProvider();
                //we are going to use autofac
  
            var abuilder = new ContainerBuilder();

            // Register dependencies, populate the services from
            // the collection, and build the container. If you want
            // to dispose of the container at the end of the app,
            // be sure to keep a reference to it as a property or field.
            abuilder.RegisterType<TestSvc>().As<ITestSvc>();

            var module = new ConfigurationModule(configuration); //this loads modules form the configuration - see IOC
            abuilder.RegisterModule(module);

            abuilder.Populate((ServiceCollection)services);
            var ApplicationContainer = abuilder.Build();

            // Create the IServiceProvider based on the container.
            var serviceProvider = new AutofacServiceProvider(ApplicationContainer);


            //we can now resolve things from the container.
            serviceProvider.GetService<ILoggerFactory>()
            .AddConsole(LogLevel.Debug);

            var factory = serviceProvider.GetService<ILoggerFactory>();
            factory.AddNLog();
            factory.ConfigureNLog("nlog.config");

            var logger = factory.CreateLogger<Program>();

            logger.LogDebug("Starting application");

            logger.LogDebug($"with setting {value}");

          //do the actual work here
            var bar = serviceProvider.GetService<IBarService>();
            bar.DoSomeRealWork();

            logger.LogDebug("All done!");

        }
    }

    ```