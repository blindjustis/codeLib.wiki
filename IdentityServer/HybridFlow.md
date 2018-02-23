# Hybrid flow

In a hybrid flow, the identity server is responsible for providing the login pages for the user.

The client web application redirects the user to the Identity server, the user loggis in on the IS,
and is redirected back to the client app on successful login, along with a valid token.

This work flow can return refresh tokens if required, but these should be retained on the client server rather than in 
a javascript applivation.

It can also be configured for reference tokens, which have to be sent to the IS to be validated to get 
a proper bearer token.

## IS

Client class in the IS configuration

```csharp
new Client
{
    ClientId = "mvc",
    ClientName = "Hybrid workflow for mvc",
    AllowedGrantTypes = GrantTypes.Hybrid,
    RedirectUris = new List<string>
    {
        "http://localhost:5002/signin-oidc"
    },
    PostLogoutRedirectUris = new List<string>
    {
        "http://localhost:5002"
    },
    ClientSecrets = new List<Secret>
    {
        new Secret("GiantMushroomMorningside".Sha256())
    },
    //AccessTokenType = AccessTokenType.Reference,
    //AccessTokenLifetime = 600, // 10 minutes, default 60 minutes
    //AllowAccessTokensViaBrowser = true,
    //AllowedCorsOrigins = new List<string>
    //{
    //    "https://localhost:5002",
    //    "http://localhost:5002"
    //},
    AllowedScopes = new List<string>
    {
        StandardScopes.OpenId.Name,
        StandardScopes.Profile.Name,
        "w2p"
    },
    RequireConsent = false
}
```

note the configured redirec url - this needs to match.

This is set up for a pure microsoft client:

```csharp
public void Configure(IApplicationBuilder app, IHostingEnvironment env, ILoggerFactory loggerFactory)
{
    //...

    app.UseCookieAuthentication(new CookieAuthenticationOptions
    {
        AuthenticationScheme = "Cookies",
        AutomaticAuthenticate = true
    });

    var options = app.ApplicationServices.GetService<IOptions<SiteConfig>>();
    var config = options.Value;

    var oidcOptions = new OpenIdConnectOptions
    {
        AuthenticationScheme = "oidc",
        SignInScheme = "Cookies",

        Authority = config.AuthServer,
        RequireHttpsMetadata = false,
        PostLogoutRedirectUri = config.SiteBaseAddress,
        ClientId = "mvc",
        ClientSecret = "GiantMushroomMorningside",
        ResponseType = "code id_token",
        GetClaimsFromUserInfoEndpoint = true,
        SaveTokens = true
    };

    //...
}       
```
