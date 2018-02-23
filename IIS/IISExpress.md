# IIS Express

## Set SSL cert.

If it is just missing, do a repair on the IISExpress application in Programs and features.

Else:

 12
down vote
	

Sometimes this error is because of a different certificate installed for localhost. If that is the case, there is no need to restore the IIS Express certificate. Instead, you can do the following to tell IIS Express to use your existing certificate:

    Open the Certificates MMC snap-in as described here
    Find your localhost certificate e.g. under Personal...Certicates and get its thumbprint:
        Bring up the properties dialog for the localhost certificate and find the Thumbprint property
        Paste the thumbprint value into Notepad (or whatever) and remove the spaces and any special characters at the beginning
    Find the port value of your IIS Express project:
        Go to the project properties in Visual Studio and finding the "SSL URL" value, e.g. "https://localhost:44300/MyApp".
        In this example 44300 is the port number. If yours is different, change that value in the later commands.
    Use the following commands in an administrative command prompt (not Powershell):

netsh http delete sslcert ipport=0.0.0.0:44300

netsh http add sslcert ipport=0.0.0.0:44300 certhash=your_cert_hash_with_no_spaces appid=
{123a1111-2222-3333-4444-bbbbcccdddee}

The Guid in the above command can be replaced with one that you generate. It does not correspond to any existing IIS Express value.

For further reference see Handling URL Binding Failures in IIS Express.
