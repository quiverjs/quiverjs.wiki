# Streamable Conventions

## toStream()

```javascript
streamable.toStream() => Promise<readStream>
```

## reusable

```javascript
streamable.reusable :: bool
```

## contentLength

```javascript
streamable.contentLength :: int
```


## contentType

```javascript
streamable.contentType :: string
```

## toText()

```javascript
streamable.toText() => Promise<string>
```

## toJson()

```javascript
streamable.toJson() => Promise<json>
```

## toBuffers()

```javascript
streamable.toBuffers() => Promise<Buffer[]>
```

## toBuffer()

```javascript
streamable.toBuffer() => Promise<Buffer>
```

## toFilePath()

```javascript
streamable.toFilePath() => Promise<string>
```

## toByteRangeStream()

```javascript
streamable.toByteRangeStream(start, end) => Promise<readStream>
```

## toNodeStream()

```javascript
streamable.toNodeStream() => Promise<nodeStream>
```

## etag

```javascript
streamable.etag :: string
```

## offMemory

```javascript
streamable.offMemory :: bool
```

## tempFile

```javascript
streamable.tempFile :: bool
```