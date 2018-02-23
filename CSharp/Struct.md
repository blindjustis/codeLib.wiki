# Struct

Note - as structs are value types they are copied into collections

And a struct derefernced from a collection s not a variable - it cannot be changed:

```csharp
public struct Test {  public int Value { get; set; } }
var list = new List<Test> { new Test { Value = 6 } };

var item = list[0];
item.Value = 9;

//still list[0].Value == 6

list[0].Value = 55;  //this won't compile list[0] is not a variable.
```