# Custom Binding
There are combinations of features in WCF that are not exposed by the pre packages bindings.

e.g.

```xml
      <ws2007HttpBinding>
        <binding name="wsHttpCertificateEndPointBinding">
            <security mode="TransportWithMessageCredential"> 
            <transport clientCredentialType="Certificate" />
            <message clientCredentialType="Certificate" establishSecurityContext="false" />
          </security>
        </binding>
      </ws2007HttpBinding>
```

is invalid, you cant have certificates used for transport and message security.

This example comes from services provided from behind a loadbalancer.
In this case the intention is to authenticate at the load balancer,
and at the endpoint.

`TransportWithMessageCredential` means that the `<transport clientCredentialType="Certificate" />` is invalid.

The credentials will be sent embedded in the soap message, and will not be sent as part of the https setup
with the load balancer.

A custom binding builds the stack of components directly in the following order:

Transaction Flow, 
Reliable Session, 
Security, 
Composite Duplex, 
One-way, 
Stream Security, 
Message Encoding, 
Transport

Only the last item is requied for the stack to be valid.

for this example we only require security, encoding (we still want to send soap messages and the transport.

```xml
<customBinding>
    <binding name="TehRealBinding">
        <security authenticationMode="MutualCertificate" />
        <textMessageEncoding messageVersion="Soap12" />
        <httpsTransport requireClientCertificate="true" />
    </binding>
</customBinding>
```

So this has only been tested against iis (no load balancer), with the iis sete hosting the services set to require
certificates. In this case the original ws2007HttpBinding (without the `<transport clientCredentialType="Certificate" />`) will fail.
(It will work if the IIS mode is accept, in which case the client certificate needs to be in the trusted people collection)
but the new custom binding will work.

The `<security authenticationMode="MutualCertificate" />` does the message encryption while `requireClientCertificate="true"`
presents the certificate for point to point authentication.