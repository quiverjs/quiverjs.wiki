## Table of Contents

  - [Stream Filter](#stream-filter)
  - [Args Filter](#args-filter)
  - [Http Filter](#http-filter)

## Stream Filter

```javascript
streamHandler(args, streamable) => Promise<streamable>
```

```javascript
streamHandlerFunc(args, streamable) => Promise?<streamable>
```

```javascript
streamFilterFunc(config, streamHandler) =>
  Promise?<streamHandlerFunc>
```

## Args Filter

```javascript
argsHandler(args) => Promise?<args?>
```

```javascript
class ArgsFilter extends... StreamFilter {
  constructor(argsHandler, options={})
}
```

```javascript
var argsFilterToStreamFilter = argsHandler =>
  (args, streamable) =>
    resolve(argsHandler(args))
    .then((newArgs=args) => 
      handler(newArgs, streamable))
```

## Args Builder Filter

```javascript
argsBuilder(config) => Promise?<argsHandler>
```

```javascript
class ArgsBuilderFilter extends... StreamFilter {
  constructor(argsBuilder, options={})
}
```

## Http Filter