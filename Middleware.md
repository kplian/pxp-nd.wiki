### Middleware

It is a function that gets in the way of our request before accessing a controller, we add it inside our **config** file as follows.


```
import { IConfigPxpApp } from '@pxp-nd/core';
import { customMiddleware } from './middlewares';

const config: IConfigPxpApp = {
  defaultDbSettings: 'Orm', // Orm, Procedure, Query
  apiPrefix: '/api',
  logDuration: true,
  showRoutes: true,
  middlewares: [customMiddleware],
};

export default config;
```

The middlewares are like an intermediary between the client and the access to the application, you can configure different types of middlewares according to the requirement of our applications.
we are going to create a new file in src/middlewares, in this file we are going to create a function, it is important that our middlewares have these three parameters **request**, **response**, **next**.

   - **request**

     It is where the header of the request we are making will reach us.

   - **response**

     It is where we will be able to inject headers that we need to return to the client or send information from a controller.

   - **next**

     It is a callback type function that tells us if the request is going to continue or if this function is going to be rejected, it receives a parameter that is an error, if an error occurs, the error can be sent as a parameter to this function that will stop the request and go send the error as an answer.