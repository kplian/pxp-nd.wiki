# Enable Authenticacion Pxp

The framework includes some basic security and parameterization tables (users, permissions, etc.) within the @pxp-nd/common package. To enable this functionality, following the steps:

### 1. Install common and auth pages

  - **Auth**

     It contains what is necessary to initialize the creation, management and control of routes, it has a custom middleware.

       ```shell
       npm i @pxp-nd/auth
       ```

  - **Common**

     It contains a set of entities and controllers that will serve us in different projects in this case to perform the authentication.

       ```shell
       npm i @pxp-nd/auth
       ```



### 2. Set common entities
Edit the `ormconfig.js` file, add entities from common package.
```javascript
const { entities } = require('@pxp-nd/common');
...
const connection = {
   ...
   entities,
};
```

### 3. Enable auth 
Edit the `src/config.ts` file, add this configuration:
```typescript
...
import { Session } from '@pxp-nd/common';
import {  isAuthenticated } from '@pxp-nd/auth';

const config: IConfigPxpApp = {
  ...
  middlewares: [ isAuthenticated ],
  session: Session,
  auth: true,
};
```
### 4. Config auth functions
Edit the `src/App.ts` file, add this configuration:

```typescript
...
import { configAuth } from '@pxp-nd/auth';

class App extends PxpApp {
  constructor() {
    ...
    this.ConfigAuth = configAuth;
  }
}
```

### 5. Run common scripts
In `src/config.ts` file, add commonScripts:
```typescript
...
import { ..., commonScripts } from '@pxp-nd/common';

const config: IConfigPxpApp = {
  ...
  scripts: [...commonScripts],
};
```
Now in the console, can running the `script-loader` script, this script add the necesary data in your database:
```shell
  npm run script-loader
```
### Test
Test your configuration in Postman, add new `POST` request, with url `http:localhost:<your_port>/<your_api>/auth/login`, add body json params with this fields:
```json
{
   "username": "admin",
   "password": "admin"
}
```
Run your request, this service should show user data:
```json
{
    "userId": 1,
    "username": "admin",
    "style": null,
    "authenticationType": "local",
    "person": {
        "name": "admin",
        "lastName": "admin",
        "lastName2": null,
        "mail": null,
        "fullName": "admin admin ",
        "fullName2": "admin  admin"
    }
}
```
