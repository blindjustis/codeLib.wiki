# To Compare Arrays (and other collections)

Using Linq. where Version is some array (say byte[])

```csharp
     if (Version != null && !result.Version.SequenceEqual(Version)) return (false, null);
```