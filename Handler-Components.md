## Table of Contents

  - [Introduction](#introduction)
  - [Stream Handler](#stream-handler)
  - [Simple Handler](#simple-handler)
  - [Http Handler](#http-handler)
  - [Handleable](#handleable)

## Introduction

The handler component classes wraps around different types of handler and eventually convert them into [handleable builders](Architecture-Constructs#handleable-builder). The handler component classes also extend from [ExtensibleHandler](Base-Components#extensible-handler), making them easily extensible with middleware components.

## Handler Component

```javascript
interface HandlerComponent {
  isHandlerComponent :: true

  toHandleableBuilder() => HandleableBuilderFunc
}
```

## ExtensibleHandler

```javascript
class ExtensibleHandler extends ExtensibleComponent {
  toHandleableBuilder() => HandleableBuilderFunc

  abstract toMainHandleableBuilder() => HandleableBuilderFunc

  loadHandler(config) => Promise<handler>

  setLoader(handlerLoader) => this

  get defaultLoader :: handleableLoader

  get isHandlerComponent :: true
}
```

### extensibleHandler.toHandleableBuilder()

### extensibleHandler.toMainHandleableBuilder()

### extensibleHandler.loadHandler()

### extensibleHandler.setLoader()

### extensibleHandler.defaultLoader

### extensibleHandler.isHandlerComponent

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

The `StreamHandler` component is constructed from an [unnormalized](Component-System#function-normalization) [stream handler function](Architecture-Constructs#stream-handler). Skipping the builder function, the stream handler component will ignore the provided `config` during handler loading time and return the stream handler function straight.

`StreamHandler` overrides the handlerLoader to be a stream handler loader. So calling [loadHandler()](Base-Components#handlercomponentloadhandler) on the component instance should yield a stream handler function, assuming the attribute is not overridden.

### Definer

```javascript
streamHandler(streamHandlerFunc) => ExtensibleHandler
```

The `streamHandler()` [component definer function](Component-System#component-definer), not to be confused with [stream handler function](Architecture-Constructs#stream-handler), wraps around the constructor of `StreamHandler` and returns a new component instance. From caller perspective, the returned component from `streamHandler()` SHOULD NOT be assumed to be instance of `StreamHandler`, but instead a generic `ExtensibleHandler` instance.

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

Similar to `StreamHandler` component, the `StreamHandlerBuilder` component is built from an unnormalized [builder](Architecture-Constructs#builder) function which returns an unnormalized stream handler function.

### Definer
```javascript
streamHandlerBuilder(streamHandlerBuilderFunc) => ExtensibleHandler
```

## Simple Handler

In many cases a stream handler implementation might just return basic types that do not require the complicated [stream manipulation](Architecture-Constructs#stream-channel) features in Quiver. For these simple cases Quiver provides the `SimpleHandler` component to reduce the boilerplate of stream handler functions and give more focus on application logic.

```javascript
simpleHandlerFunc(args, body :: InputType) => 
  Promise?<OutputType>
```

```javascript
class SimpleHandler extends... StreamHandler {
  constructor(simpleHandlerFunc, 
    inputType :: string, outputType :: string, options={})

  get handlerLoader :: simpleHandlerLoader(
    inputType, outputType)
}
```

The `SimpleHandler` component accepts a custom handler function and two additional string parameters to define what kind of input streams the handler function expects. The component then generates a stream handler that implicitly use the [stream utilities](Stream-Utilities) conversion functions to convert input streamables to the custom simple type, and convert the custom result returned into a streamable.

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

Currently there are six simple types that can be used for the input or output type of simple handler.

#### void

A `void` input type indicates that the simple handler ignores the given input stream and only processes `args`. The wrapper will call [closeStreamable()](Stream-Utilities#closestreamable) to close the underlying input stream and the second parameter of the handler function will be `undefined`.

A `void` output type indicates that the simple handler returns empty result. The wrapper will ignore any result returned by the handler and create new [empty streamable](Stream-Utilities#emptystreamable) as the result streamable.

#### text

To avoid ambiguity, the term "text" is used to refer to string content of streams in Quiver. The wrapper for `text` input type will convert input streamable to string using [streamableToText()](Stream-Utilities#streamabletotext). The wrapper for `text` output type will convert any string returned by the handler to streamable using [textToStreamable](Stream-Utilities#texttostreamable).

#### html

The `html` simple type is almost the same as the `text` simple type, except when used as output type the result streamable will have its content type attribute as 'text/html' instead of 'text/plain'.

Note that the `html` simple type DO NOT parse the HTML content into DOM, and MAY contain invalid HTML.

#### json

The `json` type allows json objects as input/output types. The wrapper converts any input streamable or output result using the [json conversion functions](Stream-Utilities#json-conversion).

#### stream

The `stream` type performs trivial conversion between streamable and stream using [`streamable.toStream()`](Streamable#tostream) and [`streamToStreamable()`](Stream-Utilities#streamtostreamable). It is useful for handler functions that do not care about streamable optimization and just want to manipulate on the raw streams.

#### streamable

The `streamable` type do not perform any conversion. It is available so that simple handler functions with only custom input or output type to be defined.

### Definer

```javascript
simpleHandler(simpleHandlerFunc, inputType, outputType) => 
  ExtensibleHandler
```

### Example

```javascript
import { simpleHandler } from 'quiver-component'

var hello = simpleHandler(
  (args, name) => 'Hello, <b>' + name + '</b>',
  'text', 'html')
```

The example above shows a simple handler component defined with handler function that converts its input type into string and returns a string containing HTML code.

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

Similar to `SimpleHandler`, `SimpleHandlerBuilder` is constructed from an unnormalized [builder function](Architecture-Constructs#builder) that yields a simple handler function of provided simple types.

### Definer

```javascript
simpleHandlerBuilder(simpleHandlerBuilderFunc, 
  inputType, outputType) => ExtensibleHandler
```

### Example

```javascript
import { simpleHandlerBuilder } from 'quiver-component'

var greeter = simpleHandlerBuilder(
  config => {
    var { greet='Hello' } = config
    return (args, name) => 
      greet + ', <b>' + name + '</b>'
  }, 
  'text', 'html')
```

The example above shows a greet handler with its greet word configurable from `config`.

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

The `HttpHandler` component is constructed from unnormalized [http handler function](Architecture-Constructs#http-handler). Calling `loadHandler()` on a http handler component should yield a http handler, if the handler loader is not overridden.

### Definer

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

The `HttpHandlerBuilder` component is constructed from unnormalized builder function that returns unnormalized http handler function.

### Definer

```javascript
httpHandlerBuilder(httpHandlerBuilderFunc) => ExtensibleHandler
```

## Handleable

```javascript
class Handleable extends... ExtensibleHandler {
  constructor(handleableObj, options={})
}
```

The `Handleable` component trivially wraps around [handleable object](Architecture-Constructs#handleable) that contains _normalized_ handler functions. NO conversion or normalization will be made on the handleable object.

### Definer

```javascript
handleable(handleableObj) => ExtensibleHandler
```

## HandleableBuilder

```javascript
class HandleableBuilder extends... ExtensibleHandler {
  constructor(handleableBuilderFunc, options={})
}
```

The `HandleableBuilder` component is made from _unnormalized_ [builder function](Architecture-Constructs#builder) that yields [handleable object](Architecture-Constructs#handleable) containing _normalized_ handler functions. No conversion or normalization will be made on the returned handleable object from the builder function.

### Definer

```javascript
handleableBuilder(handleableBuilderFunc) => ExtensibleHandler
```