# Implicit flow implementation

## Auth setup

This configures the OWIN pipeline for implicit flow.
note that the first `UseCookieAuthentication` has `AuthenticationMode = AuthenticationMode.Passive` 
and `AuthenticationType = "Application"`. The `AuthenticationType` can be any unique string.

This means that the method wont trigger on it's own from a plain old 401.

The `UseOAuthAuthorizationServer` deeper down the pipe specifies a `AuthorizeEndpointPath`.
This is an MVC controler route (see the controller below).

The important feature of Katana is that this is a stack of interceptors.
They can execute code both on the way down (to the routes end point),
and on the way back after the endpoint has executed.

The actual handlers execute FILO.

Calls like `UseCookieAuthentication` and `UseOAuthAuthorizationServer` on the appbuilder 
insert handlers in the chain.
The first one is the first one the request encounters on the way to the end point 
and the last one on the return to the client.

The simplest interceptor:

``` csharp
    app.Use(async (Context, next) =>
            {
                await next.Invoke();
            });
```

you can place breakpoints before and after `await next.Invoke();`

The authentication endpoint can maintain a login state using cookies, so multiple
visits to the same endpoint by the same resource owner in a limited period of time dont require
re-authentication.

The resulting flow is (see below).

On a request to `AuthorizeEndpointPath` nothing in the pipline triggers on the way in.
The endpoint checks to see if the current request is authenticated. (is the user already logged in)
## If not (skipped if logged in)
    the controller issues a challenge :

``` csharp
var authentication = HttpContext.GetOwinContext().Authentication;
authentication.Challenge("Application");
return new HttpUnauthorizedResult();  //401
```

Note that the name of the challenge matches the `AuthenticationType` matches the configuration
of the first `UseCookieAuthentication`

The challenge means that the handler it inserted will trigger on the return to that handler.

It (this is what it does) will convert the 401 to a redirect to its configured login URL.
The current URL for the `AuthorizeEndpointPath` will be the return URL on the querystring
along with the original querystring as the query string to `AuthorizeEndpointPath`.

The browser will make the login request, interacting with the server until the user is authenticated.
When the controller for that process finally authenticates the user and calls :

``` csharp
var authentication = HttpContext.GetOwinContext().Authentication;
authentication.SignIn( ... set claims ... , "Application");
return new HttpStatusCodeResult(200);
```

Again the first handler inserted by the first `UseCookieAuthentication` will trigger:
Note that the SignIn used the same authentication type identifier as the first handler (the last sign in parameter)
`"Application"`. It will see the user is now logged in and redirect the user to the url in the return_url query string
(? or perhaps the `AuthorizeEndpointPath` not tested or documented ?) resulting in a 302.

The browser will revisit the original `AuthorizeEndpointPath`, but now is authenticated, see next.
(note the final redirect will be rechecked)

## If Authenticated
The `AuthorizeEndpointPath` has the option of displaying a page to see if the user is prepared to grant the client app access.

When all the requirements are satisfied, the `AuthorizeEndpointPath` endpoint will:

``` csharp
    var ticket = authentication.AuthenticateAsync("Application").Result;
    var identity = ticket != null ? ticket.Identity : null;
    identity = new ClaimsIdentity(identity.Claims, "Bearer", identity.NameClaimType, identity.RoleClaimType);
    authentication.SignIn(identity);
    return new HttpStatusCodeResult(200);
```

Which creates the bearer token. In this example the claims are copied from the identity created by the login controller.
This code is in the controller. This result is modified by the handler inserted by `UseOAuthAuthorizationServer`,
and results in a 302 redirect being returned to the browser, which redirects to a URL on the client site which will manage the token,
and display the client app ui.


