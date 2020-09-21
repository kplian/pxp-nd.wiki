## Configuration pxp-nd
Once the application is installed, you can create configuration files, inside the root folder of your project: .env, ormconfig.js, src / config.ts, these files can be created as copies of the following files: .env.sample, ormconfig.js.sample, config.ts.sample.

1. Create a .env file and copy the content found .env.sample

   `##########APP ENV VARIABLES########### `

   `##development, production`

   `NODE_ENV=production`

   `PORT=3000`

   `#####THIS CONNECTIONS MUST EXIST IN ormconfig.json`

   `DB_LOG_CONNECTION_NAME=default`

   `DB_WRITE_CONNECTION_NAME=default`


2. Create the ormconfig.js file, this file is to use the typeorm tools, copy the ormconfig.js.sample file, with the following configurations: type, host, username, password and database, as you can see in the example.

 ```json
[
    {
      "name": "default",
      "type": "postgres",
      "host": "localhost",
      "port": 5434,
      "username": "dbkplian",
      "password": "admin",
      "database": "admin",
      "synchronize": true,
      "logging": false,
      "entities": [
        "dist/modules/**/entity/*.js"
      ],
      "migrations": [
        "src/migration/**/*.ts"
      ],
      "subscribers": [
        "src/subscriber/**/*.ts"
      ],
      "cli": {
        "entitiesDir": "src/modules",
        "migrationsDir": "src/migration",
        "subscribersDir": "src/subscriber"
      }
    }
  ]
```



3. Create a new file inside src / config.ts and copy the contents of the file config.ts.sample.

```javascript
export default {
    defaultDbSettings: 'Orm', // Orm, Procedure, Query
    apiPrefix: '/api',        // To prefix your url
    logDuration: true,
  };
```


And finally, do the installation of the typeorm globally with the following command in console

`npm install typeorm -g`


