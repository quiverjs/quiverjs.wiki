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

```javascript
component.id :: Symbol
```

Every component has a component ID that uniquely identify the component. [ES6 Symbol](http://www.2ality.com/2014/12/es6-symbols.html) is used as the ID type to guarantee key uniqueness. It is used to identify loaded handler instances from `config` during loading time so that it is only loaded once. When a component is cloned or forked, the new component will get a different ID.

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