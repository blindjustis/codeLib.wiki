# Reflection in .net

## FInd all the types in an assembly

### Full dotNet

```csharp
return AppDomain.CurrentDomain
    .GetAssemblies()
    .SelectMany(assembly => assembly.GetExportedTypes());
```

### Core
using `Microsoft.Extensions.DependencyModel`

```csharp
return GetReferencingLibraries("<top level assy>")
    .SelectMany(assembly => assembly.ExportedTypes);

public static IEnumerable<Assembly> GetReferencingAssemblies(string assemblyName)
{
    var assemblies = new List<Assembly>();
    var dependencies = DependencyContext.Default.RuntimeLibraries;
    foreach (var library in dependencies)
    {
        if (IsCandidateLibrary(library, assemblyName))
        {
            var assembly = Assembly.Load(new AssemblyName(library.Name));
            assemblies.Add(assembly);
        }
    }
    return assemblies;
}

private static bool IsCandidateLibrary(RuntimeLibrary library, assemblyName)
{
    return library.Name == (assemblyName) || library.Dependencies.Any(d => d.Name.StartsWith(assemblyName));
}
```

**note** if you only want to inspect one assemby, you can use `typeof(<a type in that assembly>).GetTypeInfo().Assembly`
to get an assembly.

## Construct an object with defalt constructor

## full .net


## Core

```csharp

```

