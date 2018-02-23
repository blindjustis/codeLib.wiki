# Certificates in Azure

The certificates need to be uploaded to the azure plan (via on of the app services)

The setting  WEBSITE_LOAD_CERTIFICATES with a value of the thumprint of the certificate needs to be added to the web app.
I fmultiple certificates are required, it's a comman separated list. In extremis use * and all the certs will be loaded.

They are loaded into the Current user store for the service user for the web app.

So load with 

```csharp
    using (X509Store certStore = new X509Store(StoreName.My, StoreLocation.CurrentUser))
    {  
        certStore.Open(OpenFlags.ReadOnly);

        X509Certificate2Collection certCollection = certStore.Certificates.Find(
                                 X509FindType.FindByThumbprint,
                                 // Replace below with your cert's thumbprint
                                 “E661583E8FABEF4C0BEF694CBC41C28FB81CD870”,
                                 false);

        // Get the first cert with the thumbprint
        if (certCollection.Count > 0)
        {
            X509Certificate2 cert = certCollection[0];
            //...
        }
    }    
```
