# WCF Dependency Injection

Note that in most circumstances, there are packages to integrate the chosen container with
WCF service implementation construction.

If there is a requirement to implement the solution manually (In this exmaple Unity is used as an example):

The end product is a service factory class that has a configure container method that will carry out the container initialisation.

	public class WcfServiceFactory : UnityServiceHostFactoryBase
	{
		protected override void ConfigureContainer(IUnityContainer container)
		{
			/* 
				your unity configuration here.
				
				Note that all the service implementations need to be listed here too
				
				e.g. container.RegisterType<IWCFServiceInterface, WCFServiceImplementation>();
			*/
			
		}
	}

The factory can be configured in the application configuration file as normal 
if the configure container calls ` container.LoadConfiguration(); `

The service endpoint can be configured with:

	<system.serviceModel>
		...
		<serviceHostingEnvironment aspNetCompatibilityEnabled="true" multipleSiteBindingsEnabled="true">
			<serviceActivations>
			
				<add factory="Cashfac.Sso.Services.WcfServiceFactory" 
						relativeAddress="~/RemoteSecurityService.svc" 
						service="Cashfac.Sso.Services.RemoteSecurityService" />
						
				<!-- 
					add other service to  url mappings NOTE the interface to class mapping 
					must be in the WCF configuration for unity
					NOTE that different services can use different service factories
					and so different container configurations
				-->
			
			</serviceActivations>
		</serviceHostingEnvironment>
		...
	</system.serviceModel>
	
	
The infrustructure for this consists of:

## Base class for all factories
So all the container configuration classes are based on this ServiceHostFactory.
It creates the Service Host which in this case is a UnityServiceHost.
The UnityServiceHost will add the UnityContractBehavior to all the contracts it supports 
The UnityContractBehaviour adds a UnityContect Initialier to the runtime dispatcher
And the context intialiser adds the context extension to add the container to the context of the call.

	public abstract class UnityServiceHostFactoryBase : ServiceHostFactory
	{
		/// <summary>
		/// real unity configurations for a set of services implement this
		/// </summary>
		/// <param name="container">the configured unity container</param>
		protected abstract void ConfigureContainer(IUnityContainer container);
	
		/// <summary>
		/// create a configured ServiceHost
		/// </summary>
		/// <param name="serviceType">the type of the service</param>
		/// <param name="baseAddresses">the URLs it is available at</param>
		/// <returns>the service host that will configure the service stack</returns>
		[System.Diagnostics.CodeAnalysis.SuppressMessage("Microsoft.Reliability", "CA2000:Dispose objects before losing scope", Justification = "Handled by the container at shutdown, thats how unity works(!)")]
		protected override ServiceHost CreateServiceHost(Type serviceType, Uri[] baseAddresses)
		{
			var container = new UnityContainer();
	
			this.ConfigureContainer(container);
	
			return new UnityServiceHost(container, serviceType, baseAddresses);
		}   
	}     
	
