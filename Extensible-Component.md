## Table of Contents

  - [Introduction](#introduction)
  - [Class Overview](#class-overview)
  - [extensibleComponent.addMiddleware()](#extensiblecomponentaddmiddleware)
  - [extensibleComponent.middlewareComponents](#extensiblecomponentmiddlewarecomponents)
  - [extensibleComponent.toExtendMiddleware()](#extensiblecomponenttoextendmiddleware)

## Introduction

The `ExtensibleComponent` class enables component instances to add [middleware components](Middleware-Components) as its subcomponents. The middleware components can then be combined into a single [handleable middleware](Architecture-Constructs#middleware) that can be applied to other handler or middleware constructs.

## Class Overview

```javascript
class ExtensibleComponent extends Component {
  addMiddleware(middlewareComponent) => this

  middleware(middlewareComponent) => this

  get middlewareComponents :: MiddlewareComponent[]

  toExtendMiddleware() => HandleableMiddlewareFunc

  inputHandler(handlerComponent, configKey, options={}) => this

  inputHandlers(handlerMap) => this

  configOverride(overrideMap) => this

  configAlias(aliasMap) => this
}
```

### extensibleComponent.addMiddleware()
### extensibleComponent.middleware()

```javascript
extensibleComponent.addMiddleware(middlewareComponent) => this
```

Adds a middleware component to the end of the component's middleware list. The `.middleware()` method is a short hand alias to `.addMiddleware()`.

### extensibleComponent.middlewareComponents

```javascript
extensibleComponent.middlewareComponents => MiddlewareComponent[]
```

Get the array of middleware components added.

### extensibleComponent.toExtendMiddleware()

```javascript
function handeableMiddlewareFunc(config, handleableBuilderFunc) => 
  Promise<handleable>

extensibleComponent.toExtendMiddleware() => handeableMiddlewareFunc
```

Combines the [handleable middleware functions](Architecture-Constructs#handleable-middleware) of all middleware components and returns a single handleable middleware function.

