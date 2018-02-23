# Creating Certificates with MakeCert.exe

## Create a root cert
	makecert -n "CN=[CACERT]" -r -sv [CACERT].pvk [CACERT].cer
	
Note that the .pvk is the private key file.
	
## Create an ID cert
	makecert -sk [IDPCERTID] -iv [CACERT].pvk -n "CN=[IDPCERTID]" -ic [CACERT].cer -sr localmachine -ss My -sky exchange –pe [IDPCERTID].cer
	
The cert with private key will be in the local machine \ My certtificates.
Note that if you are not running as admin use CurrentUser instead of local machine.

## Create an SSL cert for a machine - note that the name is the machine FQDN.
	makecert -sk localhost -iv WCFROOT.pvk -n "CN=localhost" -ic WCFROOT.cer  -ss My -sky exchange -pe -eku 1.3.6.1.5.5.7.3.1 localhost.cer
	
Example is for local host.


## Assigning acces to the private key to a user
	FindPrivateKey.exe My localmachine -t "d4 7d 78 8d 76 b7 21 4f 31 b6 a0 40 0d 88 1c e0 5f 73 25 39" -a > loc.txt
	
the file loc.txt will have the path and filename for the key. then use

	cacls.exe "[paste path here]" /E /G "[USER]":R
	
to give access to \[USER\] where user includes the domain.