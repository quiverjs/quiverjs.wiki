```bash
$ npm install -g traceur
```

```javascript
/* index.js */
var traceur = require('traceur')
module.exports = require('./es5/lib/index.js')
```

```bash
$ traceur --dir lib es5/lib --modules commonjs
```