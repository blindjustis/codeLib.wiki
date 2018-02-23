#  Core .net as Azure web jobs .

All you need to enable using a core.net console app as a webjob is a batch file:

Give the .bat the same name as the webjob name you will create in the Azure console to avoid confusion.

```bat
dotnet CoreWebJob.dll %1
```

### DO NOT PUT A BOM at the start of teh file.
Youe will get the error  '﻿dotnet' is not recognized as an internal or external command
The first characters (the BOM ﻿) won't be visible in the log 

In this case it runs `CoreWebJob.dll` and may pass one parameter,
The parameter would be passed when the job is triggered via a REST request (with a parameter).

You prepare the deployment the job by publishing it to a directory (with the .bat in the same directory)
and zipping the contents of that directory.

In the Azure console, add a new web job to the required app, give it a name (see above) and select the .zip file.

## Continuous jobs
Graceful shutdown - the system creates a file when the job is to exit. The filename is available as an environment variable.

The applicaiton gets 5 seconds to shutdown before termination. 
(there is a config file this can be changed called : `settings.job`,
it's a JSON file containing `{ "stopping_wait_time": x }` 
where x is the time to wait before terminating in seconds)

here is a very simple example

``` csharp

   public class Program
    {

        private volatile static bool _running = true;
        private static string _shutdownFile;

        public static void Main(string[] args)
        {
            _shutdownFile = Environment.GetEnvironmentVariable("WEBJOBS_SHUTDOWN_FILE");

            // Setup a file system watcher on that file's directory to know when the file is created
            var fileSystemWatcher = new FileSystemWatcher(Path.GetDirectoryName(_shutdownFile));
            fileSystemWatcher.Created += OnChanged;
            fileSystemWatcher.Changed += OnChanged;
            fileSystemWatcher.NotifyFilter = NotifyFilters.CreationTime | NotifyFilters.FileName | NotifyFilters.LastWrite;
            fileSystemWatcher.IncludeSubdirectories = false;
            fileSystemWatcher.EnableRaisingEvents = true;

            // Run as long as we didn't get a shutdown notification
            var transport = new QueueTransport();
            while (_running)
            {
                // Here is my actual work
                /// Your job here assuming it completes in less than the configured shutdown
                /// e.g. read and process a message - the wait being in the process
                /// othe shutdown controle may be required in other circumstances
            }

            Console.WriteLine("Stopped " + DateTime.UtcNow);
        }

        private static void OnChanged(object sender, FileSystemEventArgs e)
        {
            if (e.FullPath.IndexOf(Path.GetFileName(_shutdownFile), StringComparison.OrdinalIgnoreCase) >= 0)
            {
                // Found the file mark this WebJob as finished
                _running = false;
            }
        }
    }
```

