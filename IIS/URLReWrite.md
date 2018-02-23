# URL Rewriting
The most important thing to remember in the URL rewriting rules is that the match is just the path
in the URL

so although you can test paths including the http://server:port/stuff, the bit that will be used in a real scenario is the 
stuff with no loeading / (!)

So if you have ARR installed and are using IIS as a reverse proxy and load balancer, but want to use some local websites,
the pattern should match the path on the remote server e.g. myapp/*

and the \{R:0\} for http://host/myapp/controller/action will be controller/action
so the 'Path' at the bottom will be:

http://  farm  /\{R:0\}

NOTE view in display mode - some characters are escaped.