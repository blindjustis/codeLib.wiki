# Access Values from appSettings in an XML config file

##console
`ConfigurationManager.AppSettings["TargetEnv"]` will fetch the string value for the key `TargetEnv`

the exe file name (and path) can be obtained through : `Environment.GetCommandLineArgs()[0]` i.e. it provides a c== like interface to args

##web
The top level web config app settings can be accessed using `System.Web.Configuration.WebConfigurationManager.AppSettings["settingKey"]`

```csharp
	public Configuration SecurityServiceFileConfiguration { get; private set; }
	public const string ADContainerKey = "ADContainer";
	private string activeDirectoryContainerCache = null;
	
	/// <summary>
	/// Gets the AD container
	/// </summary>
	public string ADContainer
	{
		get
		{
			if (null == activeDirectoryContainerCache)
			{
				var setting = SecurityServiceFileConfiguration.AppSettings.Settings[ADContainerKey];
				if (setting == null)
				{
					return null;
				}
	
				activeDirectoryContainerCache = setting.Value;
			}
	
			return activeDirectoryContainerCache;
		}
	}
```

The Configuration can be fetched by using the staic `ConfigurationManager`. I.E. `SecurityServiceFileConfiguration is replaced by ConfigurationManager`

Web configs can be loaded with `var config = System.Web.Configuration.WebConfigurationManager.OpenWebConfiguration("~");`
Note the possibility of loading configs from paths lower in the website if required. I.E. `SecurityServiceFileConfiguration = config`