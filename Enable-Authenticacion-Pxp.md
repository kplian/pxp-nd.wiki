# Enable Authenticacion Pxp

### 1. Install common and auth pages
```shell
npm install @pxp-nd/common @pxp-nd/auth
```

### 2. Set common entities
Edit the `ormconfig.js` file, add entities from common package.
```javascript
const { entities } = require(@pxp-nd/common)
...
const config = {
   ...
   entities,
};
```

### 3. Enable auth 
Edit the `src/config.ts` file, add this configuration:
```typescript
...
import { Session } from '@pxp-nd/common';
import {  isAuthenticated } from '@pxp-nd/auth';

const config: IConfigPxpApp = {
  ...
  middlewares: [ isAuthenticated ],
  session: Session,
  auth: true,
};
```
### 4. Config auth functions
Edit the `src/App.ts` file, add this configuration:

```typescript
...
import { configAuth } from '@pxp-nd/auth';

class App extends PxpApp {
  constructor() {
    ...
    this.ConfigAuth = configAuth;
  }
}
```