## Unity contract behaviour
Adds a Unity context initialiser to the dispatcher runtime

	using System.ServiceModel.Description;
	using System.ServiceModel.Dispatcher;
	
	/// <summary>
	/// contract behaviour to apply a dispatch behaviour that adds a UnityInstanceContextInitializer
	/// as an InstanceContextInitializers and a UnityFactory as the instance provider
	/// </summary>
	public class UnityContractBehavior : IContractBehavior
	{
		/// <summary>
		/// The instance factory
		/// Note the word Behavior has been added to the style cop dictionary
		/// to keep the spelling standardised since the interface uses the
		/// american spelling for the methods
		/// </summary>
		private readonly IInstanceProvider instanceFactory;
	
		/// <summary>
		/// Initialises a new instance of the <see cref="UnityContractBehavior" /> class
		/// </summary>
		/// <param name="factory">the actual instance provider</param>
		public UnityContractBehavior(IInstanceProvider factory)
		{
			if (null == factory)
			{
				throw new ArgumentNullException("factory"); 
			}
	
			instanceFactory = factory;
		}
	
		/// <summary>
		/// Required  interface method AddBindingParameters does nothing
		/// </summary>
		/// <param name="contractDescription">the contract description</param>
		/// <param name="endpoint">the end point</param>
		/// <param name="bindingParameters">the binding parameters</param>
		public void AddBindingParameters(ContractDescription contractDescription, ServiceEndpoint endpoint, System.ServiceModel.Channels.BindingParameterCollection bindingParameters)
		{
		}
	
		/// <summary>
		/// Required  interface method ApplyClientBehaviour does nothing
		/// </summary>
		/// <param name="contractDescription">the contract description</param>
		/// <param name="endpoint">the end point</param>
		/// <param name="clientRuntime">the client runtime</param>
		public void ApplyClientBehavior(ContractDescription contractDescription, ServiceEndpoint endpoint, System.ServiceModel.Dispatcher.ClientRuntime clientRuntime)
		{
		}
	
		/// <summary>
		/// This is the one we want that lets us add construction behaviour
		/// </summary>
		/// <param name="contractDescription">the contract description</param>
		/// <param name="endpoint">the endpoint</param>
		/// <param name="dispatchRuntime">the dispatch runtime</param>
		public void ApplyDispatchBehavior(ContractDescription contractDescription, ServiceEndpoint endpoint, System.ServiceModel.Dispatcher.DispatchRuntime dispatchRuntime)
		{
			dispatchRuntime.InstanceProvider = instanceFactory;
			dispatchRuntime.InstanceContextInitializers.Add(new UnityInstanceContextInitializer());
		}
	
		/// <summary>
		/// Required  interface method ApplyClientBehavior does nothing
		/// </summary>
		/// <param name="contractDescription">the contract description</param>
		/// <param name="endpoint">the endpoint</param>
		public void Validate(ContractDescription contractDescription, ServiceEndpoint endpoint)
		{
		}
	}	
		
## Unity Service Host
The service host mediates the creation of services, and in this case adds the unity contract behaviour

	public class UnityServiceHost : ServiceHost
	{
		/// <summary>
		/// Initialises a new instance of the <see cref="UnityServiceHost" /> class
		/// constructor. Base implementation will construct the service of type serviceType
		/// </summary>
		/// <param name="container">configured unity container </param>
		/// <param name="serviceType">service being instantiated</param>
		/// <param name="baseAddresses">address it it bound to</param>
		public UnityServiceHost(IUnityContainer container, Type serviceType, params Uri[] baseAddresses)
			: base(serviceType, baseAddresses)
		{
			if (container == null)
			{
				throw new ArgumentNullException("container");
			}
	
			// add service behaviours confgured in the unity container (of type IServiceBehavior)
			this.ApplyServiceBehaviors(container);
	
			// add contact behavious configured in the unity container (of type IContractBehavior)
			this.ApplyContractBehaviors(container);
	
			// for all the implemented contracts add a unity contract behaviour
			foreach (var contractDescription in ImplementedContracts.Values)
			{
				var contractBehavior =
					new UnityContractBehavior(new UnityFactory(container, contractDescription.ContractType));
	
				contractDescription.Behaviors.Add(contractBehavior);
			}
		}
	
		/// <summary>
		/// applies the contract behaviours
		/// </summary>
		/// <param name="container">the unity container to search</param>
		private void ApplyContractBehaviors(IUnityContainer container)
		{
			var registeredContractBehaviors = container.ResolveAll<IContractBehavior>();
	
			foreach (var contractBehavior in registeredContractBehaviors)
			{
				foreach (var contractDescription in ImplementedContracts.Values)
				{
					contractDescription.Behaviors.Add(contractBehavior);
				}
			}
		}
	
		/// <summary>
		/// applies the service behaviours
		/// </summary>
		/// <param name="container">the unity container to search</param>
		private void ApplyServiceBehaviors(IUnityContainer container)
		{
			var registeredServiceBehaviors = container.ResolveAll<IServiceBehavior>();
	
			foreach (var serviceBehavior in registeredServiceBehaviors)
			{
				Description.Behaviors.Add(serviceBehavior);
			}
		}
	}
	
