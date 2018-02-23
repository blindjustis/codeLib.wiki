# Basic Node

A node program does not exit automatically.
It blocks processing its event queue until `process.exit()` is called.

The executing directory is available as the global `__dirname` (double underscore)

## Process

there are some global objects. One unique to Node programs
is process. It is the basic interface to the running system.

It provides access to the io streams:
process.stdout
process.stdin
process.stderr

To interact asynchronously with them you can wait on an event:

```javascript
process.stdin.on('readable', function() {
    //here you can process.stdin and process.stdout.write
    var input = process.stdin.read();

    if (input !== null) {
        // echo the text
        process.stdout.write(input);
    }
});
```

If you want to handle io data as strings: `process.stdin.setEncoding('utf8');` 
and the same for other streams as required.
Otherwise they are treated as buffers.

You can terminate the current instance with `process.exit(n)` where `n` is an int return code.

Note that an Action can be queued to execute asynchronously with `process.nextTick(fn)`

This will allow the execution of fn to be deferred until all the current synchronous processing
is complete. (any previously queued items will execute first too.)

A normal pattern in these callback situations is to make the first parameter of any callback 
function an `error` object - null if there is no error. Thus errors can be propogated 
without promises. `error` objects are constructed with `new Error('an error message of some sort')`


## EventEmitter
 Event emitter is `the base class` or prototype for objects thar raise events that can be subscribed to:

 ```javascript
var eventEmitter = require('events').EventEmitter;
var counter = 0;
var em = new eventEmitter();

setInterval(function() { em.emit('timed', counter++); }, 3000);

em.on('timed', function(data) {
    console.log('timed ' + data);
});
```

Here a raw `EventEmitter` is used.

An event listener can be removed with `.removeListener( eventName, fn)` where fn is a reference tot he original
listner function that was added.

You can listen to a single event with `.once( eventName, fn)`

By default a warning will be generated if there are more than 10 listeners for an event.
use `.setMaxListners(n)` to change the default. Set `n = 0` for unlimited listeners.

### Adding an EventEmitter to a constructor

To add the event emitter functionality to an object, the simplest method is to use one of the 
methods in the utility package:

```javascript
var util = require('util');
util.inherits(Someobj, EventEmitter);
```

Note that `Someobj` is the constructor function, not an instance.

Consider the following program (note the use of es6 features e.g. `let` and `0o` for octal values):

```javascript
"use strict";
var util = require('util');
var eventEmitter = require('events').EventEmitter;
var fs = require('fs');

function InputChecker(name, file) {
    this.name = name;
    this.writeStream = fs.createWriteStream('./' + file + '.txt',
        {
            'flags': 'a',
            'encoding': 'utf8',
            'mode': 0o666
        });
};

util.inherits(InputChecker, eventEmitter);

InputChecker.prototype.check = function check(input) {
    // trim extraneous white space
    let command = input.trim().substr(0, 3);
    // process command
    // if wr, write input to file
    if (command == 'wr:') {
        this.emit('write', input.substr(3, input.length));
        // if en, end process
    } else if (command == 'en:') {
        this.emit('end');
        // just echo back to standard output
    } else {
        this.emit('echo', input);
    }
};

// testing new object and event handling
let ic = new InputChecker('Shelley', 'output');
ic.on('write', function (data) {
    this.writeStream.write(data, 'utf8');
});
ic.on('echo', function (data) {
    process.stdout.write(ic.name + ' wrote ' + data);
});
ic.on('end', function () {
    process.exit();
});

// capture input after setting encoding
process.stdin.setEncoding('utf8');
process.stdin.on('readable', function () {
    let input = process.stdin.read();
    if (input !== null)
        ic.check(input);
});
```
