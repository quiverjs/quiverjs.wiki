# Component

```javascript
component.get id() => Symbol
```

```javascript
component.makePrivate(privateTable={}) => Component
```

## Handler Component

```javascript
handlerComponent.get handleableBuilder() => handleableBuilder
```

## Middleware Component

```javascript
middlewareComponent.get handleableMiddleware() => handleableMiddleware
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

## Route List

## Static Route

## Param Route

## Regex Route

## Dynamic Route

# Filter Components

## Stream Filter

## Args Filter

## Args Builder Filter

## Error Filter

## Transform Filter

## Http Filter

## Handleable Filter

# Middleware Components

## Input Handler Middleware

## Config Middleware

## Config Override Middleware

## Config Alias Middleware