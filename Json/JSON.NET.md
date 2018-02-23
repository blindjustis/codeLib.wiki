# JSON.NET

JSONConvert does not need a parameterless constructorto deserialise...
if there is a public one - it will be called

basic operations:

Serialize `JsonConvert.SerializeObject(message);`
Deserialise `JsonConvert.DeserializeObject<T>(data)`

These have overrides that take a settings parameter e.g.

```csharp
    var settings = new JsonSerializerSettings
    {
        DateFormatString = "yyyy-MM-dd HH:mm:ss.fff",
        NullValueHandling = true
    };

    return JsonConvert.SerializeObject(o, settings);
```

## Anon types

Anonymous classes serialise normally, deserialisation requires an exemplar.
(note hat this will work with types that were serialised from known objects too.)

```csharp
    var definition = new { id = Guid.Empty, list = new [] { Guid.Empty } };
    var obj = JsonConvert.DeserializeAnonymousType(msg.Data, definition);
```

Note that the number of fields doen not have to match (in the default case)

so for a type `new { p1 = "one", p2 = "two" };`
the following definitions will both work:

```csharp
var definition = new { p1 = ""};
var def2 = new { p1 = "", p2 = "", p3 = "" };
```

they will have null for the unmatched parameters

