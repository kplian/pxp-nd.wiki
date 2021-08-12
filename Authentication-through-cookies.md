## Authentication through cookies

We are going to make an authentication request that will create a cookie that will contain encrypted variables where the session data will be handled.
We need to install two libraries that are from pxp:

   - **Auth**
     
     It contains what is necessary to initialize the creation, management and control of routes, it has a custom middleware.

   - **Common**

     It contains a set of entities and controllers that will serve us in different projects in this case to perform the authentication.

Inside our config file we are going to add the **auth**, **session**, this variable receives as a parameter a Session entity that we import from @pxp-nd/common

```
import { IConfigPxpApp } from '@pxp-nd/core';
import { customMiddleware } from './middlewares';
import { Session } from '@pxp-nd/common';

const config: IConfigPxpApp = {
  defaultDbSettings: 'Orm', // Orm, Procedure, Query
  apiPrefix: '/api',
  logDuration: true,
  showRoutes: true,
  middlewares: [customMiddleware],
  auth:true,
  session: Session,
};

export default config;
```

And in the **ormconfig** file we are also going to import the session from @pxp-nd/common, it will be in an entity parameter which is an array that receives a set of entities. This entities parameter is important to configure when we are going to use some modules, subsystems that are already packaged and are not included in our project that could be found in a library, where we can inject all the entities that have common to be able to handle translations, roles, users, etc.

```
const { createConnections } = require('@pxp-nd/core');
const {Session} = require('@pxp-nd/common'); 

/** You can use these parameters
 * synchronize: boolean, - Indicates if database schema should be auto created on every application launch. 
 *                         Be careful with this option and don't use this in production -
 *                         otherwise you can lose production data. 
 * logging: boolean,     - If set to true then query and error logging will be enabled.
**/
const connection = {
  name: 'default',
  type: 'postgres',
  host: 'localhost',
  port: 5432,
  username: 'postgres',
  password: 'admin',
  database: 'dbapp_pxp',
  synchronize: true,
  entities: [Session],
  
};

module.exports = createConnections(connection);
```