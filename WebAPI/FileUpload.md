# File Uploads

## to memory
In this example the file can be processed in memory

```csharp
//check this - it is a .net core version
//it expects the field to be called files I think
namespace Cashfac.CashGrid.Api.Controllers
{
    using Cashfac.CashGrid.Services;
    using Cashfac.CashGrid.Services.Data.Uploads;
    using Microsoft.AspNetCore.Authorization;
    using Microsoft.AspNetCore.Http;
    using Microsoft.AspNetCore.Mvc;
    using Microsoft.Extensions.Logging;
    using Microsoft.Extensions.Options;
    using Cashfac.CashGrid.Services.Utility;
    using System;
    using System.Collections.Generic;
    using System.IO;
    using System.Linq;
    using System.Threading.Tasks;
    using Utility;

    /// <summary>
    /// File uploads for later import
    /// </summary>
    [Route("[controller]")]
    public class UploadsController : CompanyDataControllerBase<ICsvService, CsvUpload>
    {
        /// <summary>
        /// Posts the specified request.
        /// </summary>
        /// <param name="files">The value.</param>
        /// <returns></returns>
        [HttpPost("UploadFile")]
        public async Task<IActionResult> PostFile(ICollection<IFormFile> files)
        {
            if (files.Count > 0)
            {
                var credentials = this.securityService.GetCredentials(HttpContext.User);

                var uploads = new List<CsvUpload>();
                foreach (var file in files.Where(f => f.Length > 0))
                {
                    var fileName = Guid.NewGuid().ToString() + ".csv";
                    await fileStore.SaveData(file.OpenReadStream(), fileName, credentials.CompanyId.ToString());
                    var value = new CsvUpload() { ClientId = file.Name, FileRef = fileName };
                    var responseObject = await service.Post(credentials, value);
                    var result = ExtractResult(responseObject);
                    if (result.Item2 != null) return result.Item2;
                    uploads.Add(result.Item1);
                }


               // return a response
            }
            else
            {
                return this.BadRequest(ModelState);
            }
        }
    }
}
```

## stream to file(s)
In this example, the uploaded file(s) is/are streamed to file(s) on disk.

A form textbox called `caption` is also provided, and data returned to the client:

```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Linq;
using System.Net;
using System.Net.Http;
using System.Runtime.InteropServices.ComTypes;
using System.Threading.Tasks;
using System.Web;
using System.Web.Http;

namespace FilUp.Controllers
{
    public class FileDescription
    {
        public string Caption { get; set; }
        public string FileName { get; set; }
    }

    public class UploadController : ApiController
    {
        [Route("api/Upload/PostFormData")]
        public async Task<HttpResponseMessage> PostFormData()
        {
            // Check if the request contains multipart/form-data.
            if (!Request.Content.IsMimeMultipartContent())
            {
                throw new HttpResponseException(HttpStatusCode.UnsupportedMediaType);
            }

            string root = HttpContext.Current.Server.MapPath("~/App_Data"); //location to store streamed files
            var provider = new MultipartFormDataStreamProvider(root);

            try
            {
                // Read the form data.
                await Request.Content.ReadAsMultipartAsync(provider);

                var caption = provider.FormData["caption"];
                Trace.WriteLine($"Caption was {caption}");

                string filename = null;
                // This illustrates how to get the file names.
                MultipartFileData file =  provider.FileData.First() //can be multiple uploads
                {
                    Trace.WriteLine(file.Headers.ContentDisposition.FileName);   //original file
                    Trace.WriteLine("Server file path: " + file.LocalFileName);  //file streamed into this file
                    filename = file.LocalFileName; //only going to retu
                }

                var response = new FileDescription {Caption = caption, FileName = filename};
                return Request.CreateResponse(HttpStatusCode.OK, response);
            }
            catch (System.Exception e)
            {
                return Request.CreateErrorResponse(HttpStatusCode.InternalServerError, e);
            }
        }
    }
}

```