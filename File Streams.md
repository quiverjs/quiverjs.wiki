## Table of Contents

  - [`statFile(filePath)`](#statfile)
  - [`fileExists(filePath)`](#fileexists)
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

## statFile()

```javascript
statFile(filePath) => Promise<fileStats>
```

## fileExists()

```javascript
fileExists(filePath) => Promise.bool
```

## fileReadStream()

```javascript
fileReadStream(filePath, [fileStats]) => Promise<readStream>
```

Opens a file read stream from the given file path. The function will check the file stats to make sure the path contains a valid file. [`fs.stat()`](http://nodejs.org/api/fs.html#fs_fs_stat_path_callback) will be called to obtain the file stats unless an optional `fileStats` is given. The function then creates a node stream using [`fs.createReadStream()`](http://nodejs.org/api/fs.html#fs_fs_createreadstream_path_options) and converts it into Quiver stream.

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
streamableToFile(streamable, getTempPath) => 
  Promise<[filePath, isTemp]>

getTempPath() => Promise?<tempPath>
```

## toFileStreamable()

```javascript
toFileStreamable(streamable, getTempPath) => Promise<streamable>
```