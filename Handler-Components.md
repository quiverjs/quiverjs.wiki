## Stream Handler

```javascript
function simpleHandlerFunc(args, body :: InputType) => Promise?<OutputType>

class SimpleHandler {
  constructor(simpleHandlerFunc, inputType, outputType, options={})
}

simpleHandler(simpleHandlerFunc, inputType, outputType) => SimpleHandler
```