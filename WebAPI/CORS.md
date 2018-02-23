# CORS - Cross Domain Resource Sharing

There is a security restriction in browsers that all AJAX calls should be
to the same domain as the current page they are requested from.

This will trigger for services on the same server and a different ip port!

To support cross domain AJAX calls from browsers, 
the following needs to be added to a WEB api Project:

install the CORS nuget package

    Install-Package Microsoft.AspNet.WebApi.Cors

Set up the startup config
``` csharp
    public static class WebApiConfig
    {
        public static void Register(HttpConfiguration config)
        {
            // New code
            config.EnableCors();

           ... routes etc
        }
    }
``` 

Then mark the controllers that allow CORS, note that the origins pemitted urls can also be *.


``` csharp
    using System.Net.Http;
    using System.Web.Http;
    using System.Web.Http.Cors;

    [EnableCors(origins: "http://mywebclient.azurewebsites.net", headers: "*", methods: "*")]
    public class TestController : ApiController
    {
        // Controller methods not shown...
    }
```

The calling JQuery needs to indicate that it is a CORS request (note the crossDomain: true):

``` javascript
 $('#CallApi').click(function () {
                $.ajax(apiUri, {
                    beforeSend: function (xhr) {
                        xhr.setRequestHeader('Authorization', 'Bearer ' + $('#AccessToken').val());
                    },
                    dataType: 'text',
                    crossDomain: true,
                    cache: false,
                    success: function (data) {
                        console.log(data);
                        $('#output').text(data);
                    },
                    error: function (jqxhr, status, errorThrown) {
                        console.log(status);
                        console.log(errorThrown);
                        $('#output').text(errorThrown);
                    }
                });
            });
```