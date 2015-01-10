Quiver runs on [Traceur](https://github.com/google/traceur-compiler) to transpile ES6 code to ES5. Because of that developing Quiver applications is a bit more complicated, with the requirement to build and export your ES6 code before you can run them.

# Running Single File

If you just want to try out Quiver quickly, you can write your test code in ES6 and run them directly with the `traceur` commmand. This requires the `traceur` package to be npm installed globally.

```bash
$ npm install -g traceur
$ npm install quiver-core
```

After the installation your scripts can be run with `traceur` instead of `node`.

```bash
$ traceur test.js
```

## Bug

Note that Traceur 0.0.79 has a [bug](https://github.com/google/traceur-compiler/pull/1434) that prevents ES6 source files to run properly through the `traceur` command. This is expected to be fixed in 0.0.80, but for now all ES6 source files have to be manually transpiled to ES5 code before running with Node.

# Publishing ES5 code

To create reusable Quiver components, library authors have to transpile their code to ES5 before publishing them as npm packages. The current build work flow for Quiver libraries is as follow:

## Directory Structure

```
/
  index.js
  lib/
    component.js
  test/
    test.js
  es5/
    lib/
      component.js
    test/
      test.js
```

  - `lib/` - Contains the library source files written in ES6.
  - `test/` - Contains the unit test source files written in ES6.
  - `es5/` - Contains all transpiled ES5 code following the same source directory structures.
  - `index.js` - Entry point JS file in ES5 to load the transpiled ES5 library. It also loads the required `traceur` runtime library before the actual library code is loaded. The file content is typically as follow:

```javascript
/* index.js */
var traceur = require('traceur')
module.exports = require('./es5/lib/component.js')
```

## Compilation

```bash
$ traceur --dir lib es5/lib --modules commonjs
```