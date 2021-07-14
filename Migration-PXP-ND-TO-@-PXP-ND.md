### MIGRATION PXP-ND TO @ PXP-ND
To carry out the migration, of a project that has its own entities and controllers, do the following:

1. Have globally installed the latest version of **cli-pxp** available in npm https://www.npmjs.com/package/cli-pxp

 
   `npm install -g cli-pxp`
 
2. In the terminal, run the following command to install a new pxp-nd app.
 
   `pxp --newBackend kplian-Backend`

   This command will install an initial structure and configuration of an **pxp-nd app**

     ![](https://scontent.fcbb1-1.fna.fbcdn.net/v/t39.30808-6/217932709_133414655585521_5448616039037973684_n.jpg?_nc_cat=107&ccb=1-3&_nc_sid=730e14&_nc_ohc=kbzIMjuGlAcAX8XJ97V&_nc_ht=scontent.fcbb1-1.fna&oh=e407e32178843e6ee48bcc7d924decbc&oe=60F2B9C5)

3. Copy the same environment variables from your project into the **.env** file

 ```javascript
##############################APP ENV VARIABLES#####################
NODE_ENV=development 
##development, production
PORT=3003
WHITE_LIST=http://localhost:3000
#### PASSPORT ##########
SECRET=secretKey2020

GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_SECRET_ID=your_google_secrect_id

FACE_CLIENT_ID=your_facebook_client_id
FACE_SECRET_ID=your_facebook_secrect_id

DB_LOG_CONNECTION_NAME=default
DB_WRITE_CONNECTION_NAME=default
```

4. Now copy the configuration from **ormconfig** to connect to your database. **Don't replace the whole file**, you just need to change the fields: **type**, **host**, **port**, **username**, **password**, **database**.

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
  database: 'ddkplian-nd',
};

module.exports = createConnections(connection);
```

5. You can also replace the **src/config.ts** file, if you have a different configuration.

 ```javascript
export default {
  defaultDbSettings: 'Orm', // Orm, Procedure, Query
  apiPrefix: '/api',
  logDuration: true
};

```

6. Copy the entities, controllers, etc. that are specific to your project inside the **src/modules** folder, if you have this structure in a repository, for example **git** or **gitlab**, you can perform a **git clone** inside this folder.

   ![](https://scontent.fcbb1-1.fna.fbcdn.net/v/t39.30808-6/217765020_134173558842964_8345183282700371631_n.jpg?_nc_cat=111&_nc_rgb565=1&ccb=1-3&_nc_sid=730e14&_nc_ohc=FvYx9FJHvTwAX-kJKNv&_nc_ht=scontent.fcbb1-1.fna&oh=a20005d85e6ac5f92ad78bb9ff31663e&oe=60F3B7D7)

7. Now you need to update your project dependencies on all necessary files.

  - In the entities change the import of the PxpEntity class:

    **Before**

     `import { PxpEntity } from '../../../lib/pxp';`

    **Now**

     `import { PxpEntity } from '@pxp-nd/entities';`

  - In controllers change the import of Controller class and decorators:

     **Before**

    `import { Controller, Model, Route} from '../../../lib/pxp/Controller';`

     **Now**

    `import { Controller, Model, Route} from '@pxp-nd/core';`

  - All pxp-nd entities are available for import in **@pxp-nd/entities**, check all the classes and functions available in the other pxp-nd modules 
    **@pxp-nd/core**, **@pxp-nd/repositories**, **@pxp-nd/auth**.


8. Now run the npm run dev command to start the server and continue your development normally.

**Note.-** Now you must upload all the content of your project to the repository if you have one.
All **@pxp-nd** packages are installed in your project, you can find the version of them in the package.json file, check if you have the latest stable version installed.

![](https://scontent.fcbb1-1.fna.fbcdn.net/v/t1.6435-9/181912461_123665313227122_7614392796563560257_n.jpg?_nc_cat=111&ccb=1-3&_nc_sid=730e14&_nc_ohc=pjpKph3xKUsAX87UQCi&_nc_ht=scontent.fcbb1-1.fna&oh=8bcf3d56944643a1abfdfd3ee83826e1&oe=60CE1785)



  