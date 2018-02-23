# Persistent Actors

Persistent actors can journal the messages they receive.
They have a unique Id property that is used as a key for the jounrnaled messages.

When an instance of the Persistent Actor is created, if there are any journaled messages
in the configured store for that Id, they will be replayed before the actor handles any messages.

If an instance of an actor will receive a large number of messages, it can create snapshots of 
it's current internal state.

When the actor is recreated, the snapshot and any journaled messages from after the snapshot, 
for it's Id will be replayed prior to any new message being processed.

Persistent actors required further packages to be referenced:
  Akka.Persistence
  Akka.Persistence.Sql.Common
  Akka.Persistence.SqlServer

In this case using sql server.

It also requires extended configuration:

```csharp
        private const string hocon = @"
akka {

    actor.debug.unhandled = on
    stdout-loglevel = DEBUG
    loglevel = DEBUG
    log-config-on-start = off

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
    persistence{
        journal {
            plugin = ""akka.persistence.journal.sql-server""
            sql-server {
                class = ""Akka.Persistence.SqlServer.Journal.SqlServerJournal, Akka.Persistence.SqlServer""
                schema-name = dbo
                auto-initialize = on
                connection-string = ""server=.\\sql2014;database=AKKA;Integrated Security=True;""
            }
        }

        snapshot-store {            
            plugin = ""akka.persistence.snapshot-store.sql-server""
            sql-server {
		
			    # qualified type name of the SQL Server persistence journal actor
			    class = ""Akka.Persistence.SqlServer.Snapshot.SqlServerSnapshotStore, Akka.Persistence.SqlServer""

			    # dispatcher used to drive journal actor
			    plugin-dispatcher = ""akka.actor.default-dispatcher""

			    # connection string used for database access
			    connection-string = ""server=.\\sql2014;database=AKKA;Integrated Security=True;""

			    # default SQL commands timeout
			    connection-timeout = 30s

                # SQL server schema name to table corresponding with persistent journal
                schema-name = dbo

                # SQL server table corresponding with persistent journal
                table-name = SnapshotStore

                # should corresponding journal table be initialized automatically
                auto-initialize = on
            }
        }
    }
}";
```

If no specific persistence mechanism is configured, the system will default to in memory for the journal,
and files for the Snapshots.

It will also do this if there is an error in the configuration. (!)

## Usage

Persistent Actors derive from the class: `ReceivePersistentActor`

The class is required to implement an `Id` property to provide a key for the journal and snapshot entries.
Note that the Id property does not need to have the same value as the string ID for the actor on creation.
If actors are started and stopped, it is probably best to have the in memory actor id => the persistent Id
plus some counter, sto prevent an actor that may have been stopped and restarted, failing because the
in memory id is not unique. (the stopping instance may not have been removed when by the time it is restareted.) 
But it would want to keep the same ID to get the journaled messages.

```csharp
public class SomePersistentActor : ReceivePersistentActor
{
    private readonly string _id
    public override string PersistenceId{ get => _id}

    public SomePersistentActor(string id)
    {
        Command<SomeMessage>( m => Persist(m, msg => {/*the handler*/}) );
        Recover<SomeMessage>(msg => {/*the handler*/}) ;
    }
}
```

Note the difference in the handlers - the Recover will be called on startup and will receive the journaled messages, 
Command for new messages after recovery is complete. The tow handlers may not be the same - the Command one may `Tell`
a confirmation message to the Sender for example.

## Snapshots

periodicaly or on certain messages, the persistent actor may choose to create a snapshot, by calling `SaveSnapshot`.
The parameter is the object to serialise for the accumulated internal state of the object. Only messages that were
journaled after the sanpshot will be replayed during recovery.

The snapshot's save success will be confirmed with a `SaveSnapshotSuccess` message,
it's failure with a `SaveSnapshotFailure`:

```csharp
Command<SaveSnapshotSuccess>(success =>
{
    if (_lastDelete == success.Metadata.SequenceNr)
    {
        //_log.Debug($"Snapshot confirmed. No delete SequenceNr = {success.Metadata.SequenceNr} Last SequenceNr = {_lastDelete}");
        return;
    }

    _lastDelete = success.Metadata.SequenceNr;
    //_log.Debug($"Snapshot confirmed. Deleting from {success.Metadata.SequenceNr}");
    // handle snapshot save success...
    DeleteMessages(success.Metadata.SequenceNr);
});

Command<SaveSnapshotFailure>(failure =>
{
    //todo: handle snapshot save failure...
});
```   

In this case the actor has a `private long _lastDelete = -1;` property.
Deleting  when there is no records matching will raise an error.

The snapshot is recoverd with:

```csharp
Recover<SnapshotOffer>(offer =>
{
    var typedOffer = offer.Snapshot as TheTypeOfTheSavedState;
    /* set the state */
});
```

## End of recovery
At the end of recovery a `RecoveryCompleted` is recoverd, so in the constructor
it can be handled with:

```csharp
Recover<RecoveryCompleted>(m =>
{
    /* do stuff, note this is a recover message so no new messages processed yet */
});
```