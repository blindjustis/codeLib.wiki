# Node http and relelated packages
Note that the `http` module implementation is based on the tcp server `Net.server`
(see other documentation)

## Start a webserver

```javascript
var http = require('http');

http.createServer(function (req, res) {
});
```

The create server function can examine the request, and generate the response.
you can chain `.listen(port)` to specify the port.

## Process a request
Here the package `url` is used to examine the  request
The code below is in the createServer handerl function.

```javascript
var name = require('url').parse(req.url, true).query.name;
res.writeHead(200, {'Content-Type': 'text/plain'});
res.end(name);
```

This trivial example just returns the querystring parameter `name`'s value.
Note that arguments can be repeated on the query string:

ex: `somedomain.com/?value1=valueone&value1=valueoneb&value2=valuetwo`
would mean that `query` had the value
 
```javascript
{
    value1: ['valueone','valueoneb'],
    value2: 'valuetwo'
}
```

The chained code can be broken out:

```javascript
var http = require('http');

var server = http.createServer();
    server.on('request', function (request, response) {
    console.log('request event');
    response.writeHead(200, {'Content-Type': 'text/plain'});
    response.end('Hello World\n');
});

server.on('connection', function() {
    console.log('connection event');
});
server.listen(8124, function() {
    console.log('listening event');
});

console.log('Server running on port 8124');
```

## Return the contents of a file

assumes `var fs = require('fs');`

code is in call back function (this example returns an image)

```javascript
fs.stat(file, function (err, stat) {
if (err) {
    console.error(err);
    res.writeHead(404, {'Content-Type': 'text/plain'});
    res.end("File not found");
} else {
    var img = fs.readFileSync(file);
    res.contentType = 'image/png';
    res.contentLength = stat.size;
    res.end(img, 'binary');
}
``` 

## response
The response paramenter to the callback function is a stream.

.writeHead  adds a header to the output
.write      writes to the body of the response
.end        writes to the body and completes the response

## request
Is of type `IncommingMessage`.

The request has several properties

.headers            headers are exposed as properties on this object
    .headers.host

.httpVersion
.method             "GET" "POST" etc.
.rawHeaders         headers are an array set up as name1,value1,name2,value2...

Note that some of the properties on `IncommingMessage` only make sense when it is used
to make a request rather than in the parameter passed to the callback: e.g. statusCode
statusMessage. (Make requests with `HTTP.ClientRequest` see below).

### POST data

Here is a simple POST handler:

```javascript
var http = require('http');
var querystring = require('querystring');

var server = http.createServer().listen(8124);

server.on('request', function(request,response) {

    if (request.method == 'POST') {
        var body = '';

        // add handlers to the stram to accumulate the body content
        // append data chunk to body
        request.on('data', function (data) {
            body += data;
        });

        // data transmitted
        request.on('end', function () {
            var post = querystring.parse(body);
                console.log(post);
                response.writeHead(200, {'Content-Type': 'text/plain'});
                response.end('Hello World\n');
            });
    }

});
console.log('server listening on 8214');
```

## Make a server side http request

Here is an example that will send data to the above example POST handler:

Note there is another `options` property that can affect performance.
Node by default manages a pool of connections. This can limit the number of
simultanious requests. This can be turned off by addint the property
`agent: false` to the options object in the example.

`querystring.stringify` is used since form encoded content has the same escaping 
as the querystring.

```javascript
var http = require('http');
var querystring = require('querystring');

var postData = querystring.stringify({
    'msg' : 'Hello World!'
});

var options = {
    hostname: 'localhost',
    port: 8124,
    method: 'POST',
    headers: {
        'Content-Type': 'application/x-www-form-urlencoded',
        'Content-Length': postData.length
    }
};

var req = http.request(options, function(res) {
    console.log('STATUS: ' + res.statusCode);
    console.log('HEADERS: ' + JSON.stringify(res.headers));
    res.setEncoding('utf8');

    // get data as chunks
    res.on('data', function (chunk) {
        console.log('BODY: ' + chunk);
    });

    // end response
    res.on('end', function() {
        console.log('No more data in response.')
    });
});

req.on('error', function(e) {
    console.log('problem with request: ' + e.message);
});

// write data to request body
req.write(postData);
req.end();
```

## Returning larger amounts of data

When (for example) returning static files, loading the entire file into
memory can be wasteful of resources.

It is possible to open a stream on the file and pipe it to the output stream:

```javascript
// in the callback - this will handle the end of the stream internally.
// create and pipe readable stream
    var file = fs.createReadStream(pathname);

    file.on("open", function() {
        res.statusCode = 200;
        file.pipe(res);
    });
```

## Mime types

To convert a file name (with extension) to the required mime type there is an external module
`mime` (install with npm):

```javascript
    var mime = require('mime');

    // content type
    var type = mime.lookup(pathname);
    console.log(type);
    res.setHeader('Content-Type', type);    
```



