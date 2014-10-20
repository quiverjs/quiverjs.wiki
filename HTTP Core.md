```bash
$ npm install quiver-http
```

## Http Head

```javascript
class HttpHead {
  constructor(rawHead={})

  get headers :: Object

  get httpVersion :: string

  setHeader(header, value) => this

  getHeader(header) => string

  removeHeader(header)
}
```

## Request Head

```javascript
class RequestHead extends HttpHead {
  constructor({
    method='GET',
    url='/',
    headers={}
  })

  method :: string
  url :: string
  path :: string
  queryString :: string
  protocol :: string
  hostname :: string
  port :: string
  auth ::string

  get query :: Object
  get args :: Object
  get urlComponents :: Object

  setQuery(key, value)
  setArgs(key, value)
  
}
```

```javascript
requestHead.method => string

requestHead.url => string

requestHead.path => string

requestHead.queryString => string

requestHead.query => object

requestHead.setQuery(key, value)

requestHead.args => object

requestHead.protocol => string

requestHead.hostname => string

requestHead.port => string

requestHead.auth => string
```

## Response Head

```javascript
new ResponseHead({
  statusCode=200,
  headers={}
})
```

```javascript
responseHead.statusCode => int

responseHead.statusMessage => string
```

## Subrequest

```javascript
subrequest(requestHead, requestStream) => 
  Promise<[responseHead, responseStream]>

getRequest(url, requestStream) =>
  Promise<[responseHead, responseStream]>
```

## Handler

```javascript
streamToHttpHandler(streamHandler) => httpHandler

httpToNodeHandler(httpHandler) => nodeHandler
```

## Server

```javascript
startServer(handlerComponent, config) =>
  Promise<nodeServer>
```