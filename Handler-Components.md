## Simple Handler

```javascript
function simpleHandlerFunc(args, body :: InputType) => 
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
  SimpleHandler
```