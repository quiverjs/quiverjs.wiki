## Component

```javascript
class Component {
  get id() => Symbol

  get subComponents() => Object

  makePrivate(privateTable={}) => Component

  privatize(privateInstance, privateTable)
}
```

### Component.prototype.get id()

### Component.prototype.get subComponents()

### Component.prototype.makePrivate()

### Component.prototype.privatize()

## Handler Component

```javascript
class HandlerComponent extends Component {
  abstract get handleableBuilder()

  loadHandler(config) => Promise<handler>
}
```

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