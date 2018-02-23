# Make an OCSP check from the command line
Note that Open sll commands work with .PEM files (base64 encoded certifiates)
It includes utility commands to convert to this format

## Get the OCSP url
    openssl x509 -noout -ocsp_uri -in Pratim.pem

## issue the OCSP check
chain.pem is the chain for the certificate being checked. it consists of the bas64 encoded cetions including the 
-----BEGIN CERTIFICATE-----
-----END CERTIFICATE-----
for each certificates.

The certificates are in order form the certificate being checked to the CA root.

    openssl ocsp -issuer chain.pem -cert Pratim.pem -text -url http://barclays-customer-pocsp1.trustwise.com -signer James.pem

In this example the OCSP request is signed with the certificate James.pem that includes its private key (export from .pfx)
The .pem version does not have a password.