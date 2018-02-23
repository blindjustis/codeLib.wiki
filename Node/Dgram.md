# Dgram is the node module for udp.

## Server

```javascript
var dgram = require('dgram');

var server = dgram.createSocket("udp4");

server.on ("message", function(msg, rinfo) {
    console.log("Message: " + msg + " from " + rinfo.address + ":" + rinfo.port);
});

server.bind(8124);
```

## Client

```javascript
var dgram = require('dgram');

var client = dgram.createSocket("udp4");

process.stdin.on('data', function (data) {
    console.log(data.toString('utf8'));
    client.send(data, 0, data.length, 8124, "servername",
        function (err, bytes) {
        if (err)
            console.error('error: ' + err);
        else
            console.log('successful');
        });
});
```