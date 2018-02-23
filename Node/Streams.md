# Streams in Node

Because so many objects in Node implement the stream interface, there is basic functionality
available in all streams in Node:
• You can change the encoding for the stream data with setEncoding.
• You can check whether the stream is readable, writable, or both.
• You can capture stream events, such as data received or connection closed, attaching callback functions for each.
• You can pause and resume the stream.
• You can pipe data from a readable stream to a writable stream.

Readable streams support several events, but in most of our readable stream usage,
we’re interested in three events: data, end, and error. The data event is sent when
there’s a new chunk of data ready to be utilized, and the end event is sent when all of
the data has been consumed.

A writable stream is a destination data that is being sent (written) to. Among the
events we’ll listen for is error, and also finish, when an end() method is called and
all the data has been flushed. Another possible event is drain, when an attempt to
write data returns false.

A duplex stream has elements of both the readable and writable stream. A transform
stream is a duplex stream except that—unlike duplex streams, where internal input
and output buffers exist independently from one another—a transform stream
directly connects the two, with an intermediate step transforming the data. Under the
hood, transform streams must implement a function, _transform(), that takes
incoming data, does something with it, and pushes it to the output.


all streams support pipes - here res is another (writable) stream :

```javascript
var file = fs.createReadStream(pathname);
file.on("open", function() {
    file.pipe(res);
});
```

An example of a transform stream is the `zlib` module

```javascript
var zlib = require('zlib');
var fs = require('fs');

var gzip = zlib.createGzip();
var inp = fs.createReadStream('input.txt');
var out = fs.createWriteStream('input.txt.gz');
inp.pipe(gzip).pipe(out);
```

note that the result of pipe is the output stream.
(the output stream of the gzip rtansform stream in this case.)


