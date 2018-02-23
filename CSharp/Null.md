# Alternative Null Handling

It's worth remembering that the `this` parameter in an extension method can be null without
causing an error:

so with the extension:

```csharp
static class StringExtensions
{
    public static bool IsNull(string s)
    {
        return s == null;
    }
}
```

No error will be caused by the code

```csharp
var someString = null;

if( ! someString.IsNull())
{
    //...
}
```
