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

streamable.toNodeStream() => Promise<nodeReadStream>

streamable.contentLength => fileSize

streamable.reusable => true

streamable.offMemory => true
```

## Temp File Streamable

```javascript
tempFileStreamable(tempPath) => Promise<streamable>
```