```javascript
class ExtensibleComponent extends Component {
  constructor(options={})

  toExtendMiddleware() => HandleableMiddlewareFunc

  addMiddleware(middlewareComponent) => this

  middleware(middlewareComponent) => this

  get middlewareComponents :: MiddlewareComponent[]

  inputHandler(handlerComponent, configKey, options={}) => this

  inputHandlers(handlerMap) => this

  configOverride(overrideMap) => this

  configAlias(aliasMap) => this
}
```

### extensibleComponent.toExtendMiddleware()

### extensibleComponent.addMiddleware()
### extensibleComponent.middleware()

### extensibleComponent.middlewareComponents