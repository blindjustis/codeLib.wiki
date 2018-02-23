# Process a certificate Revocation List

	using Cashfac.Sso;
	using Org.BouncyCastle.Crypto;
	using Org.BouncyCastle.Security;
	using Org.BouncyCastle.X509;
	using System;
	using System.Collections.Generic;
	using System.IO;
	using crypt = System.Security.Cryptography.X509Certificates;
	
	/// <summary>
	/// Bouncy Castle implementation of a wrapper around a certificate revocation list file
	/// </summary>
	public class CertificateRevocationList
	{
		/// <summary>
		/// the revocation list
		/// </summary>
		private X509Crl crl = null;
	
		/// <summary>
		/// Initialises a new instance of the <see cref="CertificateRevocationList" /> class.
		/// </summary>
		/// <param name="fileName">file containing the CRL</param>
		/// <param name="expectedSignatureCert">The cert that should have signed the CRL</param>
		public CertificateRevocationList(string fileName, crypt.X509Certificate2 expectedSignatureCert)
		{
			var parser = new X509CrlParser();
			using (var stream = new FileStream(fileName, FileMode.Open))
			{
				this.crl = parser.ReadCrl(stream);
			}
	
			var bouncyCert = DotNetUtilities.FromX509Certificate(expectedSignatureCert);
			AsymmetricKeyParameter pubKey = bouncyCert.GetPublicKey();
			try
			{
				this.crl.Verify(pubKey);
			}
			catch (SignatureException)
			{
				throw new SignatureVerificationFailedException();
			}
		}
	
		/// <summary>
		/// Gets the Issuer form the Certificate Revocation List
		/// </summary>
		public string Issuer
		{
			get
			{
				return this.crl.IssuerDN.ToString();
			}
		}
	
		/// <summary>
		/// Gets the date this CRL was issued
		/// </summary>
		public DateTime Issued
		{
			get
			{
				return this.crl.ThisUpdate;
			}
		}
	
		/// <summary>
		/// Gets the valid until date
		/// </summary>
		public DateTime? ValidUntil
		{
			get
			{
				return this.crl.NextUpdate == null ? (DateTime?)null : this.crl.NextUpdate.Value;
			}
		}
	
		/// <summary>
		/// Gets an iterator to iterate the list of serial numbers in the CRL
		/// </summary>
		/// <returns>list of serial number , reason pairs</returns>
		public IEnumerable<CertificateRevocation> RevocationSerialNumbers
		{
			get
			{
				foreach (var item in this.crl.GetRevokedCertificates())
				{
					var typedItem = item as X509CrlEntry;
					var serial = typedItem.SerialNumber.ToString(16);
					var reason = typedItem.GetExtensionValue(new Org.BouncyCastle.Asn1.DerObjectIdentifier(NativeMethods.OidCrlReasonCode));
					var date = typedItem.RevocationDate;
					yield return new CertificateRevocation
					{
						SerialNumber = serial,
						Reason = (reason == null) ? null : reason.ToString(),
						RevocationDate = date
					};
				}
			}
		}
	}
	
This class will yield instances of:

	using System;
	using System.Runtime.Serialization;
	
	/// <summary>
	/// details of a revocation
	/// </summary>
	[DataContract]
	public class CertificateRevocation
	{
		/// <summary>
		/// Gets or sets the serial number to revoke
		/// note the serial number MUST be used in conjunction with the 
		/// issuer property on the whole list to 
		/// identify a certificate uniquely
		/// </summary>
		[DataMember]
		public string SerialNumber { get; set; }
	
		/// <summary>
		/// Gets or sets the reason for the revocation
		/// </summary>
		[DataMember]
		public string Reason { get; set; }
	
		/// <summary>
		/// Gets or sets the date the certificate was revoked
		/// </summary>
		[DataMember]
		public DateTime RevocationDate { get; set; }
	}