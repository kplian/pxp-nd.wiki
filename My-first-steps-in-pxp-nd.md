## My first steps in pxp-nd

### Introduction

To start programming in pxp-nd the first thing we have to do is create a module, within that module we must create our folder structure, then we must create its controller for the entity, finally we will do tests with postman.


Once pxp-nd is working, we are going to start creating our own module, for example with the sales name `src / modules / sales`, as we can see the pxp module` src / modules / pxp` is created by default by the system. As we can see in the image our new module would be sales, with the same structure of the pxp model (controllers, database, entity, repository).



![](https://scontent.fcbb1-2.fna.fbcdn.net/v/t1.0-9/120270815_2727253077490139_766741736896648271_n.jpg?_nc_cat=103&_nc_sid=730e14&_nc_ohc=gWIPjPOF0-YAX9yTDrb&_nc_ht=scontent.fcbb1-2.fna&oh=475297505444e92b626cc1ba314b72ff&oe=5F97DE98)



Basically, in order to start and access the pxp-nd services, we must create our entitis with their respective controllers.


- To create the entitis you can see the typeorm documentation by clicking on the following link <https://typeorm.io/#/entities>.


  - All entitis have to extend from  PxpEntity.


  - We handle a standard for the database that is underscore.


  - For the LowerCamelCase source code.


  - And you can use the class-validator, you can see the documentation by clicking on the following link <https://www.npmjs.com/package/class-validator>.


For example we are going to create the `entity/Type` (the name of the entity must always start with a capital letter).


```json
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


- Once the entity (Type) is created, now we must create the controller and we will give it the same name as the entity `controllers/type` it would be as follows:


```javascript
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


@Model('ventas/Type')
class Type extends Controller {

}

export default Type;
```


##Now we are going to test the methods that are created by default in postman:

- ### list 


Inside postman we introduce the following path `http: // localhost:3000/api/ventas/Type/list` this would be a GET method, and we send a Json in this way


```json
{
    "start":0,
    "limit":10,
    "sort":"typeId",
    "dir":"DESC"
}
```

![](https://scontent.fcbb1-1.fna.fbcdn.net/v/t1.0-9/120301699_2728205094061604_738705318596195499_n.jpg?_nc_cat=108&_nc_sid=730e14&_nc_ohc=xMrQy8x-i3YAX-WHJnZ&_nc_ht=scontent.fcbb1-1.fna&oh=6ead90d3b6d822f39f7fae8c0c33cc68&oe=5F9ABD8F)


And the result we get is the following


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

![](https://scontent.fcbb1-1.fna.fbcdn.net/v/t1.0-9/120198294_2728258877389559_5757596322289680481_o.jpg?_nc_cat=108&_nc_sid=730e14&_nc_ohc=p0TClD4zZ0cAX9MkMCW&_nc_ht=scontent.fcbb1-1.fna&oh=20d2ae93dea1a9409c1c8a9a983b8282&oe=5F9A96F4)

- ### add

`http://localhost:3000/api/ventas/Type/add`

```json
{
"name":"myname",
"table":"nametable"
}
```

![](https://scontent.fcbb1-2.fna.fbcdn.net/v/t1.0-9/120147500_2728295300719250_7679955365372071160_o.jpg?_nc_cat=102&_nc_sid=730e14&_nc_ohc=mJG08HOvh44AX8rR-M3&_nc_ht=scontent.fcbb1-2.fna&oh=5b1c0896705bfd778dbc461a0e2e52ae&oe=5F98C711)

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

![](https://scontent.fcbb1-2.fna.fbcdn.net/v/t1.0-9/120201280_2728297004052413_5983064004644814195_o.jpg?_nc_cat=100&_nc_sid=730e14&_nc_ohc=IaDDhwg3v4AAX_c36mu&_nc_ht=scontent.fcbb1-2.fna&oh=32ccb85e9df949158e6513681a523d73&oe=5F9A032F)

- ### edit
`http://localhost:3000/api/ventas/Type/edit/1` as you can see at the end url we put the typeId that we want to edit.

```json
{
    "name":"pencil",
    "table":"book"
}
```

![](https://scontent.fcbb1-1.fna.fbcdn.net/v/t1.0-9/120314742_2728327710716009_5412631662810784511_o.jpg?_nc_cat=110&_nc_sid=730e14&_nc_ohc=9KPhLUwkPygAX9G2qFH&_nc_ht=scontent.fcbb1-1.fna&oh=23d7208a53e7faa2a793532e53d76aae&oe=5F9874FA)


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

![](https://scontent.fcbb1-2.fna.fbcdn.net/v/t1.0-9/120163633_2728329610715819_7402366712951075005_o.jpg?_nc_cat=103&_nc_sid=730e14&_nc_ohc=kDff4rt9KyIAX_Gsod_&_nc_ht=scontent.fcbb1-2.fna&oh=a036d724c4ab4a1cb28dc7a3c66c4adc&oe=5F985ECC)


-### delete

`http://localhost:3000/api/ventas/Type/delete/2, As you can see at the end url we put the typeId that we want to eliminate.

![](https://scontent.fcbb1-1.fna.fbcdn.net/v/t1.0-9/120237856_2728352860713494_4736420452859886259_o.jpg?_nc_cat=108&_nc_sid=730e14&_nc_ohc=encFuvCT1AAAX-EWcm3&_nc_ht=scontent.fcbb1-1.fna&oh=ea72ac696c61de26571b73081da09cc1&oe=5F98BAB9)






