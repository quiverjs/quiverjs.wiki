# File Stream

```bash
$ npm install quiver-file-stream
```

## File Streams

```javascript
fileReadStream(filePath) => Promise<readStream>

fileWriteStream(filePath) => Promise<writeStream>
```

## File Streamable

```javascript
fileStreamable(filePath) => Promise<streamable>
```

```javascript
streamable.toFilePath() => Promise<filePath>

streamable.toByteRangeStream(start, end) => Promise<readStream>

streamable.toNodeStream() => Promise<nodeReadStream>

streamable.contentLength => fileSize

streamable.reusable => true

streamable.offMemory => true
```

## Temp File Streamable

```javascript
tempFileStreamable(tempPath) => Promise<streamable>
```

```javascript
streamable.reusable => false

streamable.tempFile => true
```