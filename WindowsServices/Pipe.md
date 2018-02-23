# A safe concurrent pipeline that can be shut down	

In this implementation, the class Queued request is the data that is passed down the pieline
and can be anything you require.
	
	public class Pipe : IDisposable
	{
		private int _timeoutMS;
		public int TimeOut { get { return _timeoutMS; } }
		
		private volatile bool _isShutdown;
		
		private Queue<QueuedRequest> _workQueue = null;
		
		//joint wait to indicate shutdown
		private ManualResetEvent _shutdown = null;
		
		private ManualResetEvent _requestAvailable = null;
		
		private Mutex _queueControl { get; set; }
		
		private WaitHandle[] _queueConditions;
		private WaitHandle[] _flowConditions;
		
		private Action _onShutdown = null;
		/// <summary>
		/// ctor
		/// </summary>
		/// <param name="timeoutMS"></param>
		public Pipe(Action onshutdown = null, int timeoutMS = -1)
		{
			_timeoutMS = timeoutMS;
			_onShutdown = onshutdown;
			_isShutdown = false;
			_workQueue = new Queue<QueuedRequest>();
			_shutdown = new ManualResetEvent(false);
			_requestAvailable = new ManualResetEvent(false);
			_queueControl = new Mutex(false);
			_queueConditions = new WaitHandle[] { _queueControl, _shutdown };
			_flowConditions = new WaitHandle[] { _requestAvailable, _shutdown };
		}
		
		/// <summary>
		/// place a request on the work queue
		/// </summary>
		/// <param name="request"></param>
		public void Enqueue(QueuedRequest request)
		{
			if (_isShutdown) throw new ShutdownException("Enqueue : Shutdown");
		
			var selectedCondition = WaitHandle.WaitAny(_queueConditions,_timeoutMS);
			if (selectedCondition == WaitHandle.WaitTimeout)
			{
				throw new TimeoutException("Enqueue timed out");
			}
		
			if (selectedCondition == 0 && !_isShutdown)
			{
				_workQueue.Enqueue(request);
				_requestAvailable.Set();
				_queueControl.ReleaseMutex();
			}
		
		}
		
		/// <summary>
		/// wait for a request on the work queue
		/// </summary>
		/// <returns></returns>
		public QueuedRequest TryAwaitPost()
		{
			if (_isShutdown) throw new ShutdownException("AwaitPost : Shutdown");
		
			var selectedCondition = WaitHandle.WaitAny(_flowConditions, _timeoutMS);
			if (selectedCondition == WaitHandle.WaitTimeout)
			{
				return null; 
			}
		
			if (selectedCondition == 0 && !_isShutdown)
			{
				var result = TryDQueue();
				return result;
			}
		
			throw new ShutdownException("TryAwaitPost : Shutdown");
		}
		
		/// <summary>
		/// fetch a request from the work queue
		/// </summary>
		/// <returns></returns>
		public QueuedRequest TryDQueue()
		{
			if (_isShutdown) throw new ShutdownException("DQueue : Shutdown");
		
			var selectedCondition = WaitHandle.WaitAny(_queueConditions, _timeoutMS);
			if (selectedCondition == WaitHandle.WaitTimeout)
			{
				throw new TimeoutException("DQueue timed out");
			}
		
			if (selectedCondition == 0 && !_isShutdown)
			{
				var result = (_workQueue.Count > 0) ? _workQueue.Dequeue() : null ;
				if (null == result) _requestAvailable.Reset();
				_queueControl.ReleaseMutex();
				return result;
			}
		
			//shutting down - client s
			throw new ShutdownException("DQueue Exited : Shutdown");
		}
		
		/// <summary>
		/// disposal
		/// </summary>
		bool _isDisposed;
		
		public virtual void Dispose(bool disposing)
		{
			if (disposing)
			{
				GC.SuppressFinalize(this);
		
				if (!_isDisposed)
				{
					_isDisposed = true;
					_isShutdown = true;
		
					//wait on released waiters
					var got = _queueControl.WaitOne(_timeoutMS);
					if(got) _queueControl.ReleaseMutex();
		
					if(_shutdown != null)_shutdown.Dispose();
					if (_requestAvailable != null) _requestAvailable.Dispose();
					if (_queueControl != null) _queueControl.Dispose();
				}
			}
		
		}
		
		public void Dispose()
		{
			//belt and braces - should only happen if the loader/processor fails on construction
			_shutdown.Set();
			_isShutdown = true;
			Dispose(true);
		}
		
		public void Shutdown()
		{
			if (_isShutdown) return;
		
			_shutdown.Set();
			_isShutdown = true;
			if (null != _onShutdown) _onShutdown();
		}
		
		public void Run()
		{
			_shutdown.WaitOne();
		}
	
	}