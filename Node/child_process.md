# Child Processes

The module supporting the creation of child processes `child_process` using spawn is only supported on unix like systems.
On windows, either exec or spawn with the option to create a command shell is required.

e.g. `spawn('echo', ['%cd%'], {shell: true});`

There can be issues with commands that buffer their output if they are piped together.

## spawn

Spawn does not create a command shell by default. It does support parameters for other parameters to 
set the working directory, start a shell, set the environment variables etc. 

An example of spawning a child process and capturing the output streams:
(note that the process creation is asynchronous. There is a sync version `spawnSync`)

```javascript
    var spawn = require('child_process').spawn;

    var pwd = spawn('pwd');

    pwd.stdout.on('data', function (data) {
        console.log('stdout: ' + data);
    });

    pwd.stderr.on('data', function (data) {
        console.error('stderr: ' + data);
    });

    pwd.on('close', function (code) {
        console.log('child process exited with code ' + code);
    });
```

Here the output streams are fed to the console log.

Command line parameters can be passed to the spawned process with a second parameter to `spawn`,
an array of strings.

Commands can be piped together: 

```javascript
var spawn = require('child_process').spawn,
find = spawn('find',['.','-ls']),
grep = spawn('grep',['test']);

grep.stdout.setEncoding('utf8');
// pipe find output to grep input
find.stdout.pipe(grep.stdin);

//...
```

Note the requirement to set the encoding on the stream.

## exec

`exec` does start a shell, but buffers results before writing to its stream.

`exec` takes `(command, [parameters], callback)` as parameters. the callback function takes error, stdout, stderr as parameters.
the process writes to the streams if error is null.


## execFile

`execFile` does not start a shell. but otherwise behaves like `exec`

## fork

`fork` behaves like unix fork(). It spawns another node process (complete with its own javascript engine).
The forked process shares a communications channel with the original.

example:

```javascript
var child = require('child_process').fork('socket_handler.js');

// Open up the server and send sockets to child
var server = require('net').createServer();

server.on('connection', function (socket) {
    child.send('socket', socket);
    console.log('Conneted...');
});
server.listen(3000);
```

where `'child2.js'` is

```javascript
process.on('message', function (msg, socket) {
    if (msg === 'socket') {
        socket.on('data', function(data) {
            // really poor echo ... 🙂
            socket.write(data);
        });
    }
});
```




