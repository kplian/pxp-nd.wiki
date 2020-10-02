## My first steps in pxp-nd

### Introduction

To start programming in pxp-nd the first thing we have to do is create a module, within that module we must create our folder structure, then we must create its controller for the entity, finally we will do tests with postman.


Once pxp-nd is working, we are going to start creating our own module, for example with the **store** name `src/modules/store`, as we can see the pxp module` src/modules/pxp` is created by default by the system. As we can see in the image our new module would be store, with the same structure of the pxp model (controllers, database, entity, repository).



![](https://scontent.fcbb1-2.fna.fbcdn.net/v/t1.0-9/120657423_2730968027118644_4884596348909412921_n.jpg?_nc_cat=101&_nc_sid=730e14&_nc_ohc=AC7X7QTDSzIAX97Hn0W&_nc_ht=scontent.fcbb1-2.fna&oh=0f013a55b4f31067fecad8d3bc3138cc&oe=5F9DC232)



Basically, in order to start and access the pxp-nd services, we must create our entitis with their respective controllers.


- To create the entitis you can see the typeorm documentation by clicking on the following link [Typeorm](https://typeorm.io/#/entities).


  - All entitis have to extend from  **PxpEntity**.


  - We handle a standard for the database that is **underscore**.


  - For the **LowerCamelCase** source code.


  - And you can use the class-validator, you can see the documentation by clicking on the following link [Class-validator](https://www.npmjs.com/package/class-validator).

### Creating an entity

For example we are going to create the `entity/Type` (the name of the entity must always start with a capital letter).


```
/**
 * Kplian Ltda 2020
 *
 * MIT
 *
 * long description for the file
 *
 * @summary short description for the file
 * @author No author
 *
 * Created at     : 2020-09-17 18:55:38
 * Last modified  : 2020-09-18 13:51:47
 */
import { Entity, PrimaryGeneratedColumn, Column, OneToMany } from 'typeorm';

import { PxpEntity } from '../../../lib/pxp';

@Entity({ name: 'tpar_type' })
export default class Type extends PxpEntity {

  @PrimaryGeneratedColumn({ name: 'type_id' })
  typeId: number;

  @Column({ name: 'name', type: 'varchar', length: 100, nullable: true })
  name: string;

  @Column({ name: 'table', type: 'varchar', length: 100, nullable: true })
  table: string;


}
```

### Creating a controller

- Once the entity (Type) is created, now we must create the controller and we will give it the same name as the entity `controllers/type` it would be as follows:


```
/**
 * Kplian Ltda 2020
 *
 * MIT
 *
 * Type Controller
 *
 * @summary Type Controller
 * @author Jaime Rivera
 *
 * Created at     : 2020-09-17 18:55:38
 * Last modified  : 2020-09-17 19:04:17
 */

import { Controller, Model } from '../../../lib/pxp';


@Model('store/Type')
class Type extends Controller {

}

export default Type;
```


### Now we are going to test the methods that are created by default in postman:

- ### list 


Inside postman we introduce the following path **GET**`http://localhost:3000/api/store/Type/list` this would be a GET method, and we send a Json in this way.


```json
{
    "start":0,
    "limit":10,
    "sort":"typeId",
    "dir":"DESC"
}
```


And the result we get is the following.


```json
        {
            "createdBy": "admin",
            "userIdAi": null,
            "userAi": null,
            "modifiedBy": null,
            "createdAt": "2020-09-29T02:49:32.883Z",
            "modifiedAt": "2020-09-29T02:49:32.883Z",
            "isActive": true,
            "typeId": 4,
            "name": "myname2",
            "table": "nametable2"
        },
```


- ### add

**POST** `http://localhost:3000/api/store/Type/add`.

```json
{
"name":"myname",
"table":"nametable"
}
```


```json
{
    "name": "myname",
    "table": "nametable",
    "createdBy": "admin",
    "userIdAi": null,
    "userAi": null,
    "modifiedBy": null,
    "modifiedAt": "2020-09-29T23:15:06.490Z",
    "createdAt": "2020-09-29T23:15:06.490Z",
    "isActive": true,
    "typeId": 6
}
```


- ### edit
**PATCH** `http://localhost:3000/api/store/Type/edit/1` as you can see at the end url we put the **typeId** that we want to edit.

```json
{
    "name":"pencil",
    "table":"book"
}
```


```json
{
    "createdBy": "admin",
    "userIdAi": null,
    "userAi": null,
    "modifiedBy": "admin",
    "createdAt": "2020-09-26T03:25:31.005Z",
    "modifiedAt": "2020-09-29T23:54:31.481Z",
    "isActive": true,
    "typeId": 1,
    "name": "pencil",
    "table": "book",
    "id": "1"
}
```


- ### delete

**DELETE** `http://localhost:3000/api/store/Type/delete/2`, As you can see at the end url we put the **typeId** that we want to eliminate.


![](https://scontent.fcbb1-1.fna.fbcdn.net/v/t1.0-9/120456549_2731046783777435_1276261552280845124_o.jpg?_nc_cat=107&_nc_sid=730e14&_nc_ohc=YuquCJkIyKoAX__zklB&_nc_ht=scontent.fcbb1-1.fna&oh=edab73dcb794541af6ff04ec0743aff9&oe=5F9C02BF)






