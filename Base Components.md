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

## Handler Component

```javascript
class HandlerComponent extends ExtensibleComponent {
  abstract toHandleableBuilder() :: HandleableBuilder

  loadHandler(config) => Promise<handler>

  get defaultLoader :: handleableLoader
}
```

### handlerComponent.toHandleableBuilder()

### handlerComponent.loadHandler

### handlerComponent.defaultLoader

## Middleware Component

```javascript
class MiddlewareComponent extends ExtensibleComponent {
  abstract toHandleableMiddleware()
}
```

## Extensible Handler

```javascript
class ExtensibleHandler extends HandlerComponent {
  abstract get mainHandleableBuilder

  addMiddleware(middlewareComponent) => this

  get handleableBuilder
}
```

## Extensible Middleware

```javascript
class ExtensibleMiddleware extends MiddlewareComponent {
  abstract get mainHandleableMiddleware

  addMiddleware(middlewareComponent) => this

  get handleableMiddleware
}
```