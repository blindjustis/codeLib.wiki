# The Util Module

provides an `inspect` method that will convert an object to a javascript object as a string:

```javascript
var fs = require('fs');
var util = require('util');

fs.stat('./phoenix5a.png', function(err,stats) {
    if (err) return console.log(err);
    console.log(util.inspect(stats));
});
```

Will result in (if the file exists, on unix)

```javascript
{ dev: 2048,
mode: 33204, 
nlink: 1,
uid: 1000,
gid: 1000,
rdev: 0,
blksize: 4096,
ino: 1419012,
size: 219840,
blocks: 432,
atime: Thu Oct 22 2015 19:46:41 GMT+0000 (UTC),
mtime: Thu Oct 22 2015 19:46:41 GMT+0000 (UTC),
ctime: Mon Oct 26 2015 13:38:03 GMT+0000 (UTC),
birthtime: Mon Oct 26 2015 13:38:03 GMT+0000 (UTC) }
```
