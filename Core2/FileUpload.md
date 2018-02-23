# File Uploads in Core

wee "Web" topic for an AJAX upload client to match.

This works as a web i.e. the basic body is form url encoded, the files are 

```csharp
/// <summary>
/// Posts the specified request.
/// </summary>
/// <param name="files">The value.</param>
/// <returns></returns>
[HttpPost()]
public async Task<IActionResult> PostFile(string caption, ICollection<IFormFile> files)
{
    var config = new FileStoreConfig { UploadFolderName = "Dump" };
    var fileStore = new FileStore(config);

    Trace.WriteLine($"Caption was {caption}");

    if (files.Count > 0)
    {
        foreach (var file in files.Where(f => f.Length > 0))
        {
            var fileName = Guid.NewGuid().ToString() + ".csv";
            // source file name is file.FileName if required
            await fileStore.SaveData(file.OpenReadStream(), fileName, "Test");
        }


        return RedirectToAction(nameof(Index));
    }
    else
    {
        return this.BadRequest(ModelState);
    }
}
```

Example Filestore

```csharp
public async Task SaveData(Stream data, string blobName, params string[] path)
{
    var folderName = Path.Combine(config.UploadFolderName, Path.Combine(path));

    if (!Directory.Exists(folderName))
    {
        Directory.CreateDirectory(folderName);
    }

    using (var fileStream = new FileStream(Path.Combine(folderName, blobName), FileMode.Create))
    {
        await data.CopyToAsync(fileStream);
    }
}

public Task<Stream> FetchData(string blobName, params string[] path)
{
    var filePath = Path.Combine(config.UploadFolderName, Path.Combine(path), blobName);
    var strm = new FileStream(filePath, FileMode.Open);
    return Task.FromResult<Stream>(strm);
}
```

You can return a file without reading the whole file into memory with

```csharp
var strm = await fileStore.FetchData( result.FileRef, credentials.CompanyId.ToString());

return File(strm, "text/csv"); //this closes stream
```