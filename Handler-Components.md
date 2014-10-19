## Table of Contents

  - [Introduction](#introduction)
  - [Stream Handler](#stream-handler)
  - [Simple Handler](#simple-handler)
  - [Http Handler](#http-handler)
  - [Handleable](#handleable)

## Introduction

The handler component classes wraps around different types of handler and eventually convert them into [handleable builders](Architecture-Overview#handleable-builder). The handler component classes also extend from [ExtensibleHandler](Base-Components#extensible-handler), making them easily extensible with middleware components.

## Stream Handler

```javascript
streamHandlerFunc(args, inputStreamable) => 
  Promise?<resultStreamable>
```

```javascript
class StreamHandler extends... ExtensibleHandler {
  constructor(streamHandlerFunc, options={})

  get handlerLoader :: streamHandlerLoader
}
```

The `StreamHandler` component is constructed from an [unnormalized](Component-System#unnormalized-architecture-constructs) [stream handler function](Architecture-Overview#stream-handler). Skipping the builder function, the stream handler component will ignore the provided `config` during handler loading time and return the stream handler function straight.

`StreamHandler` overrides the handlerLoader to be a stream handler loader. So calling [loadHandler()](Base-Components#handlercomponentloadhandler) on the component instance should yield a stream handler function, assuming the attribute is not overridden.

### Definer

```javascript
streamHandler(streamHandlerFunc) => ExtensibleHandler
```

The `streamHandler()` [component definer function](Component-System#component-definer), not to be confused with [stream handler function](Architecture-Overview#stream-handler), wraps around the constructor of `StreamHandler` and returns a new component instance. From caller perspective, the returned component from `streamHandler()` SHOULD NOT be assumed to be instance of `StreamHandler`, but instead a generic `ExtensibleHandler` instance.

### Example

```javascript
import { streamHandler } from 'quiver-component'

var myHandlerComponent = streamHandler(
  (args, streamable) => { ... })
```

It is common to use the library's `streamHandler()` function to define new components. Defining components directly through `new StreamHandler()` is discouraged and the `StreamHandler` class should only be used for inheriting child classes.

## Stream Handler Builder

```javascript
streamHandlerBuilderFunc(config) => Promise?<streamHandlerFunc>
```

```javascript
class StreamHandlerBuilder extends... ExtensibleHandler {
  constructor(streamHandlerBuilderFunc, options={})

  get handlerLoader :: streamHandlerLoader
}
```

Similar to `StreamHandler` component, the `StreamHandlerBuilder` component is built from an unnormalized [builder](Architecture-Overview#builder) function which returns an unnormalized stream handler function.

### Definer
```javascript
streamHandlerBuilder(streamHandlerBuilderFunc) => ExtensibleHandler
```

## Simple Handler

In many cases

```javascript
simpleHandlerFunc(args, body :: InputType) => 
  Promise?<OutputType>
```

```javascript
class SimpleHandler extends... StreamHandler {
  constructor(simpleHandlerFunc, 
    inputType, outputType, options={})

  get handlerLoader :: simpleHandlerLoader(
    inputType, outputType)
}
```

### Simple Types

```javascript
SimpleTypes :: {
  void,
  text,
  html,
  json,
  stream,
  streamable
}
```

### Definer

```javascript
simpleHandler(simpleHandlerFunc, inputType, outputType) => 
  ExtensibleHandler
```

## Simple Handler Builder

```javascript
simpleHandlerBuilderFunc(config) => simpleHandlerFunc
```

```javascript
class SimpleHandlerBuilder extends... StreamHandler {
  constructor(simpleHandlerBuilderFunc, 
    inputType, outputType, options={})

  get handlerLoader :: simpleHandlerLoader(
    inputType, outputType)
}
```

```javascript
simpleHandlerBuilder(simpleHandlerBuilderFunc, 
  inputType, outputType) => ExtensibleHandler
```

## Http Handler

```javascript
httpHandlerFunc(requestHead, requestStreamable) =>
  Promise?<[responseHead, responseStreamable]>
```

```javascript
class HttpHandler extends... ExtensibleHandler {
  constructor(httpHandlerFunc, options={})

  get handlerLoader :: httpHandlerLoader
}
```

```javascript
httpHandler(httpHandlerFunc) => ExtensibleHandler
```

## Http Handler Builder

```javascript
httpHandlerBuilderFunc(config) => Promise?<httpHandlerFunc>
```

```javascript
class HttpHandlerBuilder extends... ExtensibleHandler {
  constructor(httpHandlerBuilderFunc, options={})
}
```

```javascript
httpHandlerBuilder(httpHandlerBuilderFunc) => ExtensibleHandler
```

## Handleable

```javascript
class Handleable extends... ExtensibleHandler {
  constructor(handleableObj, options={})
}
```

```javascript
handleable(handleableObj) => ExtensibleHandler
```

## HandleableBuilder

```javascript
class HandleableBuilder extends... ExtensibleHandler {
  constructor(handleableBuilderFunc, options={})
}
```

```javascript
handleableBuilder(handleableBuilderFunc) => ExtensibleHandler
```