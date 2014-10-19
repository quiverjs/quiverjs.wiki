## Component

```javascript
class Component {
  get id() => Symbol

  makePrivate(privateTable={}) => Component

  privatize(privateInstance, privateTable)

  get subComponents() => Object
}
```

### Component.prototype.get id()

### Component.prototype.makePrivate()

### Component.prototype.privatize()

### Component.prototype.get subComponents()

## Handler Component

```javascript
class HandlerComponent extends Component {
  abstract get handleableBuilder()

  loadHandler(config) => Promise<handler>
}
```

### HandlerComponent.prototype.get handleableBuilder()

### HandlerComponent.prototype.loadHandler()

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