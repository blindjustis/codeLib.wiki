# Node and SSL

the internal module `https` provides classes to build an ssl server.

```javascript
var fs = require("fs"),
https = require("https");

var privateKey = fs.readFileSync('site.key').toString();
var certificate = fs.readFileSync('final.crt').toString();
var options = {
    key: privateKey,
    cert: certificate
};

https.createServer(options, function(req,res) {
    res.writeHead(200);
    res.end("Hello Secure World\n");
}).listen(443);
```

See the OpenSsl document in these notes on creating an X509 certificate => `site.key`, `final.crt`

Note that this server needs to run as `root` as it is bound to port `443` (< 1024)

