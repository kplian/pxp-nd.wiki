### My first entity

To create a new project, we must do it inside src/modules, Within our new project we have to create the following folders: **entity** and **controllers**.

  ![](https://scontent.fcbb1-2.fna.fbcdn.net/v/t1.6435-9/211421571_128114959448824_1184562035183345724_n.jpg?_nc_cat=100&_nc_rgb565=1&ccb=1-3&_nc_sid=730e14&_nc_ohc=mPpUjSKnV10AX_a6-1L&_nc_ht=scontent.fcbb1-2.fna&oh=7fd6c40a1da3e0949cd1a31a9f72b4b5&oe=60E1F0B5)

pxp-cli should always be used in the root of the project, with this command we can see all the options that pxp-cli offers us:

  `pxp --help`
  

```
  Options
    --newBackend,  -b  Generate new backend project pxp-nd
    --entity,      -e  Generate model pxp-nd from database
    --newEntity,   -n  Generate new entity file
    --controller,  -c  Generate controller pxp-nd
    --relation,    -r  Generate model relations pxp-nd
     --grid,        -g  Generate Grid for pxp-ui
     --form,        -f  Generate Form for pxp-ui
     --version,     -v  Current version for pxp-cli

  Examples
    $ pxp --entity
```

- Creating an entity from pxp-cli

  To create a new entity we will use the option:

   `pxp --newEntity`

- When creating our entity, it will ask us for the following information:
  
  - Name of the class of our entity.
  - It will ask us if it will be an extension of the pxp Entity (we select the option yes)
  - It will ask us the name of the properties of our entity.

  In this entity we will only have three properties: the primary key, name and description.
  To no longer write more properties you just give enter and we write the name of our module in this example it would be **shop**.
```
PS D:\COURSES\pxp_new\shop\my-pxp-backend> pxp --newEntity
                                                        _             
  _ ____  ___ __         __ _  ___ _ __   ___ _ __ __ _| |_ ___  _ __ 
 | '_ \ \/ / '_ \ _____ / _` |/ _ \ '_ \ / _ \ '__/ _` | __/ _ \| '__|
 | |_) >  <| |_) |_____| (_| |  __/ | | |  __/ | | (_| | || (_) | |   
 | .__/_/\_\ .__/       \__, |\___|_| |_|\___|_|  \__,_|\__\___/|_|   
 |_|       |_|          |___/                                         
=======================================================================
√ Entity class Name: ... Product
√ Entity is an extension of Pxp Entity? ... no / yes

We are going to add a property to Product
Specify an empty property name when done

√ Specify the property name: ... productId
√ Is id the property of ID? ... no / yes
√ Kind of property » number
√ It is necessary? ... yes / no

We are going to add another property to Product
Specify an empty property name when done

√ Specify the property name: ... name
√ Kind of property » string
√ It is necessary? ... yes / no

We are going to add another property to Product
Specify an empty property name when done

√ Specify the property name: ... description
√ Kind of property » string
√ It is necessary? ... yes / no

We are going to add another property to Product
Specify an empty property name when done

√ Specify the property name: ...
√ Enter PXP module name (pxp): ... shop
```

- When creating the entity it must be inherited from the **pxpEntity** as follows
import { PxpEntity } from '@pxp-nd/entities';

- Finally, we have created our first Product entity.

```
import {
	OneToMany,
	JoinColumn,
	ManyToOne,
	BaseEntity,
	Entity,
	PrimaryGeneratedColumn,
	Column
} from 'typeorm';

import { PxpEntity } from '@pxp-nd/entities';

@Entity({ name: 'product' })
export default class Product extends PxpEntity {

	@PrimaryGeneratedColumn({ name: 'productId' })
	productId: number;

	@Column({ name: 'name', type: 'varchar', nullable: true })
	name: string;

	@Column({ name: 'description', type: 'varchar', nullable: true })
	description: string;
}
```

In the following link, you can find more information on how to create an entity in [typeorm](https://typeorm.io/#/entities)




