# Storage Queues

Queues require a storage account.

nuget package `WindowsAzure.Storage`
in full fat you can reference `Microsoft.WindowsAzure.ConfigurationManager` this is not supported in core.
the core implementatin is async only.

The basic api for interactine with queues remotely in **full .net** is:

``` csharp

    using Microsoft.Azure; // Namespace for CloudConfigurationManager 
    using Microsoft.WindowsAzure.Storage; // Namespace for CloudStorageAccount
    using Microsoft.WindowsAzure.Storage.Queue; // Namespace for Queue storage types

    class Program
    {

        public static CloudQueue CreateQueue(string queueName)
        {
            if(queueName != queueName.ToLowerInvariant())
            {
                throw new ArgumentException("Queue names must be lower case.", nameof(queueName));
            }

            // Retrieve storage account from connection string.
            CloudStorageAccount storageAccount = CloudStorageAccount.Parse(CloudConfigurationManager.GetSetting("StorageConnectionString"));

            // Create the queue client.
            CloudQueueClient queueClient = storageAccount.CreateCloudQueueClient();

            // Retrieve a reference to a container.
            CloudQueue queue = queueClient.GetQueueReference(queueName);

            // Create the queue if it doesn't already exist
            queue.CreateIfNotExists();

            return queue;
        }

        public static void InsertMessage(CloudQueue queue, string msg)
        {
            // Create a message and add it to the queue.
            CloudQueueMessage message = new CloudQueueMessage(msg);
            queue.AddMessage(message);
        }

        public static string PeekNextMessage(CloudQueue queue)
        {
            CloudQueueMessage peekedMessage = queue.PeekMessage();

            return peekedMessage?.AsString;
        }

        public static void UpdateMessage(CloudQueue queue, string newContents)
        {
            CloudQueueMessage message = queue.GetMessage();
            message.SetMessageContent(newContents);
            queue.UpdateMessage(message,
                TimeSpan.FromSeconds(60.0),  // Make it visible for another 60 seconds.
                MessageUpdateFields.Content | MessageUpdateFields.Visibility);
        }

        public static void ProcessMessage(CloudQueue queue, Action<CloudQueueMessage> process)
        {
            CloudQueueMessage retrievedMessage = queue.GetMessage();

            process(retrievedMessage); //note you have 30 s to complete

            queue.DeleteMessage(retrievedMessage);
        }

        public static int? GetQueueLength(CloudQueue queue)
        {
            // Fetch the queue attributes.
            queue.FetchAttributes();

            // Retrieve the cached approximate message count.
            int? cachedMessageCount = queue.ApproximateMessageCount;
            return cachedMessageCount;
        }        

        public static void DeleteQueue(CloudQueue queue)
        {
            queue.Delete();
        }
    }
```

This program stores the connection string in app settings in app.config:
```xml
  <appSettings>
    <add key="StorageConnectionString" value="DefaultEndpointsProtocol=https;AccountName=x52b23;AccountKey=QsHG9Zx58apDIXPWD0Sxp39mh7EGnULRkbfIcAW3VxGAJVu+UYy1dE38bEcZ2ksdZDFFPeu1QCgSuhW84wBYwg==" />
  </appSettings>
```

## In core
Curretly the core is not supported by many of the azure sdks.

The interface to storeage queues is async.

```csharp
using Microsoft.WindowsAzure.Storage;
using Microsoft.WindowsAzure.Storage.Queue;
``

```csharp
       public static async Task<CloudQueue> CreateQueue(string queueName, string storageConnectionString)
        {
            if (queueName != queueName.ToLowerInvariant())
            {
                throw new ArgumentException("Queue names must be lower case.", nameof(queueName));
            }

            // Retrieve storage account from connection string.
            CloudStorageAccount storageAccount = CloudStorageAccount.Parse(storageConnectionString);

            // Create the queue client.
            CloudQueueClient queueClient = storageAccount.CreateCloudQueueClient();

            // Retrieve a reference to a container.
            CloudQueue queue = queueClient.GetQueueReference(queueName);

            // Create the queue if it doesn't already exist
            await queue.CreateIfNotExistsAsync();

            return queue;
        }

        public static async Task InsertMessage(CloudQueue queue, string msg)
        {
            // Create a message and add it to the queue.
            CloudQueueMessage message = new CloudQueueMessage(msg);
            await queue.AddMessageAsync(message);
        }

        public static async Task<string> PeekNextMessage(CloudQueue queue)
        {
            CloudQueueMessage peekedMessage = await queue.PeekMessageAsync();

            return peekedMessage?.AsString;
        }

        public static async Task UpdateMessage(CloudQueue queue, string newContents)
        {
            CloudQueueMessage message = await queue.GetMessageAsync();
            message.SetMessageContent(newContents);
           await  queue.UpdateMessageAsync(message,
                TimeSpan.FromSeconds(60.0),  // Make it visible for another 60 seconds.
                MessageUpdateFields.Content | MessageUpdateFields.Visibility);
        }

        public static async Task ProcessMessage(CloudQueue queue, Action<CloudQueueMessage> process)
        {
            CloudQueueMessage retrievedMessage = await queue.GetMessageAsync();

            process(retrievedMessage); //note you have 30 s to complete

            await queue.DeleteMessageAsync(retrievedMessage);
        }

        public static async Task<int?> GetQueueLength(CloudQueue queue)
        {
            // Fetch the queue attributes.
            await queue.FetchAttributesAsync();

            // Retrieve the cached approximate message count.
            int? cachedMessageCount = queue.ApproximateMessageCount;
            return cachedMessageCount;
        }

        public static async Task DeleteQueue(CloudQueue queue)
        {
            await queue.DeleteAsync();
        }
'''

