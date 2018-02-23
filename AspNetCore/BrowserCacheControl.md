# Browser Cache Control

You can add a global filter to eliminate browser cache control:

```csharp
public class BrowserCachePreventionFilter : IAsyncActionFilter
    {
        public async Task OnActionExecutionAsync( ActionExecutingContext context,   ActionExecutionDelegate next)
        {
            context.HttpContext.Response.Headers.Add("Cache-control", new string[] { "must-revalidate", "no-cache", "no-store", "proxy-revalidate" });
            context.HttpContext.Response.Headers.Add("Pragma", new string[] { "no-cache" });
            context.HttpContext.Response.Headers.Add("Expires", new string[] { "0" });
            await next();
        }
    }
```

Adding the filter in startup.cs in the `ConfigureServices` method:

```csharp
    services.AddMvc( options => {
        options.Filters.Add(typeof( BrowserCachePreventionFilter));
    });
```

There is a package if action by action cache control is required.
use `ResponseCacheAttribute`

For 'static' files, in startup.cs in the `Configure` method (without above filter of course.):

```csharp
app.UseStaticFiles(new StaticFileOptions  
{
    OnPrepareResponse = ctx =>
    {
        const int durationInSeconds = 60 * 60 * 24;
        ctx.Context.Response.Headers[HeaderNames.CacheControl] =
            "public,max-age=" + durationInSeconds;
    }
});
```