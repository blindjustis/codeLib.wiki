# Using OAuth with web api
These are for 'Resource Owner Password Credentials Grant' OAuth flow.

Note that there are four parties in this transation:
The user (with say a username and password)
The client (a software application with its own credentials)
The Authentication service (that issues tokens)
The Resource (that requires a token for authetication).

It optionally implements refresh (- see appendix at the end)
This is the result of implementing `IAuthenticationTokenProvider`, 
and registering it with the `RefreshTokenProvider` property in `OAuthAuthorizationServerOptions`

This results in the token getting a refreah token issued along with the basic autherisation token.
It allows the token to be refereshed without the client application storing the user's authentication details.

The client can use the autherisation token until it expires, and then use the refresh token to request
a  new autherisation token without the reentry of the users credentials. 

The client can either use the autherisation token until they receive a 401 status,
or track the time and request a new token on a timely basis.

The refresh token obviously has a longer lifespan than the autherisation token.

Note that the request from the client to refresh the autherisation token, results in a new token being issued.
This is an oppertunity to update the asserted data.

# NOTE

If the site mixes cookie authentication for users and also uses oath for WebApi
register the cookie authentication first in the startup. (or it wont work.)

I.E.

    app.UseCookieAuthentication(cookieOptions);
    app.UseOAuthAuthorizationServer(oAuthServerOptions);
    app.UseOAuthBearerAuthentication(oAuthBearerOptions);
    
If you do this you can use the cookie auth to call get methods in webapi from a browser
I.E the MVC login page on the same site.

## Nuget packages
Install the following packages:

Microsoft.Owin
Microsoft.Owin.Security.OAuth
Microsoft.Owin.Host.SystemWeb
(note that these will install other dependent packages)

## Startup
The system is initialised in the common OWIN startup class:

    [assembly: Microsoft.Owin.OwinStartup(typeof(EmbeddedAuthorizationServer.Startup))]
    namespace EmbeddedAuthorizationServer
    {
        using EmbeddedAuthorizationServer.Provider;
        using Microsoft.Owin;
        using Microsoft.Owin.Security.OAuth;
        using Owin;
        using System;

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
                        AccessTokenExpireTimeSpan = TimeSpan.FromSeconds(5),

                        Provider = new SimpleAuthorizationServerProvider(),
                        RefreshTokenProvider = new SimpleRefreshTokenProvider()
                    });

                // token consumption
                app.UseOAuthBearerAuthentication(new OAuthBearerAuthenticationOptions());
                  
                //option if all of startup is in this class rather than Gobal.Asax.cs  
                //app.UseWebApi(WebApiConfig.Register());
            }
        }
    }

This creates an endpoint at /token that will issue tokens on successful authentication.
Note that this implementation has a very short validation window for the token that will 
be created - 5 seconds

It will use the classes `SimpleAuthorizationServerProvider` and `SimpleRefreshTokenProvider`:

## Authorisation service class
Note that this simple implementation does not implement proper authentication

`ValidateClientAuthentication` is the method called by the client application to authenticate its self.
`GrantResourceOwnerCredentials` is the method called by the user to create the token for the client application.

