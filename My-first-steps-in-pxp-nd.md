## My first steps in pxp-nd


Once pxp-nd is working, we are going to start creating our own module, for example with the sales name `src / modules / sales`, as we can see the pxp module` src / modules / pxp` is created by default by the system.

![](https://scontent.fcbb1-2.fna.fbcdn.net/v/t1.0-9/120270815_2727253077490139_766741736896648271_n.jpg?_nc_cat=103&_nc_sid=730e14&_nc_ohc=gWIPjPOF0-YAX9yTDrb&_nc_ht=scontent.fcbb1-2.fna&oh=475297505444e92b626cc1ba314b72ff&oe=5F97DE98)


As we can see in the image our new module would be sales, with the same structure of the pxp model (controllers, database, entity, repository).

Basically, in order to start and access the pxp-nd services, we must create our entitis with their respective controllers.


- To create the entitis you can see the typeorm documentation by clicking on the following link <https://typeorm.io/#/entities>.


  - All entitis have to extend from  PxpEntity.


  - We handle a standard for the database that is underscore.


  - For the LowerCamelCase source code.


  - And you can use the class-validator, you can see the documentation by clicking on the following link <https://www.npmjs.com/package/class-validator>.


For example we are going to create the `entity / Type` (the name of the entity must always start with a capital letter).

```javascript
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


- Once the entity (Type) is created, now we must create the controller and we will give it the same name as the entity `controllers / type` it would be as follows:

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

Now we can start by testing with Postman:

- #### list 

![](https://scontent.fcbb1-2.fna.fbcdn.net/v/t1.0-9/120465155_2727568314125282_6747459808910817915_o.jpg?_nc_cat=101&_nc_sid=730e14&_nc_ohc=xAg-I_csM-UAX9oie_b&_nc_ht=scontent.fcbb1-2.fna&oh=5562a31c6d4f98562df849161275663e&oe=5F977DAF)


- #### add

![](https://scontent.fcbb1-2.fna.fbcdn.net/v/t1.0-9/120436920_2727568167458630_2467080944107990879_o.jpg?_nc_cat=103&_nc_sid=730e14&_nc_ohc=-QV5eankEh0AX-ToC-E&_nc_ht=scontent.fcbb1-2.fna&oh=a337ae8e72fa342cd9d11bf7e86bde79&oe=5F996FA3)




