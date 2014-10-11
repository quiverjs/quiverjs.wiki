Architecture Overview
=====================

## Stream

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