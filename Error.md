The [`quiver-error`](https://github.com/quiverjs/quiver-error) package provides a helper function to create errors containing HTTP error codes.

```bash
$ npm install quiver-error
```

## error()

```javascript
error(code, message) => Error
```

`error()` is a simple wrapper around `new Error()`. It also accepts an error code as first parameter for the purpose of formatting the error in HTTP responses.

```javascript
err.errorCode :: int
```

It is common practice for http Filters to catch errors rejected from the inner http handler. It would get the error code from the `errorCode` attribute or default it to status 500, and then format appropriate HTTP response according to the error code.

An error object SHOULD only have 4XX or 5XX error code. Any other custom errors will be ignored by the outermost error handler and the server would return status 500 instead.

### Example

```javascript
var readFile = (filePath) => {
  ...
  return Promise.reject(
    error(404, 'Not Found'))
}
```

`error()` is usually used together with `Promise.reject()` or `throw()`.