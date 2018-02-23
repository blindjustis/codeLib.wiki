# How to Encrypt settings in code
Execute the Crypt method in application start
Example is for connection strings, but machine key etc need it too

	using System.Web.Configuration;
	
	public static class Enc
	{
		public static void Crypt()
		{
			var config = WebConfigurationManager.OpenWebConfiguration("~");
			var section = config.GetSection("connectionStrings");
			if (!section.SectionInformation.IsProtected)
			{
				section.SectionInformation.ProtectSection("DataProtectionConfigurationProvider");
				config.Save();
			}
		}
	
		public static void DeCrypt()
		{
			var config = WebConfigurationManager.OpenWebConfiguration("~");
			var section = config.GetSection("connectionStrings");
			if (section.SectionInformation.IsProtected)
			{
				section.SectionInformation.UnprotectSection();
				config.Save();
			}
		}
	}