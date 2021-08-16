### Installation

#### Requirement .- **Access an empty database.**

To install @pxp-nd you have to follow these steps:


- Check the node version in the console.

   `node -v`

- Check the version of the npm in the console.

  `npm -v`


- Install typeorm globally with the following command in console.

  `npm install typeorm -g`

- Have the latest version of cli-pxp available in npm installed globally https://www.npmjs.com/package/cli-pxp.

  `npm install -g cli-pxp`

- If you use linux or mac you can install with the following command.

  `$ sudo npm install -g cli-pxp`

- Check the version of the pxp in the console.

  `pxp -v`

- In terminal, run the following command to install a new @pxp-nd app.

  `pxp --newBackend <name of your project>`

  ![](https://scontent.fcbb1-2.fna.fbcdn.net/v/t1.6435-9/204052985_125590683034585_2842249795899274904_n.jpg?_nc_cat=100&ccb=1-3&_nc_sid=730e14&_nc_ohc=AnKc6bjf5foAX8utkPI&_nc_ht=scontent.fcbb1-2.fna&oh=c30efed78ff09249123c479f85498192&oe=60D789DA)

- This command will install an initial structure and configuration of a @pxp-nd app

### Configuration

Once the application is installed, you can create configuration files, inside the root folder of your project, these files are the following: **.env**, **ormconfig.json**, **src/config.ts.**

- **.env** In this file we can see two types of connection, the connection to save in the LOG and the WRITE connection.

```
##############################APP ENV VARIABLES#####################
NODE_ENV=development 
##development, production
PORT=3200
WHITE_LIST=http://localhost:3000,http://localhost:3001,http:test.kplian.com,http:test.kplian.com:3000
#### PASSPORT ##########
SECRET=secretKey2020

GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_SECRET_ID=your_google_secrect_id

FACE_CLIENT_ID=your_facebook_client_id
FACE_SECRET_ID=your_facebook_secrect_id

DB_LOG_CONNECTION_NAME=default
DB_WRITE_CONNECTION_NAME=default
```

- **ormconfig.js** This file allows us to use the typeorm tools and place your own configuration options for connection to the database.

 ```
const { createConnections } = require('@pxp-nd/core');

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
  password: 'postgres',
  database: 'dbpostgres',
};

module.exports = createConnections(connection);
```

- You can also configure the file found inside **src/config.ts**. if you want a different configuration.

```javascript
import { IConfigPxpApp } from '@pxp-nd/core';

const config: IConfigPxpApp = {
  defaultDbSettings: 'Orm', // Orm, Procedure, Query
  apiPrefix: '/api',
  logDuration: true,
  showRoutes: false,
};

export default config;
```

### Initializing

Once the configuration is finished, we initialize pxp-nd with the following console commands:

- With the following command we will compile the typescript code and convert it to javascript.

  `npm run build`

- To make the synchronization we execute the following command in console. **Warning, never run this command if your database has content or is in production.**

  `typeorm schema:sync`

- Finally we initialize the application with the following command.

  `npm run dev`

- Once synchronized, we insert and execute the next command.

  `npm run script-loader`

- Finally we have the pxp-nd working correctly.

### Authentication with pxp

The framework includes some basic security and parameterization tables (users, permissions, etc.) within the @pxp-nd/common package. To enable this functionality, follow the following steps:

  - **Auth**

     - It contains what is necessary to initialize the creation, management and control of routes, it has a custom middleware.

       `npm i @pxp-nd/auth`

  - **Common**

     - It contains a set of entities and controllers that will serve us in different projects in this case to perform the authentication.

       `npm i @pxp-nd/common`
