# Transactions and components

The transaction requirements of a method can be set as an attribute.
This is set on the method in the implementattion, not the service contract interface.
The created transactionscope's isolation level is set at the service class level

    using System.ServiceModel;

    [ServiceContract]
    public interface IEchoService
    {
        [OperationContract(IsOneWay = true)]
        void EchoThis(Guid id, MessageContext context, EchoMessage data);
    }
    
could be implemented:

    using System.ServiceModel;
    using System.Transactions;

    [ServiceBehavior(
    TransactionIsolationLevel = System.Transactions.IsolationLevel.ReadCommitted,
    TransactionTimeout = "00:00:30",
    ReleaseServiceInstanceOnTransactionComplete = true)]
    public class EchoServiceImplementation : IEchoService
    {
        private readonly IServerMessageQueue outgoing;
        private readonly IServerMessageQueue repo;

        public EchoServiceImplementation(IServerMessageQueue outgoing, IServerMessageQueue repo)
        {
            this.outgoing = outgoing;
            this.repo = repo;
        }

        [OperationBehavior(TransactionAutoComplete = true, TransactionScopeRequired = true)]
        public void EchoThis(Guid id, MessageContext context, EchoMessage data)
        {
            using (var scope = new TransactionScope(TransactionScopeOption.Required, new TransactionOptions { IsolationLevel = IsolationLevel.ReadCommitted }))
            {

                scope.Complete();
            }
        }
    }

