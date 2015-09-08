Express
=======

Express is a minimal and flexible Node.js application framework providing a robust set of features to develop web and mobile applications.  
Install it terminal with : ```npm install express --save```

##Links
http://www.tutorialspoint.com/nodejs/nodejs_express_framework.htm  
http://code.tutsplus.com/tutorials/introduction-to-express--net-33367

##First steps

###Example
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

It works the following way :  
```javascript
//Regular HTTP get
app.get(some/url, do-something);
 
//Some other page
app.get(some/other/url, do-something-else);
 
//I can respond to a form post
app.post(some/url, do-more-stuff);
```

##Tools to build a simple website
###To send an html file as a response to a request :  
```javascript
app.get('/article', function(req, res) {
    res.sendfile('./views/article.html');
});
```

###Add style sheets and script
Express provides a simple way to add support for static resources like images, JavaScript libraries, and style sheets. By simply defining a static folder, any request will for a file will be checked against that particular folder before being compared to routes. You should place all your files in *myfolder* and write in you *server.js* :  

```javascript app.use(express.static('myfolder')); ```
