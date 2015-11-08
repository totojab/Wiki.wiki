AngularJS
=========

AngularJS est un framework JavaScript fondé sur l'extension du HTML.

##Links
[Code School](https://www.codeschool.com/courses/shaping-up-with-angular-js)   
[Testing & Debugging](http://www.yearofmoo.com/2013/09/advanced-testing-and-debugging-in-angularjs.html)  
[Transclusion](http://teropa.info/blog/2015/06/09/transclusion.html)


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

###MyController.js
```javascript
myApp.controller("MyController", function($scope) {
	$scope.message = "Hello World";
});
```
The `$scope`is the glue between the view and the controller.  

##Form validation
A form must have a name to check its properties.

Here are examples of validation directives:
* `ng-minlength`
* `ng-maxlength`
* `ng-pattern`
* `required`

In addition angular gives us built-in type for fields to ease the validation
* email
* number

###Complete example of validation:
```html
<label>Name</label>
<input type="text" placeholder="Name" name="name" 
ng-model="settings.name" ng-minlength="3" ng-maxlength="20" ng-pattern="/^[a-zA-Z]+$/" required />
<div ng-show="form.name.$dirty && form.name.$invalid">
<div ng-show="form.name.$error.required">Your name is required</div>
<div ng-show="form.name.$error.minlength">Your name must be greater than 3 characters</div>
<div ng-show="form.name.$error.maxlength">Your name cannot be greater than 20 characters</div>
```

###Event directives
####ngClick
Execute the click handler
```html
<div data-ng-click="myFunction(myparam)"></div>
```
myFunction must be defined on the scope of the controller.


###Other directives
####ngSwitch
```html
<div ng-controller="ExampleController">
  <select ng-model="selection" ng-options="item for item in items">
  </select>
  <code>selection={{selection}}</code>
  <hr/>
  <div class="animate-switch-container"
    ng-switch on="selection">
      <div class="animate-switch" ng-switch-when="settings">Settings Div</div>
      <div class="animate-switch" ng-switch-when="home">Home Span</div>
      <div class="animate-switch" ng-switch-default>default</div>
  </div>
</div>
```

####ngInit
Set up state inside the scope of a directive when that directive is invoked.
```html
<div ng-init="greeting='Hello'; person='World'">
    {{greeting}} {{person}}
</div>
```

####ngIf
It differs from `ng-show` and `ng-hide` in that it actually removes and recreates the DOM nodes, rather than just showing or hiding them via css.
```html
<div ng-if="2 + 2 === 5">
Won't see this DOM node, not even in the source code
</div>
<div ng-if="2 + 2 === 4">
Hi, I do exist
</div>
```

##Filters
It is the way to modify the data before it is render.
It can be used to do :
* Formatting
* Sorting a dataset
* Filter a dataset
```
{{expression | filter }}
```

###Built in filters

####uppercase and lowercase
```
{{event.name | uppercase}}
{{event.name | lowercase}}
```

####number
```html
{{3.1455445 | number:2 }}
{{ 34 | currency }}
```

####date
```html
{{ today | date:'medium' }}     <!-- Aug 09, 2013 12:09:02 PM -->
{{ today | date:'short' }}      <!-- 8/9/13 12:09 PM -->
{{ today | date:'fullDate' }}   <!-- Thursday, August 09, 2013 -->
{{ today | date:'longDate' }}   <!-- August 09, 2013 -->
{{ today | date:'mediumDate' }} <!-- Aug 09, 2013 -->
{{ today | date:'shortDate' }}  <!-- 8/9/13 -->
{{ today | date:'mediumTime' }} <!-- 12:09:02 PM -->
{{ today | date:'shortTime' }}  <!-- 12:09 PM -->
{{ today | date:'yyyy' }}       <!-- 2013 -->
{{ today | date:'yy' }}         <!-- 13 -->
{{ today | date:'y' }}          <!-- 2013 -->
{{ today | date:'MMMM' }}       <!-- August -->
{{ today | date:'MMM' }}        <!-- Aug -->
{{ today | date:'MM' }}         <!-- 08 -->
{{ today | date:'M' }}          <!-- 8 -->
{{ today | date:'dd' }}         <!-- 09 -->
{{ today | date:'d' }}          <!-- 9 -->
{{ today | date:'EEEE' }}       <!-- Thursday -->
{{ today | date:'EEE' }}        <!-- Thu -->
{{ today | date:'HH' }}         <!-- 00 -->
{{ today | date:'H' }}          <!-- 0 -->
{{ today | date:'hh' }}         <!-- 12 -->
{{ today | date:'h' }}          <!-- 12 -->
{{ today | date:'mm' }}         <!-- 09 -->
{{ today | date:'m' }}          <!-- 9 -->
{{ today | date:'ss' }}         <!-- 02 -->
{{ today | date:'s' }}          <!-- 2 -->
{{ today | date:'.sss' }}       <!-- .995 -->
```


###filter
use `'!'` to indicate a exclusion.

####json (used for debugging)
```html
{{ {a:3 , b : 'hi' , c : { value : 12} | json }}
```

####orderBy
```html
<li ng-repeat="session in event.session | orderBy : sortorder"></li>
```
in the controller
```javascript
$scope.sortorder ="-upVoteCount";
```

####limitTo
```html
<li ng-repeat="session in event.session | orderBy : sortorder | limitTo:2"></li>
```

###Custom filter
```javascript
module.filter("myfilter" , function() {
	return function(input, /* filter parameters */) {
		// modify input
		return modifiedOutput
	}
});
```

```html
<div>{{event.duration | myfilter}}</div>
```

##Angular Services
####$q
The promises service, see the article [Promises](https://github.com/totojab/Wiki/wiki/promises).

####$http
The http service, see the article [HTTP](https://github.com/totojab/Wiki/wiki/http).  
$http documentation : https://docs.angularjs.org/api/ng/service/$http

####$timeout
```$timeout([fn], [delay], [invokeApply], [Pass]);```

``` fn ``` : function whose execution should be delayed.

``` delay``` : Delay in milliseconds *(default : 0)*.

``` invokeApply``` : If set to false skips model dirty checking, otherwise will invoke fn within the $apply block *(default:true)*.

``` Pass ``` : additional parameters to the executed function.

**returns** : Promise that will be resolved when the timeout is reached. The value this promise will be resolved with is the return value of the fn function.

The return value of calling $timeout is a promise, which will be resolved when the delay has passed and the timeout function, if provided, is executed.   
To cancel a timeout request, call ``` $timeout.cancel(promise). ```  
If you only want a promise that will be resolved after some specified delay then you can call $timeout without the fn function.  

####$rootscope
Every application has a single root scope. All other scopes are descendant scopes of the root scope. Scopes provide separation between the model and the view, via a mechanism for watching the model for changes. They also provide an event emission/broadcast and subscription facility.

Scopes can propagate events in similar fashion to DOM events. The event can be broadcasted to the scope children or emitted to scope parents.
```
angular.module('eventExample', [])
.controller('EventController', ['$scope', function($scope) {
  $scope.count = 0;
  $scope.$on('MyEvent', function() {
    $scope.count++;
  });
}]);
```
and in your html : 
```html
<div ng-controller="EventController">
  Root scope <tt>MyEvent</tt> count: {{count}}
  <ul>
    <li ng-repeat="i in [1]" ng-controller="EventController">
      <button ng-click="$emit('MyEvent')">$emit('MyEvent')</button>
      <button ng-click="$broadcast('MyEvent')">$broadcast('MyEvent')</button>
      <br>
      Middle scope <tt>MyEvent</tt> count: {{count}}
      <ul>
        <li ng-repeat="item in [1, 2]" ng-controller="EventController">
          Leaf scope <tt>MyEvent</tt> count: {{count}}
        </li>
      </ul>
    </li>
  </ul>
</div>
```

**$Watch** method : ``` $watch(watchExpression, listener, [objectEquality]); ```    
**$digest();** : Processes all of the watchers of the current scope and its children. Because a watcher's listener can change the model, the $digest() keeps calling the watchers until no more listeners are firing. This means that it is possible to get into an infinite loop. This function will throw 'Maximum iteration limit exceeded.' if the number of iterations exceeds 10.  
**$on(name, listener);** : Listens on events of a given type.

**$emit(name, args);** : Dispatches an event name upwards through the scope hierarchy notifying the registered $rootScope.Scope listeners. The event life cycle starts at the scope on which $emit was called. All listeners listening for name event on this scope get notified. Afterwards, the event traverses upwards toward the root scope and calls all registered listeners along the way. The event will stop propagating if one of the listeners cancels it.

**$broadcast(name, args);** : Dispatches an event name downwards to all child scopes (and their children) notifying the registered $rootScope.Scope listeners. The event life cycle starts at the scope on which $broadcast was called. All listeners listening for name event on this scope get notified. Afterwards, the event propagates to all direct and indirect scopes of the current scope and calls all registered listeners along the way. The event cannot be canceled.

**ngRoute**
```js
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

