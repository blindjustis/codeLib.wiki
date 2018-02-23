# WCF Queued Components

WCF Queued components read from MSMQ queues as teh transport.
they use the `netMsmqBinding` binding

## Configuration

    <endpoint
    address = "net.msmq://localhost/private/MyServiceQueue"
    binding = "netMsmqBinding"
    ...
    />
    
NOTE that the queue name does not include the '$' in $private

If the service is hosted by WAS, the xxx.svc file name: xxx must be the queue name.

typically in development security is disabled ( even needed with private queues) 

    <system.serviceModel>
        <client>
            <endpoint
            address = "net.msmq://localhost/private/MyServiceQueue"
            binding = "netMsmqBinding"
            bindingConfiguration = "NoMSMQSecurity"
            contract = "..."
            />
        </client>
        <bindings>
            <netMsmqBinding>
                <binding name = "NoMSMQSecurity">
                    <security mode = "None"/>
                </binding>
            </netMsmqBinding>
        </bindings>
    </system.serviceModel>                

## transactional queues
In this document we will examine transactional queues where the message is written to the queue by the client as part of a transaction,
And the component will read the message and execute some action as part of another transaction.

These are the Client and Playback Tranasctions.

## Contract
Note the `IsOneWay` added to the methods

    using System.ServiceModel;
    
    [ServiceContract]
    public interface IEchoService
    {
        [OperationContract(IsOneWay = true)]
        void EchoThis(EchoMessage data);

        [OperationContract(IsOneWay = true)]
        void SendPreviousMessages(DataRequest request);
    }
    
## Implementation
Note that the method implementations have `TransactionScopeRequired`

    using System;
    using System.ServiceModel;

    public class EchoServiceImplementation : IEchoService
    {
        [OperationBehavior(TransactionScopeRequired = true)]
        public void EchoThis(EchoMessage data)
        {
            throw new NotImplementedException();
        }

        [OperationBehavior(TransactionScopeRequired = true)]
        public void SendPreviousMessages(DataRequest request)
        {
            throw new NotImplementedException();
        }
    }
## No Sessions.
NOTE the calls committed as a batch by transaction, but written to the queue as they occur 
and the lifetime of the client has no impact.
the calls can happen on different client instances , 
and the client can be resused after transaction complete.

    using(TransactionScope scope = new TransactionScope())
    {
        MyContractClient proxy = new MyContractClient();
        proxy.MyMethod(); //Message written to queue
        proxy.MyMethod(); //Message written to queue
        scope.Complete();
        proxy.Close();   
    } //Messages committed to queue here
        
## Sessions.
NOTE The client MUST have an ambient transaction, 
and the proxy must close AFTER the scope completes in this case.

As the messages are written as a single batch message to the queue on the transaction commits.

If the service supports sessions, 
all the calls in the lifetime of the client transaction 
will be in a single execution transaction on the queued component. 

The service contract requires `SessionMode = SessionMode.Required`:

    [ServiceContract(SessionMode = SessionMode.Required)]


