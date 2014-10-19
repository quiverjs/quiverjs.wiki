## Simple Handler

```javascript
function simpleHandlerFunc(args, body :: InputType) => 
  Promise?<OutputType>

class SimpleHandler extends... ExtensibleHandler {
  constructor(simpleHandlerFunc, 
    inputType, outputType, options={})

  handlerLoader :: simpleHandlerLoader(
    inputType, outputType)
}

simpleHandler(simpleHandlerFunc, inputType, outputType) => 
  SimpleHandler
```