# Validate a PKCS \#7 Document (CMS doc)

	void ValidateCMS(byte[] cms, out X509Certificate2Collection certs, out string data)
	{
		var msg = new SignedCms();
		msg.Decode(cms);
		msg.CheckSignature(true);
		certs = msg.Certificates;
		data = Encoding.UTF8.GetString(msg.ContentInfo.Content);
	}