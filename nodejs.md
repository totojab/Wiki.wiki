Node.js
=======
Node.js is a server side platform built on javascript. 

A Node.js application consists of following three important parts:

* Import required modules: We use require directive to load a Node.js module.

* Create server: A server which will listen to client's request similar to Apache HTTP Server.

* Read request and return response: server created in earlier step will read HTTP request made by client which can be a browser or console and return the response.

##Links  
https://nodejs.org/en/  
http://www.tutorialspoint.com/nodejs

##First Steps
####Import required modules
We use 'require' directive to load http module and store returned HTTP instance into http variable as follows:
```node
var http = require("http");
```
####Export a module
When you write a myfile.js file, you can chose to make public some of the code you wrote by usine module.exports  
**Example**:
```javascript
module.exports = {
  sayHelloInEnglish: function() {
    return "HELLO";
  },
       
  sayHelloInSpanish: function() {
    return "Hola";
  }
};
```
You can now import it in any other file with : ```var greetings = require('path/to/myfile.js');```

Pay attention that only the code placed in module.exports will be available publicly, and not necessarily the whole file.

####Create a server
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
Run your file in terminal with ```node your-node-file.js``` and check for the output to be *'Server running at http://127.0.0.1:8081/'*. Then open http://127.0.0.1:8081/ and check if *'Hello World'* displays.

##Terminal commands

####REPL
REPL stands for Read Eval Print Loop and represents an environment where system responds with an output in interactive mode.  
Open your terminal and type ```node``` to start.  
```.save myfile.js``` : save current Node REPL session to a file
```.load myfile.js``` : load file content in current Node REPL session
**ctrl + c twice** or **ctrl + d** gets you out of Node.js REPL.

####Node Package Manager
npm provides two main functionalities: 
* Online repositories
* Command line utility to install Node.js packages, do version management and dependency management.

To install a package locally (in the folder where Node application is present), run : ```npm install ≤module-name≥```  
To install a package globally, run : ```npm install ≤module-name≥ -g```

##Event driven programming
####Callback
A callback function is called at the completion of a given task. Node uses callbacks a lot.   
Non-blocking code is powerful because it complete tasks asynchronously : it doesn't wait for a task to be completed to keep executing the code.

####Events
Whenever an event gets fired, its listener function starts executing. To import events module and create an eventEmitter object :  
```javascript
var events = require('events');
var eventEmitter = new events.EventEmitter();
```

To bind an event and an event handler : ```eventEmitter.on('eventName', eventHandler);```

To fire an event : ```eventEmitter.emit('eventName');```

**Example**

```javascript
// Import events module
var events = require('events');
// Create an eventEmitter object
var eventEmitter = new events.EventEmitter();

// Create an event handler as follows
var connectHandler = function connected() {
   console.log('connection succesful.');
  
   // Fire the data_received event 
   eventEmitter.emit('data_received');
}

// Bind the connection event with the handler
eventEmitter.on('connection', connectHandler);
 
// Bind the data_received event with the anonymous function
eventEmitter.on('data_received', function(){
   console.log('data received succesfully.');
});

// Fire the connection event 
eventEmitter.emit('connection');

console.log("Program Ended.");
```

####Error and Data
Any async function accepts a callback as a last parameter, and this callback accepts error as a first parameter.  
**Example**

```javascript
var fs = require("fs");

fs.readFile('someText.txt', function (err, data) {
   if (err){
      console.log(err.stack);
      return;
   }
   console.log(data.toString());
});
console.log("Program Ended");
```

Here *fs.readFile()* is a async function whose purpose is to read a file. If an error occurs during read of file, then err object will contain the corresponding error else data will contain the contents of the file. readFile passes err and data to callback function after file read operation is complete, which finally prints the content.

####Event Emitter
Many objects in Node emit events. All of these objects are instances of event.EventEmitter  
When an EventEmitter instance faces any **error**, it emits an 'error' event. When new listener is **added**, 'newListener' event is fired and when a listener is **removed**, 'removeListener' event is fired.

See the [main methods](http://www.tutorialspoint.com/nodejs/nodejs_event_emitter.htm) of EventEmitter

All events are associated with an array of listeners.
remove a listener with : ```eventEmitter.removeListener('myEvent', aListener);```
add a listener with : ```eventEmitter.addListener('myEvent', aListener);```
store the number of listeners for myEvent : 
```javascript
var eventListeners = require('events').EventEmitter.listenerCount(eventEmitter,'myEvent');
```
##Farer
####File System
To import file system module : ```var fs = require('fs')```  
Each method of fs module has a sync and an async form.

To open a file :
```javascript
var fs = require("fs");

// Asynchronous - Opening File
fs.open('input.txt', 'r+', function(err, fd) {
   if (err) {
       return console.error(err);
   }
  console.log("File opened successfully!");     
});
```
**r+** is a flag, it tells the behavior of the file to be opened. This one tells that the file opens for reading and writing.

To see the stats of a file : ```fs.stat(path, callback);``` the callback takes error and stats as arguments, the stats argument stores the file's stats.

The following example writes a string in an existing file then read it.

```javascript
fs.writeFile('input.txt', 'my text to write',  function(err) {
   if (err) {
       return console.error(err);
   }
   fs.readFile('input.txt', function (err, data) {
      if (err) {
         return console.error(err);
      }
      console.log(data.toString()); //displays 'my text to write'
   });
});
```
####Streams & Buffers
A stream is an EventEmitter instance. 
Fore more : http://www.tutorialspoint.com/nodejs/nodejs_streams.htm

Node provides Buffer class which provides instances to store raw data similar to an array of integers.  
Buffer class is a global class and can be accessed in application without importing buffer module.

```var buf = new Buffer(10);``` creates an uninitiated Buffer of 10 octets.
```var buf = new Buffer([10, 20, 30, 40, 50]);``` creates a Buffer from a given array.

####Global Objects
These are functions that are available in all module without needing to be included.
**__filename** : contains main file name
**__dirname** :  represents the name of the directory that the currently executing script resides in
**setTimeout(cb,ms)** : runs callback *cb* after at least *ms* milliseconds.
**setInterval(cb,ms)** : runs callback *cb* every *ms* milliseconds.

##Web Module

####Web App architecture
![web_architecture](https://cloud.githubusercontent.com/assets/6795299/9718776/84ef3556-5587-11e5-956c-00718ec164e0.jpg)

####Creating a web server using node
http://www.tutorialspoint.com/nodejs/nodejs_web_module.htm


##REST
REST stands for Representational State Transfer. It is web standards based architecture and uses HTTP protocol.
A REST server simply provides access to resources and REST client accesses and modifies the resources using HTTP protocol. Its uses commonly JSON to represent a resource.




