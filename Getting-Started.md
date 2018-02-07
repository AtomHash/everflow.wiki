1. Create a file named boot.ts

2. Copy and paste this base config to get started.
```
import { App } from 'everflow'
import routes from './modules/routes';  // Your application routes
import UserModel from './modules/somename/models/user-model';  // a custom user-model designed for your application
var config = require('./config.js');  // module.exports object config file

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



