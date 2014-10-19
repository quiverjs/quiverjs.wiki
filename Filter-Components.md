## Table of Contents

  - [Stream Filter](#stream-filter)
  - [Args Filter](#args-filter)
  - [Http Filter](#http-filter)

## Stream Filter

```javascript
streamHandler(args, streamable) => Promise<streamable>
```

```javascript
streamHandlerFunc(args, streamable) => Promise?<streamable>
```

```javascript
streamFilterFunc(config, streamHandler) =>
  Promise?<streamHandlerFunc>
```

## Args Filter

## Http Filter