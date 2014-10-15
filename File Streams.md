## Table of Contents
  - [`fileReadStream(filePath)`](#filereadstream)
  - [`fileWriteStream(filePath)`](#filewritestream)
  - [`fileStreamable(filePath)`](#filestreamable)
  - [`tempFileStreamable(tempPath)`](#tempfilestreamable)

## Introduction

```bash
$ npm install quiver-file-stream
```

## fileReadStream()

```javascript
fileReadStream(filePath) => Promise<readStream>
```

## fileWriteStream()

```javascript
fileWriteStream(filePath) => Promise<writeStream>
```

## fileStreamable()

```javascript
fileStreamable(filePath) => Promise<streamable>
```

```javascript
var streamable = {
  reusable: true,
  offMemory: true,
  etag: lastModified,
  contentLength: fileSize,
  toFilePath: () => Promise<filePath>,
  toByteRangeStream: (start, end) => Promise<readStream>,
  toNodeStream: () => Promise<nodeReadStream>
}
```

## tempFileStreamable()

```javascript
tempFileStreamable(tempPath) => Promise<streamable>
```

```javascript
streamable.reusable => false

streamable.tempFile => true
```