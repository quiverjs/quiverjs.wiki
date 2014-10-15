## Table of Contents

  - [`fileReadStream(filePath)`](#filereadstream)
  - [`fileWriteStream(filePath)`](#filewritestream)
  - [`fileStreamable(filePath)`](#filestreamable)
  - [`tempFileStreamable(tempPath)`](#tempfilestreamable)
  - [`streamToFile(readStream, filePath)`](#streamtofile)
  - [`streamableToFile(streamable, getTempPath)`](#streamabletofile)
  - [`toFileStreamable(streamable, getTempPath)`](#tofilestreamable)

## Introduction

```bash
$ npm install quiver-file-stream
```

## fileReadStream()

```javascript
fileReadStream(filePath, [fileStats]) => Promise<readStream>
```

## fileWriteStream()

```javascript
fileWriteStream(filePath) => Promise<writeStream>
```

## fileStreamable()

```javascript
fileStreamable(filePath, [fileStats]) => Promise<streamable>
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
tempFileStreamable(tempPath, [fileStats]) => Promise<streamable>
```

```javascript
var tempFileStreamable = {
  reusable: false,
  tempFile: true,
  offMemory: true,
  etag: lastModified,
  contentLength: fileSize,
  toFilePath: () => Promise<filePath>,
  toByteRangeStream: (start, end) => Promise<readStream>,
  toNodeStream: () => Promise<nodeReadStream>
}
```

## streamToFile()

```javascript
streamToFile(readStream, filePath) => Promise<>
```

## streamableToFile()

```javascript
streamableToFile(streamable, getTempPath) => Promise<[filePath, isTemp]>

getTempPath() => Promise?<tempPath>
```

## toFileStreamable()

```javascript
toFileStreamable(streamable, getTempPath) => Promise<streamable>
```