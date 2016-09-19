#Loopback
---------
##Links
[Loopback documentation](https://docs.strongloop.com/display/SL/Installing+StrongLoop)    
[Loopback for beginners](https://www.youtube.com/watch?v=-nJyEMKJnXs)

LoopBack is a highly-extensible, open-source Node.js framework that enables you to:
* Create dynamic end-to-end REST APIs with little or no coding.  
* Access data from major relational databases, MongoDB, SOAP and REST APIs.  
* Incorporate model relationships and access controls for complex APIs.   
* Use geolocation, file, and push services for mobile apps.  
* Easily create client apps using Android, iOS, and JavaScript SDKs.  
* Run your application on-premises or in the cloud.  


####Bash commands
```npm install -g strongloop``` : installs loopback generally.  
```slc loopback``` : scaffolds a new loopback project.  
```slc loopback:datasource ItemsDB``` : creates a new datasource.  
```slc loopback:model Item``` : creates a new model  
```slc run``` : launches your server. Then navigate to http://localhost:3000/explorer  
```npm install loopback-connector-rethinkdbdash``` : installs loopback connector named rethinkdbdash.    
```nodemon``` : launches the server and syncs at any change. 

**Debugging** :  
```npm install -g node-inspector ``` : installs node-inspector  
```node-debug -p=4000 server/server.js``` : launches the debugger for your server on port 4000  

####Models 
yourModel's relations are defined in 'relations' attribute in yourModel.json file.  
Its properties in 'properties' attribute.   
You can create remote methods in yourModel.js file.   
In datasources.json you should list your datasources and specify the connector (has to be installed via npm before being usable), and in model-config.json you should bind each model with the datasource you want.  

To listen to the event emitted when a remote method is executed, you can add in yourModel.js an afterRemote or beforeRemote method, as in the following example :   
```js
YourModel.afterRemote('theRemoteMethod', function(ctx, modelInstance, next) {
     var currentDate = new Date();
     ctx.result.someRelationnedObject.create({
         date: currentDate,
         typeOfNewEntity: 'yourModelType'
     });
     next();
});
```
 
To add a remote method : 

```bash
Address.myMethod = function(arg1, arg2, cb) {
    do something;
        cb(null, something);
};

Address.remoteMethod(
        'myMethod', {
            http: {
                path: '/MyMethod',
                verb: 'post'
            },
            returns: {
                arg: 'log',
                type: 'object'
            },
                accepts: [{
                arg: 'arg1',
                type: 'number'
            }, {
                arg: 'arg2',
                type: 'string'
            }]
        }
    );
```

####Filters
```MyModel.find({include: 'phones'})```: includes in the instantiated objects the childs 'phones'.
```{where: {'number': 1}}```: keeps only the objects with the value '1' in the attribute 'number'

####Boot

In the boot subdirectory are all the js files that are executed when the server is built.

####API Connect  
Before starting the project, run 
```$ npm install -g http://get-studio.strongloop.com/strong-studio.tgz ```  to install strong-studio.
Than when your project is scaffolded, run ```strong-studio``` and a new window will open in your browser, where you can directly create your models and connect your db.