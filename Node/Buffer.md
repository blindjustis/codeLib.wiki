# Node buffer class
In Node, the `Buffer` class is the primary data structure used with most I/O.
It is backed by a typed array in modern browser implementations.
It represents an array of uint 32 vaules.

Any conversion to a unit32array will copy the elements.

This data is managed outside of the normal heap, and cannot be resized once
constructed.

## Construction
```javascript
let buf = new Buffer(24);
buf.fill(0);
```
is an example declaration.
note the fill with 0 to initialise the values. The buffer is not zeroed out by
default, and will contain whatever values were in those locations(!).

```javascript
let buf = new Buffer('Hello world');
```

a buffer can also be declared and initialised with a string.

Beginning with Node v5.7.0, you can also specify an encoding for
`buf.fill()`, using the syntax: `buf.fill(string[, start[, end]][, encoding])`

In Node v6, however, the constructors have been deprecated in favor of new Buffer
methods to create new buffers: 
Buffer.from(), 
Buffer.alloc(), 
and Buffer.allocUnsafe().

With the Buffer.from() function, passing in an array returns a buffer with a copy of
the contents. However, if you pass in an ArrayBuffer, with optional byte offset and
length, the buffer shares the same memory as the ArrayBuffer. Passing in a buffer
copies the contents of the buffer, and passing in a string copies the string.
The Buffer.alloc() function creates a filled buffer of a certain size, while
Buffer.allocUnsafe(), creates a buffer of a certain size, but may contain old or sen‐
sitive data, and will then need to be filled, with buf.fill() to ensure otherwise.

## conversion

a buffer can be converted to a tring with `.toString()`
which assumes `UTF-8` you can pass an encoding e.g. `.toString('ascii')`
you can also slice the buffer with `.toString('utf8', start, end)` with start and end positions

converting to JSON use `JSON.stringify(buffer)`

```javascript
"use strict";
let buf = new Buffer('This is my pretty example');
let json = JSON.stringify(buf);
console.log(json);
```

results in 

```json
{
    "type":"Buffer",
    "data":[84,104,105,115,32,105,115,32,109,121,32,112,114,101,116,116,121,32,101,120,97,109,112,108,101]
}
```

read from JSON with `let buf = new Buffer(JSON.parse(json).data);`


# values

you read and write buffers at a specific offset: `buf.writeUInt8(0x63,10);` 
puts `0x63` at location `10` so retrieve with `buffer.readUInt8(10)`

bufferes support endianness for multibyte values:
* buffer.readUIntLE(): read value at buffer offset using little-endian format
* buffer.writeUInt16BE(): write unsigned 16-bit integer at offset using bigendian format
* buffer.readFloatLE(): read float at offset with little-endian format
* buffer.writeDoubleBE(): write 64-bit double value at offset using big-endian format

You can also read and write values like an array e.g. `buf[10]`

You can chek the size of a buffer with `.length`

If you take a sction of a buffer with `buf.slice(start last)` you get a refernce to a slice of the 
ORIGINAL buffer, i.e. it's not a copy but a reference to a slice of the original.

Copy values from one buffer to another with `source.copy(destination)` if the source is larger
then the destination, the copy will truncate

Compare with `b1.compare(b2)` returns { -1, 0, 1} for b2 before b1, equal and after (lexically)







