## Table of Contents

  - [Introduction](#introduction)
  - [Route Types](#route-types)
  - [Router](#router)
  - [Route Handler Conversion](#route-handler-conversion)
  - [Route List](#route-list)
  - [Route](#route)
  - [Route Index](#route-index)

## Introduction

## Route Types

### Static Route

```javascript
staticRoute(staticPath)
```

### Dynamic Route

```javascript
matcher(path) => args?
```

### Param Route

```javascript
paramRoute(paramPath) => matcher
```

```javascript
var matcher = paramRoute('/greet/:name')

matcher('/greet/john') => { name: 'john' }
matcher('/greet/jane') => { name: 'jane' }
matcher('/other/path') => null
```

#### Rest Path

```javascript
var matcher = paramRoute('/user/:id/:restpath')

matcher('/user/john/posts') => { 
  id: 'john', 
  path: '/posts' 
}

matcher('/user/jane/profile/friends') => { 
  id: 'jane', 
  path: '/profile/friends' 
}
```

### Regex Route

```javascript
regexRoute(regex, matchFields) => matcher
```

```javascript
var matcher = regexRoute(/^\/user\/(\w+)(\/.*)$/, ['id', 'path'])
```

## Router

```javascript
routeHandler :: union {
  Router,
  HandlerComponent,
  {
    get :: HandlerComponent,
    post :: HandlerComponent,
    ...
  }
}

class Router extends ExtensibleHandler {
  constructor(options={})

  staticRoute(staticPath, routeHandler) => this
  
  paramRoute(paramPath, routeHandler) => this

  regexRoute(regex, matchFields, routeHandler) => this

  dynamicRoute(matcher, routeHandler) => this

  defaultRoute(routeHandler) => this

  addRouteList(routeList) => this

  addRoute(routeComponent) => this
}
```

### Example

```javascript
import { router } from 'quiver-component'
import { fooHandler } from './foo'
import { barGetHandler, barPostHandler } from './bar'
import { bazRouter } from './baz'

var main = router()
  .staticRoute('/foo', {
    get: fooHandler
  })
  .paramRoute('/bar/:id', {
    get: barGetHandler,
    post: barPostHandler
  })
  .paramRoute('/baz/:restpath', bazRouter)
```

## Route Handler Conversion

## Route List

```javascript
class RouteList extends Component {
  staticRoute(staticPath, routeHandler) => this
  
  paramRoute(paramPath, routeHandler) => this

  regexRoute(regex, matchFields, routeHandler) => this

  dynamicRoute(matcher, routeHandler) => this

  addRoute(routeComponent) => this

  buildRoutes(config, routeIndex)
}
```

## Route

```javascript
class Route extends Component {
  constructor(handlerComponent, options={})

  abstract addRoute(routeIndexer, handler)
}
```

## Route Index

```javascript
RouteIndex :: {
  staticRoutes: {
    '/static/path': handler,
    ...
  },
  dynamicRoutes: [
    { matcher, handler },
    ...
  ]
}
```

```javascript
RouteIndexer :: {
  addStaticRoute(path, handleable)

  addDynamicRoute(matcher, handleable)

  setDefaultRoute(handleable)

  stream :: RouteIndex
  http :: RouteIndex
}
```