# Creating and Verifying XML signatures
In this case the signature keys are certificate based

The document is signed by the private key of the shared cert
And verified with the Public key

## Signature

	namespace Cashfac.Sso
	{
		using System;
		using System.Security.Cryptography.X509Certificates;
		using System.Security.Cryptography.Xml;
		using System.Xml;
	
		/// <summary>
		/// class for building signed xml documents.
		/// only create one instance per certificate
		/// </summary>
		public class EnvelopedXmlSigner : IEnvelopedXmlSigner, IDisposable
		{
			/// <summary>
			/// Internal variable which checks if Dispose has already been called
			/// </summary>
			private bool disposed;
	
			/// <summary>
			/// certificate used to sign the xml
			/// </summary>
			private X509Certificate2 signingCertificate;
	
			/// <summary>
			/// Initialises a new instance of the <see cref="EnvelopedXmlSigner" /> class
			/// </summary>
			/// <param name="certificateFactory">source of certificates</param>
			/// <param name="name">index to look up</param>
			public EnvelopedXmlSigner(ICertificateFactory certificateFactory, string name)
			{
				var cert = certificateFactory.GetCertificate(name);
				Init(cert);
			}
	
			/// <summary>
			/// Initialises a new instance of the <see cref="EnvelopedXmlSigner" /> class
			/// constructor, requires a valid certificate
			/// </summary>
			/// <param name="certificate">a valid X509 Certificate</param>
			public EnvelopedXmlSigner(X509Certificate2 certificate)
			{
				Init(certificate);
			}
	
			/// <summary>
			/// Finalises an instance of the <see cref="EnvelopedXmlSigner" /> class.
			/// The destructor for the class.
			/// </summary>
			~EnvelopedXmlSigner()
			{
				this.Dispose(false);
			}
	
			/// <summary>
			/// sign a document
			/// </summary>
			/// <param name="document">the data to sign</param>
			/// <param name="targetURI">the uri to sign in the document</param>
			/// <param name="locationxpath">xpath to the signature location</param>
			/// <returns>the signed document</returns>
			public virtual XmlDocument AddEnvelopedSignature(XmlDocument document, string targetURI, string locationxpath)
			{
				return AddEnvelopedSignature(document, targetURI, locationxpath, null);
			}
	
			/// <summary>
			/// sign a document
			/// </summary>
			/// <param name="document">the data to sign</param>
			/// <param name="targetURI">ID of the part of the document to sign. REMEMBER THE # PREFIX</param>
			/// <param name="locationxpath">where to put the signature in the document</param>
			/// <param name="mgr">namespace manager initialised with the correct prefixes for the xpath location</param>
			/// <returns>the signed document</returns>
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
	
			/// <summary>
			/// Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources.
			/// </summary>
			public void Dispose()
			{
				// Call the private Dispose(bool) helper and indicate 
				// that we are explicitly disposing
				this.Dispose(true);
	
				// Tell the garbage collector that the object doesn't require any
				// cleanup when collected since Dispose was called explicitly.
				GC.SuppressFinalize(this);
			}
	
			/// <summary>
			/// initialise the class
			/// </summary>
			/// <param name="certificate">the certificate to use for signing</param>
			internal void Init(X509Certificate2 certificate)
			{
				if (null == certificate)
				{
					throw new ArgumentNullException("certificate");
				}
	
				if (!certificate.HasPrivateKey)
				{
					throw new ArgumentException("Certificate has no private key.", "certificate");
				}
	
				if (certificate.NotAfter < DateTime.Now)
				{
					throw new ArgumentException("Certificate has expired.", "certificate");
				}
	
				if (certificate.NotBefore > DateTime.Now)
				{
					throw new ArgumentException("Certificate is not active yet.", "certificate");
				}
	
				signingCertificate = certificate;
			}
	
			#region IDisposable Members
			/// <summary>
			/// Releases unmanaged and - optionally - managed resources
			/// </summary>
			/// <param name="disposing"><c>true</c> to release both managed and unmanaged resources; <c>false</c> to release only unmanaged resources.</param>
			protected virtual void Dispose(bool disposing)
			{
				if (disposed)
				{
					return;
				}
	
				if (disposing)
				{
					signingCertificate.Reset();
				}            
	
				disposed = true;
			}
	
			#endregion       
	
			/// <summary>
			/// Does the actual signing
			/// </summary>
			/// <param name="xmlDoc">document to sign</param>
			/// <param name="targetURI">target data to sign</param>
			/// <param name="parentNode">parent node of location to add signature</param>
			/// <param name="key">certificate with private key to sign document</param>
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
	
		}
	}

