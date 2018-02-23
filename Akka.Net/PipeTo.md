# PipeTo or Handling async in Akka

If you were to `await` some asynchronous task in akka, the thread processing the 
request would be released, but the actor would be stalled waiting on the result.

To allow it to process more messages in the meantime, the handling of the result
of an asynchronous task can be passed of as another message, deferring the
processing of the result and allowing the actor to process more messages in 
the mean time.

The required method is PipeTo. for example, in an actor:

```csharp
var resultTask = someOtherActor.Ask(someMessage);
resultTask.PipeTo(Self);
```

In this case the result is processed by the same actor (Self), but any IActorRef
could be used.

In the case of a query type operation, multiple other actors could be asked for
data. In this example list is a `List<IActorRef>`:

```csharp

var taskList = new List<Task>();
foreach(var someOtherActor in list)
{
    var resultTask = someOtherActor.Ask(someMessage);
    taskList.Add(resultTask);
}

Task.WhenAll()
    .Continue( at => {
    /*
        code to coalesce the array of results => at 
        into a single message object to send to the PipeTo's 
        IActorRef parameter
        The message sent is the return value of this code block
    */
    })
    .PipeTo(self);
```