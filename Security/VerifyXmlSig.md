# Verify a signed XML doc
Given a class with 
	private X509Certificate2 verificationCertificate;
	
The method below will verify the sig, optionally using `verificationCertificate` if it is not null
Otherwise it uses the certificate in the xml.

    using System;
    using System.Security.Cryptography.X509Certificates;
    using System.Security.Cryptography.Xml;
    using System.Xml;

	public bool VerifyXmlSignature(XmlDocument xmlDocument)
	{
		if (null == xmlDocument)
		{
			throw new ArgumentNullException("xmlDocument");
		}
	
		// Create a new SignedXml object and pass it 
		// the XML document class.
		var signedXml = new SignedXml(xmlDocument);
	
		// Find the "Signature" node and create a new 
		// XmlNodeList object.
		var nodeList = xmlDocument.GetElementsByTagName("Signature");
	
		if (nodeList == null || nodeList.Count < 1)
		{
			throw new ArgumentException("No signature element in document.", "xmlDocument");
		}
	
		if (nodeList.Count > 1)
		{
			throw new ArgumentException("More than one Signature element in document.", "xmlDocument");
		}
	
		// Load the signature node.
		signedXml.LoadXml((XmlElement)nodeList[0]);
	
		// Check the signature and return the result. 
		if (null == verificationCertificate)
		{
			return signedXml.CheckSignature();
		}
		else
		{
			return signedXml.CheckSignature(verificationCertificate, true);
		}
	}