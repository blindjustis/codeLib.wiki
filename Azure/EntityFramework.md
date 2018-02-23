#Using Entity framework with azure sql db

The only significant requirement is the use of resiliant connections:

``` csharp
using System.Data.Entity; 
using System.Data.Entity.Infrastructure; 
using System.Data.Entity.SqlServer;

public class AzureConfiguration : DbConfiguration 
{ 
    public AzureConfiguration() 
    { 
        SetExecutionStrategy("System.Data.SqlClient", () => new SqlAzureExecutionStrategy()); 
    } 
} 
```

This is applied by adding an attribute to the DbContext

``` csharp
[DbConfigurationType(typeof(AzureDbConfiguration))] 
public class MyContextContext : DbContext 
{ 
}
```

If some configuration determines whether azure is in use or not, the configuration
could be checked by the `AzureConfiguration` class.
(there is a default execution strategy for sql server)