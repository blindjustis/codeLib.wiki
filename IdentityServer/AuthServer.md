# Configure an Identity Server

See note at bottom on `Identity Server 4 2.0 for Asp.Net core 2.0`

Install the Nuget Pkg: `IdentityServer4` - currently you will need to check the box to include prerelease packages. 
To us standard data access from tables via EntityFramework use `IdentityServer4.EntityFramework`
Note that this means the identity server will access the database and will requier the package `EntityFramework`
(it's worth adding "Microsoft.EntityFrameworkCore.Tools": "1.0.0-preview2-final" to the "tools" in project.json)

## Configuration
Configuration is in the `Startup` class, and will involve the implementation of various interfaces to support:
* Token persistance for refresh tokens
* Classes to integrate the user identity into an existing database infrastructure.


In this example the seeding of the database is carried out in the `Configure` method.
(see end for option if number of clients & scopes is limited and not modifiable at rutime)

**Note** the connection string is hard coded in this example.

**Note** You have to manually add the required migrations to the project to setup the database for clients and scopes
**note** Change project.json - adding the elements below
```json
{
    "dependencies": {
        "Microsoft.EntityFrameworkCore.SqlServer": "1.0.1",
        "Microsoft.EntityFrameworkCore.Tools": "1.0.0-preview2-final",
    },
    "tools": {
        "Microsoft.EntityFrameworkCore.Tools": "1.0.0-preview2-final"
   }
}

```

``` cmd
    dotnet ef migrations add InitialIdentityServerMigration -c PersistedGrantDbContext -o Migrations/IdentityServer/PersistedGrantDb
    dotnet ef migrations add InitialIdentityServerMigration -c ConfigurationDbContext -o Migrations/IdentityServer/ConfigurationDb
```


```csharp
   public class Startup
    {
        public void ConfigureServices(IServiceCollection services)
        {
            var connectionString = @"server=.\sql2014;database=IdentityServer4;Integrated Security=True;";
            var migrationsAssembly = typeof(Startup).GetTypeInfo().Assembly.GetName().Name;   //GetTypeInfo requires using System.Reflection;

            //client gets the public key via the descovery endpoint ../.well-known/openid-configuration 
            // in the jwks_uri field use https so you guarentee the serer source
            // so what does OAuth do? (it is a subset of openid)
            // in this case the certificate is just being taken from a password protected file.
            // todo - how to do this securely on azure?
            // in this part we are adding the required services to the container for IOC
            var certificate = new X509Certificate2(@"D:\Projects2\OA2\src\OA2Auth\cslaptop041.pfx", "!Aerobat2");
            var credential = new SigningCredentials(new X509SecurityKey(certificate), "RS256");

            var builder = services.AddIdentityServer()
                //.SetSigningCertificate(certificate) //not till a later release - extract credential above and use next api does the same thing
                .SetSigningCredential(credential)   
                // the following will install the schema for the scopes and clients in the database             
                .AddConfigurationStore( b=> b.UseSqlServer(connectionString, options => options.MigrationsAssembly(migrationsAssembly)))
                .AddOperationalStore( b => b.UseSqlServer(connectionString, options => options.MigrationsAssembly(migrationsAssembly)));

            builder.Services.AddTransient<IPersistedGrantStore, GrantStore>();
            builder.Services.AddTransient<IResourceOwnerPasswordValidator, ResourceOwnerPasswordValidator>();
            builder.Services.AddTransient<IProfileService, ProfileService>();
        }

        // This method gets called by the runtime. Use this method to configure the HTTP request pipeline.
        public void Configure(IApplicationBuilder app, IHostingEnvironment env, ILoggerFactory loggerFactory)
        {
            loggerFactory.AddConsole();

            //this is just to seed the initial database setup.
            //the only advantage this has over the in memory versions for clients and scopes is the
            //facuility for extending the data at runtime.
            InitdDb(app);

            if (env.IsDevelopment())
            {
                app.UseDeveloperExceptionPage();
            }

            // this fires up identity sever by adding it to the pipleline
            // wired up from the ioc container.
            app.UseIdentityServer();
        }

        private void InitdDb(IApplicationBuilder app)
        {
            using (var methodScope = app.ApplicationServices.GetService<IServiceScopeFactory>().CreateScope())
            {
                var ctx = methodScope.ServiceProvider.GetRequiredService<ConfigurationDbContext>();
                ctx.Database.Migrate();

                if( ! ctx.Clients.Any())
                {
                    foreach( var client in IdentityServerConfig.GetClients())
                    {
                        ctx.Clients.Add(client.ToEntity());
                    }
                    ctx.SaveChanges();
                }

                if( ! ctx.Scopes.Any())
                {
                    foreach( var scope in IdentityServerConfig.GetScopes())
                    {
                        ctx.Scopes.Add(scope.ToEntity());
                    }
                    ctx.SaveChanges();
                }
            }
        }
    }
```

With the above configuration the system requires the following implementations:

The above implementation uses the follwing definitions for scopes and clients. In this case
there are several standard scopes, the most importan is `StandardScopes.OfflineAccess.Name`
This indacates that the system is going to support refresh tokens.

The client `ro.client` has access to that scope and will support the flow `GrantTypes.ResourceOwnerPassword`
Note the **non production** generation of a hash for the secrets password(!)

In this case the application will expect tokens with a scope containing 'api1'.

``` csharp
    using IdentityServer4.Models;
    using System.Collections.Generic;

    public static class IdentityServerConfig
    {
        public static IEnumerable<Scope> GetScopes()
        {
            return new
            List<Scope>
            {
                new Scope
                    {
                        Name = StandardScopes.OpenId.Name,
                        Description = "Open ID"
                    },
                new Scope
                    {
                        Name = StandardScopes.Profile.Name,
                        Description = "Profiles"
                    },
                new Scope
                    {
                        Name = StandardScopes.OfflineAccess.Name,
                        Description = "Refresh Tokens"
                    },
                new Scope
                    {
                        Name = "api1",
                        Description = "My API"
                    }
            };
        }

        public static IEnumerable<Client> GetClients()
        {
            return new List<Client>
            {
                new Client
                {
                    ClientId = "ro.client",
                    ClientName = "Clients using Resource Owner password",
                    AllowedGrantTypes = GrantTypes.ResourceOwnerPassword,
                    ClientSecrets = new List<Secret>
                    {
                        new Secret("secret".Sha256())
                    },
                    AllowedScopes = new List<string>
                    {
                        StandardScopes.OpenId.Name,
                        StandardScopes.Profile.Name,
                        StandardScopes.OfflineAccess.Name,
                        "api1"
                    }
                }
            };
        }

    }
```
The configuration above also required the following:

`IPersistedGrantStore`. This is the implementation that supports the refresh tokens.
If the scope for refresh tokens is available and this interface is not registered in IOC
an exception will be thrown on startup.
Note this simple implementation is not hashing passwords, is in memory and not production quality:

``` csharp
    using IdentityServer4.Models;
    using IdentityServer4.Stores;
    using System.Collections.Concurrent;
    using System.Collections.Generic;
    using System.Linq;
    using System.Threading.Tasks;

    public class GrantStore : IPersistedGrantStore
    {
        private static ConcurrentDictionary<string, PersistedGrant> TicketStore { get; set; }

        static GrantStore()
        {
            TicketStore = new ConcurrentDictionary<string, PersistedGrant>();
        }

        public Task<IEnumerable<PersistedGrant>> GetAllAsync(string subjectId)
        {
            return Task.FromResult(TicketStore.Values.Where(v => v.SubjectId == subjectId));
        }

        public Task<PersistedGrant> GetAsync(string key)
        {
            if (key == null || !TicketStore.ContainsKey(key)) return Task.FromResult<PersistedGrant>(null);
            return Task.FromResult(TicketStore[key]);
        }

        public Task RemoveAllAsync(string subjectId, string clientId)
        {
            var removelist = TicketStore
                .Where(v => v.Value.SubjectId == subjectId && v.Value.ClientId == clientId)
                .Select(v => v.Key)
                .ToArray();

            if (removelist.Count() == 0) return Task.FromResult(0);

            PersistedGrant current;
            foreach (var key in removelist)
                TicketStore.TryRemove(key, out current);

            return Task.FromResult(0);
        }

        public Task RemoveAllAsync(string subjectId, string clientId, string type)
        {
            var removelist = TicketStore
                .Where(v => v.Value.SubjectId == subjectId && v.Value.ClientId == clientId && v.Value.Type == type)
                .Select(v => v.Key)
                .ToArray();

            if (removelist.Count() == 0) return Task.FromResult(0);

            PersistedGrant current;
            foreach (var key in removelist)
                TicketStore.TryRemove(key, out current);

            return Task.FromResult(0);
        }

        public Task RemoveAsync(string key)
        {
            PersistedGrant current;
            TicketStore.TryRemove(key, out current);
            return Task.FromResult(0);
        }

        public Task StoreAsync(PersistedGrant grant)
        {
            TicketStore.TryAdd(grant.Key, grant);
            return Task.FromResult(0);
        }
    }
```

`IResourceOwnerPasswordValidator` evaluestes the users login attempt.
Again this is a trivial implementation. It does not use hashed passwords, is not persistent

Note the difference between the login username: Name
and the asserted user is the `Subject`

``` csharp
    using IdentityServer4.Validation;
    using System.Collections.Concurrent;
    using System.Collections.Generic;
    using System.Security.Claims;
    using System.Threading.Tasks;

    public class User
    {
        public string Name { get; set; }
        public string Password { get; set; }
        public string Subject { get; set; }
    }

    public class ResourceOwnerPasswordValidator : IResourceOwnerPasswordValidator
    {
        public static ConcurrentDictionary<string, User> Users = new ConcurrentDictionary<string, User>();

        static ResourceOwnerPasswordValidator()
        {
            Users.TryAdd("bob@contoso.com", new User { Name = "bob@contoso.com", Password = "password", Subject = "bob" });
        }

        public Task ValidateAsync(ResourceOwnerPasswordValidationContext context)
        {
            var username = context.UserName;
            var password = context.Password;
            //goto database and await
            //if it is valid => values from db

            if (Users.ContainsKey(username))
            {
                User user = Users[username];
                if (user.Password == password)
                {
                    string userSubject = user.Subject;
                    IEnumerable<Claim> userClaims = null;
                    context.Result = new GrantValidationResult(userSubject, "password", userClaims, "local", null);
                }
            }

            return Task.FromResult(0);
        }
    }
```

`IProfileService` Basic User details that can be queried remotely that are not part of the claims token.

``` csharp
    using IdentityServer4.Models;
    using IdentityServer4.Services;
    using System.Linq;
    using System.Threading.Tasks;

    public class ProfileService : IProfileService
    {
        public Task GetProfileDataAsync(ProfileDataRequestContext context)
        {
            //the request will include the subject as the sub assertion in the authentication token.
            string subject = context.Subject.Claims.ToList().Find(s => s.Type == "sub").Value;            
            // get subsidiry claims from db if required
            // if any create new List<Claim> of claims called claimsList
            // context.IssuedClaims = claimsList.Where(x => context.RequestedClaimTypes.Contains(x.Type)).ToArray();
            return Task.FromResult(0);
        }

        // is the user available and in this case is the active flag set
        public Task IsActiveAsync(IsActiveContext context)
        {
            var user = _repository.GetUserById(context.Subject.GetSubjectId());

            context.IsActive = (user != null) && user.IsActive;
            return Task.FromResult(0);
        }
    }
```

An example claims list (user from database):

```csharp
var claims = new List<Claim>
            {
                new Claim(JwtClaimTypes.Subject, user.Id),
                new Claim(JwtClaimTypes.Name, $"{user.FirstName} {user.LastName}"),
                new Claim(JwtClaimTypes.GivenName, user.FirstName),
                new Claim(JwtClaimTypes.FamilyName, user.LastName),
                new Claim(JwtClaimTypes.Email, user.Email),
                new Claim(JwtClaimTypes.EmailVerified, user.EmailVerified.ToString().ToLower(), ClaimValueTypes.Boolean)
            };
```

see [MongoDb implementation](http://blog.stoverud.no/posts/identity-server-with-mongodb/) 
for a slightly out of date example _ it has been cut to evernote

If scopes and clients are limited in number, and don't requier modification at runtime,
There are in memory versions of the providers:

replace in the startup class:

```csharp
.AddConfigurationStore( b=> b.UseSqlServer(connectionString, options => options.MigrationsAssembly(migrationsAssembly)))
.AddOperationalStore( b => b.UseSqlServer(connectionString, options => options.MigrationsAssembly(migrationsAssembly)));
```

with
```csharp
.AddInMemoryClients(IdentityServerConfig.GetClients())
.AddInMemoryScopes(IdentityServerConfig.GetScopes());
```

Which uses the same collection class as was used to seed the database.

## 2.0
Updating to 2.0

In the web/exe with the migrations add the following classes:

```csharp
    using Cashfac.CashGrid.Authentication;
    using IdentityServer4.EntityFramework.DbContexts;
    using IdentityServer4.EntityFramework.Options;
    using Microsoft.EntityFrameworkCore;
    using Microsoft.EntityFrameworkCore.Design;
    using Microsoft.Extensions.Configuration;
    using System.IO;
    using System.Reflection;

    public class DesignTimePersistedGrantDbContextFactory : IDesignTimeDbContextFactory<PersistedGrantDbContext>
    {
        public PersistedGrantDbContext CreateDbContext(string[] args)
        {
            IConfigurationRoot configuration = new ConfigurationBuilder()
                .SetBasePath(Directory.GetCurrentDirectory())
                .AddJsonFile("appsettings.json")
                .Build();

            var builder = new DbContextOptionsBuilder<PersistedGrantDbContext>();
            var connectionString = configuration.GetConnectionString("Cashfac.IS");
            var migrationsAssembly = typeof(Startup).GetTypeInfo().Assembly.GetName().Name;
            builder.UseSqlServer(connectionString, sql => sql.MigrationsAssembly(migrationsAssembly));
            return new PersistedGrantDbContext(builder.Options, new OperationalStoreOptions());
        }
    }
```

```csharp
    using Cashfac.CashGrid.Authentication;
    using IdentityServer4.EntityFramework.DbContexts;
    using IdentityServer4.EntityFramework.Options;
    using Microsoft.EntityFrameworkCore;
    using Microsoft.EntityFrameworkCore.Design;
    using Microsoft.Extensions.Configuration;
    using System.IO;
    using System.Reflection;

    public class DesignTimeConfigurationDbContextFactory : IDesignTimeDbContextFactory<ConfigurationDbContext>
    {
        public ConfigurationDbContext CreateDbContext(string[] args)
        {
            IConfigurationRoot configuration = new ConfigurationBuilder()
                .SetBasePath(Directory.GetCurrentDirectory())
                .AddJsonFile("appsettings.json")
                .Build();

            var builder = new DbContextOptionsBuilder<ConfigurationDbContext>();
            var connectionString = configuration.GetConnectionString("Cashfac.IS");
            var migrationsAssembly = typeof(Startup).GetTypeInfo().Assembly.GetName().Name;
            builder.UseSqlServer(connectionString, sql => sql.MigrationsAssembly(migrationsAssembly));
            return new ConfigurationDbContext(builder.Options, new ConfigurationStoreOptions());
        }
    }
```

and run the following to update the schema with the changes for 2.0

```bat
dotnet ef migrations add IdentityServerMigration2P -c PersistedGrantDbContext
dotnet ef migrations add IdentityServerMigration2C -c ConfigurationDbContext

dotnet ef migrations script -c ConfigurationDbContext -i -o D:\SourceCode\Cashgrid\DbScripts\001IS.sql
dotnet ef migrations script -c PersistedGrantDbContext -i -o D:\SourceCode\Cashgrid\DbScripts\002IS.sql
```
