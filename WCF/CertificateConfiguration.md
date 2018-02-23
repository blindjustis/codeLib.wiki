# WCF with the client and the server configured to authenticate by certificate

The only constraint on the certificate container is that the clients public certificate is in the 
Trusted People container on the server.

In the example the certificate searches are configured to search by thumbprint.

Note that only one certificate con be configured to identify the server at the client end.

The configuration is for Message level security. Note that in this case any suitable certificate can
be used. If the mode is changed to Transport the certificates subject must match the FQDN in the url.

Also note the attributes on the authentication element that may require changing.

Neither of these configurations perform revokation checks.

##Client Configuration
Note that ChainTrust implies check the CA

	<system.serviceModel>
	
		<behaviors>
			<endpointBehaviors>
				<behavior name="CertificateAuthenticationBehaviour">
					<clientCredentials>
						<clientCertificate 
							findValue="43 5f 0e 19 85 44 5c f6 36 0b 46 a3 d7 e8 d3 6c 7b 77 3f 2d" 
							storeLocation="LocalMachine" 
							storeName="My" 
							x509FindType="FindByThumbprint"
							/>
						
						<serviceCertificate>
							<authentication 
								certificateValidationMode="ChainTrust" 
								revocationMode="NoCheck" 
								trustedStoreLocation="LocalMachine"/>
								
						</serviceCertificate>
					
					</clientCredentials>
				</behavior>
			</endpointBehaviors>
		</behaviors>
		
		<bindings >
			<ws2007HttpBinding>
				<binding name="wsHttpCertificateEndpoint">
					<security>
						<message clientCredentialType="Certificate" />
					</security>
				</binding>
			</ws2007HttpBinding>
		</bindings>
		
		<client>
			<endpoint
			address="url.svc" <!-- the .svc is important see activation -->
			behaviorConfiguration="CertificateAuthenticationBehaviour"
			binding="ws2007HttpBinding"
			bindingConfiguration="wsHttpCertificateEndpoint"
			contract="Cashfac.Sso.ISecurityServices"
			name="BasicHttpBinding_ISecurityServices">
		
				<identity>
			
					<certificateReference
							findValue="76 9c 74 40 51 7c 5a 47 27 0b 6d c7 47 91 8f 0d 9d 36 81 39"
							storeLocation="LocalMachine"
							storeName="My"
							x509FindType="FindByThumbprint"
						/>
					
				</identity>
		
			</endpoint>
		</client>
	
	</system.serviceModel>


## Server Configuration
Again note the client cert is assumed to be in the Trusted People container (PeerTrust in clientCertificate/authentication), in this case in Local Machine's containers
see the authentication element. (again check other attributes.)

	<system.serviceModel>
	
		<bindings >
			<ws2007HttpBinding>
				<binding name="wsHttpCertificateEndpointBinding">
					<security>
						<message clientCredentialType="Certificate" />
					</security>
				</binding>
			</ws2007HttpBinding>
		</bindings>
		
		<services >
			<service name="Cashfac.Sso.Services.RemoteSecurityService"
					 behaviorConfiguration="CertificateBehaviour">
					 
				<endpoint address=""
							binding="ws2007HttpBinding"
							bindingConfiguration="wsHttpCertificateEndpointBinding"
							name="wsHttpEndpoint"
							contract="NamespaceAndInterface" >
			
				</endpoint>
			</service>
		</services>
		
		<!-- remember to add the Service hosting environment for the service factories here -->
		
		<behaviors>
			<serviceBehaviors>
				<behavior name="CertificateBehaviour">
					<!-- To avoid disclosing metadata information, set the values below to false before deployment -->
					<serviceMetadata httpGetEnabled="true" httpsGetEnabled="true" />
					<!-- To receive exception details in faults for debugging purposes, set the value below to true.  Set to false before deployment to avoid disclosing exception information -->
					<serviceDebug includeExceptionDetailInFaults="true" />
					<serviceCredentials>
						<serviceCertificate 
								findValue="76 9c 74 40 51 7c 5a 47 27 0b 6d c7 47 91 8f 0d 9d 36 81 39" 
								storeLocation="LocalMachine" 
								storeName="My" 
								x509FindType="FindByThumbprint" 
							/>
						<clientCertificate>
							<authentication certificateValidationMode="PeerTrust" revocationMode="NoCheck" trustedStoreLocation = "LocalMachine"/>
						</clientCertificate>
					</serviceCredentials>
				</behavior>
			</serviceBehaviors>
		</behaviors>
	
	</system.serviceModel>

## Other configurations

###M essage with a load balancer
Same binding, but use the load balancer certificate for the endpoint

### SSL with Windows Authentication
url is https://

	<binding name="wsHttpSslCertificateEndpoint">
		<security mode="TransportWithMessageCredential">
			<transport clientCredentialType="Windows" />
			<!-- may need <message clientCredentialType="Windows" /> in some cases-->
		</security>
	</binding>
	
use 
	<identity>
		<servicePrincipalName value="domain\service user"/>
	</identity>
	
for the id in place of the certificate reference, where the service executes as `domain\service user`
	
### SSL just point to point
url is https://

	<binding name="wsHttpSslIdCertificateEndpoint">
		<security mode="Transport">
		<transport clientCredentialType="Certificate" />
		</security>
	</binding>
	
### SSL with load balancer (or P2P)
url is https://

	<binding name="wsHttpSslIdMsgCertificateEndpoint">
		<security mode="TransportWithMessageCredential">
			<transport clientCredentialType="Windows" />
			<message clientCredentialType="Certificate" />
		</security>
	</binding>
	
again certs match the immediate endpoint