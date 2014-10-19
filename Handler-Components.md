## Simple Handler

```javascript
function simpleHandlerFunc(args, body :: InputType) => 
  Promise?<OutputType>

class SimpleHandler extends... HandlerComponent {
  constructor(simpleHandlerFunc, 
    inputType, outputType, options={})

  handlerLoader :: simpleHandlerLoader(
    inputType, outputType)
}

simpleHandler(simpleHandlerFunc, inputType, outputType) => 
  SimpleHandler
```