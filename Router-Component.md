## Table of Contents

  - [Route Types](#route-types)
  - [Router](#router)
  - [Route List](#route-list)
  - [Route](#route)
  - [Route Index](#route-index)

## Route Types

### Static Route

### Param Route

### Regex Route

### Dynamic Route


## Router

```javascript
class Router extends ExtensibleHandler {
  constructor(options={})

  addRouteList(routeList) => this

  setDefaultHandler(handlerComponent) => this

  addRoute(routeComponent) => this

  addStaticRoute(handlerComponent, staticPath) => this
  
  addParamRoute(handlerComponent, paramPath) => this

  addRegexRoute(handlerComponent, regex, matchFields) => this

  addDynamicRoute(handlerComponent, matcher) => this

}
```

## Route List

```javascript
class RouteList extends Component {
  addRoute(routeComponent) => this

  addStaticRoute(handlerComponent, staticPath) => this
  
  addParamRoute(handlerComponent, paramPath) => this

  addRegexRoute(handlerComponent, regex, matchFields) => this

  addDynamicRoute(handlerComponent, matcher) => this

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
RouteIndexer :: {
  addStaticRoute(path, handleable)

  addDynamicRoute(matcher, handleable)

  setDefaultRoute(handleable)

  stream :: RouteIndex
  http :: RouteIndex
}
```