## Configuration od Katana pipeline
``` csharp
    using Constants;
    using Microsoft.Owin;
    using Microsoft.Owin.Security;
    using Microsoft.Owin.Security.Cookies;
    using Microsoft.Owin.Security.Infrastructure;
    using Microsoft.Owin.Security.OAuth;
    using Owin;
    using System;
    using System.Collections.Concurrent;
    using System.Linq;
    using System.Security.Claims;
    using System.Security.Principal;
    using System.Threading.Tasks;

    public partial class Startup
    {
        public void ConfigureAuth(IAppBuilder app)
        {
            app.Use(async (Context, next) =>
            {
                await next.Invoke();
            });

            // Enable Application Sign In Cookie
            app.UseCookieAuthentication(new CookieAuthenticationOptions
            {
                AuthenticationType = "Application",
                AuthenticationMode = AuthenticationMode.Passive,
                LoginPath = new PathString(Paths.LoginPath),
                LogoutPath = new PathString(Paths.LogoutPath),
            });

            app.Use(async (Context, next) =>
            {
                await next.Invoke();
            });

            // Enable External Sign In Cookie
            app.SetDefaultSignInAsAuthenticationType("External");

            app.Use(async (Context, next) =>
            {
                await next.Invoke();
            });

            app.UseCookieAuthentication(new CookieAuthenticationOptions
            {
                AuthenticationType = "External",
                AuthenticationMode = AuthenticationMode.Passive,
                CookieName = CookieAuthenticationDefaults.CookiePrefix + "External",
                ExpireTimeSpan = TimeSpan.FromMinutes(5),
            });

            app.Use(async (Context, next) =>
            {
                await next.Invoke();
            });

            // Enable google authentication
            app.UseGoogleAuthentication();

            app.Use(async (Context, next) =>
            {
                await next.Invoke();
            });

            // Setup Authorization Server
            app.UseOAuthAuthorizationServer(new OAuthAuthorizationServerOptions
            {
                AuthorizeEndpointPath = new PathString(Paths.AuthorizePath),
                TokenEndpointPath = new PathString(Paths.TokenPath),
                ApplicationCanDisplayErrors = true,
#if DEBUG
                AllowInsecureHttp = true,
#endif
                // Authorization server provider which controls the lifecycle of Authorization Server
                Provider = new OAuthAuthorizationServerProvider
                {
                    OnValidateClientRedirectUri = ValidateClientRedirectUri,
                    OnValidateClientAuthentication = ValidateClientAuthentication,
                    OnGrantResourceOwnerCredentials = GrantResourceOwnerCredentials,
                    OnGrantClientCredentials = GrantClientCredetails
                },

                // Authorization code provider which creates and receives authorization code
                AuthorizationCodeProvider = new AuthenticationTokenProvider
                {
                    OnCreate = CreateAuthenticationCode,
                    OnReceive = ReceiveAuthenticationCode,
                },

                // Refresh token provider which creates and receives referesh token
                RefreshTokenProvider = new AuthenticationTokenProvider
                {
                    OnCreate = CreateRefreshToken,
                    OnReceive = ReceiveRefreshToken,
                }
            });

            app.Use(async (Context, next) =>
            {
                await next.Invoke();
            });
        }

        //in this case we expect specific return endpoints based on client identity
        //more commonly, it will only check the domain matches the client identity
        //an thus that the client id is valid
        //so that the resource owner cannot be spoofed
        private Task ValidateClientRedirectUri(OAuthValidateClientRedirectUriContext context)
        {
            if (context.ClientId == Clients.Client1.Id)
            {
                context.Validated(Clients.Client1.RedirectUrl);
            }
            else if (context.ClientId == Clients.Client2.Id)
            {
                context.Validated(Clients.Client2.RedirectUrl);
            }
            else if (context.ClientId == Clients.Client3.Id)
            {
                context.Validated(context.RedirectUri);
            }
            return Task.FromResult(0);
        }

        private Task ValidateClientAuthentication(OAuthValidateClientAuthenticationContext context)
        {
            string clientId;
            string clientSecret;
            if (context.TryGetBasicCredentials(out clientId, out clientSecret) ||
                context.TryGetFormCredentials(out clientId, out clientSecret))
            {
                if (clientId == Clients.Client1.Id && clientSecret == Clients.Client1.Secret)
                {
                    context.Validated();
                }
                else if (clientId == Clients.Client2.Id && clientSecret == Clients.Client2.Secret)
                {
                    context.Validated();
                }
            }
            return Task.FromResult(0);
        }

        private Task GrantResourceOwnerCredentials(OAuthGrantResourceOwnerCredentialsContext context)
        {
            var identity = new ClaimsIdentity(new GenericIdentity(context.UserName, OAuthDefaults.AuthenticationType), context.Scope.Select(x => new Claim("urn:oauth:scope", x)));

            context.Validated(identity);

            return Task.FromResult(0);
        }

        private Task GrantClientCredetails(OAuthGrantClientCredentialsContext context)
        {
            var identity = new ClaimsIdentity(new GenericIdentity(context.ClientId, OAuthDefaults.AuthenticationType), context.Scope.Select(x => new Claim("urn:oauth:scope", x)));

            context.Validated(identity);

            return Task.FromResult(0);
        }

        private readonly ConcurrentDictionary<string, string> _authenticationCodes =
            new ConcurrentDictionary<string, string>(StringComparer.Ordinal);

        private void CreateAuthenticationCode(AuthenticationTokenCreateContext context)
        {
            context.SetToken(Guid.NewGuid().ToString("n") + Guid.NewGuid().ToString("n"));
            _authenticationCodes[context.Token] = context.SerializeTicket();
        }

        private void ReceiveAuthenticationCode(AuthenticationTokenReceiveContext context)
        {
            string value;
            if (_authenticationCodes.TryRemove(context.Token, out value))
            {
                context.DeserializeTicket(value);
            }
        }

        private void CreateRefreshToken(AuthenticationTokenCreateContext context)
        {
            context.SetToken(context.SerializeTicket());
        }

        private void ReceiveRefreshToken(AuthenticationTokenReceiveContext context)
        {
            context.DeserializeTicket(context.Token);
        }
    }
```

