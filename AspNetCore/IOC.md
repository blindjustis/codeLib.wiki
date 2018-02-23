# IOC

Dependency injection is also provided as an abstraction with a simple implementation in 
Asp.Net core. The basic implementation can be overridden with an alternative

## Provided implementation

The provided implementation provides the following extension methods to the services collection:

`service.AddTransient`      which tells the ioc framework to create a new object per constructor
`services.AddScoped`        which tells the ioc framework to create a new object per request

these are generic and may take either the type parameters `< TInterface, TImplementation >`
or just `<TInterface>` and a func that will return an instance of the required implementation.
The Func gets passed an `IServiceProvider` as a parameter to allow constructor types to be resolved.

`services.AddSingleton`     which tells the ioc framework to create a singleton 
this is generic generic and may take either the type parameters `< TInterface, TImplementation >`
or just `<TInterface>` and the call takes the singleton instance to use as a parameter.

However the current default implementaion does not support concepts such as:
    multiple classes that implement the same interface selectable by name 
    file based configuration
    passing parameters to the constructor per instance resolved

these can be implemented by using the IOC container to store a factory rather than the specific instance mappings
reqired. So the constructor of the parent takes a IXFactory rather than an IX and the IX Create(...) on the factory
controls the actual type created by some index hint and passes construction parameters as well.

## Autofac

Install the nuget packages: `Autofac.Extensions.DependencyInjection` and if you want file 
configuration `Autofac.Configuration`.

In startup you can programatically configure Autofac:
(note that the return type of `ConfigureServices` changes from `void` to `IServiceProvider`)

``` csharp

    public IContainer ApplicationContainer { get; private set; }

    public IServiceProvider ConfigureServices(IServiceCollection services)
    {
        // Add framework services.
        services.AddMvc();

        var builder = new ContainerBuilder();

        // Register dependencies, populate the services from
        // the collection, and build the container. If you want
        // to dispose of the container at the end of the app,
        // be sure to keep a reference to it as a property or field.
        builder.RegisterType<TestSvc>().As<ITest>();

        var module = new ConfigurationModule(Configuration);
        builder.RegisterModule(module);

        builder.Populate(services);
        this.ApplicationContainer = builder.Build();

        // Create the IServiceProvider based on the container.
        return new AutofacServiceProvider(this.ApplicationContainer);
    }
```

note the `ConfigurationModule` that is added - in this case part of the configuration is in the configuration.

The Autofac configuration can be kept in a separate file and added to the configuration in the `Startup` constructor.

``` csharp
        public Startup(IHostingEnvironment env)
        {
            var builder = new ConfigurationBuilder()
                .SetBasePath(env.ContentRootPath)
                .AddJsonFile("Autofac.json")                    // add startup configuration for IOC
                .AddJsonFile("appsettings.json", optional: true, reloadOnChange: true)
                .AddJsonFile($"appsettings.{env.EnvironmentName}.json", optional: true)
                .AddEnvironmentVariables();
            Configuration = builder.Build();
        }
```

note the Autofac.config file that has been added to the configuration.

To simplify configuration, autofac mappings can be built from modules:

``` csharp
    public class TestModule : Module
    {
        public TestModule(int impl)
        {
            Test2Impl = impl;
        }

        public int Test2Impl { get; set; }

        protected override void Load(ContainerBuilder builder)
        {
            //could register a group of things
            //c is the container - use c.Resolve<Ix>() for a parameter of type Ix to be resolved etc.
            if (Test2Impl == 0)
                builder.Register(c => new Test2Impl0()).As<ITest2>();
            else
                builder.Register(c => new Test2Impl1()).As<ITest2>();
        }
    }
```

which would be registered as:

``` json
{
  "defaultAssembly": "AutoFacTrial",
  "modules": [
    {
      "type": "AutoFacTrial.TestModule",
      "parameters": {
        "impl": 1
      }      
    }
  ]
}
```

With the above code it would mean that `Test2Impl1` would be mapped to `ITest2`