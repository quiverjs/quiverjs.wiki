## Table of Contents

  - [Stream Channel](#stream-channel)
  - [Streamable](#streamable)
  - [Handler](#handler)
    - [Stream Handler](#stream-handler)
    - [HTTP Handler](#http-handler)
    - [Handleable](#handleable)
  - [Builder](#builder)
  - [Filter](#filter)
  - [Middleware](#middleware)

## Stream Channel

Quiver has its own streams that are different from standard [Node streams](http://nodejs.org/api/stream.html). Rather than comparing with conventional concept of streams, Quiver streams are much more similar to the channel concept in [Communicating Sequential Processes](http://www.wikiwand.com/en/Communicating_sequential_processes) (CSP) and [Go](https://golang.org/doc/effective_go.html#channels).

The main reason Quiver made its own streams is because Node streams are too complex and error-prone. Node streams encourage subclassing abstract stream classes to implement mechanisms for reading from a source or writing to a sink. It is also cumbersome to transform a stream by subclassing the `TransformStream` class.

By contrast, Quiver streams are actually channels that are non-subclass-able. For example, to "implement" a "concrete" read stream, one may simply create a read/write stream channel pair, write to the write stream from any underlying source, then return the read stream end for the caller to consume.

It is technically more correct to refer to Quiver streams as channels, and they may be used like a general purpose CSP channel. But we will refer to them as streams since they were built specifically to be used for streaming.

### Constructor

```javascript
createChannel() => { readStream, writeStream }
```

A channel constructor is a function that returns a fresh `readStream`/`writeStream` pair that are interconnected from inside. Anything that is written to the `writeStream` will be readable from the `readStream`. The connection between the read stream and the write stream is hidden and inaccessible. Usually a stream constructor would create a channel pair internally and return one of the end point while reading/writing to the other end point.

### Ownership

Stream channels is strictly designed to be single ownership for each of the end point. It is a programming error for multiple readers to attempt to read a single `readStream`, or for multiple writers to write to a `writeStream`. Users who wish to expose a `readStream` to multiple readers may use the [Stream Utilities](quiver-stream-util) library to split a `readStream` into multiple instances.

### Read Stream

```javascript
readStream.read() => Promise<{closed, data}>

readStream.closeRead(err)
```

A read stream is a plain object with two compulsory methods. Calling `read()` will return a promise containing the read result. The read result is an object with either the `closed` or `data` key defined. 

If the `closed` value is truthy, it means the reader has finished reading all data from the read stream. Otherwise the reader can get the read result from `data`. Both `closed` and `data` MUST NOT be set at the same time. i.e. If `closed` is truthy, then `data` MUST be either undefined or null. The reader MAY NOT need to call the `closeRead()` method after the `closed` signal, since the stream channel is already closed in both ends.

The `read()` method MUST NOT be called again until the promise returned by previous `read()` call has been resolved. Any such call is considered an error and is potentially caused by sharing the read stream with multiple readers.

If the reader do not wish to further consume the read stream, they SHOULD call the `closeRead()` method to signal the writer at the other end to stop writing. `closeRead()` MAY be called while the promise returned from `read()` is not yet resolved. However any promise returned from `read()` before `closeRead()` is called MAY still be resolved with a data result at later time.

Calls to `read()` after `closeRead()` is allowed, but they are expected to always return with either `closed` result truthy or have the promise rejected due to close errors.

### Write Stream

```javascript
writeStream.prepareWrite() => Promise<{closed}>

writeStream.write(data)

writeStream.closeWrite(err)
```

A write stream is a plain object with three compulsory methods. The writer MAY call the `write()` method at any time and the data will be buffered in the stream channel before sending to the reader. The `data` argument MAY contain any truthy value, and falsy values such as null or underfined are NOT allowed.

Write stream also support optional back pressure with the `prepareWrite()` method. Calling it would allow the writer to wait until the reader is ready to receive data. `prepareWrite()` returns a promise that resolved when the reader is ready. The promise result is a plain object with a `closed` key that contain truthy value if the reader has closed the underlying channel. 

The writer SHOULD stop writing to the write stream after receiving the `closed` signal. However any further write to the write stream is allowed but will be silently discarded. The writer MAY NOT need to call the `closeWrite()` method after the `closed` signal, since the stream channel is already closed in both ends. `prepareWrite()` MUST NOT be called again until the promise returned by previous `prepareWrite()` call has been resolved.

At the end of writing, the writer SHOULD call the `closeWrite()` method to signal the end of the stream. If an error `err` value is provided, it indicates that there may be problems getting the data from underlying source for the writer to write to the stream. In such case the reader at the other end will get a rejected promise from `readStream.read()` with the provided error value.

Subsequent calls to `write()` is allowed after the write stream is closed. However the data provided will be silently discarded and not delivered to the reader. Calls to `prepareWrite()` after stream is closed will return either result with `closed` value set or with the promise rejected with given closed error.

### Buffer Data

The stream channel itself does not restrict on the type of data allowed to be transferred. However it is common practice to restrict the data type to either string or [Buffer](http://nodejs.org/api/buffer.html). Readers that intend to process raw byte content of a stream SHOULD use the `Buffer.isBuffer()` method to check whether a data is already a Buffer object, and use the Buffer constructor `new Buffer(data)` to wrap around non-Buffer data.
 
## Streamable

Read streams are great for transferring data between different read/write sources. However they do not serve well as general function arguments due to several reasons. Because Quiver streams are single ownership, it is not clear that by the time a function receive a read stream, whether the same read stream has been claimed ownership by others.

In most cases, functions that accept read streams usually intend to parse the entire stream content into some other representation, such as JSON, before doing the actual processing. In such cases the function become non-optimizable if the caller happen to already have the same object representation of the stream content.

```javascript
streamable.toStream() => Promise<readStream>

// Optional
streamable.toText() => Promise<string>
streamable.toJson() => Promise<json>
...
```

Streamable is a solution to these two problems by acting as a simple wrapper around read streams. A streamable represents an abstract object with an underlying read stream. By calling the `toStream()` method, the streamable expose the underlying read stream for the caller to consume.

Streamable also has a concept of reusability. If a streamable is reusable, `toStream()` MAY be called multiple times with each call returning a separate `readStream` object having the same underlying stream content. However if a streamable is non-reusable, `toStream()` may be called only once and subsequent calls to `toStream()` would result in rejected promise. This effectively provides a simple way to enforce the single ownership requirement of read streams.

The full [streamable specification](streamable) is available at a separate [wiki page](streamable).

## Handler

```javascript
nodeHandler(request, response)
```

Quiver has different approach for handler APIs from [Node](http://nodejs.org/api/http.html#http_event_request) and [Express](http://expressjs.com/4x/api.html#middleware.api). The typical way of defining a handler is to create a function that accepts a `request` object and a `response` object, in addition to other parameters such as `next` in Express. There are several problems with this approach that makes it hard to reuse handler functions:

  - Handler functions have to return results by writing directly to the `response` object. If user want to extend the handler by altering the results, they have to resort to ugly hacking on the response methods to intercept the write actions.
  - The handler has to consider the full HTTP protocol and various ways of dealing with HTTP requests and responses. In most cases application logic is separated from HTTP logic, but the two logic are forced to be mixed in a HTTP handler implementation.
  - Middleware has no place to store intermediary results to forward to the main handler. As a workaround intermediary results are often stored in the `request` object itself. This makes it hard to understand the `request` object or make a copy of it.
  - It is hard to consume a handler function other than HTTP request coming from network. The `request` and `response` object are too complicated to create from scratch, and it is hard to interpret the results written into a `response` object.
  - The semantics of `request` and `response` ownership is not clear. It is too easy to have multiple users to attempt to read from a request or write to a response.
  - The handler cannot accept or return object representation other than streams. So simple representation such as string and json has to parsed over and over again if the handler is consumed internally.

Quiver solves the problem by defining two types of handlers: stream handler and http handler. The stream handler is suited for majority of application code that do not contain HTTP-related logic. The HTTP handler is used to handle full HTTP request only when necessary. Helper functions are provided to trivially convert a stream handler to http handler, so stream handlers can handle HTTP requests without being concerned of the protocol-specific details.

Quiver handlers are all first class constructs, in the sense that they can be consumed internally just like regular functions. It is common practice for one handler to call another handler internally. In this sense Quiver handlers are more like regular functions with standard signatures, so that they can easily be interoperable with other tools in Quiver.

### Stream Handler

```javascript
streamHandler(args, inputStreamable) => 
  Promise<resultStreamable>
```

A stream handler closely mimics the design of Unix processes. Similar to STDIN, stream handler accepts a input streamable as the standard stream input. Similar to STDOUT, stream handler returns a promise containing a result streamable for caller to read the standard output stream results. 

Similar to command line arguments, stream handler also accepts an `args` plain object as first argument. The main difference is args may contain any JavaScript object in its key-value entries. It is a common practice for middlewares to preprocess some part of incoming requests and set the intermediary results in `args`.

Having stream handler return a streamable (containing read stream) rather than writing results straight to a write stream has several advantages. This makes it trivial for middleware intermediaries to intercept the result stream, do some transformation, and return a different result stream in the final result.

Returning streamable also allows stream handler to have implicit error signaling mechanism through the returned promise. Any error handling the incoming request will result in a rejected promise, which can easily propagate through the promise rejection mechanism. This provides clean separation of errors result from handling incoming requests rather from errors in transferring bytes through streams. For example, the stream handler may return a permission denied error straight as rejected promise, rather than obscuring it as an error when reading the result stream.

By having stream handler accept and return streamables, the stream handler can be used for both processing network requests as well as internal consumption. For example an API handler that return JSON results may return a streamable containing `toJson()` method. With that internal consumer of the handler may convert the streamable directly to JSON without having to go through the penalty of parsing JSON from the raw stream.

### HTTP Handler

```javascript
httpHandler(requestHead, requestStreamable) => 
  Promise<[responseHead, responseStreamable]>
```

Http Handler is designed to handle full HTTP requests. Unlike conventional node handlers, Quiver http handler separates the request and response heads from the request and response bodies. The main reason is to separate the logic of handling bodies from the logic of handling headers. 

Rather than writing to a response writer, the http handler also returns the response as a promise containing a two-member array. This allows HTTP middlewares to easily intercept the response results and perform transformations.

Very often HTTP middlewares would want to intercept the body of a request or response and perform stream transformation based on the headers information. For example a compression middleware may want to compress the result stream and set the Content-Encoding header. With Quiver the middleware may simply create a new stream to replace the body streamable while keeping the response/request head.

As http handler returns promises, it can has a fail fast mode of returning simple error rather than set the error as a full HTTP 5XX response. It is a common practice for http handlers to return generic errors which are then intercepted by HTTP middlewares to format the errors as full HTTP responses.

### Handleable

Handlers in Quiver are just plain functions. Currently there are two types of Quiver handlers, but there may be more handler types defined in the future. To make it easy to identify which handler type is behind a handler function, handlers are often wrapped around a plain object called _handleable_

```javascript
var handleable = {
  // optional
  streamHandler,
  httpHandler,
  ...
}
```

Handleable is a plain object with specific fields containing the actual handler functions. For example, a stream handler would be wrapped into a handleable with a `streamHandler` field pointing to the handler function.

Handleable may contain multiple handler types simultaneously. For example, a handleable may have both the `streamHandler` and `httpHandler` fields defined. That would indicate that the handleable knows how to handle both stream and http requests in similar ways.

Similar to streamable, handleable also provides a simple way to extend features around a handler. For example, a handleable may contain a `urlBuilder()` function that returns a URL that represents a way to access the given handler remotely.

### Handler Terminology

To simplify terminology, the term "handler" is used to refer to any kind of Quiver handlers in general. In further sections there are higher order constructs that built on top of handlers. For each handler type there is a corresponding higher order construct of the specific handler type. Higher order constructs are then generalized by building on top of handleables so that they can act on any handler type.

## Builder

Handler provides a universal interface to handle incoming requests. However before a handler can be defined there are often many configuration dependencies that need to be resolved. For example, a handler may require database access, which in turn require database credentials to connect to a database server.

There is currently no standard solution to manage configuration dependencies. Often configurations are exposed pseudo-globally, and handlers are created synchronously through some custom constructor functions.

```javascript
builder(config) => Promise<handler>
```

Quiver specifically tackle the dependency management problem by introducing a universal _builder_ construct. The builder is a function that takes in a `config` plain object, and return a promise that contain the constructed handler.

There are few crucial design decisions around the builder construct. First the constructor arguments are consolidated into one single `config` object. This makes it easy to manage builders as a general function without knowing the specific construction parameters. 

The builder also returns promises instead of returning the result synchronously. This allows builder to perform asynchronous operations during the construction, such as connecting to the database server, and resolve the promise only after all operations succeeded. With that any asynchronous errors can be captured as promise rejection, instead of starting a server with broken dependencies.

### Closure Construction

It is common to instantiate handlers in Quiver by capturing config variables through function [closures](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Closures). Closures is a neat way of keeping the config variables private and allow the handler function maintain the dependencies without explicitly storing it in special locations like `this`.

```javascript
var greetBuilder = config => {
  var greet = config.greet || 'Hello'

  return (args, streamable) => { ... }
}
```

Above is an example of a greet handler that can be configured with custom greet words. The greet config is assigned the greet variable, and the builder then return the handler function that capture the greet variable.

### Handleable Builder

Because handlers often have external dependencies, it is common to wrap all handlers as builder functions so that they can all be managed in the same way. 

As there are multiple types of handlers, there is also the problem of identifying which handler type a builder function corresponds to. To solve that all builders and handlers are converted into _handleable builders_ so that there is a unified way to manage all different constructs.

## Filter

There are many middleware architectures around that provide ways to extend functionality of a handler. Quiver also has two constructs made for handler extensions - filter and middleware. Filter is a subtype of middleware and middleware is the general construct for handler extensions. But filter has a simpler function signature and is often used for simpler kind of extensions.

```javascript
filter(config, handler) => Promise<handler>
```

The filter function accepts two arguments, a `config` plain object and a handler function, and return a promise containing a new handler function that wraps around the original handler.

With the wrapping, the filter has full control over the input and output of the original handler. The filter design also makes it easy to intercept both the input and output while keeping states around.

Because handler is just a function closure, it is effectively a black box and a filter has no access to the internal states of the handler. This enforce the encapsulation of the handler and force extension to be done through composition instead of traditional inheritance with shared states.

Other than the original handler, the filter also accepts a config object, which also allow it to have complex configuration dependencies. Returning promises also allow the filter to perform asynchronous operations before extending a handler, or return errors as rejected promises.

The encapsulation of filter also allow the extended handler to be handled as a single object. The filter also gets the guarantee that the original handler it extends remain the same for every incoming request. By contrast in some other middleware designs the downstreams are dynamically provided together with request arguments. This makes it hard to reason about the middleware chains as they might be changed in runtime.

Filters are designed to be even allowed to return a completely different handler from the original handler. It is also possible for filters to issue internal requests to the original handler before deciding how to extend the handler.


### Filter Closure

```javascript
var uppercaseResultFilter = (config, handler) =>
  (args, inputStreamable) =>
    handler(args, inputStreamable)
    .then(resultStreamable => { ... })
```

Similar to builder, filters extend handlers by creating new handler function closure that capture the original handler variable. The example above is a filter that converts the original handler result to uppercase.

The implementation might look tedious in trivial cases, but it can be very powerful when trying to implement more advanced filters. There are also [helper components](component-types) that allow users to easily define simpler kind of filter constructs. 

## Middleware

Filters can easily extend the functionality of a handler, but it can't access the internal states of the handler nor how the handler is constructed. There are cases where a handler builder need some form of dependency injection to obtain external services from `config`. Some handler extensions may also want to alter how the handler is constructed in addition to extending the constructed handler.

```javascript
middleware(config, builder) => Promise<handler>
```

Middleware is the supertype cousin of filter that extends on a _builder_ instead of a constructed handler. With that a middleware can intercept the config and modify it before passing to the original builder. In addition the middleware can also intercept the handler result returned by the builder and return an extended handler.

There is rarely cases where middlewares would intercept both config and builder results. More often middlewares are used to modify the config before passing it to the builder, while handler extensions are usually done using filters.

### Depdency Injection

With dependency injection, middlewares can often significantly simplify boilerplate handler construction code. In other words most heavyweight configurations are usually done in middleware, while a builder function simply captured ready-to-use config variables and return handler function closure.

```javascript
var databaseMiddleware = (config, builder) =>
  createDatabase(config.dbUsername, config.dbPassword)
  .then(db => {
    config.db = db
    return builder(config)
  })
```

The above example shows a simple database middleware that extracts out the boilerplate of instantiating database object. It allows the input config to simply specify database credentials. The actual instantiation of the database is then done in the middleware which then injected into `config.db` by the time the builder receives the config.

### Filter-Middleware Conversion

```javascript
var filterToMiddleware = filter =>
  (config, builder) =>
    builder(config).then(handler =>
      filter(config, handler))
```

It is trivial to convert a filter into a middleware. A filter is basically just a middleware that does not modify the input config and instead only extends on the result handler.

### Builder-Middleware Combination

```javascript
var combineBuilderMiddleware = (builder, middleware) =>
  config =>
    middleware(config, builder)
```

Given a builder and a middleware, it is trivial to combine the two into a new builder. An important consequence is that by converting all constructs into builders and middlewares, it become trivial to encapsulate very complex constructs arrangements into just a single builder.

### Handleable Middleware

Same as builders, there is a need to distinguish the handler types of a middleware. Quiver generalize all middleware types into handleable middleware so that they can be handled the same way.

One consequent of this is that it is possible to combine middlewares and builders of different handler types. The handler type incompatibility can only be detected at configuration time. For instance a stream filter would be converted into a handleable middleware that retrieves the `streamHandler` field of the result handleable. If the handleable turns out to be a http handler, the filtering would fail and the middleware would return an error instead.

Note that any handleable middleware can theoretically convert the result handler from one type to another. Therefore it is not possible determine if the handler types are compatible when combining a handleable builder with handleable middleware. Nevertheless, this dynamic nature of handleable can prove to be useful in certain cases and make the trade off worthwhile.

## Conclusion

Builder and middleware are the two most powerful constructs in Quiver. Together with the Quiver [component system](component-system), this allows applications to be written as interconnected handler or middleware components. These components can be connected declaratively, all without having to know the configuration dependencies beforehand. All Quiver components can then be "magically" encapsulated into one handleable builder function.