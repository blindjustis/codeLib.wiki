# Uploading files from C#

This example uses OAUTH tokens:

```csharp
 public string UploadFileWithData(string url, string filepath, IDictionary<string,string> inputs, out HttpStatusCode code, out string location, out string body)
        {
            var message = new HttpRequestMessage();
            var filecontent = new MultipartFormDataContent();

            using (var filestream = new FileStream(filepath, FileMode.Open))
            {
                var fileName = System.IO.Path.GetFileName(filepath);
                using (var sc = new StreamContent(filestream))
                {
                    foreach( var item in inputs)
                    {
                        var stringContent = new StringContent(item.Value);
                        filecontent.Add(stringContent, item.Key);
                    }

                    //note you could add multiple files...
                    filecontent.Add(sc, "files", fileName); //"file" for older versions (looks like it could be any field name...)

                    message.Method = HttpMethod.Post;
                    message.Content = filecontent;
                    message.RequestUri = new Uri(baseURL + url);

                    var tokens = GetToken();
                    var client = new HttpClient();
                    client.SetBearerToken(tokens.AccessToken);

                    var response = client.SendAsync(message);

                    var task = response.Result.Content.ReadAsStringAsync();
                    body = task.Result;

                    code = response.Result.StatusCode;
                    location = response.Result.IsSuccessStatusCode && response.Result.Headers.Any(h => h.Key == "Location") ? string.Join(",", response.Result.Headers.Single(h => h.Key == "Location").Value) : null;

                    return task.Result;
                }
            }
        }
```

The whole client

