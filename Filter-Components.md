## Table of Contents

  - [Stream Filter](#stream-filter)
  - [Args Filter](#args-filter)
  - [Http Filter](#http-filter)

## Stream Filter

```javascript
// normalized stream handler
streamHandler(args, streamable) => Promise<streamable>
```

```javascript
// unnormalized stream handler
streamHandlerFunc(args, streamable) => Promise?<streamable>
```

```javascript
// accepts normalized handler and returns unnormalized handler
streamFilterFunc(config, streamHandler) =>
  Promise?<streamHandlerFunc>
```

```javascript
class StreamFilter extends... ExtensibleMiddleware {
  constructor(streamFilterFunc, options={})
}
```

```javascript
streamFilter(streamFilterFunc) => ExtensibleMiddleware
```

## Args Filter

```javascript
argsHandlerFunc(args) => Promise?<args?>
```

```javascript
class ArgsFilter extends... StreamFilter {
  constructor(argsHandlerFunc, options={})
}
```

```javascript
var argsFilterToStreamFilter = argsHandler =>
  (args, streamable) =>
    resolve(argsHandler(args))
    .then((newArgs=args) => 
      handler(newArgs, streamable))
```

```javascript
argsFilter(argsHandlerFunc) => ExtensibleMiddleware
```

## Args Builder Filter

```javascript
argsBuilderFunc(config) => Promise?<argsHandlerFunc>
```

```javascript
class ArgsBuilderFilter extends... StreamFilter {
  constructor(argsBuilderFunc, options={})
}
```

```javascript
argsBuilderFilter(argsBuilderFunc) => ExtensibleMiddleware
```

## Error Filter

## TransformFilter

## Http Filter
