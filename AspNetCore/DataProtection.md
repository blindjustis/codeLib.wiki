# Data Protection API

Microsoft no provides middleware to provide encryption of data.

```csharp
public void ConfigureServices(IServiceCollection services)
{
    // ...
    services.AddDataProtection();
    // ...
}
```

Constructors can now use DI to get a `IDataProtectionProvider`:
```csharp
 public DataEventRecordRepository(DataEventRecordContext context, ILoggerFactory loggerFactory, IDataProtectionProvider provider)
{
    _context = context;
    _logger = loggerFactory.CreateLogger("IDataEventRecordResporitory");
    _protector = provider.CreateProtector("DataEventRecordRepository.v1");
}
```

It is used:

```csharp
private string protectDescription(string data)
{
    // TODO add this when keys work again
    var protectedData = _protector.Protect(dataEventRecord.Description);
    return protectedData;
}

private string unprotectDescription(string data)
{
    // TODO add this when keys work again
    var unprotectedData = _protector.Unprotect(dataEventRecord.Description);
    return unprotectedData;
}
```

##Configuration

The provider can be configured to use a certificate to generate the symmetric keys used for encryption,
but it MUST be in the certificate store, load from a file will fail!

``` csharp
public void ConfigureServices(IServiceCollection services)
{
    // ...
    // Important The folderForKeyStore needs to be backed up.
    services.AddDataProtection()
        .SetApplicationName("AspNet5IdentityServerAngularImplicitFlow")
        .PersistKeysToFileSystem(new DirectoryInfo(folderForKeyStore))
        .ProtectKeysWithCertificate(x509Cert);
    //...
```

The default sets up the keystore in appdata and generates an application name.
The `SetApplicationName` is not intended to be secret, it just prevents
different components from reading each others data.