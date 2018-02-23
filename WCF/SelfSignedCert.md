# Self Signed Certs

Will be rejected at the client end unless:

    using (ServiceReference1.Service1Client proxy = new ServiceReference1.Service1Client())
    {
        System.Net.Security.RemoteCertificateValidationCallback callBack = (sender, certificate, chain, sslPolicyErrors) => true;
        ServicePointManager.ServerCertificateValidationCallback += callBack;

        Console.WriteLine(proxy.GetData(35));

        ServicePointManager.ServerCertificateValidationCallback -= callBack;
    } 
    
The callback will accept any certificate