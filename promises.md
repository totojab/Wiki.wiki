Promises
========

Promises provide an alternative to raw callbacks when dealing with asynchronous code.

##First steps

Callbacks are the simplest mechanism we could have for asynchronous code in JavaScript. Unfortunaley, rawing them sacrifices many things we are familiar with in synchronous code.

The core component of a promise object is its ``` then ``` method. The ``` then ``` method is how we get the return value (known as the fulfillment value) or the exception thrown (known as the rejection reason) from an asynchronous operation. ``` then ``` takes two optional callbacks as arguments, which we’ll call ```onFulfilled ``` and ``` onRejected ```