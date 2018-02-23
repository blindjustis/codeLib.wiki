# Configure a client for IdentityServer

## Client for password owner resource grant

Install the Nuget package `IdentityModel`

This is an example client call. Note that the discovery endpoint is used
Note that the request is for the scopes `api1` **and** `offline_access`
The latter is a request for a refresh token:

```csharp
    var disco = DiscoveryClient.GetAsync("http://localhost:5000").Result;

    var tokenClient = new TokenClient(disco.TokenEndpoint, "ro.client", "secret");
    var tokenResponse = tokenClient.RequestResourceOwnerPasswordAsync("bob@contoso.com", "password", "api1 offline_access").Result;   //password owner grant

    if (tokenResponse.IsError)
    {
        Console.WriteLine(tokenResponse.Error);
        return;
    }

    Console.WriteLine(tokenResponse.Json);

    var client = new HttpClient();
    client.SetBearerToken(tokenResponse.AccessToken);

    // this is a resource with scope == "api1"
    var response = client.GetAsync("http://localhost:5001/identity").Result;

    if (!response.IsSuccessStatusCode)
    {
        Console.WriteLine(response.StatusCode);
        return;
    }

    var content = response.Content.ReadAsStringAsync().Result;
    // in the sample api it lists the asserted claims in the token
    Console.WriteLine(JArray.Parse(content));
```