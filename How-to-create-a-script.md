## How to create a script

We are going to create a script to add new people to our person table.


### 1. Inside our module
 we are going to create a folder with the name of `database` and add a file with the name `script.ts`

### 2. Run common scripts
Edit the `src/config.ts` file, add the commonScripts settings:

```typescript
...
import { commonScripts } from '@pxp-nd/common';
import {  isAuthenticated } from '@pxp-nd/auth';

const config: IConfigPxpApp = {
  ...
  middlewares: [ isAuthenticated ],
  auth: true,
  scripts: [...commonScripts],
};
```

### 3. Script

With this script we are going to add a person and for that we need to import the person entity that we have created, `scriptCode` we will put our initials, module, date, and the script number

```typescript
import { ScriptInterface } from "@pxp-nd/core";
import Person from '../entity/Person';

const scripts: ScriptInterface[] = [{
    scriptCode: 'DLL-PXP-ND-20210823-001', 
    scriptFunction: async (manager:any) => {
        await manager.save(Person, {
            name: 'person script',
            isActive: true,
        })
    }    
}];

export default scripts;
```
