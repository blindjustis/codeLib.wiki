# Ambient Transactions

If you ar using the `TransactionScope` class make sure to set sensible values for some of its properties:

```csharp
public class TransactionUtils {
  public static TransactionScope CreateTransactionScope()
  {
    var transactionOptions = new TransactionOptions();
    transactionOptions.IsolationLevel = IsolationLevel.ReadCommitted;
    transactionOptions.Timeout = TransactionManager.MaximumTimeout;
    return new TransactionScope(TransactionScopeOption.Required, transactionOptions);
  }
}
```

It defaults to serializable and a 1 minute transaction timeout.

If you are using `async` make sure to add the `TransactionScopeAsyncFlowOption.Enabled` option
as a parameter to the constructor.