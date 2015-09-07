Node.js
=======
Node.js is a server side platform built on javascript. 

A Node.js application consists of following three important parts:

* Import required modules: We use require directive to load a Node.js module.

* Create server: A server which will listen to client's request similar to Apache HTTP Server.

* Read request and return response: server created in earlier step will read HTTP request made by client which can be a browser or console and return the response.

####Import required modules
We use 'require' directive to load http module and store returned HTTP instance into http variable as follows:
```node
var http = require("http");
```
####Create Server
```javascript
http.createServer(function (request, response) {

   // Send the HTTP header 
   // HTTP Status: 200 : OK
   // Content Type: text/plain
   response.writeHead(200, {'Content-Type': 'text/plain'});
   
   // Send the response body as "Hello World"
   response.end('Hello World\n');
}).listen(8081);

// Console will print the message
console.log('Server running at http://127.0.0.1:8081/');
```

####Testing request & response
Run your file in terminal with ```node your-node-file.js``` and check for the output to be <blockquote> 'Server running at http://127.0.0.1:8081/' </blockquote>. Then open http://127.0.0.1:8081/ and check if <blockquote>'Hello World'</blockquote> displays.