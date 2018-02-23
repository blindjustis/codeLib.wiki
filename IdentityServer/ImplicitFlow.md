# Implicit FLow

Implicit flow does not support refresh tokens.

The identity server is responsible for rendering the login pages.

The details of the request are on the querystring (!)

The IS configuration looks like:

```csharp
    new Client
    {
        ClientName = "Implicit workflow for swagger",
        ClientId = "swagger",
        //AccessTokenType = AccessTokenType.Reference,  //what this does is store the actual cred son the auth server and emits a ref token
                                                        //the  resource server needs to validate the token against the on stored on the server.
                                                        //requires credentials in the request 
                                                        //I think this involves scope secrets - set on scope in IS and resource server config
        //AccessTokenLifetime = 600, // 10 minutes, default 60 minutes
        AllowedGrantTypes = GrantTypes.Implicit,
        AllowAccessTokensViaBrowser = true,
        RedirectUris = new List<string>
        {
            "http://localhost:5001/swagger/o2c.html"

        },
        PostLogoutRedirectUris = new List<string>
        {
            "https://localhost:5001/Unauthorized"
        },
        AllowedCorsOrigins = new List<string>
        {
            "https://localhost:5001",
            "http://localhost:5001"
        },
        AllowedScopes = new List<string>
        {
            "w2p",
            StandardScopes.OpenId.Name,
            StandardScopes.Profile.Name
            //no refresh - no client creds for implicit either
        },
        RequireConsent = false,
        ClientSecrets = new List<Secret>
        {
            new Secret("GiantMushroomMorningside".Sha256())
        }
    }
```

This particular client id for swagger. - check the redirect url.

in this case the login is pure javascript. -see an apropriate library `oidc-client.js` for example.

