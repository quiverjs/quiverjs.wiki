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

This is the reference implementation for creating stream channels. The actual code resides on the [`quiver-stream-channel`](https://github.com/quiverjs/stream-channel) package but re-exported by `quiver-stream-util` for convenience. Third party implementations may be written as long as the stream APIs conform to the standard.

### emptyStreamable()

```javascript
emptyStreamable() => streamable
```

Creates a streamable with empty content. An empty streamable has the following attributes defined:

```javascript
var streamable = {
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

Wraps a stream into a non-reusable streamable. The result `streamable.toStream()` method may be opened only once and further calls will result in rejected promise.

### reuseStream()

```javascript
reuseStream(readStream) => Promise<streamable>
```

Creates a reusable streamable from a read stream. The entire content of the given read stream is eagerly cached in memory. the result `streamable.toStream()` may be called multiple times.

If error occured in the middle of read stream, the `streamable.toStream()` method will be changed to immediately return a rejected promise. Any call to `streamable.toStream()` prior to the error first occured will continue to receive data until the exact position of the read stream error.

### reuseStreamable()

```javascript
reuseStreamable(streamable) => Promise<streamable>
```

If the given streamable is already reusable, return the same streamable. Otherwise converts a non-reusable streamable into a reusable streamable. The reusable streamable will be different object from the original non-reusable streamable.

## Text Conversion

In Quiver the term "text" is used over "string" to specifically refer to streams containing string content. This is to avoid confusion and ambiguous methods such as `toString()`.

### streamToText()

```javascript
streamToText(readStream) => Promise<string>
```

Gather all content in a read stream and convert it to string. The conversion is done in UTF8 encoding and is safe for Unicode characters.

### streamableToText()

```javascript
streamableToText(streamable) => Promise<string>
```

Converts a streamable to string. If the streamable has a `toText()` method, use it as optimized way of getting the text result. Otherwise get the read stream from `toStream()` and perform conversion from there. At the end of success conversion, if the streamable is reusable then attach a `toText()` method to it for future optimized usage.

### textToStream()

```javascript
textToStream(string) => readStream
```

Converts a string to a read stream encoded in UTF8.

### textToStreamable()

```javascript
textToStreamable(string, contentType='text/plain') => streamable
```

Converts a string to a reusable streamable. The content type of the streamable can be customized through a second optional parameter. The result streamable has the following attributes defined:

```javascript
var textStreamable = {
  reusable: true,
  contentLength: Buffer(string).length,
  contentType: 'text/plain',
  toText: () => Promise<string>,
  toBuffer: () => Promise<Buffer(string)>,
  toBuffers: () => Promise<[Buffer(string)]>,
  toStream: () => Promise<readStream>
}
```

## JSON Conversion

### streamToJson()

```javascript
streamToJson(readStream) => Promise<json>
```

Parse the read stream content to json. If the content is not a valid json format, the promise is rejected with error code 400 Bad Request.

### streamableToJson()

```javascript
streamableToJson(streamable) => Promise<json>
```

Converts a streamable to json. If the streamable has a `toJson()` method, call that as optimized way to get the json result. Otherwise use `streamableToText()` for optimize convert it into string and `JSON.parse()` the result text. If the streamable if reusable, attach a `toJson()` method to return copy of the same json result for future optimized usage.

### jsonToStream()

```javascript
jsonToStream(json) => readStream
```

Converts a json to stream using `JSON.stringify()`. The function will throw any error from failure to stringify.

### jsonToStreamable()

```javascript
jsonToStreamable(json) => streamable
```

Lazily converts a json to streamable. The json is only stringified and cached at the first call to any method/getter other than `toJson()` on the streamable. This is to avoid overhead of eager stringify overhead when the streamable is only consumed internally. One thing to be caution of is that any failure to stringify will only throw error when the streamable is accessed instead of when it is created.

A json streamable has the following attributes:

```javascript
var jsonStreamable = {
  reusable: true,
  contentType: 'application/json',
  get contentLength() => Buffer(stringify(json)).length,
  toJson: () => Promise<copy(json)>
  toText: () => Promise<stringify(json)>,
  toBuffer: () => Promise<Buffer(stringify(json))>,
  toBuffers: () => Promise<[Buffer(stringify(json))]>,
  toStream: () => Promise<readStream>
}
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