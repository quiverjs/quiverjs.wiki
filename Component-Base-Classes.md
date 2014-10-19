## Component

```javascript
class Component {
  id :: Symbol

  subComponents :: Object

  makePrivate(privateTable={}) => Component

  privatize(privateInstance, privateTable)
}
```

### component.id

### component.subComponents

### component.makePrivate()

### component.privatize()

## Handler Component

```javascript
class HandlerComponent extends Component {
  abstract get handleableBuilder()

  loadHandler(config) => Promise<handler>

  handlerLoader :: handleableLoader
}
```

### handlerComponent.handleableBuilder

### handlerComponent.loadHandler

### handlerComponent.handlerLoader

## Middleware Component

```javascript
class MiddlewareComponent extends Component {
  abstract get handleableMiddleware()
}
```

## Extensible Handler

```javascript
class ExtensibleHandler extends HandlerComponent {
  abstract get mainHandleableBuilder()

  addMiddleware(middlewareComponent) => this

  get handleableBuilder()
}
```

## Extensible Middleware

```javascript
class ExtensibleMiddleware extends MiddlewareComponent {
  abstract get mainHandleableMiddleware()

  addMiddleware(middlewareComponent) => this

  get handleableMiddleware()
}
```