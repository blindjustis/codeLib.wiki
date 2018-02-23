# Multiple Inheritance

There is a sort of multiple inheritance that can be used to add trait like
mixin methods to c# classes.

Extention methods can be added to interfaces:

```csharp
void Main()
{
	var ex = new Exemplar{ Value = 12};
	ex.PrintValue();
}

interface IMarker
{
	int Value{get; set;}
}

class Exemplar : IMarker
{
	public int Value{get; set;}
}

//this is the mixin that works with the interface
static class IMarkerTraits
{
	public static void PrintValue( this IMarker instance)
	{
		instance.Value.Dump();
	}
}
```

