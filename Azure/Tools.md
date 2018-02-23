#Azure Tools

Local development and testing is possible.

## Storage
Run from menu "Azure storage command line"
`cd "Storage Emulator"`
`AzureStorageEmulator.exe start` 
Halt the process with `AzureStorageEmulator.exe stop`
You can also `clear` the stored data.

The connection string for local storage development is:

```xml
    <add key="StorageConnectionString" value="UseDevelopmentStorage=true" />
```

The connection iformation is:

    Account name: devstoreaccount1
    Account key: Eby8vdM02xNOcqFlqUwJPLlmEtlCDXJ1OUzFT50uSRZ6IFsuFq2UVErCz4I6tq/K1SZFPTOtr/KBHBeksoGMGw==

So the full connection string (as opposed to the short cut) is:

    DefaultEndpointsProtocol=http;AccountName=devstoreaccount1;
    AccountKey=Eby8vdM02xNOcqFlqUwJPLlmEtlCDXJ1OUzFT50uSRZ6IFsuFq2UVErCz4I6tq/K1SZFPTOtr/KBHBeksoGMGw==;
    BlobEndpoint=http://127.0.0.1:10000/devstoreaccount1;
    TableEndpoint=http://127.0.0.1:10002/devstoreaccount1;
    QueueEndpoint=http://127.0.0.1:10001/devstoreaccount1;

 Note that the addresses use ip not name resolution.

 So a local url to a specific Blob would look like say:

    http://127.0.0.1:10000/devstoreaccount1/SomeContainer/SomeBolob.ext
