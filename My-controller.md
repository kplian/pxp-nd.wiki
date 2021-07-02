### Controller

A controller is a class that extends from a controler we import it from the pxp-nd/core module.
Receive a configuration through decorators for example `@Route('/ product')` which is also in pxp-nd/core`
When we extend from the Controller class, we inherit four basic methods: **list**, **add**, **edit**, **delete**.

```
import { Controller, Route} from "@pxp-nd/core";

@Route('/product')
class Product extends Controller{

}

export default Product;
```

El metodo:
- **list** nos va a traer todos los registros para esta entidad.
- **edit** para editar los registros de la entidad.
- **add**
- **delete**