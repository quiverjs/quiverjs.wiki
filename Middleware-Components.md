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
handleableMiddleware(handleableMiddlewareFunc) => ExtensibleMiddleware
```

## Input Handler Middleware

## Config Override Middleware

## Config Alias Middleware