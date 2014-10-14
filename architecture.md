Architecture Overview
=====================

## Stream Channel

Quiver has its own streams that are different from standard [Node streams](http://nodejs.org/api/stream.html). Rather than comparing with conventional concept of streams, Quiver streams are much more similar to the channel concept in [Communicating Sequential Processes](http://www.wikiwand.com/en/Communicating_sequential_processes) (CSP) and [Go](https://golang.org/doc/effective_go.html#channels).

The main reason Quiver made its own streams is because Node streams are too complex and error prone. Node streams encourage subclassing abstract stream classes to implement mechanisms for reading from a source or writing to a sink. It is also cumbersome to transform a stream by subclassing the `TransformStream` class.

By contrast, Quiver streams are actually channels that are non-subclass-able. For example to "implement" a "concrete" read stream, one simply create a read/write stream channel pair, write to the write stream from any underlying source, and return the read stream end for caller to consume.

```javascript
createChannel() => { readStream, writeStream }
```

A channel constructor is a function that return fresh a readStream/writeStream pair that are interconnected from inside. Anything that is written to the writeStream will be readable from the readStream. The connection between the read stream and the write stream is hidden and inaccessible. Usually a stream constructor would create a channel pair internally and return one of the end point while reading/writing to the other end point.

```javascript
readStream.read() => Promise<{closed, data}>

readStream.closeRead(err)
```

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