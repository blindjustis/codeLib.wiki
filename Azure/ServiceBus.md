#Service Bus Queues

Use Package `Microsoft.Azure.ServiceBus`

## Configuration

```csharp
    public class AzureQueueSettings
    {

        public AzureQueueSettings()
        {
            //this constructor for Options in config
        }

        public AzureQueueSettings(string connectionString, string queueName)
        {
            if (string.IsNullOrEmpty(connectionString))
                throw new ArgumentNullException("connectionString");

            if (string.IsNullOrEmpty(queueName))
                throw new ArgumentNullException("queueName");

            this.ConnectionString = connectionString;
            this.QueueName = queueName;
        }

        public string ConnectionString { get; set; }
        public string QueueName { get; set; }
    }
```

## Options on processing a message

```csharp
    public enum MessageProcessResponse
    {
        Complete,
        Abandon,
        Dead
    }
```

## Write to a queue

```csharp

//in setup somewhere
client = new QueueClient(this.settings.ConnectionString, this.settings.QueueName);

// write a serialised object of type T : class
public async Task SendAsync(T item, Dictionary<string, object> properties)
{
    var json = JsonConvert.SerializeObject(item);
    var message = new Message(Encoding.UTF8.GetBytes(json));

    if (properties != null)
    {
        foreach (var prop in properties)
        {
            message.UserProperties.Add(prop.Key, prop.Value);
        }
    }

    await client.SendAsync(message);
}
```

## Read from The Queue

Messages on the queue are processed by message handler

```csharp
//in setup somewhere
client = new QueueClient(this.settings.ConnectionString, this.settings.QueueName);

public void Receive(
              Func<T, MessageProcessResponse> onProcess,
              Action<Exception> onError,
              Action onWait)
        {
            var options = new MessageHandlerOptions(e =>
            {
                onError(e.Exception);
                return Task.CompletedTask;
            })
            {
                AutoComplete = false,
                MaxAutoRenewDuration = TimeSpan.FromMinutes(1) //, MaxConcurrentCalls
            };

            client.RegisterMessageHandler(
                async (message, token) =>
                {
                    try
                    {
                        // Get message
                        var data = Encoding.UTF8.GetString(message.Body);
                        T item = JsonConvert.DeserializeObject<T>(data);

                        // Process message
                        var result = onProcess(item);

                        if (result == MessageProcessResponse.Complete)
                            await client.CompleteAsync(message.SystemProperties.LockToken);
                        else if (result == MessageProcessResponse.Abandon)
                            await client.AbandonAsync(message.SystemProperties.LockToken);
                        else if (result == MessageProcessResponse.Dead)
                            await client.DeadLetterAsync(message.SystemProperties.LockToken);

                        // Wait for next message
                        onWait();
                    }
                    catch (Exception ex)
                    {
                        await client.DeadLetterAsync(message.SystemProperties.LockToken);
                        onError(ex);
                    }
                }, options);
        }
```

## Shutdown

Give the `client` created in the setup to the registration, call `client.CloseAsync()` Note that this is 
an async method so either `await` or `.Wait()`

