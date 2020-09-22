## Configuration 
Once the application is installed, you can create configuration files, inside the root folder of your project, these files can be created as a copy of the sample files: `.env.sample`,` ormconfig.js.sample`, str / `config.ts.sample`. for example:

- Duplicate the file `.env.sample` and change the name of the file for example` .env`, in this file we can see two types of connection, the connection to save in the LOG and the WRITE connection.

```
############APP ENV VARIABLES############
##development, production
NODE_ENV=production
PORT=3000
#####THIS CONNECTIONS MUST EXIST IN ormconfig.json
DB_LOG_CONNECTION_NAME=default
DB_WRITE_CONNECTION_NAME=default
```

- Duplicate the file `ormconfig.js.sample`, and change the name of the file, for example` ormconfig.js` this file allows us to use the typeorm tools and place your own configuration options for connection to the database.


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

- Also duplicate the file found inside src / `config.ts.sample`, and change the name for example to` config.ts`

```javascript
export default {
    defaultDbSettings: 'Orm',    // Orm, Procedure, Query
    apiPrefix: '/api',           // To prefix your url
    logDuration: true,
  };
```


## Initializing

Once the configuration is finished, we initialize pxp-nd with the following console commands:

- With the following command we will compile the typescript code and convert it to javascript.

  `npm run build`


- To make the synchronization we execute the following command in console

  `typeorm schema:sync`


- Once synchronized, we insert and execute the data that is in the file src / modules / database / `data.sql`, in our database.


- Finally we initialize the application with the following command

  `npm run dev`


We already have the pxp-nd ready to use



