## Table of Contents

  - [Introduction](#introuction)
  - [Http Head](#http-head)
  - [Request Head](#request-head)
  - [Response Head](#response-head)
  - [`subrequest(requestHead, requestStream)`](#subrequest)
  - [`getRequest(url, requestStream)`](#getrequest)
  - [`streamToHttpHandler(streamHandler)`](#streamtohttphandler)
  - [`httpToNodeHandler(httpHandler)`](#httptonodehandler)
  - [`startServer(handlerComponent, config)`](#startserver)

## Introduction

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

## Response Head

```javascript
class ResponseHead extends HttpHead {
  constructor({
    statusCode=200,
    headers={}
  })

  statusCode :: int
  statusMessage :: string
}
```

## subrequest()

```javascript
subrequest(requestHead, requestStream) => 
  Promise<[responseHead, responseStream]>
```

## getRequest()

```javascript
getRequest(url, requestStream) =>
  Promise<[responseHead, responseStream]>
```

## streamToHttpHandler()

```javascript
streamToHttpHandler(streamHandler) => httpHandler
```

## httpToNodeHandler()

```javascript
httpToNodeHandler(httpHandler) => nodeHandler
```

## startServer()

```javascript
startServer(handlerComponent, config) =>
  Promise<nodeServer>
```