## Table of Contents

  - [Introduction](#introduction)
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

The [`quiver-file-stream`](https://github.com/quiverjs/quiver-file-stream) package provides helper functions to convert between streams and files. It takes advantage of the [streamable conventions](Streamable) to create file streamables that has optimized attributes of converting the streamable back to file.

## statFile()

```javascript
statFile(filePath) => Promise<fileStats>
```

Simple wrapper around [`fs.stat()`](http://nodejs.org/api/fs.html#fs_fs_stat_path_callback) to make it return promises.

## fileExists()

```javascript
fileExists(filePath) => Promise<bool>
```

Simple wrapper around [`fs.exists()`](http://nodejs.org/api/fs.html#fs_fs_exists_path_callback) to make it return promises.

## fileReadStream()

```javascript
fileReadStream(filePath, [fileStats]) => Promise<readStream>
```

Opens a file read stream from the given file path. The function will check the file stats to make sure the path contains a valid file. The function then creates a node stream using [`fs.createReadStream()`](http://nodejs.org/api/fs.html#fs_fs_createreadstream_path_options) and converts it into Quiver stream.

### fileStats Parameter

The optional `fileStats` parameter can be provided to let the function skip calling `statFile()` to get the file stats. `fileStats` may be either an instance of [`fs.Stats`](http://nodejs.org/api/fs.html#fs_class_fs_stats) or a JSON representation of the file stats. A file stats JSON has all method fields such as `isFile()` converted to become attributes of the same name.

## fileWriteStream()

```javascript
fileWriteStream(filePath) => Promise<writeStream>
```

Create a file write stream writing to the given file path. The function wraps directly around [`fs.createWriteStream()`](http://nodejs.org/api/fs.html#fs_fs_createwritestream_path_options) and do not check whether the destination is writable.

## fileStreamable()

```javascript
fileStreamable(filePath, [fileStats]) => Promise<streamable>
```

Creates a file streamable from a given file path. The file is expected to permanently exist and the result streamable is reusable. An optional `fileStats` can be provided to save time verifying the file stats.

A file streamable has the following attributes define:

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

Creates a file streamable from a temporary file. The streamable takes ownership of the temporary file. If `toStream()` is called, will remove it at the end of streaming. 

If `toFilePath()` is called, the caller takes ownership of the temporary file. The caller MUST check that the `tempFile` attribute is true and therefore is responsible for removing it after consuming the file.

Temp file streamable is non-reusable and its conversion methods can be opened only once. i.e. Once `toStream()` is called any subsequent call to `toFilePath()` will result in rejected promise.

```javascript
var tempFileStreamable = {
  reusable: false,
  tempFile: true,
  offMemory: true,
  etag: lastModified,
  contentLength: fileSize,
  toStream: () => Promise<readStream>,
  toFilePath: () => Promise<filePath>,
  toByteRangeStream: (start, end) => Promise<readStream>,
  toNodeStream: () => Promise<nodeReadStream>
}
```

## streamToFile()

```javascript
streamToFile(readStream, filePath) => Promise<>
```

Streams the content of a read stream to the given file path. Returns a Promise to indicate the success status of the streaming.

## streamableToFile()

```javascript
streamableToFile(streamable, getTempPath) => 
  Promise<[filePath, isTemp]>

getTempPath() => Promise?<tempPath>
```

Converts a streamable to a file. The return result is a promise containing two-item array. The first result is the file path and the second result indicates whether the file is a temporary file. If `isTemp`is true the caller SHOULD remove the temporary file after processing it.

If the streamable has a `toFilePath()` method, the function will use that as optimization and return the file path from there. Otherwise it would call the provided `getTempPath()` function to generate a temporary file path to write the stream content to. `getTempPath()` may return either immediate or promised value of unique temporary path.

## toFileStreamable()

```javascript
toFileStreamable(streamable, getTempPath) => Promise<streamable>
```

Converts a streamable to a file streamable. If the given streamable already has a `toFilePath()` method, return the same streamable. Otherwise stream the content to a temporary file path and create a temp file streamable from it.