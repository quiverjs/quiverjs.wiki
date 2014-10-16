# Table of Contents

  - [Abstract Base Classes](#abstract-base-classes)
    - [Component](#component)
    - [Handler Component](#handler-component)
    - [Middleware Component](#middleware-component)
  - [Handler Components](#handler-components)
    - [Simple Handler](#simple-handler)

# Abstract Base Classes

## Component

```javascript
component.id :: Symbol
```

```javascript
component.makePrivate(privateTable={}) => Component
```

## Handler Component

```javascript
handlerComponent.handleableBuilder :: handleableBuilder
```

```javascript
handlerComponent.addMiddleware(middlewareComponent) => 
  handlerComponent
```

```javascript
handlerComponent.loadHandler(config) => Promise<handler>
```

## Middleware Component

```javascript
middlewareComponent.get handleableMiddleware() => 
  handleableMiddleware

middlewareComponent.addMiddleware(middlewareComponent) => 
  middlewareComponent
```

# Handler Components

## Simple Handler

```javascript
simpleHandler(args, InputType input) => Promise<OutputType>
```

## Simple Handler Builder

```javascript
simpleHandlerBuilder(config) => Promise<simpleHandler>
```

## Stream Handler

```javascript
streamHandler(args, inputStreamable) => 
  Promise<resultStreamable>
```

## Stream Handler Builder

```javascript
streamHandlerBuilder(config) => Promise<streamHandler>
```

## Http Handler

```javascript
httpHandler(requestHead, requestStreamable) =>
  Promise<[responseHead, responseStreamable]>
```

## Http Handler Builder

```javascript
httpHandlerBuilder(config) => Promise<httpHandler>
```

## Handleable

```javascript
handleable = {
  streamHandler,
  httpHandler,
  ...
}
```

## Handleable Builder

```javascript
handleableBuilder(config) => Promise<handleable>
```

# Router Handler

## Router

```javascript
var router = new Router()
```

## Route List

```javascript
var routeList = new routeList()
```

## Static Route

```javascript
router.addStaticRoute(handlerComponent, String staticPath) => router
```

## Param Route

```javascript
router.addParamRoute(handlerComponent, String paramRoute) => router
```

## Regex Route

```javascript
router.addRegexRoute(handlerComponent, regex, matchFields[]) => router
```

## Dynamic Route

```javascript
router.addDynamicRoute(handlerComponent, matcher) => router

matcher(String path, args) => Bool matched
```

## Default Route

```javascript
router.setDefaultHandler(handlerComponent) => router
```

# Filter Components

## Stream Filter

```javascript
streamFilter(config, streamHandler) => Promise<streamHandler>
```

## Args Filter

```javascript
argsFilter(args) => Promise<args>
```

## Args Builder Filter

```javascript
argsBuilderFilter(config) => argsFilter
```

## Error Filter

```javascript
errorFilter(error) => Promise<resultStreamable>
```

## Transform Filter

```javascript
var filter = new TransformFilter(handlerComponent, transformMode)
```

## Http Filter

```javascript
httpFilter(config, httpHandler) => Promise<httpHandler>
```

## Handleable Filter

```javascript
handleableFilter(config, handleable) => Promise<handleable>
```

# Middleware Components

## Input Handler Middleware

```javascript
var middleware = new InputHandlerMiddleware(
  handlerComponent, String toConfig, options)
```

## Config Middleware

```javascript
configMiddleware(config) => Promise<config>
```

## Config Override Middleware

```javascript
var middleware = new ConfigOverrideMiddleware({
  key: newValue
})
```

## Config Alias Middleware

```javascript
var middleware = new ConfigAliasMiddleware({
  originalKey: 'newKey'
})
```