# The Node REPL

The character `_` is the result of the previous expression.

basic methods:

.break
If you get lost during a multiline entry, typing .break will start you over again.
You’ll lose the multiline content, though.

.clear
Resets the context object and clears any multiline expression. This command
basically starts you over again.

.exit
Exits REPL.

.help
Displays all available REPL commands.

.save filename
Saves the current REPL session to a file.

.load filename
Loads a file into the current session (.load /path/to/file.js).

## Customisation
The REPL can be customised 

```javascript
var repl = require('repl');
repl.start( {
    prompt: 'my repl> ',
    replMode: repl.REPL_MODE_STRICT,
    ignoreUndefined: true,
});
```

Running `node customreplscript.js` will run the customised REPL

A typical use of such a script is to preload modules with require 
so that they are automatically available in the REPL

The options object passsed to `start` has other properties too:

here is an example of a REPL that listens on a TCP socket (!)

```javascript
var net = require("net"),
repl = require("repl");
connections = 0;
repl.start({
    prompt: "node via stdin> ",
    input: process.stdin,
    output: process.stdout
});

net.createServer(function (socket) {
    connections += 1;
    repl.start({
        prompt: "node via Unix socket> ",
        input: socket,
        output: socket
    }).on('exit', function() {
        socket.end();
    })
}).listen("/tmp/node-repl-sock");

net.createServer(function (socket) {
    connections += 1;
    repl.start({
    prompt: "node via TCP socket> ",
    input: socket,
    output: socket
}).on('exit', function() {
        socket.end();
    });
}).listen(5001);
```
This example can be interacted with locally as well as over the network on port 
and on a unix domain socket.

Interaction depends on the quality of the telnet server for the port.

use `nc -U /tmp/node-repl-sock` for the unix domain socket.



