## Component

```javascript
class Component {
  constructor(options={})

  get id :: Symbol

  get isQuiverComponent :: true

  get subComponents :: Object

  factory() => ComponentFactory

  each(iteratee)

  map(mapper)

  implement(componentMap)

  fork(forkTable={}) => Component

 protected:
  clone()

  doMap(target, mapper)
}
```

### component.id

### component.isQuiverComponent

### component.subComponents

### component.factory()

### component.each()

### component.map()

### component.implement()

### component.clone()

### component.fork()

### component.doMap()

## Extensible Component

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