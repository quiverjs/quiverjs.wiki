## Table of Contents

  - [Introduction](#introduction)
  - [Route Types](#route-types)
  - [Router](#router)
  - [Method Router](#method-router)
  - [Route List](#route-list)
  - [Route](#route)

## Introduction

The router component is a common building block in Quiver to combine multiple [handler components](Handler-Components) together and expose them as a single API endpoint. Router is just another handler component, and user don't necessary need to use Quiver's built in router to perform routing. But because routing is so essential in web applications, Quiver provides the router as built in component to make things easy.

Router has a _dual-handler_ type, i.e. it can be loaded as either stream or http handler. Routing is mainly done based on the path and http method. Both stream and http handler can be attached to a route, with stream handler be implicitly converted into http handler. The stream router can only be used to access stream handlers, while http router can be used to access both kinds of routes.

## Route Types

### Static Route

```javascript
staticRoute(staticPath)
```

### Dynamic Route

```javascript
matcher(path) => args?
```

```javascript
matcher(path, args)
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
MethodMap :: {
  get :: HandlerComponent,
  post :: HandlerComponent,
  ...
}

RouteHandler :: HandlerComponent || MethodMap

class Router extends ExtensibleHandler {
  constructor(options={})

  staticRoute(staticPath, routeHandler) => this
  
  paramRoute(paramPath, routeHandler) => this

  regexRoute(regex, matchFields, routeHandler) => this

  dynamicRoute(matcher, routeHandler) => this

  defaultRoute(routeHandler) => this

  routeList(routeList) => this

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

## Method Router

```javascript
class MethodRouter extends HttpHandlerBuilder {
  constructor(methodMap)
}
```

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
StaticRouteSpec :: {
  routeType: 'static',
  path :: string
}

DynamicRouteSpec :: {
  routeType: 'dynamic',
  matcher(path, args)
}

RouteSpec :: StaticRouteSpec || DynamicRouteSpec

class Route extends Component {
  constructor(routeHandler, options={})

  get routeSpec :: RouteSpec
  get handlerComponent :: HandlerComponent
}
```