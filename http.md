HTTP requests and XML HTTP
==========================
C'est un protocole de communication client serveur.

##REST
REST stands for Representational State Transfer. It is web standards based architecture and uses HTTP protocol.
A REST server simply provides access to resources and REST client accesses and modifies the resources using HTTP protocol. Its uses commonly JSON to represent a resource.

####HTTP methods

* **GET** : to provide a read access to a resource
* **PUT** : to create a new resource
* **DELETE** : to remove a resource
* **POST** : to update an existing resource or create a new one

####Using *express*

Create a file *users.json*. Then create the following *server.js* :

```javascript 
var express = require('express');
var app = express();
var fs = require("fs");

app.get('/listUsers', function (req, res) {
   fs.readFile( __dirname + "/" + "users.json", 'utf8', function (err, data) {
       console.log( data );
       res.end( data );
   });
})
//When the url /listUsers is typed, reads file users.json

var server = app.listen(8081, function () {

  var host = server.address().address
  var port = server.address().port

  console.log("Example app listening at http://%s:%s", host, port)

})
```




