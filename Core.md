## Introduction

```bash
$ npm install quiver-core
```

The [`quiver-core`](https://github.com/quiverjs/quiver-core) package is a meta npm package that includes the core quiver packages up to the `quiver-component` package. The main rational for `quiver-core` is to make it easy to install and manage versions of Quiver library packages by simply npm install the latest `quiver-core` package.

## Core Subpackages

Instead of requiring individual Quiver packages directly, users should load the modules at the subpath of `quiver-core`. For example, the `quiver-component` package can be loaded from `quiver-core/component`.

  - `traceur` -> `quiver-core/traceur`
  - [`quiver-error`](Error) -> `quiver-core/error`
  - `quiver-object` -> `quiver-core/object`
  - [`quiver-promise`](Promises) -> `quiver-core/promise`
  - `quiver-stream-channel` -> `quiver-core/stream-channel`
  - [`quiver-stream-util`](Stream-Utilities) -> `quiver-core/stream-util`
  - [`quiver-file-stream`](File-Streams) -> `quiver-core/file-stream`
  - `quiver-simple-handler` -> `quiver-core/simple-handler`
  - [`quiver-component`](Component-System) -> `quiver-core/component`

## Traceur

`quiver-core` also includes Traceur in its subpackages to make sure all Quiver libraries share the same installation of Traceur. Applications that use Quiver should load the Traceur module from `quiver-core/traceur` instead of installing and requiring `traceur` directly. This is to avoid conflicting versions of Traceur runtimes that might prevent the application from running properly. `quiver-core` also exports the `traceur` binary to allow the use of `traceur` command.