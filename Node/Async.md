# The Async Module

To prevent complex nested callbacks, ( sometimes referred to as a tower of doom)
One option is to use the async module.

install with : `npm install async --save`

It provides the following methods:

waterfall
Functions are called in turn, and results of all are passed as an array to the last
callback (also called series and sequence by others).

series
Functions are called in turn and, optionally, results are passed as an array to the
last callback.

parallel
Functions are run in parallel and when completed, results are passed to the last
callback (though the result array isn’t part of the pattern in some interpretations
of the parallel pattern).

whilst
Repeatedly calls one function, invoking the last callback only if a preliminary test
returns false or an error occurs.

queue
Calls functions in parallel up to a given limit of concurrency, and new functions
are queued until one of the functions finishes.

until
Repeatedly calls one function, invoking the last callback only if a post-process
test returns false or an error occurs.

auto
Functions are called based on requirements, each function receiving the results of
previous callbacks.

iterator
Each function calls the next, with the ability to individually access the next
iterator.

apply
A continuation function with arguments already applied combined with other
control flow functions.

nextTick
Calls the callback in the next loop of an event loop—based on process.next
Tick in Node.

Example use of `waterfall` (example uses named functions to aid debugging)

```javascript
var fs = require('fs'),
async = require('async');

async.waterfall([
    function readData(callback) {
        fs.readFile('./data/data1.txt', 'utf8', function(err, data){
        callback(err,data);
    });
    },
    function modify(text, callback) {
        var adjdata=text.replace(/somecompany\.com/g,'burningbird.net');
        callback(null, adjdata);
    },
    function writeData(text, callback) {
        fs.writeFile('./data/data1.txt', text, function(err) {
        callback(err,text);
    });
    }
], function (err, result) {
    if (err) {
    console.error(err.message);
    } else {
    console.log(result);
    }
});
```