## the `AuthorizeEndpointPath` endpoint

``` csharp
    using System.Security.Claims;
    using System.Web;
    using System.Web.Mvc;

    public class OAuthController : Controller
    {
        public ActionResult Authorize()
        {
            //if (! (Response.StatusCode == 200 || Response.StatusCode == 204))
            //{
            //    return View("AuthorizeError");
            //}

            var authentication = HttpContext.GetOwinContext().Authentication;
            var ticket = authentication.AuthenticateAsync("Application").Result;
            var identity = ticket != null ? ticket.Identity : null;
            if (identity == null)
            {
                authentication.Challenge("Application");
                return new HttpUnauthorizedResult();
            }

            var scopes = (Request.QueryString.Get("scope") ?? "").Split(' ');

            if (Request.HttpMethod == "POST")
            {
                if (!string.IsNullOrEmpty(Request.Form.Get("submit.Grant")))
                {
                    identity = new ClaimsIdentity(identity.Claims, "Bearer", identity.NameClaimType, identity.RoleClaimType);
                    foreach (var scope in scopes)
                    {
                        identity.AddClaim(new Claim("urn:oauth:scope", scope));
                    }
                    authentication.SignIn(identity);
                    return new HttpStatusCodeResult(200);
                }
                if (!string.IsNullOrEmpty(Request.Form.Get("submit.Login")))
                {
                    authentication.SignOut("Application");
                    authentication.Challenge("Application");
                    return new HttpUnauthorizedResult();
                }
            }

            return View();
        }
    }
```

## The authorisation controller

``` csharp
    using Microsoft.Owin.Security;
    using System.Security.Claims;
    using System.Web;
    using System.Web.Mvc;

    public class AccountController : Controller
    {
        public ActionResult Login()
        {
            var authentication = HttpContext.GetOwinContext().Authentication;
            if (Request.HttpMethod == "POST")
            {
                var isPersistent = !string.IsNullOrEmpty(Request.Form.Get("isPersistent"));

                if (!string.IsNullOrEmpty(Request.Form.Get("submit.Signin")))
                {
                    authentication.SignIn(
                        new AuthenticationProperties { IsPersistent = isPersistent },
                        new ClaimsIdentity(new[] { new Claim(ClaimsIdentity.DefaultNameClaimType, Request.Form["username"]) }, "Application"));
                    return new HttpStatusCodeResult(200);
                }
            }

            return View();
        }

        public ActionResult Logout()
        {
            return View();
        }

        public ActionResult External()
        {
            var authentication = HttpContext.GetOwinContext().Authentication;
            if (Request.HttpMethod == "POST")
            {
                foreach (var key in Request.Form.AllKeys)
                {
                    if (key.StartsWith("submit.External.") && !string.IsNullOrEmpty(Request.Form.Get(key)))
                    {
                        var authType = key.Substring("submit.External.".Length);
                        authentication.Challenge(authType);
                        return new HttpUnauthorizedResult();
                    }
                }
            }
            var identity = authentication.AuthenticateAsync("External").Result.Identity;
            if (identity != null)
            {
                authentication.SignOut("External");
                authentication.SignIn(
                    new AuthenticationProperties { IsPersistent = true },
                    new ClaimsIdentity(identity.Claims, "Application", identity.NameClaimType, identity.RoleClaimType));
                return Redirect(Request.QueryString["ReturnUrl"]);
            }

            return View();
        }
    }
```
