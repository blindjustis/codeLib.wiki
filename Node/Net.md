# Low level Node Networking

We can create a TCP server and client just as we did with HTTP, with some differences.
When creating a TCP server, rather than passing a requestListener to the
server creation function, with its separate response and request objects, the TCP callback
function’s sole argument is an instance of a socket that can both send and
receive.

```javascript
var net = require('net');

const PORT = 8124;

var server = net.createServer(function(conn) {
    console.log('connected');

    conn.on('data', function (data) {
        console.log(data + ' from ' + conn.remoteAddress + ' ' +
        conn.remotePort);
        conn.write('Repeating: ' + data);
    });

    conn.on('close', function() {
        console.log('client closed connection');
    });

}).listen(PORT);

server.on('listening', function() {
    console.log('listening on ' + PORT);
});

server.on('error', function(err){

    if (err.code == 'EADDRINUSE') {
        console.warn('Address in use, retrying...');
        setTimeout(() => {
            server.close();
            server.listen(PORT);
        }, 1000);
    }
    else {
        console.error(err);
    }
});
```

ex. test on unix with `nc locahost 8124 test < dataFromFile.txt`

When creating the TCP socket, you can pass in an optional parameters object, consisting
of two values: pauseOnConnect and allowHalfOpen. The default value for both
is false:

```javascript
{ 
    allowHalfOpen: false,
    pauseOnConnect: false 
}
```
Setting allowHalfOpen to true instructs the socket not to send a FIN when it receives
a FIN packet from the client. Doing this keeps the socket open for writing (not reading).
To close the socket, you must use the end() function. Setting pauseOnConnect
to true allows the connection to be passed, but no data is read. To begin reading data,
call the resume() method on the socket.

Here is a matching client

```javascript
var net = require('net');

var client = new net.Socket();
client.setEncoding('utf8');
// connect to server
client.connect ('8124','localhost', function () {
    console.log('connected to server');
    client.write('Who needs a browser to communicate?');
});
// when receive data, send to server
process.stdin.on('data', function (data) {
    client.write(data);
});
// when receive data back, print to console
client.on('data',function(data) {
    console.log(data);
});
// when server closed
client.on('close',function() {
    console.log('connection is closed');
});
```

The connection between the client and server is maintained until you kill one or the
other using Ctrl-C. Whichever socket is still open receives a close event that’s printed
out to the console. The server can also serve multiple connections from multiple clients,
since all the relevant functions are asynchronous.

Instead of binding to a port with the TCP server, we can bind directly to a socket. To
demonstrate this capability, I modified the TCP server from the earlier examples, but
instead of binding to a port, the new server binds to a Unix socket, as shown in
the next example. The Unix socket is a pathname somewhere on your server. The read
and write permissions can be used to finitely control application access, which makes
the approach more advantageous than Internet sockets.

```javascript
var net = require('net');
var fs = require('fs');

const unixsocket = '/somepath/nodesocket';

var server = net.createServer(function(conn) {

    console.log('connected');
        conn.on('data', function (data) {
        conn.write('Repeating: ' + data);
    });

    conn.on('close', function() {
        console.log('client closed connection');
    });

}).listen(unixsocket);

server.on('listening', function() {
    console.log('listening on ' + unixsocket);
});

// if exit and restart server, must unlink socket (not in PROD - may be in use (!))
server.on('error',function(err) {
    if (err.code == 'EADDRINUSE') {
        fs.unlink(unixsocket, function() {
        server.listen(unixsocket);
    });
    } else {
        console.log(err);
    }
});

process.on('uncaughtException', function (err) {
    console.log(err);
});
```

Matching client

```javascript
var net = require('net');

var client = new net.Socket();
client.setEncoding('utf8');

// connect to server
client.connect ('/somepath/nodesocket', function () {
    console.log('connected to server');
    client.write('Who needs a browser to communicate?');
});
// when receive data, send to server
process.stdin.on('data', function (data) {
    client.write(data);
});
// when receive data back, print to console
client.on('data',function(data) {
    console.log(data);
});
// when server closed
client.on('close',function() {
    console.log('connection is closed');
});
```


A better solution for production

As other people have mentioned, you cannot do anything in response to SIGKILL, 
which is in general why forever (and everybody else) should not be using SIGKILL 
except in extreme circumstances. So the best you can do is clean up in another process.

I suggest you clean up on start. When you get EADDRINUSE, 
try to connect to the socket. If the socket connection succeeds, 
another server is running and so this instance should exit. 
If the connection fails then it is safe to unlink the socket file and create a new one.

```javascript
var fs = require('fs');
var net = require('net');
var server = net.createServer(function(c) { //'connection' listener
    console.log('server connected');
    c.on('end', function() {
        console.log('server disconnected');
    });
    c.write('hello\r\n');
    c.pipe(c);
});

server.on('error', function (e) {
    if (e.code == 'EADDRINUSE') {

        var clientSocket = new net.Socket();
        clientSocket.on('error', function(e) { // handle error trying to talk to server
            if (e.code == 'ECONNREFUSED') {  // No other server listening
                fs.unlinkSync('/tmp/app-monitor.sock');
                server.listen('/tmp/app-monitor.sock', function() { //'listening' listener
                    console.log('server recovered');
                });
            }
        });

        clientSocket.connect({path: '/tmp/app-monitor.sock'}, function() { 
            console.log('Server running, giving up...');
            process.exit();
        });

    }
});

server.listen('/tmp/app-monitor.sock', function() { //'listening' listener
    console.log('server bound');
});
```