## Verify
Note - this verifier is not required to trust the certificate serialised in the message,
it can use a certificate loaded by the factory as the key

	namespace Cashfac.Sso
	{
		using System;
		using System.Security.Cryptography.X509Certificates;
		using System.Security.Cryptography.Xml;
		using System.Xml;
	
		/// <summary>
		/// verifies an XML SIG signature
		/// Tests in EnvelopedXmlSignerTests file
		/// </summary>
		public class EnvelopedXmlSignatureVerifier : IDisposable, IEnvelopedXmlSignatureVerifier
		{
			/// <summary>
			/// Internal variable which checks if Dispose has already been called
			/// </summary>
			private bool disposed;
	
			/// <summary>
			/// certificate to verify against (only public key required)
			/// </summary>
			private X509Certificate2 verificationCertificate;
	
			/// <summary>
			/// Initialises a new instance of the <see cref="EnvelopedXmlSignatureVerifier" /> class
			/// </summary>
			/// <param name="certificateFactory">the certificate factory</param>
			/// <param name="name">name of the application setting with the configuration to find the certificate</param>
			public EnvelopedXmlSignatureVerifier(ICertificateFactory certificateFactory, string name)
			{
				var cert = certificateFactory.GetCertificate(name);
				Init(cert);
			}
	
			/// <summary>
			/// Initialises a new instance of the <see cref="EnvelopedXmlSignatureVerifier" /> class
			/// constructor, requires a valid certificate
			/// </summary>
			/// <param name="certificate">a valid X509 Certificate, or null if contained certificate is assumed valid</param>
			public EnvelopedXmlSignatureVerifier(X509Certificate2 certificate)
			{
				Init(certificate);
			}
	
			/// <summary>
			/// Finalises an instance of the <see cref="EnvelopedXmlSignatureVerifier" /> class.
			/// The destructor for the class.
			/// </summary>
			~EnvelopedXmlSignatureVerifier()
			{
				this.Dispose(false);
			}
	
			/// <summary>
			/// Verify the signature of an XML file and return the result. 
			/// Only supports a single sig per xml document
			/// NOTE load doc with xmlDocument.PreserveWhitespace = true;
			/// Not static to allow replacement of class in testing
			/// </summary>
			/// <param name="xmlDocument">the document to verify</param>
			/// <returns>was it valid</returns>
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
	
			/// <summary>
			/// Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources.
			/// </summary>
			public void Dispose()
			{
				// Call the private Dispose(bool) helper and indicate 
				// that we are explicitly disposing
				this.Dispose(true);
	
				// Tell the garbage collector that the object doesn't require any
				// cleanup when collected since Dispose was called explicitly.
				GC.SuppressFinalize(this);
			}
	
			/// <summary>
			/// initialisation method
			/// </summary>
			/// <param name="certificate">the cert to verify against</param>
			internal void Init(X509Certificate2 certificate)
			{
				if (null != certificate)
				{
					if (certificate.NotAfter < DateTime.Now)
					{
						throw new ArgumentException("Certificate has expired.", "certificate");
					}
	
					if (certificate.NotBefore > DateTime.Now)
					{
						throw new ArgumentException("Certificate is not active yet.", "certificate");
					}
				}
	
				verificationCertificate = certificate;
			}
	
			#region IDisposable Members
	
			/// <summary>
			/// Releases unmanaged and - optionally - managed resources
			/// </summary>
			/// <param name="disposing"><c>true</c> to release both managed and unmanaged resources; <c>false</c> to release only unmanaged resources.</param>
			protected virtual void Dispose(bool disposing)
			{
				if (disposed)
				{
					return;
				}
	
				if (disposing)
				{
					if (null != verificationCertificate)
					{
						verificationCertificate.Reset();
					}
				}            
	
				disposed = true;
			}
	
			#endregion     
		}
	}
