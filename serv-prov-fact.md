Service - Provider - Factory
============================
In AngularJS, services, providers and factories allow you to create isolated javascript objects.   
Each service/factory/provider allows you to have a group of functionalities isolated from the rest of your code.   
Thanks to Dependency injection, you can then access to this code elsewhere.

##The Provider
His role is to create an object that will be usable elsewhere in your app.  
**Syntax** : ``` module.provider( 'providerName', function ); ``` 
**Result** : When declaring providerName as an injectable argument you will be provided with ``` ProviderFunction().$get() ``` . The constructor function is instantiated before the ``` $get ``` method is called - ProviderFunction is the function reference passed to module.provider.  
Providers have the advantage that they can be configured during the module configuration phase.


```javascript
monApp.provider("profile", function(){
 
    // Cette fonction doit avoir une méthode nommé "$get" attachée à son "this"
    this.$get = function() {
 
        // Et la méthode "$get" doit retourner l'objet qu'on veut créer.
        return {
            "name": "Anonymous",
            "Id": null,
            "login": function(){
                // faire un truc pour se connecter
            },
            "logout": function(){
                // faire un truc pour se déconnecter
            }
        }
    }
});
```

In your controller : 

```javascript
myApp.controller('UnControlleurCommeUnAutre', function($scope, profile) {
    $scope.profile = profile;
});
```

Angular automatically attaches the name 'playlistProvider' to the provider which created your provider 'playlist'.

##The Factory

**Syntax**: ``` Syntax: module.factory( 'factoryName', function ); ```   
**Result**: When declaring factoryName as an injectable argument you will be provided with the value that is returned by invoking the function reference passed to module.factory

```javascript

monApp.factory('profile', function() {
    return {
        "name": "Anonymous",
        "Id": null,
        "login": function(){
            // faire un truc pour se connecter
        },
        "logout": function(){
            // faire un truc pour se déconnecter
        }
    }
});
```

You can also configure your object : 

```javascript
monApp.factory("playlist", function(profile){
 
    // je vais modifier l'objet avant de le retourner
    var playlist = {
        "name": "Playlist de " + profile.name
        "videos": [],
        "currentVideo": 1,
        "next": function(){
            // passer à la vidéo suivante
        },
        "previous": function(){
            // passer à la vidéo précédente
        }
    };
 
    // I check that the playlist is never empty
    if (playlist.videos.length === 0){
        playlist.videos = [
            {"title": "video 1", "url": "http://..."},
            {"title": "video 2", "url": "http://..."}
        ]
    }
    //now return your object
    return playlist;
});
```


##The Service

**Syntax**: ``` module.service( 'serviceName', function ); ```  
**Result**: When declaring serviceName as an injectable argument you will be provided with an instance of the function. In other words ``` new FunctionYouPassedToService() ``` .

```javascript
monApp.service('profile', function() {
    this.name = "Anonymous";
    this.id = null;
    this.login = function(){
        // faire un truc pour se connecter
    }
    this.logout = function(){
        // faire un truc pour se déconnecter
    }
});
```

Your provider can use a service (*'profile'* in the following example): 
```javascript
monApp.provider("playlist", function(){
 
    //j'injecte le service profile
    this.$get = function(profile) {
 
        return {
            // Je peux alors accéder aux attributs de l'objet.
            "name": "Playlist de " + profile.name
            "videos": [],
            "currentVideo": 1,
            "next": function(){
                // passer à la vidéo suivante
            },
            "previous": function(){
                // passer à la vidéo précédente
            }
        }
    }
});

```

Or with a factory : 
```javascript
monApp.factory("playlist", function(profile){
    return {
        "name": "Playlist de " + profile.name
        "videos": [],
        "currentVideo": 1,
        "next": function(){
            // passer à la vid suivante
        },
        "previous": function(){
            // passer à la vid précédente
        }
    }
});
```
