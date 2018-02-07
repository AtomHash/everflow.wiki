1. Create a basic package.json file
```
{
    "name": "app",
    "version": "0.0.1",
    "description": "app",
    "main": "./build/boot.js",
    "author": "AtomHash",
    "dependencies": {
        "everflow": "^2.1.2",
        "everflow-webpack-config": "^2.1.2"
    }
}
```
2. run `npm install` in this directory

3. Create an Everflow config file. Call it config.js
4. Copy and Paste the below is this file and modify it to your needs
```
module.exports = {
    "debug": true,  // boolean, development  = true, production = false
    "routerMode": "history",  // router routingMode
    "language": "en",  // ISO 639-1 or ISO 639-2 (or en-us ect...)
    "mountId": "app",  // HTML element ID to bind VueJS to.
    "baseURL": "https://app.localhost",  // change to your baseURL
    "prefix": "/v1",  // optional
    "storage": {  // localforage storage config
        "name": "default",
        "driver": "asyncStorage",
        "size": 4980736,
        "storeName": "app"
    },
    "datetime": {  // momentJS format datetime settings
        "date": {
            "format": "YYYY-MM-DD"
        },
        "time": {
            "format": "HH:mm:ss"
        }
    }
}
```

5. Create a file named boot.ts

6. Copy and paste this into boot.ts to get started.
```
import { App } from 'everflow';
import routes from './modules/routes';
import UserModel from './modules/somename/models/user-model';
var config = require('./config.js');

export module App
{
    /*
        *** INIT ***
        Create an everflow application with config and usermodel, then load routes.
    */
    const app = new App(UserModel, config);
    app.run(routes);
}
```
* `App` is the everflow library.
* `routes` are the application client-side application endpoints.
* `UserModel` is a everflow user-model overridden with custom application specific user properties.
* `config` is a module.exports object Everflow config file

7. Create a webpack config file(webpack.config.js)
8. 
```
var everflowWebpackConfig = require('everflow-webpack-config');
module.exports = everflowWebpackConfig;
```
8. run `webpack`