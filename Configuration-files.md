### Configuration files

1.- **Config**
 
- They allow us to configure what type of query will be executed in our application, in this case we will use orm from typeorm for the core of our queries.

  `defaultDbSettings: 'Orm',`

- They allow us to configure what type of query will be executed in our application, in this case we will use orm from typeorm for the core of our queries.

  `apiPrefix: '/api',`

- In the console of our server we see the execution time that is taking to execute a query or transaction, it is basically the call to a service.

  `logDuration: true,`

- It will show us the routes that we have configured in the console.

  `showRoutes: false,`

_**eye**.- when these two **logDuration **options are in production, **showRoutes** must be set to false, as they could overload the server minority._

  
2.- **Ormconfig**

- When we have the application running, every change we make to our typeorm entities will update them in the database.

   `synchronize: true,`

- If the **synchronize: false**, we would have to do the manual update with the following command in console.

   `typeorm schema:sync`

_**eye**.- When our project is in production, **synchronize **always has to be **false**.._

3.- **.env**

