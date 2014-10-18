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
}
```

## Middleware Component

```javascript
class MiddlewareComponent extends Component {
  get handleableMiddleware()
}
```