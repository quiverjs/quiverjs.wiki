## Table of Contents

  - [Introduction](#introduction)
  - [createPromise()](#createpromise)
  - [resolve()](#resolve)
  - [reject()](#reject)
  - [safePromised()](#safepromised)
  - [promisify()](#promisify)
  - [async()](#async)
  - [timeout()](#timeout)
  - [promisifyMethod()](#promisifymethod)
  - [promisifyMethods()](#promisifymethods)

## Introduction

The [`quiver-promise`](https://github.com/quiverjs/quiver-promise) library provides utility functions to create or use [promise-based](http://www.2ality.com/2014/09/es6-promises-foundations.html) functions.

## createPromise()

```javascript
createPromise(constructor) => Promise
```

Promise constructor that simply wraps around `new Promise()`.

```javascript
// Implementation
var createPromise = construct => 
  new Promise(construct)
```

## resolve()

```javasript
resolve(val) => Promise
```

Short hand for `Promise.resolve()`

## reject()

```javascript
reject(err) => Promise
```

Short hand for `Promise.reject()`

## safePromised()

```javascript
safePromised(func) => promisedFunc
```

Returns a wrapped function that always return promises. The wrapped function also catch all errors thrown in the original function and convert them into rejected promise.

```javascript
// Implementation
var safePromised = fn =>
  (...args) =>
    createPromise(resolve =>
      resolve(fn(...args)))
```
## promisify()

```javascript
promisify(callbackFunc) => promisedFunc
```

Converts a callback-based function into a promise-returning function.

```javascript
// Implementation
var promisify = fn =>
  (...args) =>
    createPromise((resolve, reject) =>
      fn(...args, (err, result) =>
        err ? reject(err) : resolve(result)))
```

## async()

```javascript
async(generatorFunc) => promisedFunc
```

Generator wrapper function that allows code to written similar to the upcoming ES7 [async-await](https://github.com/lukehoban/ecmascript-asyncawait) standard. The generator function can perform asynchronous function call by calling `yield` on returned promises. The wrapped function always return promises.

For example, the following two function implementations are equivalent:

```javascript
var asyncFunction = async(function*(foo, bar) {
  var fooResult = yield doFoo(foo)
  var barResult = yield doBar(bar)
  return compute(fooResult, barResult)
})

var promiseFunction = (foo, bar) =>
  doFoo(foo).then(fooResult =>
    doBar(bar).then(barResult =>
      compute(fooResult, barResult)))
```

## timeout()

```javascript
timeout(milliseconds) => Promise
```

```javascript
// Implementation

```

## promisifyMethod()

```javascript
promisifyMethod(object, method) => promisifiedMethod
```

```javascript
// Implementation

```
## promisifyMethods()

```javascript
promisifyMethods(object, methods) => promisifiedObject
```

```javascript
// Implementation

```