# Application Base URL
i.e. the url for the site hosted in the root directory of the current web application.

``` csharp
    public string GetBaseUrl()
    {
        var start = System.Web.HttpRuntime.AppDomainAppVirtualPath;
        return start.EndsWith("/") ? start : start + "/";
    }
```

Formats it with a `/` on the end.

You can call this in `Application_Start`.

If you need to feed it to classes not created by IoC

try adding a static property to the class, call the above code in `Application_Start` 
and set the property there. That way you can set a different value for testing etc.