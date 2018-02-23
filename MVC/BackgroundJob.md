# Run job(s) in the background safely on a web server

## Create a job class it run the job
This example is a job that wakes up on a timely basis to execute some admin function

``` csharp
	namespace BackgroundJob.Util
	{
		using NLog;
		using System;
		using System.Collections.Generic;
		using System.Linq;
		using System.Threading;
		using System.Web;
		using System.Web.Hosting;
	
		public class Job : IRegisteredObject
		{
			private static Logger _log = LogManager.GetLogger("Job");
	
			private ManualResetEvent evt;
	
			public void Stop(bool immediate)
			{
				if (null != evt)
				{
					evt.Set();
					evt = null;
				}
				_log.Info(string.Format("Stop Called with immediate == {0}", immediate));
			}
	
			public bool JobAction()
			{
				try
				{
					_log.Debug("Running");
					//Execute the job here
					return true;
				}
				catch(Exception ex)
				{
					_log.Error("Running", ex);
					return false;
				}
			}
	
			public void Run()
			{
				//This ensures that the application will be notified on shutdown
				//Note that configuration may mean the app periodically shuts down
				HostingEnvironment.RegisterObject(this);
	
				evt = new ManualResetEvent(false);
				while (true)
				{
					if(evt.WaitOne(10000))
					{
						break;
					} 
					else
					{
						if (!JobAction())
							break;
					}
				}
			}
		}
	}
```
	
## And start the job on Application Start 

``` csharp
	public class MvcApplication : System.Web.HttpApplication
	{
		Task bg;
	
		protected void Application_Start()
		{
			AreaRegistration.RegisterAllAreas();
			RouteConfig.RegisterRoutes(RouteTable.Routes);
	
			bg  = new Task(() => new Job().Run());
			bg.Start();
		}
	}
```