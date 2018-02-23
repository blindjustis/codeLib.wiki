# Webjobs

Web jobs can be scheduled, or continuously running.

They can contain methods which will trigger if there is a message in queue.

# SDK does not curently support .net core

## Note
The basic visual studio template has a bug: the Program class must be *public* !

The basic configuration requires a storage account for the logs etc. and a storage account for queues.

These can be specified in the app.config, but should use Azure best practice.

```xml
  <connectionStrings>
    <add name="AzureWebJobsDashboard" connectionString="DefaultEndpointsProtocol=https;AccountName=x52b23;AccountKey=QsHG9Zx58apDIXPWD0Sxp39mh7EGnULRkbfIcAW3VxGAJVu+UYy1dE38bEcZ2ksdZDFFPeu1QCgSuhW84wBYwg==" />
    <add name="AzureWebJobsStorage" connectionString="DefaultEndpointsProtocol=https;AccountName=x52b23;AccountKey=QsHG9Zx58apDIXPWD0Sxp39mh7EGnULRkbfIcAW3VxGAJVu+UYy1dE38bEcZ2ksdZDFFPeu1QCgSuhW84wBYwg==" />
  </connectionStrings>
```

They can be different accounts. The `AzureWebJobsStorage` connection is the one that will contain the queues that will trigger methods.

A web job host looks like:

```csharp
    public class Program
    {

        public static void WriteLogPOCO([QueueTrigger("logqueue")] BlobInformation blobInfo, TextWriter logger)
        {
            // you can view the log in the azure management pages
            logger.WriteLine("Queue message refers to blob: " + blobInfo.BlobName);
        }

        // Please set the following connection strings in app.config for this WebJob to run:
        // AzureWebJobsDashboard and AzureWebJobsStorage
        public static void Main()
        {
            var host = new JobHost();
            // The following code ensures that the WebJob will be running continuously
            host.RunAndBlock();
        }
    }
```

## Note :
Queue names e.g. `logqueue` MUST be lower case.

## dynamic queue name set at runtime

note the `%` around the queue name. The contents of the `%%` are passed to the configured name resolver.

```csharp
public static void WriteLog([QueueTrigger("%logqueue%")] string logMessage)
{
    Console.WriteLine(logMessage);
}

public class QueueNameResolver : INameResolver
{
    public string Resolve(string name)
    {
        return ConfigurationManager.AppSettings[name].ToString();
    }
}

public static void Main()
{
    var host = new JobHost(new JobHostConfiguration { NameResolver = new QueueNameResolver()});
    host.RunAndBlock();
}

```

Note on queue driven web jobs - to stop webjobs in deployment slots reading the queue, either use slots
specific queues, or set `WEBJOBS_STOPPED` to `1` to prevent any webjobs running in that slot.
MAKE SURE this is a slot specific setting.

## logs
Note that the basedir for the logs (unless given an absolute path) is `D:\local\Temp\jobs\continuous ...`

ON THE SYSTEM DRIVE - click the system drive icon above the directory listing.

## configuration

```csharp
    var config = new JobHostConfiguration();
    config.Queues.BatchSize = 10;
    config.Queues.MaxDequeueCount = 1;
    config.Queues.MaxPollingInterval = TimeSpan.FromSeconds(2);
    config.NameResolver = new QueueNameResolver(env);
    var host = new JobHost(config);
    // The following code ensures that the WebJob will be running continuously
    host.RunAndBlock();
```

## logging 
normal console out to stdio and stderr write to the webjob log as info and error

## scheduled jobs
use cron notation - but allow seconds - real cron jobs only go as far as minutes.

{second} {minute} {hour} {day} {month} {day of the week}

when the field matches it triggers so * is everything */x is every x

0 */15 * * * * would run every 15 mins

0 0 9-17 * * * would run every day on the hour x:00:00 when x = 9,10,...,17

days 1-5 are weekdays, 0 sunday, 6 saturday

months 1-12