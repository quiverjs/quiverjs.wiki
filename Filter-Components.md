## Table of Contents

  - [Introduction](#introduction)
  - [Stream Filter](#stream-filter)
  - [Args Filter](#args-filter)
  - [Error Filter](#error-filter)
  - [Transform Filter](#transform-filter)
  - [Http Filter](#http-filter)

## Introduction

## Stream Filter

```javascript
// normalized stream handler
streamHandler(args, streamable) => Promise<streamable>
```

```javascript
// unnormalized stream handler
streamHandlerFunc(args, streamable) => Promise?<streamable>
```

```javascript
// accepts normalized handler and returns unnormalized handler
streamFilterFunc(config, streamHandler) =>
  Promise?<streamHandlerFunc>
```

```javascript
class StreamFilter extends... ExtensibleMiddleware {
  constructor(streamFilterFunc, options={})
}
```

The `StreamFilter` component is constructed from [unnormalized](Component-System#unnormalized-architecture-constructs) [stream filter function](Architecture-Overview#filter). The filter function accepts a _normalized_ stream handler, i.e. the original stream handler always return promises. The filter function MAY then return an _unnormalized_ filtered handler function either immediately or inside promises.

### Definer
```javascript
streamFilter(streamFilterFunc) => ExtensibleMiddleware
```

### Example

```javascript
import { streamFilter } from 'quiver-component'

var myFilter = streamFilter(
  (config, handler) =>
    (args, inputStreamable) =>
      handler(args, inputStreamable).then(
        resultStreamable => { ... }))
```

The example above shows a stream filter component that modifies only the result streamable of the original handler. The filter function immediately returns a filtered handler function instead of having to wrap it around promises. The filtered handler function can confidently know that the original handler function always return promises and can safely attach `.then()` to the original result.

## Args Filter

```javascript
argsHandlerFunc(args) => Promise?<args?>
```

```javascript
class ArgsFilter extends... StreamFilter {
  constructor(argsHandlerFunc, options={})
}
```

The args filter is a simplified version of stream filter that only intercepts the `args` input of the original stream handler. The `ArgsFilter` component is constructed from an unnormalized args handler function. 

The args handler function is given one `args` input. It MAY modify the `args` object or return a new object to replace the original args. Since `args` is a plain object, any modification to `args` will be visible to the original handler. If the function do not return anything, i.e. returns `undefined`, the original `args` object will be passed to the original handler. The args handler function MAY return its result either immediately or wrapped inside promises.

Args filter is different from regular stream handler function that accept and return json values. The difference is that args filter may apply side effects by modifying the `args` object directly. The filter MAY also insert non-json values such as functions and class instances. This makes it more flexible but not as scalable as regular json stream handlers.

### Filter conversion

```javascript
var argsHandlerToStreamFilter = argsHandler =>
  (config, handler) =>
    resolve((args, streamable) =>
      new Promise(resolve =>
        resolve(argsHandler(args))
      .then((newArgs=args) => 
        handler(newArgs, streamable)))
```

Converting an args handler to stream filter is relatively straight forward. The code above demonstrates how the conversion can be done. Wrapping the call to `argsHandler` inside `new Promise()` would normalize return values into promises as well as catching any thrown exceptions and converting them into rejected promises.

### Definer

```javascript
argsFilter(argsHandlerFunc) => ExtensibleMiddleware
```

### Example

```javascript
import { error } from 'quiver-error'
import { argsFilter } from 'quiver-component'

var adminOnlyFilter = argsFilter(
  args => {
    if(args.username != 'admin')
      throw error(403, 'Admin Only')
  })
```

The above example shows a simple admin-only filter that checks on `args.username`. It is assumed that `args.username` is set by the caller or injected by some outer filters.

## Args Builder Filter

```javascript
argsBuilderFunc(config) => Promise?<argsHandlerFunc>
```

```javascript
class ArgsBuilderFilter extends... StreamFilter {
  constructor(argsBuilderFunc, options={})
}
```

Similar to `ArgsFilter`, the `ArgsBuilderFilter` accepts unnormalized [builder function](Architecture-Overview#builder) that yields a args handler function. This allows args filters to be configurable with `config` while remain simple.

### Definer

```javascript
argsBuilderFilter(argsBuilderFunc) => ExtensibleMiddleware
```

## Error Filter

```javascript
errorHandlerFunc(err) => Promise?<resultStreamable?>
```

The error filter is a stream filter that intercepts and recover errors from a stream handler. Since it is a stream filter, the error handler function SHOULD return a streamable for any non-error result. The function is unnormalized and may return a recovery result either immediately or wrapped in promises. If the error handler function returns undefined in non-error result, the original error is re-thrown and the entire handler result remain to be rejected promises.

```javascript
class ErrorFilter extends... StreamFilter {
  constructor(errorHandlerFunc, options={})
}
```

The `ErrorFilter` component is constructed from an error handler function.

### Conversion Function

```javascript
var errorHandlerToStreamFilter = errorHandler =>
  (config, handler) =>
    resolve((args, streamable) =>
      handler(args, streamable)
      .catch(err => 
        resolve(errorHandler(err))
        .then(result) {
          if(!result) throw err
          return result
        }))
```

The conversion from an error handler to stream filter is fairly straight forward and the code above demonstrates how the conversion is done. `.catch()` is used to catch any rejected promise from the original handler and pass the error to the error handler. The filter then checks for non-error result if the promise is fulfilled, and throw/reject the original error if the non-error result is undefined.

### Definer

```javascript
errorFilter(errorHandlerFunc) => StreamFilter
```

### Example

```javascript
import { errorFilter } from 'quiver-component'

var errorLogger = errorFilter(
  err => console.log('an error has occured!', err))
```

Error filters are often used for logging errors returned from stream handlers. Above is a simple example error filter that simply logs any errors to console.

## TransformFilter

```javascript
class TransformFilter extends... StreamFilter {
  constructor(handlerComponent, transformMode, options={})
}
```

The transform filter component is a higher-order filter component that takes a stream handler component and convert it into stream filter component. It uses other stream handlers to transform either the input or result stream of the original handler.

Transform filters are useful because it is harder to extend filters and filter function signature is more complicated than handler function signature. Transform filter is similar to the [pipeline handler](Handler-Components#pipeline), except that it is more flexible and an be used to extend handler without modifying the original handler definition.

### Transform Modes

```javascript
transformModes :: {
  in
  out
  inout
}
```

There are 3 transform modes that can be set for transform filter. The `in` mode makes the transform filter pipe the input streamable through the transform handler before passing it to the original handler. 

The `out` mode makes the transform filter intercepts the result streamable returned by the original handler and pipe it through the transform handler. 

The `inout` mode performs the same stream transformation on both the input and result streamable.

### Definer

```javascript
transformFilter(handlerComponent, transforMode) => StreamFilter
```

### Example

```javascript
import { simpleHandler, transformFilter } from 'quiver-component'

var uppercaseHandler = simpleHandler(
  (args, body) => body.toUpperCase(),
  'text', 'text')

var uppercaseResultFilter = transformFilter(
  uppercaseHandler, 'out')
```

Above is an example trivial transform handler that converts the original handler result to uppercase. Because the transform handler is defined as a simple handler, it is much simpler to perform string conversion directly.

Defining the same filter as a stream handler otherwise would result in a lot of boilerplate code that makes it hard to understand and less-reusable:

```javascript
import { streamFilter } from 'quiver-component'
import { 
  streamableToText, textToStreamable 
} from 'quiver-stream-util'

var uppercaseResultFilter = streamFilter(
  (config, handler) =>
    (args, streamable) =>
      handler(args, streamable)
      .then(streamableToText)
      .then(result =>
        result.toUpperCase())
      .then(textToStreamable)
```

There are more practical use cases for using transform filter, such as rendering json results with html templates, or perform stream conversions such as compression or encryption.

## Http Filter

```javascript
// normalized http handler
httpHandler(requestHead, requestStreamable) => 
  Promise<[responseHead, responseStreamable]>
```

```javascript
// unnormalized http handler
httpHandlerFunc(requestHead, requestStreamable) => 
  Promise?<[responseHead, responseStreamable]>
```

```javascript
// accepts normalized handler and returns unnormalized handler
httpFilterFunc(config, httpHandler) =>
  Promise?<httpHandlerFunc>
```

```javascript
class HttpFilter extends... ExtensibleMiddleware {
  constructor(httpFilterFunc, options={})
}
```

Similar to [`StreamFilter`](#stream-filter), the `HttpFilter` component is constructed from unnormalized [http filter function](Architecture-Overview#filter). The filter function accepts a _normalized_ http handler and return an _unnormalized_ filtered handler function either immediately or as promises.

Unlike stream filter, there are currently no derivative components that simplify the construction of http filter components. The reason is that with the addition of request and response header, the possible combination of simplified http filter grows exponentially and might cause too much confusion than needed. 

Http filter also often need both the context of original request and response headers in order to make decision on the protocol-specific filter actions. With most of the application-specific logic implemented in stream handlers and stream filters, http filter is considered an advanced construct which users should be comfortable enough to write full filter code.

### Definer

```javascript
httpFilter(httpFilterFunc) => ExtensibleMiddleware
```