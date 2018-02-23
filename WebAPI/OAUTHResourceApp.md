# For the resource service

If they are going to support AJAX clients the services will have to support CORS (see separate doc).

For authentication all they require is (implicit or resource holder password grants):

``` csharp
    using Owin;

    public partial class Startup
    {
        public void ConfigureAuth(IAppBuilder app)
        {
            app.UseOAuthBearerAuthentication(new Microsoft.Owin.Security.OAuth.OAuthBearerAuthenticationOptions());
        }
    }
```