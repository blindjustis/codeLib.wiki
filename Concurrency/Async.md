# Async

adding async to the type sig of a method that returns Task allows the method to be broken 
into a series of contiuations at the points that it calls `await somefn()`

The thread will be reused to execute other code until some function completes.

So the continuation may well execute on another thread. Hence the requierment for the 
new constructor on TransactionScope.

## called from non async code.

In a web action there may be a requirement for a method to execute synchronously.

An example is an action in an MVC method that will be called from within another view:

`@Html.Action("Index", "EstimateAdmin")` requires the action `Index` on the EstimateAdmin Controller
to be synchronous.

The implemenation may be calling an async repository implementation. Care must be taken to
prevent the method just hanging. Calling Wait() or using Result directly will cause this.

Instead use:

``` csharp
    var task = Task.Run(async () => await this.alertService.Get(credentials));
    var alerts = task.Result;
```
Where Get is an async method in this case.

## Note 
If you dont `await` the async method, it may still run, you just dont know when.
So on an async action, calling an async db access to do an update without `await`
may mean that the update is delayed, so that the redisplay of the page will show
the old values, looking like caching.

