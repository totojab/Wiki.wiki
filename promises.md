Promises
========

##Links
https://strongloop.com/strongblog/promises-in-node-js-with-q-an-alternative-to-callbacks/  
https://www.youtube.com/watch?v=kMFnhKru2o0&list=PLjwdMgw5TTLUDlJyx4yIPQjoI-w-7Zs1r&index=7

Promises provide an alternative to raw callbacks when dealing with asynchronous code.

##First steps

Callbacks are the simplest mechanism we could have for asynchronous code in JavaScript. Unfortunaley, rawing them sacrifices many things we are familiar with in synchronous code.

The core component of a promise object is its ``` then ``` method. The ``` then ``` method is how we get the return value (known as the fulfillment value) or the exception thrown (known as the rejection reason) from an asynchronous operation. ``` then ``` takes two optional callbacks as arguments, which we will call ```onFulfilled ``` and ``` onRejected ```. Once promise is resolved, one and only one of them is triggered, depending on the promise resolution.

```script
var promise = doSomethingAync()
promise.then(onFulfilled, onRejected)
```

``` then ``` unwraps then promise to reveal what happened from the async operation.

##Chaining and nesting
####Chaning
The then method itself returns a promise:
```script
var promise = readFile();
var promise2 = promise.then(readAnotherFile, console.error);
```
This promise represents the return value for its onFulfilled or onRejected handlers if specified.

Since then returns a promise, it means promises can be chained to avoid callback hell: 
```script
readFile()
  .then(readAnotherFile)
  .then(doSomethingElse)
  .then(...)
``` 

####Nesting
Promises can be nested if keeping a closure alive is important : 

```script
readFile()
  .then(function (data) {
    return readAnotherFile().then(function () {
      // do something with `data`
    })
  })
```

####Error handling
Any thrown exception, implicit or explicit, from the then callbacks is also handled in promises:

``script
doThisAsync()
  .then(function (data) {
    data.foo.baz = 'bar' // throws a ReferenceError as foo is not defined
  })
  .then(null, console.error)
``` 

Here the raised ReferenceError will be caught by the next onRejected handler in the chain. This works for explicit throw as well: 
```script
doThisAsync()
  .then(function (data) {
    if (!data.baz) throw new Error('Expected baz to be there')
  })
  .then(null, console.error)
```

##Q Library

####Convert a callback to a promise
```script
var fs_readFile = Q.denodeify(fs.readFile)
var promise = fs_readFile('myfile.txt')
promise.then(console.log, console.error)
```
>Q provides a number of helper functions for adapting Node and other environments to be promise aware.

####Manually create a promise
You can manually create a promise using Q.defer
```script
function fs_readFile (file, encoding) {
  var deferred = Q.defer()
  fs.readFile(file, encoding, function (err, data) {
    if (err) deferred.reject(err) // rejects the promise with `er` as the reason
    else deferred.resolve(data) // fulfills the promise with `data` as the value
  })
  return deferred.promise // the promise is returned
}
fs_readFile('myfile.txt').then(console.log, console.error)
```

####Making APIs that support both callbacks and promises
You can also make APIs that provide both a promise and callback interface. For example, let’s turn fs.readFile into an API that supports both callbacks and promises:
```script
function fs_readFile (file, encoding, callback) {
  var deferred = Q.defer()
  fs.readFile(function (err, data) {
    if (err) deferred.reject(err) // rejects the promise with `er` as the reason
    else deferred.resolve(data) // fulfills the promise with `data` as the value
  })
  return deferred.promise.nodeify(callback) // the promise is returned
}
```
If a callback is provided, it will be called with the standard Node style (err, result) arguments when the promise is rejected or resolved.

####Doing parallel operations with promises
So far, we’ve only talked about sequential asynchronous operations. For parallel operations, Q provides the Q.all method which takes in an array of promises and returns a new promise. The new promise is fulfilled after all the operations have completed successfully. If any of the operations fail, the new promise is rejected.

```script
var allPromise = Q.all([ fs_readFile('file1.txt'), fs_readFile('file2.txt') ])
allPromise.then(console.log, console.error)
```

> A function only has one return value. When passing Q.all two promises that complete successfully, onFulfilled will >be called with only one argument (an array with both results).
>If you want to spread results out into multiple arguments, Q.spread can be used.

