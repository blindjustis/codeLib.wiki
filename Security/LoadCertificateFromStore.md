# Load an X509Certificate2 from the store

	using System.Security.Cryptography.X509Certificates;
	
	public static X509Certificate2 FetchFromStore(string name, StoreName storeName, StoreLocation storeLocation)
	{
		var store = new X509Store(storeName, storeLocation); //guess what - no IDispose
	
		try
		{
			store.Open(OpenFlags.ReadOnly);
	
			var myCerts = store.Certificates.Find(X509FindType.FindByThumbprint, name, false);
			return  myCerts[0];
		}
		finally
		{
			store.Close();
		}
	}