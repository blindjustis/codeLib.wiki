# Autofac Configuration

## basic registration and factory creation
Configuration with automatic factory creation - note the `Func<string,IDoer>` parameter on the `Worker` constructor.

```csharp
    using System;
    using System.Collections.Generic;
    using Autofac;

    public interface IDoStuff
    {
        void DoStuff(string data);
    }

    public class Doer : IDoStuff
    {
        private string _route;
        public Doer(string route)
        {
            _route = route;
        }

        public void DoStuff(string data)
        {
            Console.WriteLine($"Sent to {_route} {data}");
        }
    }

    public interface IWorker
    {
        void Run();
    }

    public class Worker : IWorker
    {
        public Worker(WorkerConfig config, Func<string, IDoStuff> actionFactory )
        {
            _connections = new List<string>(config.Connections);
            _actionFactory = actionFactory;
        }

        private IList<string> _connections;
        private Func<string, IDoStuff> _actionFactory;

        public void Run()
        {
            foreach( var item in _connections)
            {
                _actionFactory("Database").DoStuff(item);
            }
        }
    }

    public class WorkerConfig
    {
        public IEnumerable<string> Connections { get ; set ; }
    }

    class Program
    {
        static void Main(string[] args)
        {
            var builder = new ContainerBuilder();

            builder.RegisterType<Worker>().As<IWorker>();
            builder.RegisterType<Doer>().As<IDoStuff>();
            var config = new WorkerConfig { Connections = new[] { "A", "B", "C" } };
            builder.RegisterInstance(config);

            builder.RegisterInstance( s => new Doer(s + " Some Stuff"));

            var container = builder.Build();

            var test = container.Resolve<IWorker>();

            test.Run();
        }
    }
```

## Named Registrations and joining them up
in this example, the `IQueueWriter` registration used to provide a parameter to `ExternalAPIQueueProxy`
when `IAsyncExternalAPIQueueMessage` is resolved is the one that resolves to a new `ExternalAPIQueueWriter`
not a `QueueWriter`.

```csharp
builder.RegisterType<ExternalAPIQueueWriter>().Named<IQueueWriter>("api"); //named registration

builder.RegisterType<ExternalAPIQueueProxy>().WithParameters(new[]
{
        new ResolvedParameter(
            (p, c) => p.ParameterType == typeof(ILogger<ExternalAPIQueueProxy>),
            (p,c) => c.Resolve<ILogger<ExternalAPIQueueProxy>>()  //use normal reistration
            ),
        new ResolvedParameter(
            (p, c) => p.ParameterType == typeof(IJsonParser),
            (p,c) => c.Resolve<IJsonParser>()
            ),
        new ResolvedParameter(
            (p, c) => p.ParameterType == typeof(IQueueWriter),
            (p,c) => c.ResolveNamed<IQueueWriter>("api")  //user named registration
            )
}).As<IAsyncExternalAPIQueueMessage>();

builder.RegisterType<QueueWriter>().As<IQueueWriter>();
```

## Select a constructor to use
```csharp
builder.RegisterType<AppDataCtxFactory>()
    .WithParameters(new[]
        {
            new ResolvedParameter(
                (p,c) => p.ParameterType == typeof(IPartitionKey),
                (p,c) => c.Resolve<IPartitionKey>()
                )
        })
    .As<IAppDataCtxFactory>();
```
Note in this example, the selected constructor would be the one where there is only parameters of type `IPartitionKey`.
The value would be resolved from the collection. It could be a constant value (for example).

For a constructor to be selected - all teh parameters that need to be matched must be matched by something.
so a sig of `cons(string x, params int[] args)` would only need to match the string. Likewise parameters with defaults can be ignored.

### NOTE
the first parameter to `ResolvedParameter` is a filter on the list of parameters. If there are more parameters of the same type,
The filter can use other properties of the `ParameterInfo` passed as the first parameter, e.g. the name.
a selector based only on type will supply the "same" parameter (the result of ANOTHER invocation the second lambda in the constructor
The lambda could use the data in the `ParamerterInfo` to generate a completely different value). Potentially teh Lambda could modify global state
e.g. an int parameter with `(p,c) => globalint++` where `globalint` is a captured integer.

## Lifetimes

### basic scopes
When you resolve something from autofac it retains a reference to it.

So if you resolve from the root container, the object lasts as long as the root container!

Typically to scope object to units of work you:

```csharp
while (true)
{
    using (var lifetimeScope = container.BeginLifetimeScope())
    {
        var r = lifetimeScope.Resolve<IMyResource>();
        // r, all of its dependencies and any other components
        // created indirectly will be released here
    }
}
```

So in this example, the resolved `IMyResource` only lasts as long as the variable `lifetimeScope`.
Web integration for autofac already does this for the controller etc.

Note that lifetime scopes can be nested.

### named scopes

in the example below,  when processing messages in a session, 
even though we always Resolve() dependencies from the messageScopes, 
all components will **share a single CredentialCache at the session level.**

```csharp
//at some session level
var sessionScope = container.BeginLifetimeScope("session");

// For each message received in the session:
var messageScope = sessionScope.BeginLifetimeScope("message");
var dispatcher = messageScope.Resolve<IMessageDispatcher>();
dispatcher.Dispatch(…);

builder.RegisterType<CredentialCache>()
    .InstancePerMatchingLifetimeScope("session");
```

note that there is a registration methos `InstancePerLifetimeScope()` 
that will mean that there is a single instance shared in any scope that is created.
(unlike a singleton (`.RegisterInstance(obj)`) of which there is only ever one in the whole application.)

### So you want access to a lifetime scope in a container...
Don't ref the root container.

