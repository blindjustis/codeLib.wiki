# Node file handling

## Read a file
uses the class fs.ReadStream

### Synchronous

```javascript
var fs = require('fs');
var img = fs.readFileSync(file);
```

### Asynchronous

```javascript
var fs = require('fs');
fs.readFile('./some.txt','utf-8', function(data,err) {
    if (err) return console.error(err);
    console.log(data);
    //any other  code to execute on completion.
});
```

## Check a file's details
uses the class fs.Stats

```javascript
fs.stat(file, function (err, stat) {
if (err) {
    //error
} else {
    // use properties
    // e.g. stat.size;
    // stat.isFile()
    // stat.isDirectory()
}
```

the `mode` property is the permissions in unix

it can be unpicked as follows:

```javascript
var fs = require('fs');
var Mode = require('stat-mode');

fs.stat('./phoenix5a.png', function(err,stats) {
    if (err) return console.log(err);
    // get permissions
    var mode = new Mode(stats);
    console.log(mode.toString());
    console.log('Group execute ' + mode.group.execute);
    console.log('Others write ' + mode.others.write);
    console.log('Owner read ' + mode.owner.read);
})
```

a mode example (printed) might be `-rw-rw-r--`. The other values as booleans.


## write a file
uses the fs.WriteSream class

Async example:

```javascript
var fs = require('fs');

//note that this will truncate the file if it exists
fs.writeFile('./some.txt','Writing to a file', function(err) {
    if (err) return console.error(err);

    //any other code to execute on completion
});
```

## watch a file
uses the fs.FSWatcher class

However the implementation is inconsistent across platforms and is best avoided.

## to make multiple writes and reads:

```javascript
"use strict";
var fs = require('fs');

fs.open('./new.txt','a+',0x666, function(err, fd) {
    if (err) return console.error(err);

    fs.write(fd, 'First line', 'utf-8', function(err,written, str) {
        if (err) return console.error(err);

        var buf = new Buffer(written);  //get a buffer the right size
        fs.read(fd, buf, 0, written, 0, function (err, bytes, buffer) { //read into buffer at offest 0, read written bytes from file fd from position 0
            if (err) return console.error(err);

            console.log(buf.toString('utf8'));
        });
    });
});
```

## read a directory
This example reads all the files in a directory and deletes .gz files


```javascript
'use strict';
var fs = require('fs');
var path = require('path');

fs.readdir ('./',function(err, files) {
    for (let file of files) {
        console.log(file);
        if (path.extname(file) == '.gz') {
            fs.unlink('./' + file);
        }
    }
});
```

## open a file and update the contents
`'r+'` is read & modify

```javascript
var fs = require('fs');

fs.open('./working.txt', 'r+',function (err, fd) {
    if (err) return console.error(err);

    var writable = fs.createWriteStream(null, {fd: fd, start: 10, defaultEncoding: 'utf8'});
    writable.write(' inserting this text ');
});
```

## copy

```javascript
var fs = require('fs');
var readable = fs.createReadStream('./working.txt');
var writable = fs.createWriteStream('./working2.txt');
readable.pipe(writable);
```