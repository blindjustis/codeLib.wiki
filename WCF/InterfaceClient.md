# Creating a WCF Client using just an interface and the ChannelFactory
Bonus: loads it's own configuration

    using System.ServiceModel
    
	public class Client
	{
		Configuration FileConfiguration { get; set; }
		string ConfigFilePath{get; set;}
		public string EndpointConfigurationName { get; set; }
	
		public Client(string configFilePath, string endpointConfigurationName)
		{
			ConfigFilePath = configFilePath;
	
			EndpointConfigurationName = endpointConfigurationName;
	
			FileConfiguration = ConfigurationManager.OpenMappedExeConfiguration(
				new ExeConfigurationFileMap { ExeConfigFilename = configFilePath },
				ConfigurationUserLevel.None);
		}
	
		public void CallService<T>(Action<T> op)
            where T : ICommunicationObject
		{
	
			using(var factory = new ConfigurationChannelFactory<T>(EndpointConfigurationName, FileConfiguration, null))
			{
				var client = factory.CreateChannel();
				op(client);		
                client.Close();	
			}
		}
	}
	
Usage:
Here the service interface is `IService` which has a method `string GetData(int)` 
that takes an `int` as an argument and returns a `string`.

create the interface:

    public interface IServiceClient : IService, ICommunicationObject {}

And then you can make the call

	string result = null;
    client.CallService<IServiceClient>(c => result = c.GetData(3));
    
 Note that the interface `IServiceClient` will be recognised as an `IService`
 The addition of `ICommunicationObject` provides access to the underlying proxy object methods
 Such as Close();
 
 Close() not really needed for http but important for other bindings