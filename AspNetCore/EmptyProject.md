# Buiding from an empty project

## To add MVC

### project.json

```json
{
  "dependencies": {
        // ...
        "Microsoft.AspNetCore.Mvc": "1.0.1",
        "Microsoft.AspNetCore.Razor.Tools": {
            "version": "1.0.0-preview2-final",
            "type": "build"
        },        
        "Microsoft.AspNetCore.Routing": "1.0.1",
        //...
  },
  // ...
  "tools": {
    "Microsoft.AspNetCore.Razor.Tools": "1.0.0-preview2-final",
  }
}
```
and then `dotnet restore`

### startup.cs
```csharp
    public class Startup
    {       
        public void ConfigureServices(IServiceCollection services)
        {
            // ...
            services.AddMvc();
            // ...
        }

        public void Configure(IApplicationBuilder app, IHostingEnvironment env, ILoggerFactory loggerFactory)
        {
            // ...
            app.UseMvc(routes =>
            {
                routes.MapRoute(
                    name: "default",
                    template: "{controller=Home}/{action=Index}/{id?}");
            });

            // ...
        }
    }
```

### Controllers

Most basic controller:

```csharp
using Microsoft.AspNetCore.Mvc;

namespace id.test.blog{
    
    public class BlogController : Controller
    {
        public IActionResult Index()
        {
            return this.View();
        }
    }
}
```

### Views

Add the following directory tree:

<ul>
<li>Views</li>
<li>
    <ul>
        <li>Controller Name</li>
        <li>Shared</li>
    </ul>
</li>
</ul>

And the following files

### ~/Views/_ViewStart.cshtml
```cshtml
@{
    Layout = "_Layout";
}
```

### ~/Views/_ViewImports.cshtml
```cshtml
@using projectnamespace
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

### ~Views/Shared/_Layout.cshtml
this is a minimal layout
```cshtml
<!DOCTYPE html>
<html>
    <head>
        <title>A Test App</title>
    </head>
    <body>
        @RenderBody()
    <body>
</html>
```

## To serve staic files
The directory above the content to be served is set in the Program startup.
`.UseContentRoot` typically for the default wwwroot in the project 
use: `.UseContentRoot(Directory.GetCurrentDirectory())
(note that this is also wjere you set the startup class)

### project.json
```json
{
    "dependencies": {
        // ...
        "Microsoft.AspNetCore.StaticFiles": "1.0.0",
        // ...
    }
    // ...
}`
```
and then `dotnet restore`

### Startup.cs
```csharp
   public class Startup
    {       
        public void Configure(IApplicationBuilder app, IHostingEnvironment env, ILoggerFactory loggerFactory)
        {
            // ...
            //typically before authentication and any mvc stuff
            app.UseStaticFiles();
            // ...
        }
    }
```

## Error Pages

for simple text for http error codes use:
### Startup.cs
```csharp
   public class Startup
    {       
        public void Configure(IApplicationBuilder app, IHostingEnvironment env, ILoggerFactory loggerFactory)
        {
            // ...
            //possibly as the last item
            app.UseStatusCodePages();
        }
    }
```

to handle exceptions:
### Startup.cs
```csharp
   public class Startup
    {       
        public void Configure(IApplicationBuilder app, IHostingEnvironment env, ILoggerFactory loggerFactory)
        {
            // ...
            //typically after logging - it catches stuff on the way back up so near the top
            if (env.IsDevelopment())
            {
                app.UseDeveloperExceptionPage();
            }
            else
            {
                //or whatever controller
                //on the contrroller Error is just the action returning the view
                //typically put the error.cshtml in the Shared folder
                app.UseExceptionHandler("/Home/Error");
            }

        }
    }
```