## Table of Contents

  - [Introduction](#introduction)
  - [Class Overview](#class-overview)
  - [extensibleComponent.addMiddleware()](#extensiblecomponentaddmiddleware)
  - [extensibleComponent.middlewareComponents](#extensiblecomponentmiddlewarecomponents)
  - [extensibleComponent.toExtendMiddleware()](#extensiblecomponenttoextendmiddleware)
  - [extensibleComponent.inputHandler()](#extensiblecomponentinputhandler)
  - [extensibleComponent.inputHandlers()](#extensiblecomponentinputhandlers)
  - [extensibleComponent.argsFilter()](#extensiblecomponentargsfilter)
  - [extensibleComponent.configOverride()](#extensiblecomponentconfigoverride)
  - [extensibleComponent.configAlias()](#extensiblecomponentconfigalias)

## Introduction

The `ExtensibleComponent` class enables component instances to add [middleware components](Middleware-Components) as its subcomponents. The middleware components can then be combined into a single [handleable middleware](Architecture-Constructs#middleware) that can be applied to other handler or middleware constructs.

## Class Overview

```javascript
class ExtensibleComponent extends Component {
  addMiddleware(middlewareComponent) => this

  middleware(middlewareComponent) => this

  get middlewareComponents :: MiddlewareComponent[]

  toExtendMiddleware() => HandleableMiddlewareFunc

  inputHandler(handlerComponent, configKey) => this

  inputHandlers(handlerMap) => this

  argsFilter(argsFilterFunc) => this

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

### extensibleComponent.inputHandler()

```javascript
extensibleComponent.inputHandler(handlerComponent, configKey) => this

// short hand for
extensibleComponent.middleware(
  inputHandlerMiddleware(handlerComponent, configKey))
```

Short hand for adding [input handler middleware component](Middleware-Components#input-handler-middleware)

### extensibleComponent.inputHandlers()

```javascript
extensibleComponent.inputHandler(handlerComponents) => this
```

Short hand for adding multiple input handler middleware components, with the key being the config key.

### extensibleComponent.argsFilter()

```javascript
function argsFilterFunc(args) => Promise?<args?>

extensibleComponent.argsFilter(argsFilterFunc) => this

// short hand for
extensibleComponent.middleware(argsFilter(argsFilterFunc)) => this
```

Short hand for adding an [args filter component](Filter-Components#args-filter)

### extensibleComponent.configOverride()

```javascript
extensibleComponent.configOverride(overrideMap) => this

// short hand for
extensibleComponent.middleware(configOverrideMiddleware(overrideMap))
```

Short hand for adding a [config override middleware component](Middleware-Components#config-override-middleware)

### extensibleComponent.configAlias()

```javascript
extensibleComponent.configAlias(aliasMap) => this

// short hand for
extensibleComponent.middleware(configAliasMiddleware(aliasMap))
```

Short hand for adding a [config alias middleware component](Middleware-Components#config-alias-middleware)