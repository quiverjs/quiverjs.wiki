## Table of Contents

  - [Introduction](introduction)

## Introduction

The `quiver-stream-util` package provides common stream utility functions to manipulate and convert Quiver streams. In most simple cases user rarely need to read directly to Quiver streams.

```bash
$ npm install quiver-stream-util
```

## Stream Channel

```javascript
createChannel() => { readStream, writeStream }
```

## Read Stream

```javascript
readStream.read() => Promise<{closed, data}>
```

```javascript
readStream.closeRead(err)
```

## Write Stream

```javascript
writeStream.prepareWrite() => Promise<{closed}>
```

```javascript
writeStream.write(data)
```

```javascript
writeStream.closeWrite(err)
```

## Streamable

```javascript
emptyStreamable() => streamable
```

```javascript
streamToStreamable(readStream) => streamable
```

```javascript
reuseStream(readStream) => Promise<streamable>
```

```javascript
reuseStreamable(streamable) => Promise<streamable>
```

## Text Conversion

```javascript
streamToText(readStream) => Promise<string>
```

```javascript
streamableToText(streamable) => Promise<string>
```

```javascript
textToStream(string) => readStream
```

```javascript
textToStreamable(string, contentType) => streamable
```

## Json Conversion

```javascript
streamToJson(readStream) => Promise<json>
```

```javascript
streamableToJson(streamable) => Promise<json>
```

```javascript
jsonToStream(json) => readStream
```

```javascript
jsonToStreamable(json) => streamable
```

## Buffers Conversion

```javascript
streamToBuffers(readStream) => Promise<Buffer[]>
```

```javascript
streamableToBuffers(streamable) => Promise<Buffer[]>
```

```javascript
buffersToStream(buffers) => readStream
```

```javascript
buffersToStreamable(buffers) => streamable
```

## Buffer Conversion

```javascript
streamToBuffer(readStream) => Promise<Buffer>
```

```javascript
streamableToBuffer(streamable) => Promise<Buffer>
```

```javascript
bufferToStream(buffer) => readStream
```

```javascript
bufferToStreamable(buffer) => streamable
```

## Pipe Stream

```javascript
pipeStream(readStream, writeStream) => Promise<>
```

## Node Stream

```javascript
nodeToQuiverReadStream(nodeReadStream) => readStream
```

```javascript
nodeToQuiverWriteStream(nodeWriteStream) => writeStream
```

```javascript
nodeReadToStreamable(nodeReadStream) => streamable

streamable.toNodeStream() => Promise<nodeReadStream>
```

## Pushback

```javascript
pushbackStream(readStream, buffers=[]) => readStream
```