## Unity contect initialiser
This implementation of a context initialiser adds the UnityInstanceContextExtension

	public class UnityInstanceContextInitializer : IInstanceContextInitializer
	{
		/// <summary>
		/// Adds the Unity InstanceContext Extension to the context
		/// </summary>
		/// <param name="instanceContext">the initial instance context</param>
		/// <param name="message">the message</param>
		public void Initialize(InstanceContext instanceContext, Message message)
		{
			instanceContext.Extensions.Add(new UnityInstanceContextExtension());
		}
	}
	
## Unity instance context extension
This context extension holds the container in the service context.
And manages its disposal on destruction

	public class UnityInstanceContextExtension : IExtension<InstanceContext>
	{
		/// <summary>
		/// the request level container
		/// </summary>
		private IUnityContainer contextContainer;
	
		/// <summary>
		/// Required by interface. No attach behaviour for UnityInstanceContextExtension
		/// </summary>
		/// <param name="owner">the owner</param>
		public void Attach(InstanceContext owner)
		{
		}
	
		/// <summary>
		/// Required by interface. No Detach behaviour for UnityInstanceContextExtension
		/// </summary>
		/// <param name="owner">the owner</param>
		public void Detach(InstanceContext owner)
		{
		}
	
		/// <summary>
		/// shut down the container
		/// </summary>
		public void DisposeContextContainer()
		{
			if (this.contextContainer != null)
			{
				this.contextContainer.Dispose();
				this.contextContainer = null;
			}
		}
	
		/// <summary>
		/// fetch the request level container
		/// </summary>
		/// <param name="container">the parent initialized unity container</param>
		/// <returns>the child container</returns>
		public IUnityContainer GetContextContainer(IUnityContainer container)
		{
			if (container == null)
			{
				throw new ArgumentNullException("container"); 
			}
	
			Contract.EndContractBlock();
	
			return (null == this.contextContainer) ? 
				this.contextContainer = container.CreateChildContainer() :
				this.contextContainer;
		}
	}
	
## Unity Factory
The unity factory initialises the context extension with the unity container

	public class UnityFactory : IInstanceProvider
	{
		/// <summary>
		/// the container to resolve instances from
		/// </summary>
		private IUnityContainer unityContainer;
	
		/// <summary>
		/// the type of the contract
		/// </summary>
		private Type contractType;
	
		/// <summary>
		/// Initialises a new instance of the <see cref="UnityFactory" /> class
		/// </summary>
		/// <param name="container">the unity container to use</param>
		/// <param name="contractType">the current contract type</param>
		public UnityFactory(IUnityContainer container, Type contractType)
		{
			this.unityContainer = container;
			this.contractType = contractType;
		}
	
		/// <summary>
		/// called to request an instance of the implementation of the contract interface
		/// </summary>
		/// <param name="instanceContext">the instance context</param>
		/// <param name="message">the message</param>
		/// <returns>resolved service implementation</returns>
		public object GetInstance(InstanceContext instanceContext, Message message)
		{
			var ext = instanceContext.Extensions.Find<UnityInstanceContextExtension>();
			var childContainer = ext.GetContextContainer(unityContainer);
			return childContainer.Resolve(contractType);
		}
	
		/// <summary>
		/// fetch a service implementation where there is no message
		/// </summary>
		/// <param name="instanceContext">the instance context</param>
		/// <returns>the service instance</returns>
		public object GetInstance(InstanceContext instanceContext)
		{
			return GetInstance(instanceContext, null);
		}
	
		/// <summary>
		/// release the instance container at the end of a request for that request
		/// </summary>
		/// <param name="instanceContext">the instance context</param>
		/// <param name="instance">the service instance</param>
		public void ReleaseInstance(InstanceContext instanceContext, object instance)
		{
			var ext = instanceContext.Extensions.Find<UnityInstanceContextExtension>();
			ext.DisposeContextContainer();
		}
	}