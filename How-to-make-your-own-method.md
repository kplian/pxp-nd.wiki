
## How to make your own method

First we are going to see all the options of the decorators that a method has.

- <p style='color:blue'>@Get()</p>
<span style="color: green"> Some green text </span>

<font color="green"> Some green text </font>




It tells us that this is a Get method, which allows us to place a parameter, the route we want regardless of the name of the method, and if we do not put the route, by default it will be the name of the method.

- @DbSettings('Orm')


What it is going to tell us is whether we are going to use (orm) or a stored procedure in the database. If we don't change it in the controller, by default it will take the parameter found in config.ts.

- @ReadOnly(true)


What it does is tell us if our procedure is read, or if we are also going to write to the database.

- @Permission()


It is used to validate permissions, if we do not want to validate permissions as a parameter we pass it false for example `@Permission(false)`, otherwise if it is empty by default it is true.

- @Authentication()

For example, to execute the GET method, the user needs to be authenticated, as a default it requires that it be authenticated.
If we pass it as false parameter for example `@Authentication(false)` we no longer need to be authenticated.

- @Log()


Everything that has been executed is saved in our Log table, if for some reason we do not want the decorator to be saved, it would be like this `@Log(false`).

These would be all the decorators that have a method.

The possible methods are: GET, POST, PUT, DELETE, PATCH, all receive the url parameter.

There are some differences between the methods that are listing.


- The methods that are @ReadOnly (true), the only parameters it receives are the params that are reaching it, for example:

```json
{
    "username": "admin", 
    "password": "admin" 
}
```


- The methods that are from `@ReadOnly(false)`, you will receive a params and one more manager for transaction management, you have to use this manager to make all the modifications in the database so that it is all within the transaction.


- We need to validate what we are receiving, there are two ways to validate the data.

  - Schema Validate

In a query we will generally use the validate schema, we pass it a (schema, params) the (params) is what it is receiving and it will validate that these (params) are in accordance with the schema.


   - Class Validate

These are some methods it contains (InInt, length, IsEmail, IsDate, Isoptional)

They always have to validate the input data either through a class validate or a schema validate.

