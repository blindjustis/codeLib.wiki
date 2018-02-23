# Curl

make an OAUTH2 Resource password credentials grant, client creds : W2P User creds: Austin

    curl -u W2P:CardboardTubeSamuraiUnderpants -X POST -d "grant_type=password&username=Austin&password=testing" https://mvpbrowser11.devtest.cashfac.com/W2P/token
    
or send the client credentials as a header

    -H "Authorization: Basic zJQOkNhcmRib2FyZFR1YmVTYW11cmFpVW5kZXJwYW50cw=="
    
you can then call REST apis 

    curl --header "Authorization: Bearer a503faf9-45b5-4fec-8334-337284a66ea4" http://localhost:9001/rest/v1/electronics/custoers/current