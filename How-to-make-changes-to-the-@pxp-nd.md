### How to make changes to the @ pxp-nd

- Clone the repository git@github.com: kplian/pxp-nd.git


- Switch to branch main  - git checkout main.

- The repository is now a set of submodules containing their own dependencies:

  ![](https://scontent.fcbb1-2.fna.fbcdn.net/v/t1.6435-9/213786951_129773929282927_963932886255897024_n.jpg?_nc_cat=103&ccb=1-3&_nc_sid=730e14&_nc_ohc=txYc0IbfqqIAX9zMKF2&_nc_ht=scontent.fcbb1-2.fna&oh=85c32a09430ec305dd198740dfdf092e&oe=60EA5623) 

  This implies that an npm install must be performed on each package.

  ![](https://scontent.fcbb1-2.fna.fbcdn.net/v/t1.6435-9/214239561_129775509282769_6270723923058133372_n.jpg?_nc_cat=102&_nc_rgb565=1&ccb=1-3&_nc_sid=730e14&_nc_ohc=NvCRS2AhTVYAX9Gd5mN&_nc_ht=scontent.fcbb1-2.fna&oh=c7bf9ab8a4835d7447f3d4d688108c8a&oe=60EA11E7) 

- Example based on the core package, this package contains a set of predefined scripts.

  ![](https://scontent.fcbb1-2.fna.fbcdn.net/v/t1.6435-9/213922997_129776635949323_8902519509327435200_n.jpg?_nc_cat=101&ccb=1-3&_nc_sid=730e14&_nc_ohc=AxaRhPZBimAAX_s7Xc_&_nc_ht=scontent.fcbb1-2.fna&oh=8733d5cd6acf0ebe36e6065120af3bf0&oe=60EAA57B)

  The npm run build command should be used to test that the build of changes is successful. As it is an independent package, it is difficult to test the latest changes made without having to publish the library in npm.

- To facilitate the task of testing the packages locally we will use the **yalc** library, install it globally. **npm i -g yalc**

   - On the package root use the **yalc publish** command to publish the library locally.

   - In a test project use the **yalc add @pxp-nd/core** command to add the library to your project dependencies.

  This way you will have a local version in your project where you can test your latest changes.

- Once the changes have been tested, you must move the version of the package to a next one depending on the criteria of the changes made

  ![](https://scontent.fcbb1-1.fna.fbcdn.net/v/t1.6435-9/213312844_129789829281337_1287455911306791636_n.jpg?_nc_cat=104&_nc_rgb565=1&ccb=1-3&_nc_sid=730e14&_nc_ohc=gHtEADrEohQAX-sVJWj&_nc_ht=scontent.fcbb1-1.fna&oh=ff21d4136c02498444398c7d415f5e8d&oe=60EADDA8)

  For the example I must change to a new version 1.1.1 for example

- Now I must publish the library in npm, you must log in with an npm user with the **npm login** command, this will ask you for a username, password and registered mail of npm.

- Use the **npm publish** command to publish the latest package changes.

- Make sure to **git push** the changes made.

  Having a separate structure can be complex to understand, you must use the **lerna **library, which will allow us to automate some tasks jointly for all packages. The configuration and use of **lerna **is still under investigation.

**References:**
   - https://github.com/wclr/yalc
   - https://lerna.js.org/
   - https://docs.npmjs.com/creating-and-publishing-scoped-public-packages

  