	using Cashfac.Core.Browser.DataStores;
	using System;
	using System.Collections.Generic;
	using System.IO;
	using System.Linq;
	using System.Text;
	using System.Threading.Tasks;
	
	namespace CashFac.FileImporter
	{
		public class QueueProcessor : IDisposable
		{
			private static Logger _logger = LogManager.GetLogger(typeof(QueueProcessor));
	
			public volatile bool _shutdown;
			/// <summary>
			/// the queue of requests to process
			/// </summary>
			private Pipe _workQueue = null;
			private IQueueConfig _config = null;
			private IQueuedRequestProcessor[] _processors = null;
			private Task _reader;
	
			private  ImporterSettings _settings;
	
			public QueueProcessor(Pipe workQueue, IQueueConfig config, ImporterSettings settings, params IQueuedRequestProcessor[] processors)
			{
				_shutdown = false;
				_config = config;
				_processors = processors;
				_workQueue = workQueue;
				_settings = settings;
	
				_reader = new Task( () =>StartReading());
				_reader.Start();
			}
	
			public void MoveToArchive(string filePath)
			{
				_logger.Info("Moving file to Archive :" + filePath);
				if (File.Exists(filePath))
				{
					var timestamp = DateTime.Now.ToString("yyyy-MM-dd-HH-mm-ss.");
					var filename = timestamp + Path.GetFileName(filePath);
					var archivePath = Path.Combine(_config.ArchivePath, filename);
					File.Move(filePath, archivePath);
					_logger.Info("Moved file to Archive :" + archivePath);
	
				}
				else
				{
					_logger.Error("File could not be found to move to Archive??? " + filePath);
				}
			}
	
			public void MoveToError(string filePath)
			{
				_logger.Info("Moving file to Error :" + filePath);
				if (File.Exists(filePath))
				{
					var timestamp = DateTime.Now.ToString("yyyy-MM-dd-HH-mm-ss.");
					var filename = timestamp + Path.GetFileName(filePath);
					var errorPath = Path.Combine(_config.ErrorPath, filename);
					File.Move(filePath, errorPath);
					_logger.Info("Moved file to Error :" + errorPath);
				}
				else
				{
					_logger.Error("File could not be found to move to Error??? " + filePath);
				}
			}
	
			public void StartReading()
			{
				try
				{
					_logger.Info("Starting processing loop...");
					while (!_shutdown)
					{
						var item = _workQueue.TryAwaitPost();
						if (item != null)
						{
							try
							{
								ProcessQueuedRequest(item);
	
								if (item.FatalLines.Count > 0 || item.NonFatalLines.Count > 0)
								{
									MoveToError(item.FileName);
								}
								else
								{
									MoveToArchive(item.FileName);
								}
							}
							catch (FatalImportException ex)
							{
								_logger.Error("Import failed", ex, string.Format("File : {0}", item.FileName));
								MoveToError(item.FileName);
							}
							catch(ShutdownException ex)
							{
								_logger.Error("Unexpected shutdown requested by handling a file", ex, "File: " + item.FileName);
								_shutdown = true;
								_workQueue.Shutdown();
								throw;
							}
							catch(Exception ex)
							{
								_logger.Error("Unexpected Exception handling a file", ex, "File: " + item.FileName);
								_shutdown = true;
								_workQueue.Shutdown();
								throw;
							}
						}
					}
				}catch(ShutdownException )
				{
					_shutdown = true;
				}
	
				foreach( var item in _processors)
				{
					item.Shutdown();
				}
	
				_logger.Info("Stopped processing loop...");
				
			}
	
			public virtual void Dispose(bool disposing)
			{
				if(disposing)
				{
					_shutdown = true;
					_reader.Wait();
				}
			}
	
			public void Dispose()
			{
				Dispose(true);
			}
	
			public void ProcessQueuedRequest(QueuedRequest request)
			{
				_logger.Info("Processing queued request: " + request.FileName);
	
				bool processed = false;
				foreach(var processor in _processors)
				{
					if (processor.TryProcessingRequest(request))
					{
						processed = true;
						break;
					}
				}
	
				if (!processed)
					throw new FatalImportException("Unrecognized import file type");
			}
	
		}
	}
