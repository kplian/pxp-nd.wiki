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

### Example

In this example we are going to list the tasks within the person controller.
For this we need to import the typeorm manager and the Task model, we instantiate it within our method in this way, and we will also add a filter.
Within our method we are going to receive an advanced filter.

 ```
{
    @Get('/')
    @ReadOnly(true)
    @DbSettings('Orm')
    async find (params: any): Promise<any>{
        console.log('PARAMAS', params);
        const manager = getManager();
        const tasks = await manager.find(TaskModel, {
            where:{
                status: params.status
            }
        });
        return{
            message: 'List of people',
            tasks,
        } 
    }
```

![](https://scontent.fcbb1-1.fna.fbcdn.net/v/t39.30808-6/236885057_2968368930045218_4746116572868822066_n.jpg?_nc_cat=108&ccb=1-4&_nc_sid=730e14&_nc_ohc=SHP0St1RtI4AX8OW9Ps&_nc_oc=AQkp-jaoElxLuPRLwHwHnxPnXkLUnOrlt-SyodGE3tHQw-WYPtlrtZKl3UThw-IcN8k&_nc_ht=scontent.fcbb1-1.fna&oh=500f46e2e88de63f8f48c654a5a41406&oe=61197689)

And in Postman we can see that it is only filtering the unfinished states.

 ```json
{
    "message": "List of people",
    "tasks": [
        {
            "taskId": 9,
            "description": "task 4",
            "status": "unfinished"
        },
        {
            "taskId": 10,
            "description": "task 5",
            "status": "unfinished"
        }
    ]
}
```

### Method to create a new record

Basically this would be the code necessary to create a new record where we send our variables that are in our entity.

 ```
import { Controller, Route, Post, DbSettings, ReadOnly, Get} from '@pxp-nd/core';
import { getManager } from 'typeorm';
import TaskModel from '../entity/Task';
import PersonModel from '../entity/Person';


@Route('/persons')
export default class Person extends Controller {

    @Post('/')
    @ReadOnly(false)
    @DbSettings('Orm')
    async create (params: any): Promise<any>{
        const manager = getManager();

        console.log('PARAMS', params);
        const { name, phone } = params;
        
        const person = await manager.save(PersonModel, {
            name,
            phone, 
        });
        return person;
    
    }
```

Now we are going to test this service which is of the **Post** type, http://localhost:3200/api/backend-nd/persons
Where we can see what the exact data we have sent is.

 ```json
{
    "name": "Kplian",
    "phone": "12345",
    "personId": 1
}
```

### Update method

We are going to use the update function of manager that will receive three parameters that are PersonModel, the criteria by which it will be updated, and finally we will pass the values to update.

 ```
@Patch('/:personId')
    @ReadOnly(false)
    @DbSettings('Orm')
    async update (params: any): Promise<any>{
        const manager = getManager();
        
        await manager.update(PersonModel, {
            personId: params.personId,
         }, {
            name: params.name,
            phone: params.phone,
        });
        return await manager.findOne(PersonModel, {
            where:{personId: params.personId}
        })
        
    }
   
```

Now we will send a json per postman as follows to update our record.

 PATCH http://localhost:3200/api/backend-nd/persons/1

 ```json
{
    "name": "Lucas",
    "phone": "66666",
}
```

And now we can see that the updated record is returning us.

 ```json
{
    "personId": 1,
    "name": "Lucas",
    "phone": "66666"
}
```

### Delete method

In this case we are going to use the delete function that will receive two parameters that will be the entity and a criterion by which it will be eliminated.

 ```
@Delete('/:personId')
    @ReadOnly(false)
    @DbSettings('Orm')
    async delete (params:any): Promise<any>{
        const manager = getManager();
        const row = await manager.findOne(PersonModel, {
            where:{personId: params.personId}
        
        })
        if (row){
            await manager.delete(PersonModel,{
                personId: params.personId,
            });
            return row;
        } else {
            return {
                mesage: 'El registro no existe',
                error: true
            }
        }
        
        
    }
```

Now we will send the id by postman of the registry to delete.

DELETE http://localhost:3200/api/backend-nd/persons/3
And now we can see that the record has been deleted.


 ```json
{
    "personId": 3,
    "name": "Luis",
    "phone": "44444"
}
```

### List method

 ```
@Get('/')
    @ReadOnly(true)
    @DbSettings('Orm')
    async find (params: any): Promise<any>{
        console.log('PARAMAS', params);
        const manager = getManager();

        return await manager.find(PersonModel); 
    }
    
```

with this method we will be able to list all the records.

GET http://localhost:3200/api/backend-nd/persons.

 ```json
[
    {
        "personId": 5,
        "name": "Kplian",
        "phone": "12345"
    },
    {
        "personId": 7,
        "name": "Diego",
        "phone": "11111"
    },
    {
        "personId": 10,
        "name": "Ricardo",
        "phone": "33333"
    },
    {
        "personId": 4,
        "name": "Luis",
        "phone": "44444"
    }
]
```