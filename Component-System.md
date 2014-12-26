## Table of Contents

  - [Introduction](#introduction)
  - [Component Constructs](#component-constructs)
  - [Component Classes](#component-classes)
  - [Component Definer](#component-definer)
  - [Function Normalization](#function-normalization)
  - [Component Privatization](Component-Privatization)

## Introduction

```bash
$ npm install quiver-component
```

The [`quiver-component`](https://github.com/quiverjs/quiver-component) package implements a component system to organize [architecture construct](Architecture-Constructs) functions into components. The component system allows components to have complex dependencies defined declaratively.

## Component Constructs

  - [Base Component](Base-Component)
  - [Handler Components](Handler-Components)
  - [Filter Components](Filter-Components)
  - [Middleware Components](Middleware-Components)
  - [Router Component](Router-Component)
  - [Abstract Component](Abstract-Component)
  - [Bundle Component](Bundle-Component)

## Component Classes

Each component types in Quiver is represented by a component class inheriting from the [`Component`](Base-Components#component) class. For expressiveness in exchange of ambiguity, the component classes are named the same as the architecture constructs they built from, except with first letter in upper case.

Other than that, for simplicity in documentation, the component classes use the pseudo-keyword `extends...` to indicate that the component class is indirectly inherited from the given parent class. This is because the direct parent class is really implementation details and can potentially cause confusion to newcomers.

### Example

```javascript
// Strictly should be called StreamHandlerComponent
class StreamHandler extends... HandlerComponent { 
  ... 
}
```

As an example, the stream handler component class is called `StreamHandler` rather than `StreamHandlerComponent`. The class is indirectly inherited from the `HandlerComponent` class, with the direct parent class being non-relevant from documentation purpose.

## Component Definer

The Quiver component system is made of ES6 classes inherited from the root class `Component`. The conventional way to instantiate a class is by calling the `new` operator on the class object. Quiver however favors the classic factory pattern by exporting _component definer_ functions that act as thin wrapper around direct instantiation through `new`. This allows the component classes evolve independent of the component construction mechanism.

Quiver name the definer functions the same as the component classes except starting with lower case. This is to make the component API more expressive in the expense of potential confusion on ambiguous names. In practice Quiver functions are almost always wrapped around the component definer functions and rarely exist on their own. As a result there is a rare chance of naming collision in application code.

### Example

```javascript
// Strictly should be called defineStreamHandlerComponent()
streamHandler(...) => StreamHandler
```

As an example, the `quiver-component` library exports the `streamHandler()` function that is really a definer function that has the same signature as the `StreamHandler` constructor.

```javascript
// At architecture level, streamHandler is referred to this function
streamHandlerFunc(args, streamable) => Promise<streamable>
```

This can potentially be confused with the actual [streamHandler](Architecture-Constructs#stream-handler) architecture construct. In ambiguous context, the architecture constructs are postfixed with `Func` to indicate that they are the actual functions that are passed to the constructor.

## Function Normalization

The normalized Quiver [architecture functions](Architecture-Constructs), such as handlers and builders, always return their results wrapped in promises. This allows the functions to perform asynchronous operations before returning the results.

In practice the construct implementations often can return results immediately. In such cases it might be tedious and even error-prone to have to always call `Promise.resolve()` every time to wrap the immediate results in promises.

As a result the component system allow the implementation to return either immediate results or promises. The component classes will wrap around these _unnormalized_ functions and make them always return promises. The wrapper also catch any immediate exceptions thrown in the implementation and converts them into rejected promises.

To represent the denormalized functions, the return value of the function signature are written as `Promise?<result>`, with an additional question mark behind `Promise` to indicate it is optional to wrap the results as promises.

### Example

As an example, at architecture level the [stream handler](Architecture-Constructs#stream-handler) signature is as follow:

```javascript
streamHandler(args, streamable) => Promise<streamable>
```

While at the component system level, the name is postfixed with `Func` and may return immediate results or throw errors:

```javascript
streamHandlerFunc(args, streamable) => Promise?<streamable>
```