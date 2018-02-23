# Structs as dictionary keys

Structs can be used like tuples as dictionary keys:
(but are less efficiant - tuples are classes with an IComparitor by value)

```csharp
void Main()
{
	var a = new Dictionary<Key,int>{
		{ new Key{Year = 2017, Month = 3}, 66}
	};
	
	var result = a[new Key{Year = 2017, Month = 3}];
	Console.WriteLine(result);  //will output 66
}

// note that this would fail if Key ere defined as a class without a comparitor
struct Key
{
	public int Year{get; set;}
	public int Month{get; set;}
}
```

Note that if a struct is accessed by interface, it becomes a ref type (boxed?)
e.g. the example below outputs 3,6 i.e. the first call is pass by value, the second passs be refernce
And the vraiable of the interface type can have null assigned.

```csharp
void Main()
{
	IDoStuff instance = new StuffDoer{Value = 3};
	
	IDoStuff instance2 = null;
	
	var proc = new Processor();
	
	proc.StrctProc(((StuffDoer)instance));
	((StuffDoer)instance).Value.Dump();
	proc.Process(instance);
	((StuffDoer)instance).Value.Dump();
	proc.Process(instance2);
}

public class Processor
{
	public void StrctProc(StuffDoer s)
	{
		s.Value = 7;
	}
	
	public void Process(IDoStuff i)
	{
		if (i != null)
			i.Go(6);
	}
}

// Define other methods and classes here

public interface IDoStuff
{
	void Go(int val);
}

public struct StuffDoer : IDoStuff
{
	public int Value{get; set;}
	public void Go(int val)
	{
		Value = val;
	}
}
```