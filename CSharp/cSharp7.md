# C# 7

if you use tuple return results, you may need to add the Nuget package System.ValueTuple

example:

```csharp
    class Program
    {
        public static (int count, string name) Biggest()
        {
            return (count : 6, name : "Fred");
        }

        static void Main(string[] args)
        {
             (int number, string name) = Biggest();
             // or use o = Biggest() and then o.count etc.

            Console.WriteLine($"{name} {number}");
        }
    }
```

note that you can do the deconstrcution assignemt with any type that implements the method 

    public void Deconstruct(out T1 x1, ..., out Tn xn) { ... }

which has all the required parameters for the assignemnt.
The method supports multiple overloads with different output parameters.

## Out params

Methods with out params can be called without pre declaring the out variable.
the variable is declared inline, and can either be given an explicit type or 
decalred as var.

```csharp
public static void Echo( string input, out string output)
{
    output = input;
}

//called with 
Echo("Hello", out var echo);

//use echo
```

## Patterns
Note that the variable created with pattern matching is hoisted in to the containing scope.
however, only in the code after the is, and only of that code is unreachable if the pattern fails to match.

*seems like a mad idea, it should only be in the contained scope like variables declared in a for loop etc.*

```csharp
public void PrintStars(object o)
{
    if (o is null) return;     // constant pattern "null"
    if (!(o is int i)) return; // type pattern "int i"
    WriteLine(new string('*', i));
}
```

also

```csharp
if ( o is int i || (o is string s && int.TryParse(s, out i))) { /* use i */ }
```

The same facility is available in a `switch` statement.

Note there are no warning raised if the match is not exhaustive, and null can be matched separately:

```csharp
    public interface IPublic { }

    public class X : IPublic { }
    public class Y : IPublic { }
    public class Z : IPublic { }

    public static void Identify(IPublic o)
    {
        switch (o)
        {
            case X x:
                Console.WriteLine("Was an X.");
                break;

            case Y x:
                Console.WriteLine("Was an Y.");
                break;

            case null:
                Console.WriteLine("Was an null.");
                break;
        }
    }
```


## Block Structured

the language is now block structured with local functions

```csharp
    public static IEnumerable<T> Filter<T>(IEnumerable<T> source, Func<T, bool> filter)
    {
        if (source == null) throw new ArgumentNullException(nameof(source));
        if (filter == null) throw new ArgumentNullException(nameof(filter));

        return Iterator();

        IEnumerable<T> Iterator()
        {
            foreach (var element in source)
            {
                if (filter(element)) { yield return element; }
            }
        }
    }
```
