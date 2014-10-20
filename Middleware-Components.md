## Table of Contents

  - [Introduction](#introduction)
  - [Handleable Middleware](#handleable-middleware)
  - [Input Handler Middleware](#input-handler-middleware)
  - [Config Override Middleware](#config-override-middleware)
  - [Config Alias Middleware](#config-alias-middleware)

## Introduction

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

var main = simpleHandlerBuilder(
  config => {
    var { clock } = config

    return async(function*(args, name) {
      var time = yield clock({})
      return 'Hello, ' + name + '. ' +
        'The time now is ' + time + '.'
    })
  },
  'text', 'text)
```

## Config Override Middleware

## Config Alias Middleware