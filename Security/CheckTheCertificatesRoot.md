# Check the root of a certificate
Note this will work even if the root and intermediate certs are not in the user's store,
and disables any chance of an online OCSP check.

	public bool CheckExpectedRoot(X509Certificate2 cert, X509Certificate2 expectedRoot, params X509Certificate2[] expectedIntermediates)
	{
		X509Chain chain = new X509Chain();
		chain.ChainPolicy.RevocationMode = X509RevocationMode.NoCheck;
		chain.ChainPolicy.RevocationFlag = X509RevocationFlag.ExcludeRoot;
		chain.ChainPolicy.VerificationFlags = X509VerificationFlags.AllowUnknownCertificateAuthority;
		chain.ChainPolicy.VerificationTime = DateTime.Now;
		chain.ChainPolicy.UrlRetrievalTimeout = new TimeSpan(0, 0, 0);
	
		// This part is very important. You're adding your known root here.
		// It doesn't have to be in the computer store at all. Neither certificates do.
		chain.ChainPolicy.ExtraStore.Add(expectedRoot);
		foreach (var expectedIntermediateRoot in expectedIntermediates) 
		    chain.ChainPolicy.ExtraStore.Add(expectedIntermediateRoot);
	
		if( ! chain.Build(cert)) return false;
	
		foreach (X509ChainElement item in chain.ChainElements)
			if (item.Certificate.Thumbprint == expectedRoot.Thumbprint)
				return true;
	
		return false;
	}