# Database event listener
A database event listener uses the service broker implementation of Sql Server.

The clearest implementation wil use a pre created broker and queue.

## Create queue and broker
in this case the database is TestEvents
the queue name is DataChange queue
The service is DataChangeService
*Userx* is the user in the connection string

USE TestEvents;

	CREATE QUEUE DataChangeQueue;
	CREATE SERVICE DataChangeService ON QUEUE DataChangeQueue ([http://schemas.microsoft.com/SQL/Notifications/PostQueryNotification]);
	GRANT SUBSCRIBE QUERY NOTIFICATIONS TO userx;  
	ALTER DATABASE TestEvents SET ENABLE_BROKER;
	GO
	
## Example listener
Note this listens for changes to the rows in the table [Messages] Schema at the end
It will be awakened on every change, and must requery for the data - so if the changes
are being evented out, 

	using Cashfac.Sso;
	using DBSignalR.Domain;
	using NLog;
	using System;
	using System.ComponentModel;
	using System.Data.Sql;
	using System.Data.SqlClient;
	using System.Security.Permissions;
	using System.Threading;
	using System.Web.Hosting;
	
	public class DbEvents : IWebJob, IRegisteredObject, IDisposable
	{
		private volatile bool shutdown = false;
		private volatile bool firstRun = true;
	
		public static Logger log = LogManager.GetCurrentClassLogger();
	
		private int timeoutSubscription = 120;
		private int timeoutListener = 20;
	
		/// <summary>
		/// Event for holding thread
		/// </summary>
		private ManualResetEvent evt = null;
	
		private IMessageHistory messageHistory;
	
		public DbEvents(IMessageHistory messageHistory)
		{
			this.messageHistory = messageHistory;
		}
	
		public const string connectionString = "server=localhost;database=TestEvents;User Id =EventQueue; Password=!Aerobat3";
	
		public void Run()
		{
			HostingEnvironment.RegisterObject(this);
	
			RunRequest(true);
			evt = new ManualResetEvent(false);
			evt.WaitOne();
		}
	
		public void RunRequest(bool list = true)
		{
			log.Debug("Run called.");
			if (!CanRequestNotifications())
				log.Debug("User has insufficiant permissions");
	
			try
			{
				using (var conn = new SqlConnection(connectionString))
				{
					using (var cmd = conn.CreateCommand())
					{
						cmd.CommandType = System.Data.CommandType.Text;
						cmd.CommandText = "SELECT [Id], [User], [Message], [Created] from [Dbo].Messages";
	
						//this bit sets up the events
						var request = new SqlNotificationRequest();
						request.UserData = Guid.NewGuid().ToString();
						request.Options = "service=DataChangeService;";
						request.Timeout = timeoutSubscription;
						cmd.Notification = request;
	
						conn.Open();
	
						using (var reader = cmd.ExecuteReader())
						{
							while (reader.Read())
							{
								if (list)
								{
									log.Trace(string.Format("{0} {1} {2} {3}", reader.GetGuid(0), reader.GetString(1), reader.GetString(2), reader.GetDateTime(3)));
									this.messageHistory.Load(reader, !firstRun);
								}
							}
						}
						firstRun = false;
					}
				}
	
				StartListener();
			}
			catch (Exception ex)
			{
				log.Error(ex, "Failed :");
			}
	
			log.Debug("Run complete.");
		}
	
		private void StartListener()
		{
			Thread listener = new Thread(Listen);
			listener.Name = "Query Notification Watcher";
			listener.Start();
		}
	
		private void Listen()
		{
			try
			{
				using (SqlConnection cnn = new SqlConnection(connectionString))
				{
					//this bit will wait on changes till timeoutListener
					using (SqlCommand cmd = new SqlCommand("WAITFOR ( RECEIVE * FROM DataChangeQueue);", cnn))
					{
						// timeoutListener << timeoutSubscription
						// so timeout early, check to see if we are shutting down
						// messages are queued so we wont miss anything
						cmd.CommandTimeout = timeoutListener;
	
						cnn.Open();
						SqlDataReader reader = cmd.ExecuteReader();
						while (reader.Read())
						{
							//remove all the queue message rows ?
							//think it only gets one.
							//could execute a RECEIVE * FROM DataChangeQueue on start
							//to drain queue
						}
					}
	
					if (!shutdown)
						RunRequest(true);  //list because this was an event - poss timeout of the subscription
					else
						log.Info("Shutting Down!");
				}
			}
			catch (SqlException ex)
			{
				//note this is .net 4.5 on
				if (!(ex.InnerException is Win32Exception) || ex.Errors == null)
				{
					throw;
				}
	
				bool isTimeout = false;
				foreach (var error in ex.Errors)
				{
					var item = error as SqlError;
					if (null != item)
					{
						isTimeout |= item.Number == -2;
					}
				}
	
				if (!isTimeout)
					throw;
	
				log.Debug("Legit Timeout");
	
				if (!shutdown)
					StartListener(); //listen again
				else
					log.Info("Shutting Down!");
			}
		}
	
		public void Stop(bool immediate)
		{
			shutdown = true;
			log.Debug("Stop called.");
			if (null != evt)
			{
				//release any waiting job
				evt.Set();
			}
			this.Dispose();
		}
	
		private bool CanRequestNotifications()
		{
			SqlClientPermission permission =
				new SqlClientPermission(PermissionState.Unrestricted);
			try
			{
				permission.Demand();
				return true;
			}
			catch (System.Exception)
			{
				return false;
			}
		}
	
		#region IDisposable Members
	
		/// <summary>
		/// Internal variable which checks if Dispose has already been called
		/// </summary>
		private Boolean disposed;
	
		/// <summary>
		/// Releases unmanaged and - optionally - managed resources
		/// </summary>
		/// <param name="disposing"><c>true</c> to release both managed and unmanaged resources; <c>false</c> to release only unmanaged resources.</param>
		protected virtual void Dispose(Boolean disposing)
		{
			log.Debug("Dispose called.");
			if (disposed)
			{
				return;
			}
	
			if (disposing)
			{
				if (null != evt)
				{
					evt.Dispose();
				}
			}
	
			//TODO: Unmanaged cleanup code here
	
			disposed = true;
		}
	
		/// <summary>
		/// Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources.
		/// </summary>
		public void Dispose()
		{
			// Call the private Dispose(bool) helper and indicate
			// that we are explicitly disposing
			this.Dispose(true);
	
			// Tell the garbage collector that the object doesn't require any
			// cleanup when collected since Dispose was called explicitly.
			GC.SuppressFinalize(this);
		}
	
		/// <summary>
		/// The destructor for the class.
		/// </summary>
		~DbEvents()
		{
			this.Dispose(false);
		}
	
		#endregion IDisposable Members
	}
	
## Message Table
	CREATE TABLE [dbo].[Messages](
		[Id] [uniqueidentifier] NOT NULL,
		[User] [varchar](50) NOT NULL,
		[Message] varchar(max) NOT NULL,
		[Created] [datetime2](7) NOT NULL,
	CONSTRAINT [PK_Messages] PRIMARY KEY  
	(
		[Id] ASC
	)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
	) ON [PRIMARY] TEXTIMAGE_ON [PRIMARY]