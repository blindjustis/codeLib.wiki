# Cookie authentication

reference `Microsoft.AspNetCore.Authentication.Cookies`
in project.json

In the startup class:

```csharp
app.UseCookieAuthentication(new CookieAuthenticationOptions()
{
    AuthenticationScheme = "MyCookieMiddlewareInstance",
    LoginPath = new PathString("/Account/Unauthorized/"),
    AccessDeniedPath = new PathString("/Account/Forbidden/"),
    AutomaticAuthenticate = true,
    AutomaticChallenge = true
});
```

note that ths needs to come in the pipeline before any components that
either need the users identity or need to be protected.

The login path is an action that will begin the login process.
The action will render the login page. The post action (typically) for the page
will log the user in if they successfully pass the correct data.

`await HttpContext.Authentication.SignInAsync("MyCookieMiddlewareInstance", principal);`

note that the authentication scheme must match the value in the `UseCookieAuthentication`.
the `principal` argument is a claims based principal asserting the users rights:

```csharp
var myclaims = new List<Claim>(new Claim[] { new Claim("Id", "SOME USER ID FROM SOMEWHERE!!") });

var claimsPrincipal = new ClaimsPrincipal(new ClaimsIdentity(myclaims, "MyCookieMiddlewareInstance"));

HttpContext.Authentication.SignInAsync("MyCookieMiddlewareInstance", claimsPrincipal).Wait();

return RedirectToAction("Index", "Home");
```

note that the identity needs an authentication type, value is not constrained, just indicates
the method of authentication used to create the identity.

If it is not set the identity will not have the property IsAuthenticated set to true.

Note that the best bet is to use `ClaimsIdentity.DefaultNameClaimType` and
`ClaimsIdentity.DefaultRoleClaimType` for user name and roles.

id is typically `"sub"`.

To log a user out:

`await HttpContext.Authentication.SignOutAsync("MyCookieMiddlewareInstance");` again
the authentication scheme must match.