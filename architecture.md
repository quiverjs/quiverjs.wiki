Architecture Overview
=====================

## Stream Channel

Quiver has its own streams that are different from standard [Node streams](http://nodejs.org/api/stream.html). Rather than comparing with conventional concept of streams, Quiver streams are much more similar to the channel concept in [Communicating Sequential Processes](http://www.wikiwand.com/en/Communicating_sequential_processes) (CSP) and [Go](https://golang.org/doc/effective_go.html#channels).

```javascript
createChannel() => { readStream, writeStream }
```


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