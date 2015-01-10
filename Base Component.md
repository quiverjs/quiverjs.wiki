## Table of Contents
  - [Introduction](#introduction)
  - [Class Overview](#class-overview)
  - [component.id](#componentid)
  - [component.isQuiverComponent](#componentisquivercomponent)
  - [component.subComponents](#componentsubcomponents)
  - [component.each()](#componenteach)
  - [component.map()](#componentmap)
  - [component.clone()](#componentclone)
  - [component.fork()](#componentfork)
  - [component.factory()](#componentfactory)
  - [component.implement()](#componentimplement)
  - [component.doMap()](#componentdomap)

## Introduction

The Quiver component system is made of instances of `Component`. The `Component` base class is designed to be a data structure resembling a node inside a [directed acyclic graph](http://en.wikipedia.org/wiki/Directed_acyclic_graph). The key role of the `Component` class is to contain any number of subcomponents that are also instance of `Component`.

The `Component` base class provides various methods to manipulate its subcomponent graphs, including ways to create new and distinct copies of component graph.

The component system currently do _not_ support cyclic component graph. Creating cycling components might cause infinite loop. Runtime checks will be added in near future to raise errors when cyclic component graph is detected.

## Class Overview

```javascript
class Component {
  constructor(options={})

  get id :: Symbol

  get isQuiverComponent :: true

  get subComponents :: ObjectMap<Component>

  each(iteratee)

  map(mapper)

  clone()

  fork(forkTable={}) => Component

  factory() => ComponentFactory

  implement(componentMap)

 protected:
  doMap(target, mapper)
}
```

### component.id

```javascript
component.id :: Symbol
```

Every component has a component ID that uniquely identify the component. [ES6 Symbol](http://www.2ality.com/2014/12/es6-symbols.html) is used as the ID type to guarantee key uniqueness. It is used to identify loaded handler instances from `config` during loading time so that it is only loaded once. When a component is cloned or forked, the new component will get a different ID.

### component.isQuiverComponent

```javascript
component.isQuiverComponent :: true
```

This is a duck-typing check to see if an object is a quiver component. Objects having this set to true are expected to have the same methods and behaviors as the official `Component` class.

### component.subComponents

```javascript
component.subComponents :: ObjectMap<Component>
```

Get a map of subcomponents used inside a component. This is not meant to be exhaustive list of all subcomponents. For proper list of all subcomponents, use `component.each()`.

This is used as convenient place for subclasses to store sub-components. Subcomponents _should_ be stored in this map unless traversal methods `.each()` and `.doMap()` are overridden.

### component.each()

```javascript
function iteratee(Component)

component.each(iteratee)
```

Iterate through all subcomponents using an iteratee function.

### component.map()

```javascript
function mapper(component, mapTable) => Component

component.map(mapper, mapTable={}) => Component
```

[Status: Experimental]

Map all subcomponents by converting them into some other component. This is useful for component manipulation where we want to manipulate a component together with its subcomponents. The result of the map will return a new copy of the component containing the mapped subcomponents. The original component _should_ remain the same after mapping.

For example, let's say if we want to add a debug middleware to a component and all its subcomponents. We can use `.map()` to do something similar as follow:

```javascript
var debuggableComponent = component =>
  component.map(subComponent =>
    subComponent.middleware(debugMiddleware))
  .middleware(debugMiddleware)
```

The second argument `mapTable` passed to the mapper function is a mapping table that keep tracks mapping between the original component and mapped component. This is so that if a subcomponent is referenced multiple times at different places, the map table information will allow the component mapper to map that subcomponent into the same mapped instance.

The following example adds a debug middleware to all nested subcomponents of a component:

```javascript
var nestedDebuggableComponent = (component, mapTable={}) =>
  component.map(nestedDebuggableComponent, mapTable)
  .middleware(debugMiddleware)
```

The map table is forwarded to `component.map()`, which is then forwarded to the mapper function again. The same `mapTable` is forwarded recursively to every nested subcomponents, but the mapper function is called only once for each unique component.

### component.clone()

```javascript
component.clone() => Component
```

Creates a copy of a component that has a different ID. The cloning is done by simply `Object.create(component)` and assigning a new ID to it. The cloned component share the same subcomponents as the original. To create a complete copy of a component together with all its subcomponents, use `component.fork()`.

### component.fork()

```javascript
component.fork(forkTable={}) => Component
```

Creates a copy of a component together with all its subcomponents. The forked component have different identity from the original component and thus both can be loaded at the same time with no interference.

Viewing it as a graph, `component.fork()` returns a new graph that has the same structure as the original graph, that can then be modified independently.

An optional fork table can be passed in to allow the forked component to share the same forked subcomponent from other component. It is the same as the map table used in `component.map()`.

### component.factory()

```javascript
function componentFactory() => Component

component.factory() => componentFactory
```

Returns a function that creates a forked instance of the component every time it is called. This is often used when exporting a component to be used by third parties. Since every call to the factory function will return a different copy of the component, the component library can safely be used and modified by multiple users without them interfering with each others.

```javascript
// Original component is private and not exported
var customComponent = simpleHandler(...)

// Export factory function that makes a copy of the original component
export var makeCustomComponent = customComponent.factory()
```

### component.implement()

```javascript
component.implement(implTable :: ObjectMap<Component>)
```

Implements [abstract subcomponents](Abstract-Component) by providing an table containing the implementation mapping. This allows user declare dependencies to abstract component and wait for a concrete component to be "injected" later during application setup.

### component.doMap()

```javascript
// protected
component.doMap(target, mapper, mapTable)
```

For Component subclasses that contain subcomponents at custom location, they are required to override this method to call the map its subcomponents using the mapper provided.