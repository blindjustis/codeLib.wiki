# Converting Certificate Formats

## Convert a DER file (.crt .cer .der) to PEM (base 64)

openssl x509 -inform der -in certificate.cer -out certificate.pem

## Convert a PKCS 12 file (.pfx .p12) containing a private key and certificates to PEM

openssl pkcs12 -in keyStore.pfx -out keyStore.pem -nodes

You can add -nocerts to only output the private key or add -nokeys to only output the certificates.