if the constructor takes a `ILifetimeScope` scope paraeter, you get one created and passed to you.

### Components with odd lifecycles

If you resolve something like this `var ownedService = container.Resolve<Owned<IMyService>>();`
Or (more likely) your constructor takes a factory parameter, but like this `Func<Owned<IMyResource>> resourceFactory`

You get an object with a lifespan divorced from the container lifespan. (or you get them from the factory in the second option)

I.E you need to call Dispose().

so a repository may take `Func<Owned<IAppDbContext>> contextFactory`

and use it like 

```csharp
using (var ctx = contextFactory())
{
    //use ctx here
}

//ctx has been disposed here event though the lifetimeScope isn't done.
//or safely pass it to something with a lifespan longer than the lifetimeScope

```

## Multiple Objects of the same type with different configurations

```csharp

//initialise the config from somwhere
var c1 = new MultiConfig { Value = "One" };
var c2 = new MultiConfig { Value = "Two" };
var c3 = new MultiConfig { Value = "Three" };

//in the registration register them all
builder.RegisterInstance(c1).Named<MultiConfig>("C1");
builder.RegisterInstance(c2).Named<MultiConfig>("C2");
builder.RegisterInstance(c3).Named<MultiConfig>("C3");

//register the components to configure
builder.RegisterType<TestMultiConfig>().WithParameters(
        new[]   {
            new ResolvedParameter(
                (p, c) => p.ParameterType == typeof(MultiConfig),
                (p,c) => c.ResolveNamed<MultiConfig>("C1")
                )
            })
            .Named<TestMultiConfig>("C1");

builder.RegisterType<TestMultiConfig>().WithParameters(
        new[]   {
            new ResolvedParameter(
                (p, c) => p.ParameterType == typeof(MultiConfig),
                (p,c) => c.ResolveNamed<MultiConfig>("C2")
                )
            })
            .Named<TestMultiConfig>("C2");

builder.RegisterType<TestMultiConfig>().WithParameters(
        new[]   {
            new ResolvedParameter(
                (p, c) => p.ParameterType == typeof(MultiConfig),
                (p,c) => c.ResolveNamed<MultiConfig>("C3")
                )
            })
            .Named<TestMultiConfig>("C3");
```

You can now register the components that use these configured registrations to use the named versions.

Note that this can be tidied with functions.

## Modules

Autofac supports the creation of mudules to register a collection of potential resolves as a unit


```csharp
class X : Module
{
    //if you need parameters add a constructor

    protected override void Load(ContainerBuilder builder)
    {
        //do your registrations here
    }
}
```

And register with: `builder.RegisterModule(new X());` 
if you need them to configure the registration - you can add parameters to teh constructor

You can use it to hook into container events too:

```csharp
       protected override void AttachToComponentRegistration(IComponentRegistry componentRegistry,
                                                              IComponentRegistration registration)
        {
            registration.Preparing += RegistrationOnPreparing;
            registration.Activating += RegistrationOnActivating;
            base.AttachToComponentRegistration(componentRegistry, registration);
        }

        private string GetPrefix()
        {
            return new string('-', depth * 2);
        }

        private void RegistrationOnPreparing(object sender, PreparingEventArgs preparingEventArgs)
        {
            Console.WriteLine("{0}Resolving  {1}", GetPrefix(), preparingEventArgs.Component.Activator.LimitType);
            depth++;
        }

        private void RegistrationOnActivating(object sender, ActivatingEventArgs<object> activatingEventArgs)
        {
            depth--;
            Console.WriteLine("{0}Activating {1}", GetPrefix(), activatingEventArgs.Component.Activator.LimitType);
        }
```

## File configuration

Autofac file configuration leaves it to the developer to load the file as an IConfiguration object.
With the package `Autofac.Configuration` you can then load the configuration.

```csharp
var cfgbuilder = new ConfigurationBuilder()
                .SetBasePath(env.ContentRootPath)
                .AddJsonFile($"Autofac.json");

var autofacConfig = cfgbuilder.Build();

var afbuilder = new ContainerBuilder();
var module = new ConfigurationModule(_autofacConfig);
afbuilder.RegisterModule(module);

var applicationContainer = builder.Build();
```

Example configuration (json to match the above config load)

```json
{
  "defaultAssembly": "Cashfac.Cashgrid.Api",
  "modules": [
    {
      "type": "Cashfac.Cashgrid.Api.AutofacConfig.FileStorageServiceModule",
      "parameters": {
        "service": "azure"
      }
    }
  ]
}
```

In this case the Module has a constructor parameter `service` of type `string`

The module class is devined in the assembly `Cashfac.Cashgrid.Api` and is called `Cashfac.Cashgrid.Api.AutofacConfig.FileStorageServiceModule`

## Option for implementation selection

With the registration (Note the use of keyed rather than named - so you can use a value other than a string. DeviceState is an enum)

```csharp
var builder = new ContainerBuilder();
builder.RegisterType<OnlineState>().Keyed<IDeviceState>(DeviceState.Online);
builder.RegisterType<OfflineState>().Keyed<IDeviceState>(DeviceState.Offline);
//...
```

You can

```csharp
public class Modem : IHardwareDevice
{
  IIndex<DeviceState, IDeviceState> _states;
  IDeviceState _currentState;

  public Modem(IIndex<DeviceState, IDeviceState> states)
  {
     _states = states;
     SwitchOn();
  }

  void SwitchOn()
  {
     _currentState = _states[DeviceState.Online];  //specific implementation selected here - DeviceState.Offline still available
  }
}
```
## Check out the uses of MetaData for even more flexable composition!



