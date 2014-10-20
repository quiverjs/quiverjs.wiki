## Table of Contents

  - [Introduction](#introduction)
  - [Handleable Middleware](#handleable-middleware)
  - [Input Handler Middleware](#input-handler-middleware)
  - [Config Middleware](#config-middleware)
  - [Config Override Middleware](#config-override-middleware)
  - [Config Alias Middleware](#config-alias-middleware)

## Introduction

The [middleware](Architecture-Overview#middleware) components are often used to intercept and inject configs before passing to the actual builders. Although middlewares can technically intercept both config and handler results, in practice only one interception is needed and the latter interception of handler results are grouped as [filter components](Filter-Components).

### Config Side Effects

The Quiver component system allow components to have complex dependencies with other components. However at configuration time the actual handler loading of subcomponents is non-deterministic depending on the exact component graph. Because of this middlewares that modify the config have to be wary when modifying config parameters that multiple components depend on.

Take for example two handler components `A` and `B` that both depend on `config.foo`. If `A` depends on `B` and `A` also happens to have a middleware that modifies `config.foo`, then `B` could be configured with the new `config.foo` value, or it could be configured with the old value. It all depends on whether the middleware that modifies `config.foo` come before the middleware that loads `B`, or whether `B` was already loaded at earlier time before `A` itself is loaded.

The simplest solution to this is to avoid writing middlewares that change shared config keys. In general middlewares usually write value to a config key only when it is undefined, i.e. middleware should only inject configuration values that are not yet defined. 

Another common technique is to store the actual config at some unique location, such as in a symbol key or `config.global`, and then alias it to a transiant short config key right before the target handler is loaded. In such case the value of the short config key keeps changing throughout each component loading, but the component always get the right value regardless of naming collisions.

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

The `HandleableMiddleware` component is constructed from [unnormalized](Component-System#function-normalization) [middleware function](Architecture-Overview#middleware). The middleware function accepts a _normalized_ [handleable builder function](Architecture-Overview#handleable-builder) that return promises that yield [handleables](Architecture-Overview#handleable) containing _normalized_ handler functions.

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

### Definer

```javascript
inputHandlerMiddleware(handlerComponent, configKey) =>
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

## Config Middleware

```javascript
configHandler(config) => Promise?<config?>
```

```javascript
class ConfigMiddleware extends ExtensibleMiddleware {
  constructor(configHandler, options={})
}
```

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

### Definer

```javascript
configAliasMiddleware(aliasConfig) => ExtensibleMiddleware
```

### Example


```javascript
import {
  simpleHandlerBuilder,
  configAliasMiddleware
} from 'quiver-component'

var sayConfig = configAliasMiddleware({
  greet: 'say'
})

var greet = simpleHandlerBuilder(
  config => {
    // same value as config.say: 'Hi'
    var { greet='Hello' } = config

    return (args, name) => 
      greet + ', ' + name
  },
  'text', 'text')
  .addMiddleware(sayConfig)

...

var config = {
  say: 'Hi'
}

greet.loadHandler(config)
.then(handler => {
  // handler uses greet word 'hi' based on config.say
  ...
})
```