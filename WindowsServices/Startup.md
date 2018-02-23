# Service Startup

In program.cs in the Main method, check the command line arguments.

so
	
	//prefer this method as it stops accidental doubleclick start
	if (args.Length > 0 && string.Compare(args[0], "/console", true) == 0)
	{
		//run from command line as normal program
		
	
		ShowConsoleWindow();
		Console.WriteLine("Started from command line.....");
	
		LogManager.ExtraLog = new LogManager.ExtraLogWriter { Log = s => Console.WriteLine(s) };
	
		svc.RunSynchronously((a) => 
		{ 
			Console.WriteLine("press any key to halt Service");
			Console.ReadKey(true);
			if (a != null) a();
		});
	
		
	}
	else
	{
		//run as service
		ServiceBase[] ServicesToRun;
		ServicesToRun = new ServiceBase[] 
		{ 
			svc
		};
		ServiceBase.Run(ServicesToRun);
	}
	
A console window can be displayed with:
	
	[DllImport("kernel32.dll", SetLastError = true)]
	static extern bool AllocConsole();
	
	[DllImport("kernel32.dll")]
	static extern IntPtr GetConsoleWindow();
	
	[DllImport("user32.dll")]
	static extern bool ShowWindow(IntPtr hWnd, int nCmdShow);
	
	const int SW_HIDE = 0;
	const int SW_SHOW = 5;
	
	public static void ShowConsoleWindow()
	{
		var handle = GetConsoleWindow();
	
		if (handle == IntPtr.Zero)
		{
			AllocConsole();
		}
		else
		{
			ShowWindow(handle, SW_SHOW);
		}
	}
	
	public static void HideConsoleWindow()
	{
		var handle = GetConsoleWindow();
	
		ShowWindow(handle, SW_HIDE);
	}
	
Alt. use a console appender on the logger.

In this case, the actual service implementation: `Importer`

has methods:

	protected override void OnStart(string[] args)
	{
		_isShuttingDown = false;
		_logger.Info("Service starting...");
		_mainTask = new Task(() => MainTask(a => ShutdownMethod = a, () => this.Stop()));
		_mainTask.Start();
		_logger.Info("Service started...");
	}
        
for the service startup
and

	public void RunSynchronously( Action<Action> action)
	{
		_logger.Info("Running Interactively...");
		MainTask(a => action(a));
		_logger.Info("Stopped...");
	}

Where the actual job is

	public void MainTask(Action<Action> action, Action onShutdown = null){...}
	
The implementation for a pipeline is:
NOTE that the Loader is only passed to the processor to transmit settings
The Queue processor takes a param list of IQueuedRequestProcessor after the settings param
with signature:

	public interface IQueuedRequestProcessor
	{
		bool TryProcessingRequest(QueuedRequest request);
		void Shutdown();
	}


The TryProcessingRequest in this case returns true if the specific QueuedRequestProcessor handled the message, if false,
the next one in the list will try

	public void MainTask(Action<Action> action, Action onShutdown = null)
	{
		try
		{
			_logger.Info("Creating Pipeline...");
			using (var pipe = new Pipe(onShutdown, Settings.Timeout))
			using (var loader = new QueueLoader(pipe, Settings))
			using (var processsor = new QueueProcessor(pipe, loader, Settings, new AccountHolderImporter(Settings), new TransactionImporter(Settings), new LegacyTransactionImporter(Settings)))
			{
				if (action != null)
				{
					Task abend = new Task(() => action(() => pipe.Shutdown()));
					abend.Start();
				}
	
				_logger.Info("Waiting...");
				pipe.Run();
				_logger.Info("Shutdown signalled...");
	
			}
			_logger.Info("Pipeline Disposed...");
	
		}catch(Exception e)
		{
			_logger.Error("Startup threw exception...", e);
		}
	
	}
	
	private Action ShutdownMethod = null;
	
	/// <summary>
	/// on stop handler for service
	/// </summary>
	protected override void OnStop()
	{
		_logger.Info("Service stopping...");
		if (_isShuttingDown)
		{
			return;
		}
		_isShuttingDown = true; ;
	
		try
		{
			if (null != ShutdownMethod) 
				ShutdownMethod();
		}
		catch(Exception ex)
		{
			_logger.Error("Error during shutdown", ex);
		}
	
		_logger.Info("Service stopped...");
	}

See concurrency for the pipeline