Architecture Overview
=====================

## Stream Channel

Quiver has its own streams that are different from standard [Node streams](http://nodejs.org/api/stream.html). Rather than comparing with conventional concept of streams, Quiver streams are much more similar to the channel concept in [Communicating Sequential Processes](http://www.wikiwand.com/en/Communicating_sequential_processes) (CSP) and [Go](https://golang.org/doc/effective_go.html#channels).

The main reason Quiver made its own streams is because Node streams are too complex and error prone. Node streams encourage subclassing abstract stream classes to implement mechanisms for reading from a source or writing to a sink. It is also cumbersome to transform a stream by subclassing the `TransformStream` class.

By contrast, Quiver streams are actually channels that are non-subclass-able. For example to "implement" a "concrete" read stream, one simply create a read/write stream channel pair, write to the write stream from any underlying source, and return the read stream end for caller to consume.

It is technically more correct to refer to Quiver streams as channels and they may be used like a general purpose CSP channel. But we will refer to the channel construct as streams since the purpose is to use it specifically for streaming.

### Constructor

```javascript
createChannel() => { readStream, writeStream }
```

A channel constructor is a function that return fresh a readStream/writeStream pair that are interconnected from inside. Anything that is written to the writeStream will be readable from the readStream. The connection between the read stream and the write stream is hidden and inaccessible. Usually a stream constructor would create a channel pair internally and return one of the end point while reading/writing to the other end point.

### Read Stream

```javascript
readStream.read() => Promise<{closed, data}>

readStream.closeRead(err)
```

A read stream is a plain object with two compulsory methods. Calling `read()` will return a promise containing the read result. The read result is an object with either the `closed` or `data` key defined. 

If the `closed` value is truthy, it means the reader have finished reading all data from the read stream. Otherwise the reader can get the read result from `data`. Both `closed` and `data` MUST NOT be set at the same time. i.e. If `closed` is truthy, then `data` MUST be either undefined or null. The reader MAY NOT need to call the `closeRead()` method after the `closed` signal, since the stream channel is already closed in both ends.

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

## Streamable

```javascript
streamable.toStream() => Promise<readStream>

// Optional
streamable.toText() => Promise<string>
streamable.toJson() => Promise<json>
```

## Stream Handler

```javascript
streamHandler(args, inputStreamable) => 
  Promise<resultStreamable>
```

## HTTP Handler

```javascript
httpHandler(requestHead, requestStreamable) => 
  Promise<[responseHead, responseStreamable]>
```

## Handleable

```javascript
var handleable = {
  streamHandler,
  httpHandler,
  ...
}
```

## Builder

```javascript
builder(config) => Promise<handler>
```

## Filter

```javascript
filter(config, handler) => Promise<handler>
```

## Middleware

```javascript
middleware(config, builder) => Promise<handler>
```