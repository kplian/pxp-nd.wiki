### How to create my own methods

To create our own methods that do not inherit from the framework, we are going to do it as follows, for example we are going to create a **Post** and **Get** method, Now we have our controller but we don't have any routes configured for that controller:

```
import { Controller, Model, Route } from '@pxp-nd/core';

@Route('/Persons')
export default class Person extends Controller {

}

```

- Now we are going to create a new method for our controller, where within the framework we have several decorators within **@pxp-nd/core**

- We are going to use the post decorator, for this we have to import it as follows

  `import { Controller, Route, Post, DbSettings, ReadOnly, Get} from '@pxp-nd/core';`



- We are going to create an asynchronous function where we are going to add the Post decorator

   ```
  @Route('/Persons')
  export default class Person extends Controller {

      @Post()
      async create (){

      }
  }

  ```

- Additionally this function needs a decorator **DbSettings**, **ReadOnly**.

- **ReadOnly**

  This decorator will allow us to create a transaction in the execution, if it is false, we could use it only in functions that make queries to the database and not modifications.This decorator is similar to the one we have in the **config** file.

- **DbSettings**

  This decorator is similar to the one we have in the **config** file.

- This function as it extends from a controller, the framework injects some **params** for its operation, this parameter is called params, in this parms all the parameters that we send to our application are going to be of type any to be able to receive any type of parameter and it should return a promise of type any.

   ```
  async create (params: any): Promise<any>
  ```

- This Post decorator receives a parameter that is path of type string, in this case it will be empty so that it takes the name of our function **@Post('/')**

- And finally we are going to return a message

 ```

import { Controller, Route, Post, DbSettings, ReadOnly, Get} from '@pxp-nd/core';
import { getManager } from 'typeorm';
import TaskModel from '../entity/Task';

@Route('/persons')
export default class Person extends Controller {

    @Post('/')
    @ReadOnly(false)
    @DbSettings('Orm')
    async create (params: any): Promise<any>{
        return{
            message: 'hello world from pxp'
        } 
    }
```
- Now we are going to test the method that we have created with Postman:

![](https://scontent.fcbb1-2.fna.fbcdn.net/v/t39.30808-6/236217146_2966878886860889_3159210706008669735_n.jpg?_nc_cat=100&ccb=1-4&_nc_sid=730e14&_nc_ohc=xrKzI6YiaK0AX-H029s&_nc_ht=scontent.fcbb1-2.fna&oh=609d7613e48d31e2684f21453dc5fe18&oe=6116B0DA)

- Then we create a Get method, where the method **@ReadOnly(true)** has to be true for it to create a transaction.

- Finally we can see our two basic methods created correctly

 ```

    @Get('/')
    @ReadOnly(true)
    @DbSettings('Orm')
    async find(params: any): Promise<any>{
        const manager = getManager();

        const tasks = await manager.find(TaskModel);
        return{
            message: 'listado de personas',
            tasks,
        } 
    }
}
```
