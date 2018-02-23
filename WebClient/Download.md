# Download a file, process it and call a cleanup if required

	/// <summary>
	/// Actual download and processing job
	/// </summary>
	/// <param name="action">action to carry out on the download</param>
	/// <param name="cleanup">action to clean up if required</param>
	public void DownloadAndProcess(Action<string> action, Action<string> cleanup = null)
	{
		string file = null;
		try
		{
			file = Path.GetTempFileName();
			using (var client = new WebClient())
			{
				client.DownloadFile(new Uri(this.url), file);
			}
	
			this.log.Debug(string.Format("Download Complete, processing {0}...", file));
			action(file);
		}
		finally
		{
			if (null != cleanup)
			{
				this.log.Debug("Running Cleanup...");
				cleanup(file);
			}
		}
	}