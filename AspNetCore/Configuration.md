# Configuration

The config from JSON files is added to the global configuration in 
the Startup Constructor.

``` csharp
       public Startup(IHostingEnvironment env)
        {
            var builder = new ConfigurationBuilder()
                .SetBasePath(env.ContentRootPath)
                .AddJsonFile("appsettings.json", optional: true, reloadOnChange: true)
                .AddJsonFile($"appsettings.{env.EnvironmentName}.json", optional: true)
                .AddEnvironmentVariables();
            Configuration = builder.Build();
        }
```

*Note that the configuration paths could be outside the repository tree so that they don't get checked in.*
*as an alternative see DeveloperSecrets.md*

In the above example, the value `env.EnvironmentName` comes from the environment variable `ASPNETCORE_ENVIRONMENT`
Typically set in the project file properties for development (`Properties\launchSettings.json`) and just set
in production (can be set in the azure ui).

for example the appsettings.json.

``` json
{
  "ConnectionStrings": {
    "IdentityServer": "server=.\\sql2014;database=IdentityServer4;Integrated Security=True;"
  },
  "TestKey": "TestValue",
  "TestOptions": {
    "ConfigValue0": "Item 1",
    "ConfigValue1": "Item 2"
  },
  "Logging": {
    "IncludeScopes": false,
    "LogLevel": {
      "Default": "Debug",
      "System": "Information",
      "Microsoft": "Information"
    }
  }
}
```

The easiest way to access top level settings is to add `Configuration` to the IOC container,
Options classes are added with `services.Configure<T>(sectionn)`:

``` csharp
        public void ConfigureServices(IServiceCollection services)
        {
            // Add framework services.
            services.AddMvc();
            //...
 
            services.AddOptions(); //once
            services.Configure<TestOptions>(this.Configuration.GetSection("TestOptions")); //each configured options class
        }
```

In this case we are configuring a set of settings that will be stored in an object
where the property names match the setting keys:

``` csharp
    public class TestOptions
    {
        public string ConfigValue0 { get; set; }
        public string ConfigValue1 { get; set; }
    }
```

With this in place, the settings can be made available to the controllers 
via constructor injection:

``` csharp
        private readonly IConfigurationRoot Config;
        private readonly TestOptions options;        

        public HomeController(IConfigurationRoot Config, IOptions<TestOptions> options)
        {
            this.Config = Config;
            this.options = options.Value;
        }
```


In this case the value of `Testkey` can be retrieved as `this.Config["TestKey"]` and the 
TestOptions settings from the `this.options` property.

Note - in the example below, the connection string would be `Configuration[ConnectionStrings:IdentityServer]`
or `Configuration.GetConnectionString("IdentityServer")`.