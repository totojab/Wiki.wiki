AngularJS
=========

AngularJS est un framework JavaScript fondé sur l'extension du HTML.

##Links
https://www.codeschool.com/courses/shaping-up-with-angular-js  
http://www.yearofmoo.com/2013/09/advanced-testing-and-debugging-in-angularjs.html  


##For a Basic App

###App.js
```javascript
// define the main application module
var myApp = angular.module("myApp", ['ngRoute']); 
```

###Router
```javascript
app.config(function($routeProvider){
     $routeProvider.when("/", {
            templateUrl: 'templates/home.html',
            controller: 'HomeController'
        })
        .when("/settings", {
            templateUrl: 'templates/settings.html',
            controller: 'SettingsController'
        })
        .otherwise({
            redirectTo: '/'
        });

});
```

