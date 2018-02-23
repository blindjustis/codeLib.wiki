# Hosting a WCF service in a console app
The most important point to note up front is that unless you execute the service as Administrator, 
you must configure access for the current user for the hosting url.

So a basic http service on http://localhost:8080/echo requires the following command to be issued on the hosting machine
NOTE the command must be run as admin:

    netsh http add urlacl url=http://+:8080/echo user=DOMAIN\user
    
Where DOMAIN\user is the user the host will run as.

typical exception if this is not done:

    System.ServiceModel.AddressAccessDeniedException: HTTP could not register URL http://+:8000/echo. 
    Your process does not have access rights to this namespace

## Host
A Simple http host

    using (ServiceHost host = new ServiceHost(typeof(EchoService)))
    {
        host.Open();

        Console.WriteLine("Press any key to stop the service.");
        Console.ReadKey();

        // Close the ServiceHost.
        host.Close();
    }
    
with config: 

    <system.serviceModel>
        <services>
            <service name="QueueServer.EchoService">
            <endpoint address="http://localhost:8080/echo"
                binding ="basicHttpBinding"
                contract ="InterfaceLib.IEchoService" />
            </service>
        </services>
    </system.serviceModel>

In this case ` new ServiceHost(typeof(EchoService))` looks for configuration matching the type


## Client
Here is a basic http client config

    <system.serviceModel>
        <client>
            <endpoint address="http://localhost:8080/echo" binding="basicHttpBinding"
                contract="InterfaceLib.IEchoService" name="echoServiceHttp" />
        </client>
    </system.serviceModel>