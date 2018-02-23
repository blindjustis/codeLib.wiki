# Sharing implementations of Interfaces

```csharp
void Main()
{
	var t = new Test{ Value = 6};
	t.Square().Dump();
}

// Define other methods and classes here
public interface ITest { int Value { get; set; } }
public static class TestExt { public static int Square(this ITest instance) { return instance.Value * instance.Value; } }

public class Test : ITest { public int Value{get; set;}}
```

Note if Test had an instance method `Square` it would override the extension.