The client authenticates in an http sense with the service using the first method to create the token based on the second method

    using Microsoft.Owin.Security;
    using Microsoft.Owin.Security.OAuth;
    using System;
    using System.Collections.Generic;
    using System.Linq;
    using System.Security.Claims;
    using System.Threading.Tasks;

    public class SimpleAuthorizationServerProvider : OAuthAuthorizationServerProvider
    {
        public override async Task ValidateClientAuthentication(OAuthValidateClientAuthenticationContext context)
        {
            // validate client credentials
            // should be stored securely (salted, hashed, iterated)
            string id, secret;
            if (context.TryGetBasicCredentials(out id, out secret))
            {
                if (secret == "secret")
                {
                    context.Validated();
                }
            }
        }

        public override async Task GrantResourceOwnerCredentials(OAuthGrantResourceOwnerCredentialsContext context)
        {
            // validate user credentials (demo mode)
            // should be stored securely (salted, hashed, iterated)
            if (context.UserName != context.Password)
            {
                context.Rejected();
                return;
            }

            // create identity
            var id = new ClaimsIdentity(context.Options.AuthenticationType);
            id.AddClaim(new Claim("sub", context.UserName));
            id.AddClaim(new Claim("role", "user"));

            // create metadata to pass on to refresh token provider
            var props = new AuthenticationProperties(new Dictionary<string, string>
                {
                    { "as:client_id", context.ClientId }
                });

            var ticket = new AuthenticationTicket(id, props);
            context.Validated(ticket);
        }

        //This version checks that the client id matches the client id asserted by the original toke being refreshed
        public override async Task GrantRefreshToken(OAuthGrantRefreshTokenContext context)
        {
            var originalClient = context.Ticket.Properties.Dictionary["as:client_id"];
            var currentClient = context.ClientId;

            // enforce client binding of refresh token
            if (originalClient != currentClient)
            {
                context.Rejected();
                return;
            }

            // chance to change authentication ticket for refresh token requests            
            //this example adds a new claim => newClaim (!)
            var newId = new ClaimsIdentity(context.Ticket.Identity);
            Claim claim;
            if ((claim = newId.Claims.SingleOrDefault(c => c.Type == "newClaim")) != null)
            {
                newId.RemoveClaim(claim);
            }

            newId.AddClaim(new Claim("newClaim", DateTime.UtcNow.Millisecond.ToString()));

            var newTicket = new AuthenticationTicket(newId, context.Ticket.Properties);
            context.Validated(newTicket);
        }

## A non production source of renewal tokens:
This service creates a refresh token added to the auth token, it can be used to request a new token
The serivce captures the asserted identy in the create phase, and creates a handle to that identity

The create is triggered on the creation of the authorisation token, and adds the handle to the id to the token.
The receive is triggered on the receipt of the refresh request. it removes the cached identity.
the create will then be called on the refreshed token issued by the `GrantRefreshToken`

    using Microsoft.Owin.Security;
    using Microsoft.Owin.Security.Infrastructure;
    using System;
    using System.Collections.Concurrent;
    using System.Threading.Tasks;

    // sample persistence of refresh tokens
    // this is not production ready!
    //a production version would hash the key to the data, and store it in a PERSISTENT cache
    //so the app can be deployed on multiple machines
    
    public class SimpleRefreshTokenProvider : IAuthenticationTokenProvider
    {
        private static ConcurrentDictionary<string, AuthenticationTicket> _refreshTokens = new ConcurrentDictionary<string, AuthenticationTicket>();

        public async Task CreateAsync(AuthenticationTokenCreateContext context)
        {
            var guid = Guid.NewGuid().ToString();

            // maybe only create a handle the first time, then re-use for same client
            // copy properties and set the desired lifetime of refresh token
            var refreshTokenProperties = new AuthenticationProperties(context.Ticket.Properties.Dictionary)
            {
                IssuedUtc = context.Ticket.Properties.IssuedUtc,
                ExpiresUtc = DateTime.UtcNow.AddYears(1)
            };
            var refreshTokenTicket = new AuthenticationTicket(context.Ticket.Identity, refreshTokenProperties);

            //_refreshTokens.TryAdd(guid, context.Ticket);
            _refreshTokens.TryAdd(guid, refreshTokenTicket);

            // consider storing only the hash of the handle
            context.SetToken(guid);
        }

        public async Task ReceiveAsync(AuthenticationTokenReceiveContext context)
        {
            AuthenticationTicket ticket;
            if (_refreshTokens.TryRemove(context.Token, out ticket))
            {
                context.SetTicket(ticket);
            }
        }

        public void Create(AuthenticationTokenCreateContext context)
        {
            throw new NotImplementedException();
        }

        public void Receive(AuthenticationTokenReceiveContext context)
        {
            throw new NotImplementedException();
        }
    }
    
# Client Code
Simplest is to implement a client based on the `Thinktecture.IdentityModel.Client`
example:

    using Thinktecture.IdentityModel.Client;

    //client software credentials
    var client = new OAuth2Client(
        new Uri("http://localhost:2727/token"),
        "client1",
        "secret");

    //get a token with refresh token with the users credentials
    var response = client.RequestResourceOwnerPasswordAsync("bob", "bob").Result;
    return response;
    
The token can now be refreshed

    var client = new OAuth2Client(
    new Uri("http://localhost:2727/token"),
        "client1",
        "secret");

    var response = client.RequestRefreshTokenAsync(refreshToken).Result;
    return response;
    
in each case the token to use to obtain the resource is the `AccessToken` property of the object returned in the response.

The input to the refresh call is the `RefreshToken` property of the response.

Note in the above implementation, a refresh token value can only be used once. The result of the refresh will contain a new refresh token.

# RFC 6749 Appendix
  +--------+                                           +---------------+
  |        |--(A)------- Authorization Grant --------->|               |
  |        |                                           |               |
  |        |<-(B)----------- Access Token -------------|               |
  |        |               & Refresh Token             |               |
  |        |                                           |               |
  |        |                            +----------+   |               |
  |        |--(C)---- Access Token ---->|          |   |               |
  |        |                            |          |   |               |
  |        |<-(D)- Protected Resource --| Resource |   | Authorization |
  | Client |                            |  Server  |   |     Server    |
  |        |--(E)---- Access Token ---->|          |   |               |
  |        |                            |          |   |               |
  |        |<-(F)- Invalid Token Error -|          |   |               |
  |        |                            +----------+   |               |
  |        |                                           |               |
  |        |--(G)----------- Refresh Token ----------->|               |
  |        |                                           |               |
  |        |<-(H)----------- Access Token -------------|               |
  +--------+           & Optional Refresh Token        +---------------+

               Figure 2: Refreshing an Expired Access Token

   The flow illustrated in Figure 2 includes the following steps:

   (A)  The client requests an access token by authenticating with the
        authorization server and presenting an authorization grant.

   (B)  The authorization server authenticates the client and validates
        the authorization grant, and if valid, issues an access token
        and a refresh token.

   (C)  The client makes a protected resource request to the resource
        server by presenting the access token.

   (D)  The resource server validates the access token, and if valid,
        serves the request.

   (E)  Steps (C) and (D) repeat until the access token expires.  If the
        client knows the access token expired, it skips to step (G);
        otherwise, it makes another protected resource request.

   (F)  Since the access token is invalid, the resource server returns
        an invalid token error.

   (G)  The client requests a new access token by authenticating with
        the authorization server and presenting the refresh token.  The
        client authentication requirements are based on the client type
        and on the authorization server policies.

   (H)  The authorization server authenticates the client and validates
        the refresh token, and if valid, issues a new access token (and,
        optionally, a new refresh token).
 