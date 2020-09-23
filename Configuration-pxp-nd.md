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
      "port": 5432,
      "username": "dbkplian",
      "password": "postgres",
      "database": "postgres",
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

- Also duplicate the file found inside src / `config.ts.sample`, and change the name for example to` config.ts`.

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


- To make the synchronization we execute the following command in console.

  `typeorm schema:sync`


- Once synchronized, we insert and execute the data that is in the file src / modules / database / `data.sql`, in our database.


- Finally we initialize the application with the following command.

  `npm run dev`


- To test that we already have everything installed and working correctly we can open Postman and place the following url `http://localhost:3000/api/auth/login`.

- We write the following code in Json, to be able to register, as you can see in the image.

```json
{
    "username": "admin", 
    "password": "admin", 
}
```
![](https://scontent.fcbb1-2.fna.fbcdn.net/v/t1.0-9/120112470_2723010814581032_7209345968845212969_n.jpg?_nc_cat=100&_nc_sid=730e14&_nc_ohc=5NLTq2z3lT4AX908qES&_nc_oc=AQkYdzQFEiWrQGNBiqUOl8gOl4virXdShPuL44OlH5CIYgdDPnlGHmx-WSE7otF-zps&_nc_ht=scontent.fcbb1-2.fna&oh=d9fccbcb8110136a89642436fa8b80d9&oe=5F8FA76D)






- Finally we have the pxp-nd working correctly.



