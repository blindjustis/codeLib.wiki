# Identity server tokens
The tokens generated and validated by the identity server software implement the JWT specification.

The tokens are formatted as a.b.c, where
* a is the header in base64 without padding
* b is the claims payload in base64 without padding
* c is a digital signature of the string a + "." + b in base64 without padding.

**NOTE** the without padding. 
to use most base64 decoders you need to add `=` characters to pad out the length so that length % 4 == 0

## OpenId?
in the case of Identity server software, the client validates the signature be retrieving the public key 
(assuming asymetric encryption, symetric encryption can also be used)
from a URL posted in the discovery information.

Note that this requires the whole process to be SSL in production - 
so that the response from the IdentityServer providing the key can be trusted as comming from the correct source.

## online tool
The payload can be checked at [jwt checker](http://jwt.io)