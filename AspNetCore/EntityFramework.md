# Using Entity Framework with Asp.Net core

See Entity FrameworkNew.md

for sql server use the package `using Microsoft.EntityFrameworkCore` SqlServer is in there just to confuse things

(this for a DbContext type `AppDataContext` with connectionstring key `IdentityServer`)

In the Startup class add the configuration to create contexts in `ConfigureServices`:

```csharp
var connectionString = this.Configuration["ConnectionStrings:IdentityServer"];
services.AddDbContext<AppDataContext>(options => options.UseSqlServer(connectionString));
```

Then you can use `AppDataContext ctx` as an argument in appropriate constructors.

## if you need to create the context directly

Add a constructor (you will probably want a parameterless constructor as well) 

```csharp
public AppDataContext(DbContextOptions options)
    :base(options)
{
    
}
        
```

and create the context with

```csharp
 var optionsBuilder = new DbContextOptionsBuilder();
optionsBuilder.UseSqlServer(@"server=server\instance;database=dbname;Integrated Security=True");
using (var ctx = new AppDataContext(optionsBuilder.Options))
{
}
```

## Schema
EF will put all the classes in one table, if they have a common base class and there is a `DbSet` in the `DbContext`
for the common base class. `DbSet`s can also exist for the child classes. Using the `DbSet` for the base will include the
instances of the derived classes

## Seeding and migrations

If you have a constructor like this (note parameter):

``` csharp
    public class AppDataContext : DbContext
    {
        public AppDataContext(DbContextOptions<AppDataContext> options)
            : base(options)
        {
        }

        protected override void OnModelCreating(ModelBuilder modelBuilder)
        {
            modelBuilder.ConfigureAppDataContext(); //configures the SecretEntity see below under fluent config
                                                    // where ConfigureAppDataContext is a static extension method

            base.OnModelCreating(modelBuilder);
        }
    }
}
```
You can do migrations.

The command line is now:

```cmd
dotnet ef migrations add InitialIdentityServerMigration -c AppDataContext
```

In the startup class:

```csharp
        public void ConfigureServices(IServiceCollection services)
        {
            var connectionString = this.Configuration["ConnectionStrings:IdentityServer"];
            var migrationsAssembly = typeof(Startup).GetTypeInfo().Assembly.GetName().Name;
            services.AddDbContext<AppDataContext>(options => options.UseSqlServer(connectionString, o => o.MigrationsAssembly(migrationsAssembly)));

            //...
        }

        public void Configure(IApplicationBuilder app, IHostingEnvironment env, ILoggerFactory loggerFactory)
        {
            //... logging etc.

            using (var methodScope = app.ApplicationServices.GetService<IServiceScopeFactory>().CreateScope())
            {
                var ctx = methodScope.ServiceProvider.GetRequiredService<ConfigurationDbContext>();
                ctx.Database.Migrate();

                //... seed database here
            }
            //...
        }
```

## Fluent Configuration
The above example uses fluent config.
This is the only way (currently) to describe **some** configurations

Old attribure configuration included in comments
In this case multi key columns are not supported by attributes.

the Entity
```csharp
    public class SecretEntity 
    {
        //[Key]
        //[Column(Order = 1)]
        //[StringLength(200)]
        //[Required]
        public string Key { get; set; }

        //[Key]
        //[Column(Order = 2)]
        //[StringLength(200)]
        //[Required]
        public string Kind { get; set; }

        //[StringLength(200)]
        //[Required]
        public string Hash { get; set; }

```

configuration, note that this example makes sure the id column (PK) is not in a clustered index for sql server

```csharp
    public static class SecretDbConfig
    {
        //note that his is the extension method referred to above
        public static void ConfigureAppDataContext(this ModelBuilder modelBuilder)
        {
            modelBuilder.Entity<SecretEntity>(grant =>
            {
                grant.ToTable("Secrets");                                               // can do in attributes
                grant.HasKey(x => new { x.Key, x.Kind }).ForSqlServerIsClustered(false); //how does the key Func resolve to anything? It is right.
                                                                                         // it's an expression not a delegate I guess
                grant.Property(x => x.Key).HasMaxLength(200).IsRequired();
                grant.Property(x => x.Kind).HasMaxLength(200).IsRequired();
                grant.Property(x => x.Hash).HasMaxLength(200).IsRequired();
                grant.HasIndex(u => u.Key).IsUnique();
            });
        }
    }
```

## Migration

To allow migrations, the context class class needs a no argument constructor.

The context will require an `OnConfiguring` if the project does not have the web statup type configuration to create DbContexts:

```csharp
        protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
        {
            if (isMigration)  //set to true in the no parameter constructor
            {
                var config = new ConfigurationBuilder()
                        .SetBasePath(Directory.GetCurrentDirectory())
                        .AddJsonFile("appsettings.json")
                        .Build();
                optionsBuilder.UseSqlServer(config["ConnectionStrings:Cashfac.Offline"]);
            }
        }
```

### Or
add a context factory class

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

It also may require a `OnModelCreating` override (remember - it doesn't support some of the attribute configuration)

``` csharp
      protected override void OnModelCreating(ModelBuilder modelBuilder)
        {
            // ... your config here ...

            base.OnModelCreating(modelBuilder);
        }
```

you can sprarate your config from the context with a extansion methods,
(Calling the extension methods from the OnModelCreating)
In this case for `Entity` for example:

```csharp
    public static class DbConfig
    {
        public static void ConfigureEntity(this ModelBuilder modelBuilder)
        {
            modelBuilder.Entity<Entity>(grant =>
            {
                grant.ToTable("EntityTableName");
                // ...
            });
        }
    }
```

If you need to do migrations, and your context is in a class library project,
you need to make it look like an app in project.json:

```json
  "buildOptions": {
    "emitEntryPoint": true
  },

  "frameworks": {
    "netcoreapp1.0": {
      "dependencies": {
        "Microsoft.NETCore.App": {
          "type": "platform",
          "version": "1.0.0-*"
        }
      }
    }
  }
  ```

  You will also need a class like this to provide an entry point.

  ``` csharp    
        public class Program
        {
            public static void Main(string[] args)
            {
                //this do nothing is for ef migrations (!)
            }
        }
    ```

    






