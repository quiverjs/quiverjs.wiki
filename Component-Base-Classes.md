## Component

```javascript
class Component {
  get id() => Symbol

  makePrivate(privateTable={}) => Component
}
```

## Handler Component

```javascript
class HandlerComponent extends Component {
  get handleableBuilder()

  loadHandler(config) => Promise<handler>
}
```

## Middleware Component

```javascript
class MiddlewareComponent extends Component {
  get handleableMiddleware()
}
```