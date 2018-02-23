# Swagger
Swagger ia an open standard for documenting REST APIs

There is a NUGET package `Swashbuckle` that integrates swagger into a .Net web api application.

the documentation generated is accessed on <<website>>//swagger, which will display the swagger UI.

## configuration
The basic configuration is managed in the file `SwaggerConfig.cs`.

To get it working, configure the project to create XML comment based documentation,
and uncomment the following swagger configuration line:

``` csharp
    c.IncludeXmlComments(GetXmlCommentsPath());
```

The cocumentation generated can be customised in several ways.

### Attributes
The `SwaggerResponseRemoveDefaults` attribute on an action method will stop the generation
of the default 200 response documentation. This is particularly useful if the method
returns a `HttpResponseMessage` rather than something more obviously typed.

The responses can be listed in comments on an action method:

``` csharp
    /// <response code="200">Success</response>
    /// <response code="404">There are no accounts for this user</response>
    /// <response code="500">Internal Server Error</response>
```

But if you use the provided `SwaggerResponse` attribute, they can also optionally indicate
the return type in each case:

``` csharp
        [SwaggerResponse(200, "Return all users accounts", typeof(AccountDetails))]
        [SwaggerResponse(404, "User has no accounts")]
```

Where in this case, the 200 returns an `AccountDetails` object in the `HttpResponseMessage`.

### Customising the UI
It is possible to inject the stylesheet used by the ui, but the best option is to replace
the ui completely by registering an alternative index page.

This requires a certain amount of boilerplate text in the javascript to make the UI work.

## UI Security
Assuming that the application uses OWIN, the best way to ensure the swagger UI page
requires a login is to add a filter.

in the register method in the SwaggerConfig:

``` csharp
    GlobalConfiguration.Configuration.MessageHandlers.Add(new SwaggerAccessMessageHandler());
```

Where `SwaggerAccessMessageHandler` is:

``` csharp
    using System.Net;
    using System.Net.Http;
    using System.Threading;
    using System.Threading.Tasks;

    public class SwaggerAccessMessageHandler : DelegatingHandler
    {
        protected override Task<HttpResponseMessage> SendAsync(HttpRequestMessage request, CancellationToken cancellationToken)
        {
            if (IsSwagger(request) && !Thread.CurrentPrincipal.Identity.IsAuthenticated)
            {
                var response = request.CreateResponse(HttpStatusCode.Unauthorized);
                return Task.FromResult(response);
            }
            else
            {
                return base.SendAsync(request, cancellationToken);
            }
        }

        private bool IsSwagger(HttpRequestMessage request)
        {
            return request.RequestUri.PathAndQuery.StartsWith("/swagger");
        }
    }
```

### API Security
The "try this" options in the UI will make real ajax requests. If the is configured for
cookie authentication as well as OAUTH, the login to access the SwaggerUI page will
provide sufficiant rights to access the API.

Alternativly Swagger/Swashbuckle can be configured to use the "implicit grant" workflow.
It does not currently support the "Owner Password Grant"

This requires the following changes in the `SwaggerConfig` Register method:
(most of this is already there  and can be uncommented & edited)
``` csharp
    c.OAuth2("oauth2")
        .Description("OAuth2 Implicit Grant")
        .Flow("implicit")
        .AuthorizationUrl("http://localhost:11625/OAuth/Authorize")
        .Scopes(scopes =>
        {
            scopes.Add("bio", "Read access to protected resources");
            scopes.Add("notes", "Write access to protected resources");
        });

    c.OperationFilter<AssignOAuth2SecurityRequirements>(); //note that this is the security for calling the documented REST API

//the next bit is in the EnableSwaggerUi section of the method
    c.EnableOAuth2Support(
            clientId: "xxx",
            clientSecret: "xxx",
            realm: "test-realm",
            appName: "Swagger UI"
```

which uses the class `AssignOAuth2SecurityRequirements` to identify operations requiring authentication:

``` csharp
    using Swashbuckle.Swagger;
    using System.Collections.Generic;
    using System.Linq;
    using System.Web.Http;
    using System.Web.Http.Description;

    public class AssignOAuth2SecurityRequirements : IOperationFilter
    {
        public void Apply(Operation operation, SchemaRegistry schemaRegistry, ApiDescription apiDescription)
        {
            var actFilters = apiDescription.ActionDescriptor.GetFilterPipeline();
            var allowsAnonymous = actFilters.Select(f => f.Instance).OfType<OverrideAuthorizationAttribute>().Any();
            if (allowsAnonymous)
                return; // must be an anonymous method

            //var scopes = apiDescription.ActionDescriptor.GetFilterPipeline()
            //    .Select(filterInfo => filterInfo.Instance)
            //    .OfType<AllowAnonymousAttribute>()
            //    .SelectMany(attr => attr.Roles.Split(','))
            //    .Distinct();

            if (operation.security == null)
                operation.security = new List<IDictionary<string, IEnumerable<string>>>();

            var oAuthRequirements = new Dictionary<string, IEnumerable<string>>
            {
                {"oauth2", new List<string> {"sampleapi"}}
            };

            operation.security.Add(oAuthRequirements);
        }
    }
```

