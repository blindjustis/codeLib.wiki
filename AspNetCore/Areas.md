# Areas
To further divide the views up (controllers can go anywhere).

## Add the views to the search path
And add a route

```csharp
using Microsoft.AspNetCore.Mvc.Razor;

    public class Startup
    {       
        public void ConfigureServices(IServiceCollection services)
        {
            // ...
            services.Configure<RazorViewEngineOptions>(options =>
            {
                options.AreaViewLocationFormats.Clear();
                options.AreaViewLocationFormats.Add("/{2}/Views/{1}/{0}.cshtml");
            });
            // ...
        }

        public void Configure(IApplicationBuilder app, IHostingEnvironment env, ILoggerFactory loggerFactory)
        {
            // ...
            app.UseMvc(routes =>
            {
                routes.MapRoute(
                    name: "areaRoute",
                    template: "{area:exists}/{controller=Home}/{action=Index}/{id?}");

                routes.MapRoute(
                    name: "default",
                    template: "{controller=Home}/{action=Index}/{id?}");
            });

            // ...
        }
    }
```

And mark the controllers with the `[Area("AreaName")]` attribute.

Links can be added to views like:

```cshtml
<a asp-area="Cat" asp-controller="Catalogue" asp-action="Index">link to catalogue</a>
```

