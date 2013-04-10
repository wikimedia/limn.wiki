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

## install
standalone install
```sh
cd /one-level-up/from/desired-location
git clone git://github.com/wikimedia/limn.git
cd limn
npm install
npm start
```

## adding local datafiles
```sh
cd /path/to-limn/var/data
mkdir datafiles
cd datafiles
# create and/or copy datafiles here
```

## adding local data source
1. after adding local datafiles
1. browse to your application url, e.g. [http://localhost:8081/datasources](http://localhost:8081/datasources)
1. click on the Add a New Data Source button.
1. Datafile URL : ./data/datafiles/your-data-file.csv
1. ?? file out the id field with ??
1. click the Save button


## running node.js as a service
[Run Node.js as a Service on Ubuntu][as-service]
store the file in /etc/init/
example :
```sh
description "limn server"
author      "your-email-address@mail.com"

# used to be: start on startup
# until we found some mounts weren't ready yet while booting:
start on started mountall
stop on shutdown

# Automatically Respawn:
respawn
respawn limit 99 5

script
   # Not sure why $HOME is needed, but we found that it is:
   export HOME="/home/your-service-user-name"

   cd /path/to/limn
   exec su your-service-user-name -c 'npm start' >> /var/log/limn.log 2>&1
end script


post-start script
  # Optionally put a script here that will notifiy you node has (re)started
  # /root/bin/hoptoad.sh "node.js has started!"
end script
```


[npm]: http://npmjs.org/
[express]: http://expressjs.com "Express"
[connect]: http://senchalabs.org/connect "Connect"
[limn_middleware]: https://github.com/wikimedia/limn/wiki/Middleware
[as-service]: http://kvz.io/blog/2009/12/15/run-nodejs-as-a-service-on-ubuntu-karmic/