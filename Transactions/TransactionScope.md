# TransactionScope
A transaction scope provides an ambient transaction on the curent thread.

NOTE the default isolation level is serializable (!) so be sure to set the isolation level you required:

    using (var scope = new TransactionScope(TransactionScopeOption.Required, new TransactionOptions { IsolationLevel = IsolationLevel.ReadCommitted }))
    {

        scope.Complete();
    }
    
