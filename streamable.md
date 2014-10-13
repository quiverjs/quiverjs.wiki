# Streamable

A streamable is a plain object with one compulsory `toStream()` method. Streamable encapsulates an underlying read stream source that can be exposed in multiple ways. The `toStream()` method "opens" the underlying read stream and effectively convert the streamable into a read stream.

## Conversion Methods

Other than `toStream()`, a streamable may also contain any number of optional conversion methods and attributes that represent the same underlying stream in different representation format. For example, a streamable that has a `toText()` method indicates that the streamable has a string representation with the same content as the underlying read stream. 

Users may use these conversion methods as a optimized way to convert the streamable into different representation without parsing. However because the methods may not exist, there must be a fallback way of parsing raw read stream content into the desired representation.

The streamable conversion methods MUST return results that has the same semantics as the underlying read stream. If a conversion method is called multiple times, it MUST return different copy of converted objects. 

Any modification to the converted object MUST NOT be reflected back to the underlying read stream. In other words, the underlying stream content of a streamable MUST be immutable.

## Streamable Reusability

The underlying stream content of a streamable MAY be "opened" multiple times either through the standard `toStream()` method or one of the optional conversion methods. A streamable is said to be _reusable_ if the underlying stream content can be "opened" multiple times.

When a streamable is not reusable, it MAY restrict the number of times the `toStream()` and other conversion methods may be called. Once the streamable is opened through one of the restricted methods, the streamable is put into a closed state in which further call to any methods result in rejected promise.

## Streamable Methods Invocation

Any method on the streamable MUST NOT depend on the `this` object to be the same as the streamable object. i.e. streamable methods MAY be called as plain function:

```javascript
var myToStream = streamable.toStream

myToStream().then(...)
```

## Adding Attributes to Streamable

User MAY add any method or attribute to a streamable object if it is reusable. The attributes MAY be accessed from any owner that hold reference to the same streamable. User SHOULD NOT add reusable attributes to a non-reusable streamable, as they are expected to be disposed after being used once.

It is a common practice to add conversion methods to a reusable stream if they have been parsed from a raw stream.

## Attribute Semantics

Streamable attributes is NOT the same as HTTP response headers. Any attribute that may change the way to interpret the underlying stream is PROHIBITED by the standard. For example, a gzip content encoding attribute is prohibited to be applied to streamable, because it force users to interpret the underlying read stream as a compressed stream rather than a raw stream.

Attributes MAY be added to streamable for the purpose of setting metadata about the underlying stream, such as content length and content type. Attributes that contain only HTTP-specific semantics such as cookies is also PROHIBITED.

# Standard Streamable Attributes

## toStream()

```javascript
streamable.toStream() => Promise<readStream>
```

Open the underlying read stream of a streamable. If the streamable is reusable, then each call to `toStream()` returns a new readStream object which the caller has exclusive ownership. If the streamable is not reusable, then the streamable may only be opened once and further call to `toStream()` would return a rejected promise.

## reusable

```javascript
streamable.reusable :: bool
```

Indicates whether a streamable is reusable. A streamable is said to be reusable if it has truthy value and non-reusable if it has a falsy value.

## contentLength

```javascript
streamable.contentLength :: int
```

Show the content length of the underlying stream if it is known beforehand.

## contentType

```javascript
streamable.contentType :: string
```

May be added by any user to hint on the content type of the underlying streamable.

## toText()

```javascript
streamable.toText() => Promise<string>
```

Gets the string representation of the underlying stream. The underlying raw stream MUST be encoded in UTF8. In the future conversion methods such as `toUTF16Text()` may be added to support texts of other encoding.

The word "text" is used to refer to string representation of a streamable to avoid confusion with manipulation of plain JavaScript strings. In this case naming `streamable.toString()` would clash with the semantics of default `toString()` methods, which return string instead of Promise<string>.

## toJson()

```javascript
streamable.toJson() => Promise<json>
```

Gets the JSON representation of the underlying stream. Multiple calls to `toJson()` MUST return different copies of the parsed JSON object. Caller of `toJSON()` MAY modify the returned JSON object, but the changes MUST NOT be reflected back to the underlying stream.

## toBuffer()

```javascript
streamable.toBuffer() => Promise<Buffer>
```

Raw bytes representation of the underlying stream as a single [Buffer](http://nodejs.org/api/buffer.html) object.

## toBuffers()

```javascript
streamable.toBuffers() => Promise<Buffer[]>
```

Array of raw `Buffer` objects that are collected from the underlying raw stream.

## tempFile

```javascript
streamable.tempFile :: bool
```

Indicates that the underlying stream comes from a temporary file. The streamable SHOULD NOT be reusable and `toStream()` may be called only ONCE. At the end of streaming the temporary file is expected to be removed automatically.

## toFilePath()

```javascript
streamable.toFilePath() => Promise<string>
```

File representation of the underlying stream in the form of file path. This indicates that the same content of the streamable can be read directly from the given file.

If the streamable represents a temporary file, either `toStream()` or `toFilePath()` may be called only ONCE. It is the caller's responsibility to remove the temporary file if `toFilePath()` is called.

## toByteRangeStream()

```javascript
streamable.toByteRangeStream(start, end) => Promise<readStream>
```

Indicates the underlying stream may be skipped to a specified range. The range is zero indexed and is EXCLUSIVE of the `end` position. In other words the convention follows the `Array.slice()` method in JavaScript and NOT the `Range` HTTP header.

## toNodeStream()

```javascript
streamable.toNodeStream() => Promise<nodeStream>
```

Indicates the underlying stream is converted from a [Node stream](http://nodejs.org/api/stream.html). The raw Node stream may be retrieved for optimized piping with other Node stream sources.

## etag

```javascript
streamable.etag :: string
```

A unique identifier that represent the content checksum of the underlying stream. Two streamables with the same etag are expected to have the same stream content.

## offMemory

```javascript
streamable.offMemory :: bool
```

Indicates that the underlying stream content is not cached in memory and is instead lazily loaded. For instance file streamables only open an underlying file stream when `toStream()` is called. This flag is useful for cases where user want to force cache entire stream content in memory for performance.

The word `offMemory` is used because all attributes is optional and so the default falsy value indicates that reusable streamables are assumed to cache stream content in memory by default.