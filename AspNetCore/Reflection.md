# Reflection
[currentdirectory]

To find the directory for an assembly in the application:

```csharp
var currentAssemblyDirectoryName = Path.GetDirectoryName(typeof(Classx).GetTypeInfo().Assembly.Location);
```

where `Classx` is a class in the assembly checked.
