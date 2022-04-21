## Installation

#### Requirement .- **Access an empty database.**

To install `pxp-nd` you have to follow these steps:


- Check the node version in the console.
   ```shell
   node -v
   ```

- Check the version of the npm in the console.
   ```shell
  npm -v
   ```

- Install typeorm globally with the following command in console.
   ```shell
  npm install typeorm -g
   ```
- Have the latest version of cli-pxp available in npm installed globally [Pxp cli](https://www.npmjs.com/package/cli-pxp)     
   ```shell
  npm install -g cli-pxp
   ```
- If you use linux or mac you can install with the following command.
   ```shell
  $ sudo npm install -g cli-pxp
   ```
- Check the version of the pxp in the console.
   ```shell
  pxp -v
   ```
- In terminal, run the following command to install a new pxp-nd app.
   ```shell
  pxp --newBackend <name of your project>
   ```

- This command will install an initial structure and configuration of a @pxp-nd app

## Configuration

Once the application is installed, you can create configuration files, inside the root folder of your project, these files are the following: **.env**, **ormconfig.json**, **src/config.ts.** In this link you can see more information for the correct use and [configuration](https://github.com/kplian/pxp-nd/wiki/Configuration-files)

- **.env** In this file we can see two types of connection, the connection to save in the LOG and the WRITE connection.

```
##############################APP ENV VARIABLES#####################
NODE_ENV=development 
##development, production
PORT=3003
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
Note: first check if your database user have grants to log into database
 ```javascript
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

## Initializing

Once the configuration is finished, we initialize pxp-nd with the following console commands:

  - **Common**

     It contains a set of entities and controllers that will serve us in different projects.

       ```shell
       npm i @pxp-nd/common
       ```
- With the following command we will compile the typescript code and convert it to javascript.
   ```shell
  npm run build
  ```
- Before running the synchronization, consider installing the drive for the database for example: **postgreSQL**, **MySQL** or **MariaDB**, **SQLite**, **Microsoft SQL Server**, **sql.js**, **Oracle**.
   ```shell
  npm install pg --save
  npm install mysql --save
  npm install sqlite3 --save
  npm install mssql --save
  npm install sql.js --save
  npm install oracledb --save
   ```
- command to synchronize the new tables to our database.
   ```shell
  typeorm schema:sync
   ```
- Finally we initialize the application with the following command.
   ```shell
  npm run dev
   ```
- Finally we have the pxp-nd working correctly.