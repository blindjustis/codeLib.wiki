# Implementing OAUTH 2 in Web API

Install the required NUGET packages:

    Microsoft.AspNet.WebApi.Owin 
    Microsoft.Owin.Host.SystemWeb 
    Microsoft.Owin.Security.Oauth

Add a Startup Class

``` csharp
[assembly: Microsoft.Owin.OwinStartup(typeof(Startup))]

    public class Startup
    {
        public void Configuration(IAppBuilder app)
        {
            // token generation
            app.UseOAuthAuthorizationServer(new OAuthAuthorizationServerOptions
            {
                // for demo purposes
                AllowInsecureHttp = true,

                TokenEndpointPath = new PathString("/token"),
                AccessTokenExpireTimeSpan = TimeSpan.FromSeconds(ntimeout),

                Provider = new AuthService(...),
                RefreshTokenProvider = new RefreshService(...)
            });

            // token consumption
            app.UseOAuthBearerAuthentication(new OAuthBearerAuthenticationOptions());
        }
    }

```

Where `AuthService` => `OAuthAuthorizationServerProvider`
and `RefreshService` => `IAuthenticationTokenProvider`

``` csharp

    public class AuthService : OAuthAuthorizationServerProvider
    {

        public override async Task ValidateClientAuthentication(OAuthValidateClientAuthenticationContext context)
        {
            string id, secret;
            if (context.TryGetBasicCredentials(out id, out secret))
            {
                // validate client credentials, ie the app wanting the rights
                // on success call context.Validated();
            } //else log error
        }

        public override async Task GrantResourceOwnerCredentials(OAuthGrantResourceOwnerCredentialsContext context)
        {
            //the users credentials are context.UserName, context.Password
            //if invalid call context.Rejected();
            //else call context.Validated(ticket)
            //where ticket is an instance of Microsoft.Owin.Security.AuthenticationTicket
        }

        public override async Task GrantRefreshToken(OAuthGrantRefreshTokenContext context)
        {
            // test the request - you can get the props from 
            // context.Ticket.Properties.Dictionary["as:client_id"];
            // typically the props should have the client id added as key "as:client_id"
            // which should be the same
            // if ok call  context.Validated(newTicket);
            // else call context.Rejected();
        }
    }

```

``` csharp

    /// note the methods erquired by the interface that are not implemented
    public class AuthRefreshService : IAuthenticationTokenProvider
    {
        public void Create(AuthenticationTokenCreateContext context)
        {
            throw new NotImplementedException();
        }

        public async Task CreateAsync(AuthenticationTokenCreateContext context)
        {
            var refreshTokenProperties = new AuthenticationProperties(context.Ticket.Properties.Dictionary)
            {
                IssuedUtc = context.Ticket.Properties.IssuedUtc,
                ExpiresUtc = DateTime.UtcNow.AddDays(1)
            };
            var refreshTokenTicket = new AuthenticationTicket(context.Ticket.Identity, refreshTokenProperties);

            var key = CreateKey();

            await this.ticketStore.Add(key, refreshTokenTicket);
            var serialized = string.Format("{0}:{1}", key.Item1, key.Item2);
            context.SetToken(serialized);
        }
        
        public void Receive(AuthenticationTokenReceiveContext context)
        {
            throw new NotImplementedException();
        }

        //refresh tickets typically single use
        public async Task ReceiveAsync(AuthenticationTokenReceiveContext context)
        {
            //var original token key = context.Token; created by CreateAsync
            //fetch the ticket from storage using token key
            //delete and
            //context.SetTicket(ticket);
        }
    }

```

