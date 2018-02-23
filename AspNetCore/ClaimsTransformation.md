# Claims Transformation

# .Net core 1x
An implementation of IClaimsTransformer can be inserted in the midleware pipline.

it will modify the claims principal to add further claimes.

The implementation is configured in the pipeline as follows:
```csharp
app.UseClaimsTransformation(new ClaimsTransformationOptions
            {
                Transformer = new ClaimsTransformer()
            });
'''

Where in this case the implementation class is called `ClaimsTransformer`.

A trivial example implementation that adds an admin role to the principal.
```csharp
   public class ClaimsTransformer : IClaimsTransformer
    {
        public Task<ClaimsPrincipal> TransformAsync(ClaimsTransformationContext context)
        {
             var principal = context.Principal;
            ((ClaimsIdentity)principal.Identity).AddClaim(new Claim("role", "admin")); //note the claim type is "role" - this is the value defined for the identity
            return Task.FromResult(principal);
        }
    }
```

Note that a typocal implementation will have database access, so will typically be async and
have services injected in the constructor.

It is important to remember the following 2 items:

1) Some claim names depend on the the source of the principal, e.g. the role claim name.
in the case of the  role claim the name is exposed as a property of the principal.

2) the order of creation in the pipe line is important. so if there is middleware to
accept a JWT token for example, this componant must be added after the JWT middleware,
so that the principal has already been created. Another identity will be created otherwise.

# .net Core 2x

Note the interface name has changed: `IClaimsTransformation`

The transformer is configured in the `ConfigureServices`

```csharp
public IServiceProvider ConfigureServices(IServiceCollection services)
{
    //...
    services.AddSingleton<IClaimsTransformation, ClaimsTransformer>();
    //...
}
```

And the method sig has changed. Note that the ClaimsTransformer is now sourced form the IOC container, so any
constructor parameters will be also sourced from there.

```csharp
public class ClaimsTransformer : IClaimsTransformation
{
    public async Task<ClaimsPrincipal> TransformAsync(ClaimsPrincipal principal)
    {
    }
}
```

