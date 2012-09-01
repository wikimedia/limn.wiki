If you already have an excellent [Connect][connect]/[Express][express] application, using Limn is very simple. 

1) Install the package via [npm][npm]:

```sh
cd path/to/your/project
npm install limn
```

2) Add Limn as middleware:

```js
var limn = require('limn');

app = express.createServer();

// ... other configuration ...

// mount Limn at /vis
app.use('/vis', limn({
    dataDir : './data'
}));
```

See the [Middleware wiki page][limn_middleware] for more info.

3) Finally, you'll next need to configure Limn to know about your datasources (though in the future we aim for the client to be able introspect this information from the data).



[npm]: http://npmjs.org/
[express]: http://expressjs.com "Express"
[connect]: http://senchalabs.org/connect "Connect"
[limn_middleware]: https://github.com/wikimedia/limn/wiki/Middleware