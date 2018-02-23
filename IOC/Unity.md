# Unity Configuration
Unity can be configured either in code or in the application xml configuration file

Note that classes will have their constructor arguments filled, and that class type parameters will be created
without the need to add a mapping.

The following examples show the configuration and a code call to resolve an instance.

NOTE it is also possible to configure the system to inject property values.
Further a method can be configured to be called to complete the initialisation() with multiple resolved parameters.

## Code configuration
The basic mapping of an implementation class to an interface:

	container.RegisterType<IInterface, InterfaceImplementation>();
	...
	var implementation = container.Resolve<IInterface>();

Named instances can be created if there are multiple implementations possible:

	container.RegisterType<IInterface, InterfaceImplementation>("<name>");
	...
	var implementation = container.Resolve<IInterface>("<name>");
	var implementations = container.ResolveAll<IInterface>();

###	Singletons
Singleton instances can be registered either by:

	container.RegisterInstance<IInterface>(instanceOfTheImplementation);
	...
	var implementation = container.Resolve<IInterface>();
	
or controlled by the container:

	container.RegisterType<IInterface, InterfaceImplementation>(new ContainerControlledLifetimeManager());
	...
	var implementation = container.Resolve<IInterface>();

### Constructors
By default the constructor with the largest number of parameters is used to resolve the instance of an interface.
This can be controlled on the class using the `[]` attribute, or by specifying the intended constructor (with
arguments) in the configuration:
Where either constant values can be inserted or the parameters can be resolved from the container configuration.
Resolved parameteres can use names too to specify the required implementation.

	container.RegisterType<IInterface, InterfaceImplementation>(
		new InjectionConstructor(new ResolvedParameter<IDependentInterface>(), "SignCert")
	);
	...
	var implementation = container.Resolve<IInterface>();
    
### Add a constructor parameter at runtime (not resolved from the container)
Here is an example factory that resolves interfaces of type T from the container
where the constructor for the class implementing T requires a parameter that is not
resolved from the container - clientId of type Guid. Typically this is a value found at runtime.

    using Microsoft.Practices.Unity;
    using System;

    public class ClientDataRepositoryFactory
    {
        private readonly IUnityContainer container;

        public ClientDataRepositoryFactory(IUnityContainer container)
        {
            this.container = container;
        }

        public T GetAccountRepository<T>(Guid clientId)
        {
            return this.container.Resolve<T>(new ParameterOverride("clientId", clientId));
        }
    }

## XML Configuration
Note that you need to call : `container.LoadConfiguration();` to load any configuration from the application configuration file

The inital configuration is set up with:

	<configSections>
		<section name="unity" type="Microsoft.Practices.Unity.Configuration.UnityConfigurationSection, Microsoft.Practices.Unity.Configuration" />
	</configSections>
	
	<unity xmlns="http://schemas.microsoft.com/practices/2010/unity">

		<container>
			<!-- Your config goes here -->
		</container>

	</unity>

Basic mapping
	
	<register 	type="InterfaceWIthNamespace, Assembly" 
				mapTo="ImplementationWithNamespace, Assembly" />

Multiple mappings: Names can be added for implementation selection
	
	<register 	type="InterfaceWIthNamespace, Assembly" 
				mapTo="ImplementationWithNamespace, Assembly" name="Gemalto" />

Note that the configuration can be simplified by the use of alias elements to shorten type names:

    <alias alias="dbcontext" type="WebStore.Domain.Repository.AppDataContext, webstore" />

### Singletons

	<register type="IINterface" mapTo="InterfaceImplementation">
		<lifetime type="singleton" />
	</register>

### Constructors
Again specific constructors can be selected and passed either values or further dependencies to be resolved as arguments.

	<register type="InterfaceWIthNamespace, Assembly"  mapTo="ImplementationWithNamespace, Assembly">
		<constructor>
			<param name="param1" >
				<dependency />
			</param>
			<param name="param2" value="rootCert"/>            
			<param name="param3" >
				<dependency name="name of the registration so select between different implementations"/>
			</param>
			<param name="loggers" parameterType="ILoggerArray">
				<array>
					<dependency name="logger2"/>
					<dependency name="logger1"/>
				</array>
			</param>
			<param name="someSettings">
				<array>
					<dependency name="fastSettings" />
					<optional name="turboSettings" />
					<value value="port=1234;protocol=tcp;timeout=60" typeConverter="ConnectionSettingsTypeConverter" />
				</array>
			</param>
		</constructor>
	</register>

### Generics
Generics need to reference the instance of the generic created in this case '1 where in 'n n is the number of type parameters:

This example registers an specific mapping for a generic provided with an argument 
i.e. IUniversalFactory<DbContext> is implemented by UnityUniversalFactory<DbContext>

    <alias alias="dbcontext" type="WebStore.Domain.Repository.AppDataContext, webstore" />
	<alias alias="factory" type="WebStore.Interfaces.IUniversalFactory`1, webstore" />
    <alias alias="factoryImpl" type="WebStore.Utilities.UnityUniversalFactory`1, webstore" />

	 <register type="factory[dbcontext]" mapTo="factoryImpl[dbcontext]">
        <constructor>
          <param name="container">
            <dependency />
          </param>
        </constructor>
      </register>  

An open mapping can also be created:

In this example ILifecycle<T> mapps to TestLifecycle<T> where T is any type.

      <register type="TestTests.ILifecycle`1, TestTests"
                mapTo="TestTests.TestLifecycle`1, TestTests"/>

