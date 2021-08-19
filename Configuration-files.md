## Configuration files

### 1. **Config**
 
- They allow us to configure what type of query will be executed in our application, in this case we will use orm from typeorm for the core of our queries.

  `defaultDbSettings: 'Orm',`

- They allow us to configure what type of query will be executed in our application, in this case we will use orm from typeorm for the core of our queries.

  `apiPrefix: '/api',`

- In the console of our server we see the execution time that is taking to execute a query or transaction, it is basically the call to a service.

  `logDuration: true,`

- It will show us the routes that we have configured in the console.

  `showRoutes: false,`

_**eye**.- when these two **logDuration **options are in production, **showRoutes** must be set to false, as they could overload the server minority._

  
### 2. **Ormconfig**

- When we have the application running, every change we make to our typeorm entities will update them in the database.

   `synchronize: true,`

- If the **synchronize: false**, we would have to do the manual update with the following command in console.

   `typeorm schema:sync`

_**eye**.- When our project is in production, **synchronize **always has to be **false**.._

### 3. **.env**

- The framework enables various functions such as log, where it shows the errors with a more detailed description.

  `NODE_ENV=development`

- We can configure the port where our application runs.

  `PORT=3200`

- White list is a configuration for cors with external applications, in this example we are going to configure pxp-ui.

  `WHITE_LIST=http://localhost:3000,http://localhost:3001,http:test.kplian.com,http:test.kplian.com:30000`

- It is a secret configuration that will allow our passwords to be encrypted, so that the encryption is more secure.

  `SECRET=secretKey2020`

- We can also configure an auth with google and Facebook.
  ```
  GOOGLE_CLIENT_ID=your_google_client_id
  GOOGLE_SECRET_ID=your_google_secrect_id

  FACE_CLIENT_ID=your_facebook_client_id
  FACE_SECRET_ID=your_facebook_secrect_id
  ```
- This default typeorm configuration to make the connection, generally this will not be changed at the time of initializing the application, because it already shows us a basic configuration.

  ```
  DB_LOG_CONNECTION_NAME=default
  DB_WRITE_CONNECTION_NAME=default

  ```