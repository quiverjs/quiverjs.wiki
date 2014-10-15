## Table of Contents

  - [Introduction](#introduction)
  - [Stream Construction](#stream-construction)
    - [`createChannel()`](#createchannel)
    - [`emptyStreamable()`](#emptystreamable)
  - [Streamable Conversion](#streamable-conversion)
    - [`streamToStreamable(readStream)`](#streamtostreamable)
    - [`reuseStream(readStream)`](#reusestream)
    - [`reuseStreamable(streamable)`](#reusestreamable)
  - [Text Conversion](#text-conversion)
    - [`streamToText(readStream)`](#streamtotext)
    - [`streamableToText(streamable)`](#streamabletotext)
    - [`textToStream(string)`](#texttostream)
    - [`textToStreamable(string, contentType)`](#texttostreamable)
  - [JSON Conversion](#json-conversion)
    - [`streamToJson(readStream)`](#streamtojson)
    - [`streamableToJson(streamable)`](#streamabletojson)
    - [`jsonToStream(json)`](#jsontostream)
    - [`jsonToStreamable(json)`](#jsontostreamable)
  - [Buffers Conversion](#buffers-conversion)
    - [`streamToBuffers(readStream)`](#streamtobuffers)
    - [`streamableToBuffers(streamable)`](#streamabletobuffers)
    - [`buffersToStream(buffers)`](#bufferstostream)
    - [`buffersToStreamable(buffers)`](#bufferstostreamable)
  - [Buffer Conversion](#buffer-conversion)
    - [`streamToBuffer(readStream)`](#streamtobuffer)
    - [`streamableToBuffer(streamable)`](#streamabletobuffer)
    - [`bufferToStream(buffer)`](#buffertostream)
    - [`bufferToStreamable(buffer)`](#buffertostreamable)
  - [Node Stream Conversion](#node-stream-conversion)
    - [`nodeToQuiverReadStream(nodeReadStream)`](#nodetoquiverreadstream)
    - [`nodeToQuiverWriteStream(nodeWriteStream)`](#nodetoquiverwritestream)
    - [`nodeReadToStreamable(nodeReadStream)`](#nodereadtostreamable)
  - [Misc](#misc)
    - [`pipeStream(readStream, writeStream)`](#pipestream)
    - [`pushbackStream(readStream, buffers)`](#pushbackstream)

## Introduction

The [`quiver-stream-util`](https://github.com/quiverjs/stream-util) package provides common stream utility functions to manipulate and convert Quiver streams. In most simple cases user rarely need to read directly to Quiver streams.

```bash
$ npm install quiver-stream-util
```

## Stream Construction

### createChannel()

```javascript
createChannel() => { readStream, writeStream }
```

Creates a readStream-writeStream pair for streaming data. The API for the stream methods is available at the [stream architecture](Architecture-Overview#stream-channel) page.

This is the reference implementation for creating stream channels. The actual code resides on the [`quiver-stream-channel`](https://github.com/quiverjs/stream-channel) package but reexported by `quiver-stream-util` for convenience. Third party implementations may be written as long as the stream APIs conform to the standard.

### emptyStreamable()

```javascript
emptyStreamable() => streamable
```

Creates a streamable with empty content. An empty streamable has the following attributes defined:

```javascript
var emptyStreamable = {
  reusable: true,
  contentLength: 0,
  toStream: () => Promise<emptyStream>,
  toText: () => Promise<''>,
  toBuffer: () => Promise<Buffer(0)>
}
```

A new streamable is created with each call to `emptyStreamable()`. User SHOULD NOT reuse the same empty streamable in different contexts. This is because middlewares may add extra attributes to streamables for optimization in different contexts.

## Streamable Conversion

### streamToStreamable()

```javascript
streamToStreamable(readStream) => streamable
```

### reuseStream()

```javascript
reuseStream(readStream) => Promise<streamable>
```

### reuseStreamable()

```javascript
reuseStreamable(streamable) => Promise<streamable>
```

## Text Conversion

### streamToText()

```javascript
streamToText(readStream) => Promise<string>
```

### streamableToText()

```javascript
streamableToText(streamable) => Promise<string>
```

### textToStream()

```javascript
textToStream(string) => readStream
```

### textToStreamable()

```javascript
textToStreamable(string, contentType='text/plain') => streamable
```

## JSON Conversion

### streamToJson()

```javascript
streamToJson(readStream) => Promise<json>
```

### streamableToJson()

```javascript
streamableToJson(streamable) => Promise<json>
```

### jsonToStream()

```javascript
jsonToStream(json) => readStream
```

### jsonToStreamable()

```javascript
jsonToStreamable(json) => streamable
```

## Buffers Conversion

### streamToBuffers()

```javascript
streamToBuffers(readStream) => Promise<Buffer[]>
```

### streamableToBuffers()

```javascript
streamableToBuffers(streamable) => Promise<Buffer[]>
```

### buffersToStream()

```javascript
buffersToStream(buffers) => readStream
```

### buffersToStreamable()

```javascript
buffersToStreamable(buffers) => streamable
```

## Buffer Conversion

### streamToBuffer()

```javascript
streamToBuffer(readStream) => Promise<Buffer>
```

### streamableToBuffer()

```javascript
streamableToBuffer(streamable) => Promise<Buffer>
```

### bufferToStream()

```javascript
bufferToStream(buffer) => readStream
```

### bufferToStreamable()

```javascript
bufferToStreamable(buffer) => streamable
```

## Node Stream Conversion

### nodeToQuiverReadStream()

```javascript
nodeToQuiverReadStream(nodeReadStream) => readStream
```

### nodeToQuiverWriteStream()

```javascript
nodeToQuiverWriteStream(nodeWriteStream) => writeStream
```

### nodeReadToStreamable()

```javascript
nodeReadToStreamable(nodeReadStream) => streamable
```

```javascript
streamable.toNodeStream() => Promise<nodeReadStream>
```

## Misc

### pipeStream()

```javascript
pipeStream(readStream, writeStream) => Promise<>
```

### pushbackStream()

```javascript
pushbackStream(readStream, buffers=[]) => readStream
```