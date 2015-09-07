Express
=======

Express is a minimal and flexible Node.js application framework providing a robust set of features to develop web and mobile applications.  
Install it terminal with : ```npm install express --save```

##Links
http://www.tutorialspoint.com/nodejs/nodejs_express_framework.htm  
http://code.tutsplus.com/tutorials/introduction-to-express--net-33367

###First Example
Save this as *server.js* : 
```javascript
var express = require('express');
var app = express();

app.get('/', function (req, res) {
   res.send('Hello World');
})

var server = app.listen(8081, function () {

  var host = server.address().address
  var port = server.address().port

  console.log("Example app listening at http://%s:%s", host, port)
})
```

and run it on terminal.

###Request and response
As seen in the previous example, Express application makes use of a callback function whose parameters are request and response.
* Request object represents the HTTP request. See more [here](http://www.tutorialspoint.com/nodejs/nodejs_request_object.htm).
* Response object represents the HTTP response that an Express app sends when it gets an HTTP request. See more [here](http://www.tutorialspoint.com/nodejs/nodejs_response_object.htm).

