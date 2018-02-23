# Configure a Resource for IdentityServer4

Install the Nuget Package `IdentityServer4.AccessTokenValidation`

In this example, the controllers are marked to expect roles (that are unknown by the authentication server)
The aim is to ensure that they are only executed by tokens with the `api1` or `api2` scopes.
if you have `api1` you have read access, `api2` readwrite. This could also be managed by roles int his example.
(in this case a read write user need both api1 and api2 see the config ScopeName)

The role calims are asserted in the pipeline by code in the client application.

An important issue is that the type of the token will control the name of any claim.
Using JWT tokens the name for a role claim is just "role". The native windows claims has a much longer key.
The value of the key to indicate a role, is a property of the idnetity the claim is being added to, 
and available programatically if required.

The most important claims in the token are:
| Claim type | Value is |
|---|---|
|"sub"| The indentity for the user asserted by the identity server|
| "client_id" | the identity of the applciation using the users credentials |
| "role" | this claim will be added by the resource server in this example, typically based on the value of sub and/or client_id |

In this case policies are configured in the `ConfigureServices` method
note that the policies are mapped to checks for scope claims:

``` csharp
        public void ConfigureServices(IServiceCollection services)
        {
            // Add framework services.
            services.AddMvc();

            services.AddAuthorization(options =>
            {
                options.AddPolicy("read", policy => policy.RequireClaim("scope", "api1"));
                options.AddPolicy("readwrite", policy => policy.RequireClaim("scope", "api12"));
            });
        }
```

The authentication software is configured in the `Configure` method of the `Startup` class.
Note the order of the statements is crucial - the pipeline assembled needs to: 
* Get the identity from the token
* Add the appropriate roles
* Execute the target MVC etc.

``` csharp
       public void Configure(IApplicationBuilder app, IHostingEnvironment env, ILoggerFactory loggerFactory)
        {
            loggerFactory.AddConsole(Configuration.GetSection("Logging"));
            loggerFactory.AddDebug();

            //All must be before app.UseMvc();
            //in this order
            app.UseIdentityServerAuthentication(
                    new IdentityServerAuthenticationOptions
                    {
                        Authority = "http://localhost:5000",
                        ScopeName = "api1",
                        RequireHttpsMetadata = false
                    }
                );

            app.UseClaimsTransformation(new ClaimsTransformationOptions
            {
                Transformer = new ClaimsTransformer()
            });


            app.UseMvc();
        }
```

The claims transformation class `ClaimsTransformer` will take the current identity and add further claims to it.
In this simple example it is not looking the information up using the asserted principals name (subject):

``` csharp
    public class ClaimsTransformer : IClaimsTransformer
    {
        public Task<ClaimsPrincipal> TransformAsync(ClaimsTransformationContext context)
        {
            //check is authenticated && lookup roles

            var principal = context.Principal;
            ((ClaimsIdentity)principal.Identity).AddClaim(new Claim("role", "admin")); 
            return Task.FromResult(principal);
        }

    }
```

The protected controller:

```csharp
    using Microsoft.AspNetCore.Authorization;
    using Microsoft.AspNetCore.Mvc;
    using System.Linq;

    [Route("[controller]")]
    [Authorize()]
    public class IdentityController : Controller
    {
        // GET api/values
        [HttpGet]
        [Authorize("read", Roles = "admin")]
        public IActionResult Get()
        {
            return new JsonResult(from c in User.Claims select new { c.Type, c.Value });
        }
    }
```

Note that to call Get, the user must have the `read` policy and the `admim` role.
