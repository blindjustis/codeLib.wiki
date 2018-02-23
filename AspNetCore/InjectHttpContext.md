# Injecting the current HttpContext safely into middleware

*.net Core 2.0*

First register the access factory in startup:

```csharp
public void ConfigureServices(IServiceCollection services)
{
    // Other code...
    services.TryAddSingleton<IHttpContextAccessor, HttpContextAccessor>();
    // Other code...
}
```

Then add the parameter to the constructor of the middleware:

```csharp
//constructor for class MyMiddleware
public MyMiddleware(IHttpContextAccessor httpContextAccessor)
{
    _httpContextAccessor = httpContextAccessor;
}
```

And access it as requred in the event handler (or whatever) with `var context = _httpContextAccessor.HttpContext;`