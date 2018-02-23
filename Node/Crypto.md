# Node crypto package

## passwords
The node crypto package is a wrapper around openSSL functionality.

to hash a password `var hashpassword = crypto.createHash('sha1').update(password).digest('hex');`

`hex` => hexadecimal, the default is binary and `base64` is also an option.

For production use the original password should have a salt added, and use a longer hash.

```javascript
var salt = Math.round((Date.now() * Math.random())) + '';
var hashpassword = crypto.createHash('sha512').update(salt + password, 'utf8').digest('hex');
```

`'md5'` is also available as a hash. it is considered les secure but faster than the sha256/sha512 variants

## hash a file

```javascript
var crypto = require('crypto');
var fs = require('fs');

var hash = crypto.createHash('sha256');
hash.setEncoding('hex');

var input = fs.createReadStream('main.txt');
var output = fs.createWriteStream('mainhash.txt');
input.pipe(hash).pipe(output);
```
