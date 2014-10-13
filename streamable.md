# Streamable Conventions

## reusable

```javascript
streamable.reusable :: bool
```

## toStream()

```javascript
streamable.toStream() => Promise<readStream>
```

Open the underlying read stream of a streamable. If the streamable is reusable, then each call to `toStream()` returns a new readStream object which the caller has exclusive ownership. If the streamable is not reusable, then the streamable may only be opened once and further call to `toStream()` would return a rejected promise.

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