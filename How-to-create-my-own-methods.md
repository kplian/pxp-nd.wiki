### How to create my own methods

To create our own methods that do not inherit from the framework, we must first have a controller where we will create two basic Post and Get methods for this example.

- We have our controller that with the name person that does not have any method

  ```
  import { Controller, Model, Route } from '@pxp-nd/core';

  @Route('/persons')
  export default class Person extends Controller {

  }

  ```

- First we are going to import the Framework decorators found in **@pxp-nd/core**, the decorators that we are going to use in this example are the following:

  `import { Controller, Route, Post, DbSettings, ReadOnly, Get} from '@pxp-nd/core';`



- We are going to create an asynchronous function where we are going to add the **Post** decorator, additionally this function needs a decorator **DbSettings**, **ReadOnly**.

   - **ReadOnly**

     This decorator will allow us to create a transaction in the execution, if it is false, we could use it only in functions that make queries to the database and not modifications.

   - **DbSettings**

     This decorator is similar to the one we have in the **config** file.

- As this function extends from a controller, the framework injects some params for its operation, this parameter is called params, in this parms all the parameters that we send to our application will be of type any to be able to receive any type of parameter and it should return a promise of type any. This Post decorator receives a parameter that is path of type string, in this case it will be empty so that it takes the name of our function **@Post('/')**


  ```
  import { Controller, Route, Post, DbSettings, ReadOnly, Get} from '@pxp-nd/core';

  @Route('/persons')
  export default class Person extends Controller {

      @Post('/')
      @ReadOnly(false)
      @DbSettings('Orm')
      async create (params: any): Promise<any>{
          return{
              message: 'Hello world from pxp'
          } 
      }
  ```

- In the same way we will create our Get method, where the @ReadOnly decorator will be true, to create a transaction.

  ```
  @Get('/')
      @ReadOnly(true)
      @DbSettings('Orm')
      async find (params: any): Promise<any>{
          return{
              message: 'listado de personas'
          } 
      }
    
  ```

- Now we are going to test in Postman our methods that we just created:

  - **Post**

    Inside the [postman](https://www.postman.com/) we introduce the following POST path http://localhost:3200/api/backend-nd/tasks/add this would be our POST method, and we send a Json in this way.

   ```json
   {

   "description": "task 3",
   "status":"finished"

   }
 
  ```

    And the result we get is the following.


    
   ```json
   {
       "description": "task 3",
       "status": "finished",
       "createdBy": null,
       "taskId": 8
   }
   ```

 
  - **Get**

    GET http://localhost:3200/api/shop/products/list?start=0&limit=10&sort=name&dir=ASC
   We send parameters so that it orders us by name in ascending order.

  ![](https://scontent.fcbb1-2.fna.fbcdn.net/v/t39.30808-6/235900068_2968041133411331_5407391343577186249_n.jpg?_nc_cat=107&ccb=1-4&_nc_sid=730e14&_nc_ohc=zuTa-Y1-Q30AX_yvPXB&_nc_ht=scontent.fcbb1-2.fna&oh=553f02990dcfa15fb168af607eaff118&oe=6117F959)

   And the result we get is the following.

 ```json
{
    "data": [
        {
            "taskId": 4,
            "description": "task 1",
            "status": "finished"
        },
        {
            "taskId": 6,
            "description": "task 1",
            "status": "finished"
        },
        {
            "taskId": 7,
            "description": "task 2",
            "status": "finished"
        },
        {
            "taskId": 8,
            "description": "task 3",
            "status": "finished"
        }
    ],
    "count": 4
}
```
