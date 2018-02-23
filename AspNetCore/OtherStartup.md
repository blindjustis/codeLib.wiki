# Other startup items:

## set the policy name for the user

policies can be set in the `ConfigureServices` startup method.

```csharp
    services.AddAuthorization(options =>
    {
        options.AddPolicy(Startup.AccessPolicyName, policy => policy.RequireClaim("scope", _scope));
        options.AddPolicy(Startup.TestPolicyName, policy => policy.RequireClaim("scope", "w2pTest"));
    });
```

which you use with the `Authorize` attribute to restrict access. ex. uses policy `Startup.AccessPolicyName` (a string)
and a required role `Cashfac.CashGrid.Services.Constants.Roles.AllAccess`

Remember that the claim key expected for roles depends on the identity type.
Use `id.RoleClaimType` for the claim key e.g. `id.AddClaim(new Claim(id.RoleClaimType, role));`
where id is the IDentity the claims are added to e.g. `id = new ClaimsIdentity(AuthType);`
note `AuthType` is a descriptive string. See claims transformation below for an example source.

```csharp
[Authorize(Startup.AccessPolicyName, Roles = Cashfac.CashGrid.Services.Constants.Roles.AllAccess)]
```

## claims
You can add claims to the current user in configure:

```csharp
    app.UseClaimsTransformation(new ClaimsTransformationOptions
    {
        Transformer = new ClaimsTransformer(/*params as required*/)
    });
```

where ClaimsTransformer is a class you develop that implements `IClaimsTransformer`

Implementing `public async Task<ClaimsPrincipal> TransformAsync(ClaimsTransformationContext context)`

```csharp
        public async Task<ClaimsPrincipal> TransformAsync(ClaimsTransformationContext context)
        {
            if (!context.Principal.Identity.IsAuthenticated) return context.Principal;

            var principal = context.Principal;
            var identity = ((ClaimsIdentity)principal.Identity);
            var name = identity.Claims.Single(c => c.Type == "sub").Value;
            var clientId = identity.Claims.SingleOrDefault(c => c.Type == "client_id").Value;
            var authType = identity.Claims.SingleOrDefault(c => c.Type == "amr").Value;

            var coid = Guid.NewGuid();
            context.Context.Items["coid"] = coid; //coid available for logging;

            var method = context.Context.Request.Method;
            var path = context.Context.Request.Path;
            _logger.LogInformation("{name} {method} {path} ", method, path, name);

            var client = await _clientService.GetUserId( _sharedPartitionKeySource.GetSharedPartitionConnectionString(),name);


            var credentials = new SecureCredentials(client, clientId, authType, "00", coid);
            credentials.GetClaims(identity);
            return principal;
        }
```

In this example creating a new `SecureCredentials` actually creates the claims and returns the appropriate principal with the claims attached.