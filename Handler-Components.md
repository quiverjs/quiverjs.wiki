## Table of Contents

  - [Stream Handler](#stream-handler)
  - [Simple Handler](#simple-handler)

## Stream Handler

```javascript
streamHandlerFunc(args, streamable) => Promise?<streamable>
```

```javascript
class StreamHandler extends... HandlerComponent {
  constructor(streamHandlerFunc, options={})

  get handlerLoader :: streamHandlerLoader
}
```

```javascript
streamHandler(streamHandlerFunc) => HandlerComponent
```

### Stream Handler Builder

```javascript
streamHandlerBuilderFunc(config) => Promise?<streamHandlerFunc>
```

```javascript
class StreamHandlerBuilder extends... HandlerComponent {
  constructor(streamHandlerBuilderFunc, options={})

  get handlerLoader :: streamHandlerLoader
}
```

```javascript
streamHandlerBuilder(streamHandlerBuilderFunc) => HandlerComponent
```

## Simple Handler

```javascript
simpleHandlerFunc(args, body :: InputType) => 
  Promise?<OutputType>
```

```javascript
class SimpleHandler extends... ExtensibleHandler {
  constructor(simpleHandlerFunc, 
    inputType, outputType, options={})

  get handlerLoader :: simpleHandlerLoader(
    inputType, outputType)
}
```

```javascript
simpleHandler(simpleHandlerFunc, inputType, outputType) => 
  HandlerComponent
```

### Simple Handler Builder

```javascript
simpleHandlerBuilderFunc(config) => simpleHandlerFunc
```

```javascript
class SimpleHandlerBuilder extends... ExtensibleHandler {
  constructor(simpleHandlerBuilderFunc, 
    inputType, outputType, options={})

  get handlerLoader :: simpleHandlerLoader(
    inputType, outputType)
}
```


```javascript
simpleHandlerBuilder(simpleHandlerBuilderFunc, 
  inputType, outputType) => HandlerComponent
```
