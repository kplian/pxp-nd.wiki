For default pxp-nd has a static menu provided for UI app. To enable a dynamic menu from backend, you need to modify the config.ts file of the backend:

Original: 
<pre>
import { IConfigPxpApp } from '@pxp-nd/core';
import { Session, commonScripts } from '@pxp-nd/common';
import {  isAuthenticated } from '@pxp-nd/auth';

const config: IConfigPxpApp = {
  defaultDbSettings: 'Orm', // Orm, Procedure, Query
  apiPrefix: '/api',
  logDuration: true,
  showRoutes: true,
  middlewares: [ isAuthenticated ],
  session: Session,
  auth: true,
  scripts: [...commonScripts],
};

export default config;
</pre>

Change as follow

<pre>
import { IConfigPxpApp } from '@pxp-nd/core';
import { Session, commonScripts, entities, controllers } from '@pxp-nd/common';
import {  isAuthenticated } from '@pxp-nd/auth';

const config: IConfigPxpApp = {
  defaultDbSettings: 'Orm', // Orm, Procedure, Query
  apiPrefix: '/api',
  logDuration: true,
  showRoutes: true,
  middlewares: [ isAuthenticated ],
  session: Session,
  auth: true,
  scripts: [...commonScripts],
  modules: { pxp: { entities, controllers} }
};

export default config;
</pre>

Then you have to create your menu in the database with a custom script like that in ../database/script.ts:

<pre>
scriptsArray.push({
    scriptCode: 'RCM-CM-20210916-003', scriptFunction: async (em) => {
  
  
      const rootUi = await Ui.findOne({ code: "CM_CONF"});
      const system = await Subsystem.findOne({ code: "CM"});
  
      const ui1 = new Ui();
      ui1.code = 'CM_CONF_1';
      ui1.name = ' Configuration View';
      ui1.description = 'Configuration';
      ui1.subsystem = system as Subsystem;
      ui1.createdBy = 'admin';
      ui1.parent = rootUi as Ui;
      ui1.route = 'CM_FormExample';
      await em.save(ui1);
    }
  });
</pre>

To persist in database don't forget to run in your console:
`npm run script-loader` 

Finally, you have to configure your UI to load the dynamic menu [How to enable dynamic Menu in UI](https://github.com/kplian/pxp-ui/wiki/How-to-enable-dynamic-Menu-from-backend)



