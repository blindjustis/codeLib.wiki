# Oath Login
Send a POST to the endpoint for OAUTH tokens

Headers

    Authorization: Basic VzJQOkNhcmRib2FyZFR1YmVTYW11cmFpVW5kZXJwYW50cw==
    Content-Type: application/x-www-form-urlencoded

Body

    grant_type=password&username=bob&password=FishDogRunsQuietlyOnIce

The response will be like:

``` json
    {
        "access_token":"value",
        "token_type":"bearer",
        "expires_in":863999,
        "refresh_token":"value"
    }
```

The value for access_token is the login token.

To call an api add the header

    Authorization: Bearer value

where value is the access_token value

Typically add 

    Accept: application/json
    Content-Type: application/json

forn normal REST Json services