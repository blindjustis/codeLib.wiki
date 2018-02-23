# Basic Akka.Net

Akka.net is a .net port of the Akka project for the JVM.

It provides the infrastructure for creating software actors, objects that are single threaded,
and have an input queue.

The infrastructure schedules the actors to process messages.

A single message is in process (at most) in an actor at a time.

It requires the package `Akka`

## A simple configuration with Logging
In this example, the hyperion serialiser is being used along with NLog logging

This requires the following additional packages:

`Akka.Logger.NLog`
`Akka.Serialization.Hyperion`

``` csharp
        private const string hocon = @"
akka {

    actor.debug.unhandled = on
    stdout-loglevel = DEBUG
    loglevel = DEBUG
    log-config-on-start = on

    loggers = [""Akka.Logger.NLog.NLogLogger, Akka.Logger.NLog""]

    actor {                
        debug {  
              receive = on 
              autoreceive = on
              lifecycle = on
              event-stream = on
              unhandled = on
        }
        serializers {
            hyperion = ""Akka.Serialization.HyperionSerializer, Akka.Serialization.Hyperion""
        }
        serialization-bindings {
            ""System.Object"" = hyperion
        }
    }
}";
```

## Startup

Using the config in a string as above

```csharp
    var config = ConfigurationFactory.ParseString(hocon);
    using (var system = ActorSystem.Create("systemName", config))
    {
        //use the system here
        //note it will shutdown when the block is exited...
    }
```

## Actor creation

Actors are referenced by proxies of type `IActorRef`.
`IActorRef` objects can be passed in messages.
(there is an option to query for actors too, based on their 'unique name' or some pattern based on it. see anon.)

In the system creation block:

```csharp
Props props = Props.Create(() => new SomeActorClassname(/*constructor params*/));
IActorRef actor = system.ActorOf(props, "a unique name");
```

In an actor, use the Context property:

```csharp
Props props = Props.Create(() => new SomeActorClassname(/*constructor params*/));
IActorRef actor = Context.ActorOf(props, "a unique name");
```

Actors are instances of classes that derive ultimatly from `ReceiveActor`

## Actor shutdown

I think the safest option is to send a message of a type defined for the application:

so in the parent `childActor.Tell( new Shutdown())` say

an in the handler in the childActor `Context.Stop(Self)`

## Communications

Actors are communicated with via messages. Messages are immutable class instances.

The API is:

```csharp
actor.Tell(message);
actor.Ask(message);
actor.Forward(message);
```

On recipt of a message, the Sender property of the actor is set to the "sender" of the message.

`Tell` will set the sending actor as the Sender, and expects no response.

`Ask` will set the sending actor as the Sender, and returns a task. It does expect a response message.
    (sent by `Sender.Tell(response)` in the final recipient)

`Forward` will set the sending actor as the actor who sent the message that triggerd this operation.
    it obviously does not expect a response. But the original sender may. (it `Ask`ed the current actor
    who has passed on the responsibility of responding to the next step in the chain.)

## Handling incomming messages

In the Actors constructor you can set up handlers for messages, based on the message type.

```csharp
public class SomeActor : ReceiveActor
{
    public SomeActor(/*params*/)
    {
        // setup the actor

        Receive<SomeMessageType>( message => { /*the handler code*/});
    }
}
```

## ActorSelection

It is posible to comunicate with an actor without an `IActorRef` if you know it's name.

```csharp
Context.ActorSelection("/user/receiving").Tell(m);
```

in this case we are accessing a top level object with the name (used on creation) of "receiving".

The name system can use wildcards. It can be used for the intial contact with a remote actor.