# Loading a Bouncy Castle X509Certifiate

    using Org.BouncyCastle.Security;
    using Org.BouncyCastle.X509;
    using System;
    using dn = System.Security.Cryptography.X509Certificates;

	public static X509Certificate FetchFromStore(string name, dn.StoreName storeName, dn.StoreLocation storeLocation)
	{
		var store = new dn.X509Store(storeName, storeLocation); //guess what - no IDispose
	
		try
		{
			store.Open(dn.OpenFlags.ReadOnly);
	
			var myCerts = store.Certificates.Find(dn.X509FindType.FindByThumbprint, name, false);
			var cert = myCerts[0];
			return DotNetUtilities.FromX509Certificate(cert);
		}
		finally
		{
			store.Close();
		}
	}