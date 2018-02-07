1. Create a file named boot.ts

2. Copy and paste this base config to get started.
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



