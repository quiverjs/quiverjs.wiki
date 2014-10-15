# Table of Contents

  - [Introduction](#introduction)
  - [createChannel()](#createchannel)
  - [emptyStreamable()](#emptystreamable)
  - [streamToStreamable(readStream)](#streamtostreamable)

# Introduction

The `quiver-stream-util` package provides common stream utility functions to manipulate and convert Quiver streams. In most simple cases user rarely need to read directly to Quiver streams.

```bash
$ npm install quiver-stream-util
```

# Stream Construction

## createChannel()

```javascript
createChannel() => { readStream, writeStream }
```

## emptyStreamable()

```javascript
emptyStreamable() => streamable
```

# Streamable Conversion

## streamToStreamable()

```javascript
streamToStreamable(readStream) => streamable
```

## reuseStream()

```javascript
reuseStream(readStream) => Promise<streamable>
```

## reuseStreamable()

```javascript
reuseStreamable(streamable) => Promise<streamable>
```

# Text Conversion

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