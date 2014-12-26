## Table of Contents

  - [Introduction](#introduction)
  - [Handleable Middleware](#handleable-middleware)
  - [Input Handler Middleware](#input-handler-middleware)
  - [Config Middleware](#config-middleware)
  - [Config Override Middleware](#config-override-middleware)
  - [Config Alias Middleware](#config-alias-middleware)

## Introduction

The [middleware](Architecture-Constructs#middleware) components are often used to intercept and inject configs before passing to the actual builders. Although middlewares can technically intercept both config and handler results, in practice only one interception is needed and the latter interception of handler results are grouped as [filter components](Filter-Components).

### Config Side Effects

The Quiver component system allow components to have complex dependencies with other components. However at configuration time the actual handler loading of subcomponents is non-deterministic depending on the exact component graph. Because of this middlewares that modify the config have to be wary when modifying config parameters that multiple components depend on.

Take for example two handler components `A` and `B` that both depend on `config.foo`. If `A` depends on `B` and `A` also happens to have a middleware that modifies `config.foo`, then `B` could be configured with the new `config.foo` value, or it could be configured with the old value. It all depends on whether the middleware that modifies `config.foo` come before the middleware that loads `B`, or whether `B` was already loaded at earlier time before `A` itself is loaded.

The simplest solution to this is to avoid writing middlewares that change shared config keys. In general middlewares usually write value to a config key only when it is undefined, i.e. middleware should only inject configuration values that are not yet defined. 

Another common technique is to store the actual config at some unique location, such as in a symbol key or `config.global`, and then alias it to a transiant short config key right before the target handler is loaded. In such case the value of the short config key keeps changing throughout each component loading, but the component always get the right value regardless of naming collisions.

## Extensible Middleware

```javascript
class ExtensibleMiddleware extends ExtensibleComponent {
  toHandleableMiddleware() => HandleableMiddlewareFunc

  toMainHandleableMiddleware() => HandleableMiddlewareFunc

  get isMiddlewareComponent :: true
}
```

### extensibleMiddleware.toHandleableMiddleware()

### extensibleMiddleware.toMainHandleableMiddleware()

### extensibleMiddleware.isMiddlewareComponent


## Handleable Middleware

```javascript
handleableBuilder(config) => Promise<handleable>
```

```javascript
handleableMiddlewareFunc(config, handleableBuilder) => 
  Promise?<handleable>
```

```javascript
class HandleableMiddleware extends... ExtensibleMiddleware {
  constructor(handleableMiddlewareFunc, options={})
}
```

The `HandleableMiddleware` component is constructed from [unnormalized](Component-System#function-normalization) [middleware function](Architecture-Constructs#middleware). The middleware function accepts a _normalized_ [handleable builder function](Architecture-Constructs#handleable-builder) that return promises that yield [handleables](Architecture-Constructs#handleable) containing _normalized_ handler functions.

The middleware function MAY skip the original handleable builder function and immediately return a handleable result. Regardless, the handleable MUST contain normalized handler functions and no normalization or conversion is done on the returned handleable.

### Definer

```javascript
handleableMiddleware(handleableMiddlewareFunc) => 
  ExtensibleMiddleware
```

## Input Handler Middleware

```javascript
class InputHandlerMiddleware extends... ExtensibleMiddleware {
  constructor(handlerComponent, configKey, options={})
}
```

The `InputHandlerMiddleware` is a higher order component that takes a handler component and loads it to `config[configKey]` during handler loading time. This is the core middleware to allow handler and middleware components to have dependency on another handler component.

### options.handlerLoader

By default input handler middleware loads the handler component by calling `handlerComponent.loadHandler()`. As a result the loaded handler should be of the same type as when the handler component is defined. The loader can be overloaded by supplying a `handlerLoader` value to `options` when defining the middleware.

### Config Key

The input handler middleware ignores any existing value in `config[configKey]` and always override it with the loaded handler. The actual handler loaders always load only one instance of the handler component and cache them at the config-global handler table.

### Definer

```javascript
inputHandlerMiddleware(handlerComponent, configKey, options) =>
  ExtensibleMiddleware
```

### Example

```javascript
import { async } from 'quiver-promise'

import { 
  simpleHandler, 
  simpleHandlerBuilder,
  inputHandlerMiddleware 
} from 'quiver-component'

var clock = simpleHandler(
  args => new Date().toString(),
  'void', 'text')

var clockMiddleware = inputHandlerMiddleware(
  clock, 'clockHandler')

var main = simpleHandlerBuilder(
  config => {
    var { clockHandler } = config

    return async(function*(args, name) {
      var time = yield clockHandler({})

      return 'Hello, ' + name + '. ' +
        'The time now is ' + time + '.'
    })
  },
  'text', 'text')
  .addMiddleware(clockMiddleware)
```

The above example shows two handler component `clock` and `main`, with the `main` handler depends on the `clock` handler. A `clockMiddleware` is defined to load the `clock` handler into `config.clockHandler`. The `main` handler then defines a builder function to capture the clock handler stored in config. The builder then returns an [async generator](Promises#async) handler function. For each request the handler function calls the clock handler to get the time and add the time to the result body.

### Manual Loading

Users SHOULD NOT manually load other handlers without using input handler middleware. Due to the [component privatization](Component-Privatization) mechanism, hard-coding the handler loading will cause all private copy of the components to load the same instance of the handler component and may cause unintended side effects.

```javascript
var clock = simpleHandler(...)

// Manual loading of handler components
// is NOT allowed
var main = simpleHandlerBuilder(
  async(function*(config) {
    var clock = yield clock(config)
    ...
  }),
  ...)
```

## Config Middleware

```javascript
configHandler(config) => Promise?<config?>
```

```javascript
class ConfigMiddleware extends ExtensibleMiddleware {
  constructor(configHandler, options={})
}
```

The `ConfigMiddleware` component simplifies the manipulation of config by accepting a config handler and converts it into a handleable middleware. The config handler function accepts a config and may return a new config to replace the original config. If the handler returns undefined value, the original config is passed on to the builder. The function may return its value either immediately or as promises.

If the config handler replaces the original object, it MUST use the [`moveConfigGlobal()`](Config#global) function to move global values to the new config object.

### Conversion

```javascript
var configHandlerToMiddleware = configHandler =>
  (config, builder) =>
    new Promise(resolve =>
      resolve(configHandler(config)))
    .then((newConfig=config) =>
      builder(newConfig))
```

Conversion from config handler to middleware function is straight forward. The middleware first calls the config handler and then pass the modified config to the original builder. The middleware is also _universal_ since it does not modify the handler result and thus can be used with any kind of builder.

### Definer

```javascript
configMiddleware(configHandler) => ExtensibleMiddleware
```

### Example

```javascript
import { configMiddleware } from 'quiver-component'

var databaseMiddleware = configMiddleware(
  config => {
    var { dbUsername, dbPassword } = config

    return connectDb(dbUsername, dbPassword)
    .then(db => {
      config.db = db
    })
  })
```

The above example shows a simple database middleware that asynchronously connects a database instance base on the database credentials in config. It is common to write config middlewares that takes in more primitive config values and inject structured objects into config so that the main application logic can access dependencies more easily without worrying about instantiation of custom dependencies.

## Config Override Middleware

```javascript
overrideConfig :: {
  key: newValue,
  ...
}
```

```javascript
class ConfigOverrideMiddleware extends... ConfigMiddleware {
  constructor(overrideConfig, options={})
}
```

The `ConfigOverrideMiddleware` component creates middleware that overrides config values static values specified during component construction. This in effect creates static binding on config values and make the target component non-configurable.

The config override middleware is often use to partially bind some config values to specialize the behavior of components. It can also be used to temporary reduce the number of config parameters if some config values are already known beforehand.

### Definer

```javascript
configOverrideMiddleware(overrideConfig) => ExtensibleMiddleware
```

### Example

```javascript
import {
  simpleHandlerBuilder,
  configOverrideMiddleware
} from 'quiver-component'

var greetHi = configOverrideMiddleware({
  greet: 'Hi'
})

var greet = simpleHandlerBuilder(
  config => {
    // greet value is always 'Hi'
    var { greet='Hello' } = config

    return (args, name) => 
      greet + ', ' + name
  },
  'text', 'text')
  .addMiddleware(greetHi)

...

var config = {
  greet: 'Yo'
}

greet.loadHandler(config)
.then(handler => {
  // handler always use greet word 'Hi'
  // regardless of config
  ...
})
```

The above example shows a greet handler component extended with its incoming `config.greet` value binded with the value 'Hi'. This "freezes" the greet handler and make its greet word unconfigurable.

## Config Alias Middleware

```javascript
aliasConfig :: {
  oldKey: newKey,
  ...
}
```

```javascript
class ConfigAliasMiddleware extends... ConfigMiddleware {
  constructor(aliasConfig, options={})
}
```

The `ConfigAliasMiddleware` component gives a way to alias a config key so that users can specify config on a different key than the inner builder expects. This is useful for redefining the API on how components are built independent of how the components are implemented.

The config alias middleware is also useful when making [private copies](Component-Privatization) and make each of the private components configured differently.

The middleware constructor accepts a table with the keys as the original keys and the values as the aliased keys. When the middleware is called, it go through each aliases and assign `config[originalKey] = config[aliasKey]`. Since the value at `config[originalKey]` is overridden, user should make sure that the original key contains only [transient value](Config#transient) and not cause side effects to unrelated components.

### Definer

```javascript
configAliasMiddleware(aliasConfig) => ExtensibleMiddleware
```

### Example

```javascript
import {
  streamHandlerBuilder,
  configAliasMiddleware
} from 'quiver-component'

var fileHandler = streamHandlerBuilder(
  config => {
    // serve files resided on given directory
    var { filePath } = config
    ...
  })

var imagePathAlias = configAliasMiddleware({
  filePath: 'imagePath'
})

var documentPathAlias = configAliasMiddleware({
  filePath: 'docPath'
})

var imageFileHandler = fileHandler.makePrivate()
  .addMiddleware(imagePathAlias)

var documentFileHandler = fileHandler.makePrivate()
  .addMiddleware(documentPathAlias)

...

var config = {
  imagePath: '~/Pictures',
  docPath: '~/Documents'
}

...
```

The above example shows a practical use case of making [private copies](Component-Privatization) a file handler and specialize them to serve different file directories. The result are two new handlers that serve files specified in `config.imagePath` and `config.docPath` instead of `config.filePath`. 

For instance in `imageFileHandler`, the config alias middleware writes the value in `config.imagePath` into `config.filePath`. So when the main file handler builder gets the config and reads `config.filePath`, it would contain the value `'~/Pictures'` which makes the file handler serves the image directory.