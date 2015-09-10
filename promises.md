Promises
========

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
