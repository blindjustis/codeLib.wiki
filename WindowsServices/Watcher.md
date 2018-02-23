	using System;
	using System.IO;
	using System.Linq;
	
	namespace CashFac.FileImporter
	{
		/// <summary>
		/// creates requests and places them on the queue
		/// </summary>
		public class QueueLoader : IDisposable, IQueueConfig
		{
			private static Logger _logger = LogManager.GetLogger(typeof(QueueLoader));
	
			private volatile bool _shutdown;
			public const string NewFileSubDirectory = "New";
			public const string ProcessingSubdirectory = "Processing";
			public const string ArchiveFileSubDirectory = "Archive";
			public const string ErrorFileSubDirectory = "Error";
			public const string SuspiciousFileSubDirectory = "Quarantine";
	
			//must be upper case!
			public const string FilePattern = "*.DAT";
	
		/// <summary>
			/// the queue of requests to process
			/// </summary>
			private Pipe _workQueue = null;
	
			private FileSystemWatcher _watcher;
	
			public string NewPath { get; protected set; }
			public string ProcessingPath { get; protected set; }
			public string ArchivePath { get; protected set; }
			public string ErrorPath { get; protected set; }
			public string SuspiciousPath { get; protected set; }
	
			private bool _initialLoadComplete;
			private bool _changed;
	
			private object _lock;
	
			private ImporterSettings Settings{get; set;}
	
			/// <summary>
			/// ctor
			/// </summary>
			/// <param name="workQueue"></param>
			public QueueLoader(Pipe workQueue, ImporterSettings settings)
			{
				Settings = settings;
				_shutdown = false;
				CheckSetup();
				_workQueue = workQueue;
				_initialLoadComplete = false;
				_lock = new object();
				StartWatcher();
				DoInitialLoad();
			}
	
			/// <summary>
			/// helper - see if a dir exists - create if not
			/// </summary>
			/// <param name="subdir"></param>
			/// <returns></returns>
			public string CheckDir(string subdir)
			{
				var path = Path.Combine(Settings.RootPath, subdir);
				if(!Directory.Exists(path))
				{
					_logger.Info("Creating Directory : " + path);
					Directory.CreateDirectory(path);
				}
				return path;
			}
	
			/// <summary>
			/// sanity ceck - req sub dirs and no part processed files
			/// </summary>
			public void CheckSetup()
			{
				_logger.Info("Checking Setup...");
				NewPath = CheckDir(NewFileSubDirectory);
				ProcessingPath = CheckDir(ProcessingSubdirectory);
				ArchivePath = CheckDir(ArchiveFileSubDirectory);
				ErrorPath = CheckDir(ErrorFileSubDirectory);
				SuspiciousPath = CheckDir(SuspiciousFileSubDirectory);
	
				if (Directory.EnumerateFiles(ProcessingPath, FilePattern).Count() > 0)
					throw new InvalidOperationException("Files in processing directory: Process cannot start until these are moved. Move to New for reprocessing, Archive if processed, Error if there are issues.");
			}
	
			/// <summary>
			/// move the file to the process queue and add a queue request
			/// </summary>
			/// <param name="file"></param>
			public void EnQueue(string file)
			{
				if (_shutdown) return;
	
				try
				{
					_logger.Info("Queuing :" + file);
					
					var filename = Path.GetFileName(file);
					var processFilename = Path.Combine(ProcessingPath, filename);
					if (File.Exists(processFilename))
					{
						//somone is fiddling the system
						var uniqueID = Guid.NewGuid().ToString();
						_logger.Error("File already in processing directory!:" + uniqueID + filename);
						var suspiciousFileName = Path.Combine(SuspiciousPath, uniqueID + filename);
						File.Move(processFilename, suspiciousFileName);
					}
	
					File.Move(file, processFilename);
					_workQueue.Enqueue(new QueuedRequest(Settings) { FileName = processFilename });
	
					_logger.Info("Queued :" + processFilename);
	
				}
				catch(ShutdownException)
				{
					_shutdown = true;
					_logger.Info("Loader shutting down...");
				}
				catch(Exception ex)
				{
					_logger.Error("Error during EnQueue", ex);
				}
			}
	
			/// <summary>
			/// get list of files in directory and create queued requests for them
			/// </summary>
			public void DoInitialLoad()
			{
				while (!_shutdown)
				{
					_logger.Info("Running Initial Load. (May occur several times)");
					_changed = false;
					var initialProcessedFiles = Directory.EnumerateFiles(NewPath, FilePattern)
						.Where(e => Path.GetExtension(e.ToUpper()) == Path.GetExtension(FilePattern))
						.OrderBy(s => s)
						.ToList();
	
					foreach (var file in initialProcessedFiles)
					{
						_logger.Debug("File = " + file);
						EnQueue(file);
						if (_shutdown) return;
					}
	
					lock(_lock)
					{
						if (!_changed)
						{
							_initialLoadComplete = true;
							_logger.Info("Initial Load Complete");
							break;
						}
					}
	
				} 
	
			}
	
			/// <summary>
			/// start the file system weatcher
			/// </summary>
			public void StartWatcher()
			{
				_watcher = new InfiniteWatcher();
				_watcher.Path = NewPath;
				_watcher.Filter = FilePattern;
				_watcher.NotifyFilter = NotifyFilters.FileName;
				_watcher.IncludeSubdirectories = false;
				_watcher.Renamed += _watcher_Renamed;
				_watcher.EnableRaisingEvents = true;
				_logger.Debug("Watcher started");
			}
	
			/// <summary>
			/// handle the rename event that means a file is available
			/// </summary>
			/// <param name="sender"></param>
			/// <param name="e"></param>
			void _watcher_Renamed(object sender, RenamedEventArgs e)
			{
				if (e.ChangeType == WatcherChangeTypes.Renamed)
				{
					//renamed FROM the .DAT (from upload most likely)
					if (Path.GetExtension(e.FullPath.ToUpper()) != Path.GetExtension(FilePattern))
					{
						var filename = Path.GetFileName(e.FullPath);
						//somone is fiddling the system                   
						var uniqueID = Guid.NewGuid().ToString();
						_logger.Error("File renamed from .DAT:" + filename);
						var suspiciousFileName = Path.Combine(SuspiciousPath, uniqueID + filename);
						File.Move(e.FullPath, suspiciousFileName);
						return;
					}
	
					//or renames of already queued files
					if (Path.GetExtension(e.OldFullPath.ToUpper()) == Path.GetExtension(FilePattern)) return;
	
					_logger.Debug("Rename spotted : " + e.FullPath);
					if (_initialLoadComplete)
					{
						EnQueue(e.FullPath);
					}
					else
					{
						bool enqueue = false;
						lock (_lock)
						{
							if (_initialLoadComplete)
								enqueue = true;
							else
								_changed = true;
						}
	
						if (enqueue)
						{
							//loading is complete so just queue it
							EnQueue(e.FullPath);
						}
					}
				}
			}
	
			//idispoable implementation
			bool _isDisposed = false;
			public virtual void Dispose( bool isDisposing)
			{
				if (!_isDisposed && isDisposing)
				{
					GC.SuppressFinalize(this);
					_watcher.EnableRaisingEvents = false;
					_watcher.Dispose();
					_watcher = null;
					_logger.Debug("Watcher stopped");
				}
			}
	
	
			public void Dispose()
			{
				Dispose(true);
			}
	
		}
	}
