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

The `StreamFilter` component is constructed from [unnormalized](Component-System#unnormalized-architecture-constructs) [stream filter function](Architecture-Overview#filter). The filter function accepts a _normalized_ stream handler, i.e. the original stream handler always return promises. The filter function MAY then return an _unnormalized_ filtered handler function either immediately or inside promises.

### Definer
```javascript
streamFilter(streamFilterFunc) => ExtensibleMiddleware
```

### Example

```javascript
import { streamFilter } from 'quiver-component'

var myFilter = streamFilter(
  (config, handler) =>
    (args, inputStreamable) =>
      handler(args, inputStreamable).then(
        resultStreamable => { ... }))
```

The example above shows a stream filter component that modifies only the result streamable of the original handler. The filter function immediately returns a filtered handler function instead of having to wrap it around promises. The filtered handler function can confidently know that the original handler function always return promises and can safely attach `.then()` to the original result.

## Args Filter

```javascript
argsHandlerFunc(args) => Promise?<args?>
```

```javascript
class ArgsFilter extends... StreamFilter {
  constructor(argsHandlerFunc, options={})
}
```

The args filter is a simplified version of stream handler that only intercepts the `args` input of the original handler.

### Filter conversion

```javascript
var argsFilterToStreamFilter = argsHandler =>
  (args, streamable) =>
    resolve(argsHandler(args))
    .then((newArgs=args) => 
      handler(newArgs, streamable))
```

### Definer

```javascript
argsFilter(argsHandlerFunc) => ExtensibleMiddleware
```

### Example

```javascript
import { error } from 'quiver-error'
import { argsFilter } from 'quiver-component'

var adminOnlyFilter = argsFilter(
  args => {
    if(args.username != 'admin')
      throw error(403, 'Admin Only')
  })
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
