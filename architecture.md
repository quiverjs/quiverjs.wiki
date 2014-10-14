Architecture Overview
=====================

## Stream Channel

Quiver has its own streams that are different from standard [Node streams](http://nodejs.org/api/stream.html). Rather than comparing with conventional concept of streams, Quiver streams are much more similar to the channel concept in [Communicating Sequential Processes](http://www.wikiwand.com/en/Communicating_sequential_processes) (CSP) and [Go](https://golang.org/doc/effective_go.html#channels).

The main reason Quiver made its own streams is because Node streams are too complex and error prone. Node streams encourage subclassing abstract stream classes to implement mechanisms for reading from a source or writing to a sink. It is also cumbersome to transform a stream by subclassing the `TransformStream` class.

By contrast, Quiver streams are actually channels that are non-subclass-able. For example to "implement" a "concrete" read stream, one simply create a read/write stream channel pair, write to the write stream from any underlying source, and return the read stream end for caller to consume.

It is technically more correct to refer to Quiver streams as channels and they may be used like a general purpose CSP channel. But we will refer to the channel construct as streams since the purpose is to use it specifically for streaming.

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

If the `closed` value is truthy, it means the reader have finished reading all data from the read stream. Otherwise the reader can get the read result from `data`. Both `closed` and `data` MUST NOT be set at the same time. i.e. If `closed` is truthy, then `data` MUST be either undefined or null.

The `read()` method MUST NOT be called again until the promise returned by previous `read()` call has been resolved. Any such call is considered an error and is potentially caused by sharing the read stream with multiple readers.

If the reader do not wish to further consume the read stream, they SHOULD call the `closeRead()` method to signal the writer at the other end to stop writing. `closeRead()` MAY be called while the promise returned from `read()` is not yet resolved. However any promise returned from `read()` before `closeRead()` is called MAY still be resolved with a data result at later time.

```javascript
writeStream.prepareWrite() => Promise<{closed}>

writeStream.write(data)

writeStream.closeWrite(err)
```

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