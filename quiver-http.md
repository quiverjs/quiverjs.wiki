# HTTP

```bash
$ npm install quiver-http
```

## Http Head

```javascript
httpHead.setHeader(header, value)

httpHead.getHeader(header) => value

httpHead.removeHeader(header)

httpHead.headers => { }

httpHead.httpVersion => string
```

## Request Head

```javascript
new RequestHead({
  method='GET',
  url='/',
  headers={}
})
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