```csharp
namespace FunctionalTests.Utility
{
    using System;
    using System.Linq;
    using System.Net;
    using System.Net.Http;
    using System.Net.Http.Headers;
    using IdentityModel.Client;
    using System.IO;
    using System.Threading.Tasks;
    using Microsoft.Extensions.Configuration;
    using System.Collections.Generic;

    public class AuthData
    {
        public string AccessToken { get; set; }
        public string RefreshToken { get; set; }
        public DateTime Expires { get; set; }
    }

    public class RestClient
    {
        private IConfiguration Configuration { get; set; }

        protected readonly string baseURL;
        protected readonly string tokenURL;
        protected readonly bool alwaysRefresh;

        public readonly string goodUser;
        public readonly string badUser;

        protected readonly string goodUserPassword;

        protected readonly string goodClientUser;
        protected readonly string goodClientPassword;

        public RestClient()
        {

            var builder = new ConfigurationBuilder();
            builder.SetBasePath(Directory.GetCurrentDirectory());
            builder.AddJsonFile("appsettings.json");
            Configuration = builder.Build();


            baseURL = Configuration["TestSettings:BaseUrl"];
            tokenURL = Configuration["TestSettings:TokenUrl"];

            alwaysRefresh = Configuration.GetValue<bool>("TestSettings:AlwaysRefresh");

            goodUser = Configuration["TestSettings:UserId"]; ;
            badUser = "BadlUzer@blox.con";

            goodUserPassword = Configuration["TestSettings:UserPwd"]; ;
            goodClientUser = Configuration["TestSettings:ClientId"]; ;
            goodClientPassword = Configuration["TestSettings:ClientPwd"]; ;
        }


        private AuthData authData;

        private TokenClient GetClient()
        {
            var client = new TokenClient(
                tokenURL,
                goodClientUser,
                goodClientPassword);

            return client;
        }

        public bool Login(string name = null, string password = null)
        {
            var response = GetToken(name, password);
            if (response.AccessToken == null)
            {
                return false;
            }
            SaveToken(response);
            return true;
        }

        public string GetResult(string url)
        {
            var tokens = GetToken();
            var client = new HttpClient();
            client.SetBearerToken(tokens.AccessToken);

            var response = client.GetStringAsync(new Uri(baseURL + url)).Result;
            return response;
        }

        public string GetFullResult(string url, out HttpStatusCode code)
        {
            var tokens = GetToken();
            var client = new HttpClient();
            client.SetBearerToken(tokens.AccessToken);

            client.DefaultRequestHeaders.Accept.Add(new MediaTypeWithQualityHeaderValue("application/json"));

            var response = client.GetAsync(new Uri(baseURL + url)).Result;
            code = response.StatusCode;

            if (code == HttpStatusCode.OK)
            {
                var task = response.Content.ReadAsStringAsync();
                task.Wait();

                return task.Result;
            }
            else
            {
                return null;
            }
        }

        public string PostData(string url, string data, out HttpStatusCode code, out string location)
        {
            var tokens = GetToken();
            var client = new HttpClient();
            client.SetBearerToken(tokens.AccessToken);

            client.DefaultRequestHeaders.Accept.Add(new MediaTypeWithQualityHeaderValue("application/json"));

            var content = new StringContent(data);
            content.Headers.ContentType = new MediaTypeHeaderValue("application/json");
            var response = client.PostAsync(baseURL + url, content);

            var task = response.Result.Content.ReadAsStringAsync();
            task.Wait();

            code = response.Result.StatusCode;
            location = response.Result.IsSuccessStatusCode && response.Result.Headers.Any(h => h.Key == "Location") ? string.Join(",", response.Result.Headers.Single(h => h.Key == "Location").Value) : null;

            return task.Result;
        }



        public string PutData(string url, string data, out HttpStatusCode code, out string location)
        {
            var tokens = GetToken();
            var client = new HttpClient();
            client.SetBearerToken(tokens.AccessToken);

            client.DefaultRequestHeaders.Accept.Add(new MediaTypeWithQualityHeaderValue("application/json"));

            var content = new StringContent(data);
            content.Headers.ContentType = new MediaTypeHeaderValue("application/json");
            var response = client.PutAsync(baseURL + url, content);

            var task = response.Result.Content.ReadAsStringAsync();
            task.Wait();

            code = response.Result.StatusCode;
            location = response.Result.IsSuccessStatusCode ? response.Result.Headers.Location?.AbsolutePath : null;

            return task.Result;
        }

        public string PatchData(string url, string data, out HttpStatusCode code, out string location)
        {
            var tokens = GetToken();
            var client = new HttpClient();
            client.SetBearerToken(tokens.AccessToken);

            client.DefaultRequestHeaders.Accept.Add(new MediaTypeWithQualityHeaderValue("application/json"));

            var content = new StringContent(data);
            content.Headers.ContentType = new MediaTypeHeaderValue("application/json");
            var request = new HttpRequestMessage(new HttpMethod("PATCH"), baseURL + url) { Content = content };
            var response = client.SendAsync(request);

            var task = response.Result.Content.ReadAsStringAsync();
            task.Wait();

            code = response.Result.StatusCode;
            location = response.Result.IsSuccessStatusCode ? string.Join(",", response.Result.Headers.Single(h => h.Key == "Location").Value) : null;

            return task.Result;
        }

        public void Delete(string url, out HttpStatusCode code, out string location)
        {
            var tokens = GetToken();
            var client = new HttpClient();
            client.SetBearerToken(tokens.AccessToken);

            client.DefaultRequestHeaders.Accept.Add(new MediaTypeWithQualityHeaderValue("application/json"));

            var result = client.DeleteAsync(baseURL + url).Result;
            code = result.StatusCode;
            location = result.IsSuccessStatusCode && result.Headers.Any(h => h.Key == "Location") ? string.Join(",", result.Headers.Single(h => h.Key == "Location").Value) : null;
        }

        public string UploadFile(string url, string filepath, out HttpStatusCode code, out string location, out string body)
        {
            var message = new HttpRequestMessage();
            var content = new MultipartFormDataContent();

            using (var filestream = new FileStream(filepath, FileMode.Open))
            {
                var fileName = System.IO.Path.GetFileName(filepath);
                using (var sc = new StreamContent(filestream))
                {
                    content.Add(sc, "files", fileName); //"file" for older versions

                    message.Method = HttpMethod.Post;
                    message.Content = content;
                    message.RequestUri = new Uri(baseURL + url);

                    var tokens = GetToken();
                    var client = new HttpClient();
                    client.SetBearerToken(tokens.AccessToken);

                    var response = client.SendAsync(message);

                    var task = response.Result.Content.ReadAsStringAsync();
                    body = task.Result;

                    code = response.Result.StatusCode;
                    location = response.Result.IsSuccessStatusCode && response.Result.Headers.Any(h => h.Key == "Location") ? string.Join(",", response.Result.Headers.Single(h => h.Key == "Location").Value) : null;

                    return task.Result;
                }
            }            
        }

        public string UploadFileWithData(string url, string filepath, IDictionary<string,string> inputs, out HttpStatusCode code, out string location, out string body)
        {
            var message = new HttpRequestMessage();
            var filecontent = new MultipartFormDataContent();

            using (var filestream = new FileStream(filepath, FileMode.Open))
            {
                var fileName = System.IO.Path.GetFileName(filepath);
                using (var sc = new StreamContent(filestream))
                {
                    foreach( var item in inputs)
                    {
                        var stringContent = new StringContent(item.Value);
                        filecontent.Add(stringContent, item.Key);
                    }

                    //note you could add multiple files...
                    filecontent.Add(sc, "files", fileName); //"file" for older versions (looks like it could be any field name...)

                    message.Method = HttpMethod.Post;
                    message.Content = filecontent;
                    message.RequestUri = new Uri(baseURL + url);

                    var tokens = GetToken();
                    var client = new HttpClient();
                    client.SetBearerToken(tokens.AccessToken);

                    var response = client.SendAsync(message);

                    var task = response.Result.Content.ReadAsStringAsync();
                    body = task.Result;

                    code = response.Result.StatusCode;
                    location = response.Result.IsSuccessStatusCode && response.Result.Headers.Any(h => h.Key == "Location") ? string.Join(",", response.Result.Headers.Single(h => h.Key == "Location").Value) : null;

                    return task.Result;
                }
            }
        }

        public static Task ReadAsFileAsync(HttpContent content, string filename, bool overwrite)
        {
            string pathname = Path.GetFullPath(filename);
            if (!overwrite && File.Exists(filename))
            {
                throw new InvalidOperationException($"File {pathname} already exists.");
            }

            FileStream fileStream = null;
            try
            {
                fileStream = new FileStream(pathname, FileMode.Create, FileAccess.Write, FileShare.None);
                return content.CopyToAsync(fileStream).ContinueWith(
                    (copyTask) =>
                    {
                        fileStream.Dispose();
                    });
            }
            catch
            {
                if (fileStream != null)
                {
                    fileStream.Dispose();
                }

                throw;
            }

        }


        public void DownloadFile(string url, string filepath, out HttpStatusCode code)
        {
            var tokens = GetToken();
            var client = new HttpClient();
            client.SetBearerToken(tokens.AccessToken);

            HttpStatusCode codeTmp = HttpStatusCode.ServiceUnavailable;
            client.GetAsync(new Uri(baseURL + url)).ContinueWith(
                t =>
                {
                    HttpResponseMessage response = t.Result;
                    response.EnsureSuccessStatusCode();
                    ReadAsFileAsync(response.Content, filepath, true).Wait();
                    codeTmp = response.StatusCode;
                }).Wait();

            code = codeTmp;
        }

        private AuthData SaveToken(TokenResponse token)
        {
            var tokens = new AuthData
            {
                AccessToken = token.AccessToken,
                RefreshToken = token.RefreshToken,
                Expires = DateTime.UtcNow.AddSeconds(5 * 60)
            };
            authData = tokens;

            return tokens;
        }

        private AuthData GetToken()
        {
            if (null == authData)
            {
                throw new Exception("Not Authorized!");
            }

            if (authData.Expires < DateTime.UtcNow || alwaysRefresh)
            {
                var newToken = RefreshToken(authData.RefreshToken);
                authData = SaveToken(newToken);
            }

            return authData;
        }

        public void ShareLogin(RestClient client)
        {
            authData = client.authData;
        }

        public void ForceRefreshToken()
        {
            if (null == authData)
            {
                throw new Exception("Not Authorized!");
            }

            var newToken = RefreshToken(authData.RefreshToken);
            authData = SaveToken(newToken);
        }

        private TokenResponse GetToken(string name, string password )
        {
            return GetClient().RequestResourceOwnerPasswordAsync(name ?? goodUser, password ?? goodUserPassword).Result;
        }

        private TokenResponse RefreshToken(string refreshToken)
        {
            return GetClient().RequestRefreshTokenAsync(refreshToken).Result;
        }
    }
}

```


Sample Config

```json
{
  "TestSettings": {
    "BaseUrl": "http://localhost:5001/",
    "TokenUrl": "http://localhost:5000/connect/token",
    "UserId": "bob@contoso.com",
    "UserPwd": "xxx",
    "ClientId": "W2PTESTCLIENT",
    "ClientPwd": "yyy",
    "AlwaysRefresh": false,
    "IsSync": "true"
  }
}
```
