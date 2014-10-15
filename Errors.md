The [`quiver-error`](https://github.com/quiverjs/error) package provides a helper function to create errors containing HTTP error codes.

```bash
$ npm install quiver-error
```

## error()

```javascript
error(code, message) => Error
```

```javascript
err.errorCode :: int
```

### Example

```javascript
var readFile = (filePath) => {
  ...
  return Promise.reject(
    error(404, 'Not Found'))
}
```