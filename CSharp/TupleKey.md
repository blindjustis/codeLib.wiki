# Using Tuples as Dictionary keys
Note that tuples are classes, and significantly more performant than
structs.


```csharp
var g1 = Guid.Parse("{70685B07-43BA-4CE3-A045-D9044602A1F0}");
var g2 = Guid.Parse("{A02EDE45-3C08-4203-8FFB-45CBE1A245C7}");
var g3 = Guid.Parse("{70685B07-43BA-4CE3-A045-D9044602A1F0}");
var g4 = Guid.Parse("{A02EDE45-3C08-4203-8FFB-45CBE1A245C7}");

var t1 = new Tuple<Guid,Guid>(g1,g2);
var t2 = new Tuple<Guid,Guid>(g3,g4);
var t3 = new Tuple<Guid,Guid>(g1,g2);
(t1 == t2).Dump();
(t1 == t3).Dump();

var d = new Dictionary<Tuple<Guid,Guid>,string>();
d[t1] = "Hello";
d[t1].Dump();
d[t2].Dump();
d[t3].Dump();
```

results in 

```
False
False
Hello
Hello
Hello
```

(!)