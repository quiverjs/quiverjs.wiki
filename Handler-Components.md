## Table of Contents

  - [Simple Handler](#simple-handler)

## Simple Handler

```javascript
simpleHandlerFunc(args, body :: InputType) => 
  Promise?<OutputType>
```

```javascript
class SimpleHandler extends... ExtensibleHandler {
  constructor(simpleHandlerFunc, 
    inputType, outputType, options={})

  handlerLoader :: simpleHandlerLoader(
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

  handlerLoader :: simpleHandlerLoader(
    inputType, outputType)
}
```


```javascript
simpleHandlerBuilder(simpleHandlerBuilderFunc, 
  inputType, outputType) => HandlerComponent
```