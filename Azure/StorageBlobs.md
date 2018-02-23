# Blob storage

Nuget packages:
`WindowsAzure.Storage`
`Microsoft.WindowsAzure.ConfigurationManager` If you want to use the config helper

with .net core you currently need `portable-net451+win8` added to the imports for the framework.
You also need to use the async versions of the methods below

```json
  "frameworks": {
    "netcoreapp1.0": {
      "imports": [
        "dnxcore50",
        "portable-net451+win8"
      ]
    }
  }
```

namespaces:

```csharp
using Microsoft.Azure; // Namespace for CloudConfigurationManager
using Microsoft.WindowsAzure.Storage; // Namespace for CloudStorageAccount
using Microsoft.WindowsAzure.Storage.Blob; // Namespace for Blob storage types
```

## Security
The default setting is that a blob can only be accessed by the owner.
SAS lets you share access. Blobs can also be opened to anonymous access.

Encryption options are also available.

## Parse a connection string:
Note - you can use the normal configuration iterface to get the string

```csharp
CloudStorageAccount storageAccount = CloudStorageAccount.Parse(CloudConfigurationManager.GetSetting("StorageConnectionString"));
```

## ServiceClient:

```csharp
CloudBlobClient blobClient = storageAccount.CreateCloudBlobClient();
```

## Create Container
Note that container names must be valid dns names:

* Container names must start with a letter or number, and can contain only letters, numbers, and the dash (-) character.
* Every dash (-) character must be immediately preceded and followed by a letter or number; consecutive dashes are not permitted in container names.
* All letters in a container name must be lowercase.
* Container names must be from 3 through 63 characters long.


```csharp
CloudBlobContainer container = blobClient.GetContainerReference("mycontainer");
container.CreateIfNotExists();
```

## Store a blob
This example loads the blob from a local file.
A block blob is the recommended blob type in most scenarios.
Use an append blob (see later) if you need to update the contents.

```csharp
CloudBlockBlob blockBlob = container.GetBlockBlobReference("myblob");
using (var fileStream = System.IO.File.OpenRead(@"path\myfile"))
{
    blockBlob.UploadFromStream(fileStream);
}
```

## Retrieve a blob
This example writes the blob to a local file

```csharp
CloudBlockBlob blockBlob = container.GetBlockBlobReference("myblob");
using (var fileStream = System.IO.File.OpenWrite(@"path\myfile"))
{
    blockBlob.DownloadToStream(fileStream);
}
```

To work with it as a string:

```csharp
string text;
using (var memoryStream = new MemoryStream())
{
    blockBlob.DownloadToStream(memoryStream);
    text = System.Text.Encoding.UTF8.GetString(memoryStream.ToArray());
}
```

## List blobs in container
note that setting `flatList` to true would recure the directory blobs in the container and result
in a flat list of all the blobs in the container.

```csharp
var flatList = false
foreach (IListBlobItem item in container.ListBlobs(null, flatList))
{
    if (item.GetType() == typeof(CloudBlockBlob))
    {
        CloudBlockBlob blob = (CloudBlockBlob)item;

        Console.WriteLine("Block blob of length {0}: {1}", blob.Properties.Length, blob.Uri);

    }
    else if (item.GetType() == typeof(CloudPageBlob))
    {
        CloudPageBlob pageBlob = (CloudPageBlob)item;

        Console.WriteLine("Page blob of length {0}: {1}", pageBlob.Properties.Length, pageBlob.Uri);

    }
    else if (item.GetType() == typeof(CloudBlobDirectory))
    {
        CloudBlobDirectory directory = (CloudBlobDirectory)item;

        Console.WriteLine("Directory: {0}", directory.Uri);
    }
}
```

## Delete a blob

```csharp
CloudBlockBlob blockBlob = container.GetBlockBlobReference("myblob.txt");
blockBlob.Delete();
```

## Append Blob

```csharp
CloudAppendBlob appendBlob = container.GetAppendBlobReference("append-blob.log");
appendBlob.CreateOrReplace();
appendBlob.AppendText("some data");

//read it as a string
appendBlob.DownloadText()
``` 


