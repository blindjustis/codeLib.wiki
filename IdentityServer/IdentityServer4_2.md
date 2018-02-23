# Version of Identity server for asp.net 2.0+

The 2.0 startup for authentication and authorization moves more of the initialisation into the IOC
container.

## Identity Server Startup

```csharp
public IServiceProvider ConfigureServices(IServiceCollection services)
{
    services.AddIdentityServer(options => { options.IssuerUri = _siteBaseUrl; })
        .AddSigningCredential(certificate)
        .AddConfigurationStore(options =>
        {
            options.ConfigureDbContext = builder =>
                builder.UseSqlServer(connectionString,
                    sql => sql.MigrationsAssembly(migrationsAssembly));
        })
        .AddOperationalStore(options =>
        {
            options.ConfigureDbContext = builder =>
                builder.UseSqlServer(connectionString,
                    sql => sql.MigrationsAssembly(migrationsAssembly));

            // this enables automatic token cleanup. this is optional.
            options.EnableTokenCleanup = true;
            options.TokenCleanupInterval = 30;
        });
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env, ILoggerFactory loggerFactory)
{
    //...
    app.UseIdentityServer();
    //...
}
```

## Api Server Startup

```csharp
public IServiceProvider ConfigureServices(IServiceCollection services)
{
    //...

    var scope = this.Configuration["SiteConfig:Scope"];         //app scope
    var authServer = Configuration["SiteConfig:AuthServer"];  //DNS/ip of identity server
    services.AddAuthentication(options => {
                options.DefaultScheme = JwtBearerDefaults.AuthenticationScheme;
                options.DefaultChallengeScheme = JwtBearerDefaults.AuthenticationScheme;
                options.DefaultAuthenticateScheme = JwtBearerDefaults.AuthenticationScheme;
            })   //add the DefaultScheme, defaultAuthenticateScheme if you dont want to put them on each Authorize attrib  prolly dont need DefaultChallengeScheme unless there is a login page
        .AddIdentityServerAuthentication(options =>
        {
            options.Authority = authServer;
            options.RequireHttpsMetadata = false;

            options.ApiName = scope;
        });
    //...
}

public void Configure(IApplicationBuilder app, IHostingEnvironment env, ILoggerFactory loggerFactory)
{
    //...
    app.UseAuthentication();
    //...
}
```