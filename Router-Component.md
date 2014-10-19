## Router

```javascript
class Router extends... ExtensibleHandler {
  constructor(options={})

  addStaticRoute(handlerComponent, staticPath) => this
  
  addParamRoute(handlerComponent, paramPath) => this

  addRegexRoute(handlerComponent, regex, matchFields) => this

  addDynamicRoute(handlerComponent, matcher) => this
}
```