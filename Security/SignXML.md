# Sign an XML document with a certificate

given a class with `private X509Certificate2 signingCertificate;`

Use to insert an enverloped xml signatureat `locationxpath`. Note `mgr` can be null if there are no XML namespaces in the xpath etc.

	public virtual XmlDocument AddEnvelopedSignature(XmlDocument document, string targetURI, string locationxpath, XmlNamespaceManager mgr )
	{
		if (null == document)
		{
			throw new ArgumentNullException("document");
		}
	
		if (string.IsNullOrWhiteSpace(targetURI))
		{
			throw new ArgumentNullException("targetxpath");
		}
	
		if (string.IsNullOrWhiteSpace(locationxpath))
		{
			throw new ArgumentNullException("locationxpath");
		}
	
		var targetNodes = (null == mgr) ? 
			document.SelectNodes(locationxpath) :
			document.SelectNodes(locationxpath, mgr);
	
		if (targetNodes.Count != 1)
		{
			throw new ArgumentException("Target xpath for signature did not identify a unique parent node.", "locationxpath");
		}
	
		var targetNode = targetNodes[0];
	
		if (targetURI[0] != '#')
		{
			targetURI = '#' + targetURI;
		}
	
		SignXml(document, targetURI, targetNode, signingCertificate);
	
		return document;
	}
	
	private static void SignXml(XmlDocument xmlDoc, string targetURI, XmlNode parentNode, X509Certificate2 key)
	{
		// Create a SignedXml object.
		SignedXml signedXml = new SignedXml(xmlDoc);
	
		// Add the key to the SignedXml document.
		KeyInfo keyInfo = new KeyInfo();
		KeyInfoX509Data keyInfoData = new KeyInfoX509Data(key);
		keyInfo.AddClause(keyInfoData);
		signedXml.KeyInfo = keyInfo;
		signedXml.SigningKey = key.PrivateKey;
	
		// Create a reference to be signed.
		Reference reference = new Reference();
		reference.Uri = targetURI;
	
		// Add an enveloped transformation to the reference.
		XmlDsigEnvelopedSignatureTransform env = new XmlDsigEnvelopedSignatureTransform();
		reference.AddTransform(env);
	
		// Add the reference to the SignedXml object.
		signedXml.AddReference(reference);
	
		// Compute the signature.
		signedXml.ComputeSignature();
	
		// Get the XML representation of the signature and save 
		// it to an XmlElement object.
		XmlElement xmlDigitalSignature = signedXml.GetXml();
	
		// Append the element to the XML document.
		parentNode.AppendChild(xmlDoc.ImportNode(xmlDigitalSignature, true));
	}