# Encryption by certificate
This is not really a good idea for all sorts of reasons, both cryptographic and performancewise.

	public static string Encrypt(X509Certificate2 certificate, string stringToEncrypt)
	{
	
		RSACryptoServiceProvider rsa = certificate.PublicKey.Key as RSACryptoServiceProvider;
	
		byte[] data = Encoding.UTF8.GetBytes(stringToEncrypt);
		byte[] cryptedData = rsa.Encrypt(data, true);
	
		return Convert.ToBase64String(cryptedData);
	}
	
	public static string Decrypt(X509Certificate2 certificate, string enc)
	{
	
		RSACryptoServiceProvider rsa = certificate.PrivateKey as RSACryptoServiceProvider;
		byte[] cryptedData = Convert.FromBase64String(enc);
		byte[]  data = rsa.Decrypt(cryptedData, true);
	
		return Encoding.UTF8.GetString(data);
	}