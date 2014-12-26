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

  clone()

  fork(forkTable={}) => Component

 protected:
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

  addMiddleware(middlewareComponent) => this

  middleware(middlewareComponent) => this

  toExtendMiddleware() => HandleableMiddleware

  get middlewareComponents :: MiddlewareComponent[]
}
```