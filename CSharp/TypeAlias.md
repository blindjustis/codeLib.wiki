# Creating Type Aliases

Example: the namespace System.Collections.Generic has a generic type Dictionary<T0,T1> 

You want to use (say) Dictionary<string,string> for some purpose in your file.

```csharp
using StringDic = System.Collections.Generic.Dictionary<string,string>;
```
NOTE this needs to be at the start like all usings.
this lets you do things like:

```csharp
var x = new StringDic();

//or

class X
{
    public StringDic MethodY(StringDic sd)
    {
        //...
    }
}
```

Typically this would be used for generic types with lots of type parameters. See the `OneOf` nuget package.

This is espacially usefull for generic structs, as they are implicity sealed so cannot be renamed by inheritance.

## Limitation
The limitation is that it has to be used in every file the type is to be used in.
