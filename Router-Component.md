## Table of Contents

  - [Introduction](#introduction)
  - [Path Routing](#path-routing)
    - [Static Route](#static-route)
    - [Dynamic Route](#dynamic-route)
    - [Param Route](#param-route)
    - [Regex Route](#regex-route)
  - [Method Routing](#method-routing)
  - [Router](#router)
  - [Route List](#route-list)
  - [Route](#route)

## Introduction

The router component is a common building block in Quiver to combine multiple [handler components](Handler-Components) together and expose them as a single API endpoint. Router is just another handler component, and user don't necessary need to use Quiver's built in router to perform routing. But because routing is so essential in web applications, Quiver provides the router as built in component to make things easy.

Router has a _dual-handler type_, i.e. it can be loaded as either stream or http handler. Routing is mainly done based on the path and http method. Both stream and http handler can be attached to a route, with stream handler be implicitly converted into http handler. The stream router can only be used to access stream handlers, while http router can be used to access both kinds of routes.

## Path Routing

Path routing is the first layer of routing. The routing decision is made based on `args.path` in the case of stream router, and `requestHead.path` for http router. There are two main types of routes - static and dynamic routing. 

Path routing does NOT consider key-value parameters such as query string. Such routing is against the RESTful API principles and user should consider third-party router components if necessary.

### Static Route

Static routing is based on exact match on the path string, and is optimized as table lookup using the path as key.

```javascript
staticRoute(staticPath)
```

### Dynamic Route

Dynamic routing is based on an array of matcher functions, which the router try to match the route by calling each matchers. The route match is based on the first matcher that returns a positive result. Dynamic routing might be slowed down based on the number of dynamic routes.

```javascript
// Conceptual signature
matcher(path) => matchedArgs?
```

The conceptual signature of matcher is as of above. The matcher is given a path string and returns a non-null object if the path is matched. The returned object contains the extracted parameters from the path, and is merged with the `args` for stream router, or `requestHead.args` for http router.

```javascript
// Implementation signature
matcher(path, args) => bool
```

In the actual implementation, to optimize away merge operations, the `args` object is passed as the second argument. With that the matcher function can assign extracted parameters directly and return a boolean matched result. The matcher function MUST NOT modify the args object if the path is NOT matched.

Quiver comes with two built-in types of common dynamic routes - param route and regex route. For ease of understanding in documentation, the conceptual matcher function signature is used to document different types of dynamic matchers.

### Param Route

```javascript
paramRoute(paramPath :: string) => matcher
```

The param route allow easy specification of parameterized paths in the form of string. The string path may contain named parameters prefixed with `:`, which the matcher would extract the part and assign it to `args` at the given key.

```javascript
var matcher = paramRoute('/greet/:name')

matcher('/greet/john') => { name: 'john' }
matcher('/greet/jane') => { name: 'jane' }
matcher('/other/path') => null
```

The param route also accepts a special `:restpath` parameter at the end, which will capture all remaining characters in path and assigned them as new path in `args.path`. Rest path parameter is especially useful for nested routing.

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
regexRoute(regex, matchFields :: array[string]) => matcher
```

The regex route is a dynamic matcher that matches a path based on given regex. It will then assign matched regex results to `args` based on the keys provided in the matchedFields array.

```javascript
var matcher = regexRoute(/^\/user\/(\w+)(\/.*)$/, ['id', 'path'])

matcher('/user/john/posts') => { 
  id: 'john', 
  path: '/posts' 
}
```

For example, the same param route example can be implemented as regex route, with the regular expression capturing the parameters and assign it to fields specified in matchedFields.

## Method Routing

Method routing is the second layer of routing and is orthogonal to path routing. Method routing is done with the `MethodRouter` component, which is a http handler that dispatch requests to its handler components based on http method.

```javascript
MethodMap :: {
  get :: HandlerComponent,
  post :: HandlerComponent,
  ...
}

class MethodRouter extends HttpHandlerBuilder {
  constructor(methodMap)
}
```

The method router is constructed from a method map, which contains case-insensitive methods as keys and handler components as value. Method dispatching is implicitly wrapped into a method router before passing to path routing as single handler component.

If the method router receives request containing method not found in its method table, it will return a 405 Method Not Allowed response. The method router also has a few built-in http features available, including proper handling of HEAD and OPTIONS request.

There is little need to construct a method router manually, as it is constructed implicitly when defining routes in the main router component.

## Router

`Router` is the main class that combines all path routing and method routing features together.

```javascript
RouteHandler :: HandlerComponent || MethodMap

class Router extends ExtensibleHandler {
  constructor(options={})

  staticRoute(staticPath, routeHandler) => this
  
  paramRoute(paramPath, routeHandler) => this

  regexRoute(regex, matchFields, routeHandler) => this

  dynamicRoute(matcher, routeHandler) => this

  defaultRoute(handlerComponent) => this

  routeList(routeList) => this

  addRoute(routeComponent) => this

  middleware(middlewareComponent) => this
}
```

The router addRoute methods are named according to the type of routes. In the final arguments the route handler may either be a handler component or a method map of handler components. In latter case the method map is converted into a [method router handler](#method-routing) and then indexed based on the path.

### router.staticRoute()

Adds a [static route](#static-route).

### router.paramRoute()

Adds a [param route](#param-route)

### router.regexRoute()

Adds a [regex route](#regex-route)

### router.dynamicRoute()

Adds a [dynamic route](#dynamic-route)

### router.defaultRoute()

Sets a default handler in case none of the route matches.

### router.routeList()

Adds a [route list](#route-list). All routes in the route list are merged with the main route list in the router.

### router.addRoute()

Adds a [custom route](#route) component.

### Definer

```javascript
router() => Router
makeRouter() => Router
```

The variable name `router` can be ambiguous when used in simple application that want to call a router as simply "router". To avoid such ambiguity, a second `makeRouter()` function is provided so that users can write 

````javascript
var router = makeRouter()
````

### Example

```javascript
import { router } from 'quiver-component'
import { homeHandler } from './home'
import { getUserHandler, editUserHandler } from './user'
import { apiRouter } from './api'

var main = router()
  .staticRoute('/', {
    get: homeHandler
  })
  .paramRoute('/user/:id', {
    get: getUserHandler,
    post: editUserHandler
  })
  .paramRoute('/api/:restpath', apiRouter)
```

The above example shows a router with 3 routes. The first route binds to the static root path `/` and uses `homeHandler` to serve only http GET request. The second route extracts the `id` parameter and dispatch GET and POST requests to different user handlers. The final route mounts another router handler and add the `/api` prefix to the inner routes.

## Route List

Other than `Router`, related handlers can be grouped together in a route list component. The routes can then be added as a group to different routers. This makes it easy to define complex routes by simply organizing groups of similar routes.

```javascript
class RouteList extends Component {
  staticRoute(staticPath, routeHandler) => this
  
  paramRoute(paramPath, routeHandler) => this

  regexRoute(regex, matchFields, routeHandler) => this

  dynamicRoute(matcher, routeHandler) => this

  addRoute(routeComponent) => this

  middleware(middlewareComponent) => this
}
```

A route list on its own cannot be instantiated into router handler. It has to be added to a router component using the `.routeList()` method.

Route list has another handy feature, which is to apply middleware to all handler components in a list. The middleware is applied to each individual handlers. Because the middleware does not affect handler components to other route lists, this is a nice way to specify "conditional" middleware such as "I want to apply this middleware to handlers in these routes, but not other"

### Example

```javascript
import { routeList, router } from 'quiver-component'

import { jsHandler } from './js-asset'
import { sassHandler } from './sass-asset'
import { cdnMiddleware } from './cdn'
import { apiHandler } from './api'
import { userHandler } from './user'
import { loggerMiddleware } from './log'

var assetRouteList = routeList()
  .paramRoute('/js/:restpath', jsHandler)
  .paramRoute('/css/:restpath', sassHandler)
  .middleware(cdnMiddleware)

var main = router()
  .paramRoute('/api/:restpath', apiHandler)
  .paramRoute('/user/:id', userHandler)
  .routeList(assetRouteList)
  .middleware(loggerMiddleware)
```

The above example shows a complex main router that include an asset route list. the `loggerMiddleware` is applied once on the router handler, which affects all subhandlers including `jsHandler` and `sassHandler`. However the `cdnMiddleware` is applied individually to only `jsHandler` and `sassHandler` respectively.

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