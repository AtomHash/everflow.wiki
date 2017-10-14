Open up a typescript file and call it boot.ts (or javascript) and import everflow App

`import { App } from 'everflow';`

Next import an everflow user model object
```
import { models } from 'everflow';
UserModel = models.UserModel;
```

Next import your routes (example below)

`import routes from './view/pages/routes';`

Next initialize the application with a config
```
const app = new App(UserModel, {
        'debug': true,
        'routerMode': 'history',
        'language': 'fr',
        'mountId': 'app',
        'apiEntry': 'http://api.dev.localhost/v1/',
        'storage': {
            'name': 'default',
            'driver': 'asyncStorage',
            'size': 4980736,
            'storeName': 'app'
        }
    });
```

Next use the imported **routes** to bind to the app

`app.run(routes);`

Finished boot.ts file

```
import { App } from 'everflow';
import { models } from 'everflow';
import routes from './view/pages/routes';
UserModel = models.UserModel;

export module MyApp
{
    //Create everflow app
    const app = new App(UserModel, {
        'debug': true,
        'routerMode': 'history',
        'language': 'en',
        'mountId': 'app',
        'apiEntry': 'http://api.localhost/v1/',
        'storage': {
            'name': 'default',
            'driver': 'asyncStorage',
            'size': 4980736,
            'storeName': 'app'
        }
    });
    app.run(routes);

}
```

#### Side Note:
A **routes.ts** file example:
```
export default [
    {
        path: '/',
        redirect: '/login'
    },
    {
        path: '/login',
        name: 'login',
        component: require("./login/login.vue").default
    }
]
```

