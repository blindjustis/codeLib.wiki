# Quick Note on Closure

Note that it is teh variable that is captured, not the value.

So when the closure executes, it will use the value of the captured variable at the time of the execution,
not the value at the time of capture when the closure was created.

Hence the old:

```csharp
var a = new Action[3];
for ( int i = 0; i < 3 ; i++)
	a[i] = () => Console.WriteLine(i);
	
foreach( var f in a)
	f();
```

prints the last value multiple times

and this does not (i++ is not applied until the function executes)
and note that each labda has captured a common instance of teh variable

```csharp
var i = 0;
Action[] a = new Action[] {
    () => Console.WriteLine(i++),
    () => Console.WriteLine(i++),
    () => Console.WriteLine(i++),
};
Console.WriteLine(i);
foreach( var item in a)
    item();
```