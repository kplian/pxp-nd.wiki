### MIGRATION PXP-ND TO @ PXP-ND
To carry out the migration, of a project that has its own entities and controllers, do the following:

1. Have globally installed the latest version of **cli-pxp** available in npm https://www.npmjs.com/package/cli-pxp

 
   `npm install -g cli-pxp`
 
2. In the terminal, run the following command to install a new pxp-nd app.
 
   `pxp --newBackend kplian-Backend`

   ![](https://scontent.fcbb1-2.fna.fbcdn.net/v/t1.6435-9/202194813_123632113230442_1094206065497397575_n.jpg?_nc_cat=101&ccb=1-3&_nc_sid=730e14&_nc_ohc=jWm_5V4B808AX9FYR88&_nc_ht=scontent.fcbb1-2.fna&oh=b3d723991782e2365adf29efbd7134f8&oe=60CE757E)

   This command will install an initial structure and configuration of an **pxp-nd app**

     ![](https://scontent.fcbb1-2.fna.fbcdn.net/v/t1.6435-9/202286916_123649799895340_3209732985901435009_n.jpg?_nc_cat=100&ccb=1-3&_nc_sid=730e14&_nc_ohc=lVvP2vHi3oAAX-_HL6v&_nc_ht=scontent.fcbb1-2.fna&oh=46c504531535dec3aa33450df4dea763&oe=60CEC61E)

3. Copy the same environment variables from your project into the **.env** file

   ![](https://scontent.fcbb1-2.fna.fbcdn.net/v/t1.6435-9/201795368_123650853228568_7774321014081814849_n.jpg?_nc_cat=100&ccb=1-3&_nc_sid=730e14&_nc_ohc=OIwTk_rZNgcAX-ImZ7U&_nc_ht=scontent.fcbb1-2.fna&oh=1a67e22a40037da6f36f5dfa2d2ec004&oe=60CEA6AF)

4. Now copy the configuration from **ormconfig** to connect to your database. **Don't replace the whole file**, you just need to change the fields: **type**, **host**, **port**, **username**, **password**, **database**.

   ![](https://scontent.fcbb1-1.fna.fbcdn.net/v/t1.6435-9/201393824_123653156561671_8738486128646540614_n.jpg?_nc_cat=109&ccb=1-3&_nc_sid=730e14&_nc_ohc=m6rIo41Np9wAX82p_B0&_nc_ht=scontent.fcbb1-1.fna&oh=8a0f4a74d2f8cc7979fcd8c39e135b19&oe=60CF873D)

   It is very important to keep the other configuration data for the proper functioning of the project.

   ![](https://scontent.fcbb1-2.fna.fbcdn.net/v/t1.6435-9/198740339_123654103228243_626611164433717509_n.jpg?_nc_cat=103&ccb=1-3&_nc_sid=730e14&_nc_ohc=qe3tZ27_IHQAX_g11-k&_nc_ht=scontent.fcbb1-2.fna&oh=f370805ca0c21b2bfa72389cab9ca6f8&oe=60CEA29F)

5. You can also replace the **src/config.ts** file, if you have a different configuration.

   ![](https://scontent.fcbb1-1.fna.fbcdn.net/v/t1.6435-9/199266653_123654689894851_8528526893247656533_n.jpg?_nc_cat=111&ccb=1-3&_nc_sid=730e14&_nc_ohc=3Jh2TLIWr5oAX86Toax&_nc_ht=scontent.fcbb1-1.fna&oh=fd995c316b26ddbe161c7af88a2ef270&oe=60CE30E2)

6. Copy the entities, controllers, etc. that are specific to your project inside the **src/modules** folder, if you have this structure in a repository, for example **git** or **gitlab**, you can perform a **git clone** inside this folder.

   ![](https://scontent.fcbb1-1.fna.fbcdn.net/v/t1.6435-9/202068474_123655813228072_1016649889445191054_n.jpg?_nc_cat=108&ccb=1-3&_nc_sid=730e14&_nc_ohc=GBAihKJA3RwAX8pTADO&_nc_ht=scontent.fcbb1-1.fna&oh=50ecf179162696606be7f03e600264e4&oe=60CF93CB)

7. Now you need to update your project dependencies on all necessary files.

  - In the entities change the import of the PxpEntity class:

    **Before**

     ![](https://scontent.fcbb1-2.fna.fbcdn.net/v/t1.6435-9/201986082_123661093227544_1200594257719924175_n.jpg?_nc_cat=100&ccb=1-3&_nc_sid=730e14&_nc_ohc=_jyDvNoVSvIAX_xwIoS&_nc_ht=scontent.fcbb1-2.fna&oh=1b30c949ea4c6bec8f1d44840a3a0c62&oe=60CF1139)

    **Now**

     ![](https://scontent.fcbb1-1.fna.fbcdn.net/v/t1.6435-9/202221663_123661736560813_6637115452551786260_n.jpg?_nc_cat=110&ccb=1-3&_nc_sid=730e14&_nc_ohc=WF-LKegPenkAX-FuO_7&_nc_ht=scontent.fcbb1-1.fna&oh=765d5b3c28886a023e1293f4e4e535ae&oe=60CF6822)

  - In controllers change the import of Controller class and decorators:

     **Before**

    ![](https://scontent.fcbb1-2.fna.fbcdn.net/v/t1.6435-9/199033091_123662099894110_7788775960338858510_n.jpg?_nc_cat=106&ccb=1-3&_nc_sid=730e14&_nc_ohc=-badwaXCJuAAX8kn6wl&_nc_ht=scontent.fcbb1-2.fna&oh=5e0e2fde1ef51502d20c36745644554f&oe=60CE825B)

     **Now**

    ![](https://scontent.fcbb1-2.fna.fbcdn.net/v/t1.6435-9/199976768_123664309893889_2690847027351873707_n.jpg?_nc_cat=106&ccb=1-3&_nc_sid=730e14&_nc_ohc=6Hj8LWObXDEAX-TmrLj&_nc_ht=scontent.fcbb1-2.fna&oh=8cac7ffb273dc9d31b82dd180aee03dd&oe=60CF0E0E)

  - All pxp-nd entities are available for import in **@pxp-nd/entities**, check all the classes and functions available in the other pxp-nd modules 
    **@pxp-nd/core**, **@pxp-nd/repositories**, **@pxp-nd/auth**.


8. Now run the npm run dev command to start the server and continue your development normally.

**Note.-** Now you must upload all the content of your project to the repository if you have one.
All **@pxp-nd** packages are installed in your project, you can find the version of them in the package.json file, check if you have the latest stable version installed.

![](https://scontent.fcbb1-1.fna.fbcdn.net/v/t1.6435-9/181912461_123665313227122_7614392796563560257_n.jpg?_nc_cat=111&ccb=1-3&_nc_sid=730e14&_nc_ohc=pjpKph3xKUsAX87UQCi&_nc_ht=scontent.fcbb1-1.fna&oh=8bcf3d56944643a1abfdfd3ee83826e1&oe=60CE1785)



  