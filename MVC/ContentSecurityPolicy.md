# Content Security Policy
A header that tells the browser to restrict the sources of linked media.

header is `Content-Security-Policy`

value that supports google fonts:

```
default-src 'none'; script-src 'self'; connect-src 'self'; img-src 'self'; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com data
```

## other headers
```
X-Frame-Options: deny
X-XSS-Protection: 1; mode=block
X-Content-Type-Options: nosniff
```

so in global.asax `protected void Application_BeginRequest()`

```csharp
    Response.AppendHeader("Content-Security-Policy", "default-src 'none'; script-src 'self'; connect-src 'self'; img-src 'self'; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com data"); 
    Response.AppendHeader("X-Frame-Options", "deny"); 
    Response.AppendHeader("X-XSS-Protection", "1; mode=block");
    Response.AppendHeader("X-Content-Type-Options", "nosniff"); 
```