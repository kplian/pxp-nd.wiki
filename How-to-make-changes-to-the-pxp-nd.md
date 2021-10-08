## How to make changes to the pxp-nd


- Clone the repository https://github.com/kplian/pxp-nd.git

- Switch to branch `main - git checkout main`.

- The repository is now a set of submodules containing its own dependencies. This implies that an `npm install` must be performed on each package.


For example inside the file `node_modules/pxp-nd/common/dis/entities/index.ts`


It is where the entities are located, we first **import** the entities and then **export** them, we do the same for the controllers.

## How to publish in npm

In console we go to `pxp-nd/packages/common`, first we do an `npm run build` to test that the compilation of the changes is correct and generate the javascripts. Being an independent package, it is difficult to test the latest changes made without having to publish the library in npm.


```
npm run build
```
To publish in npm, you must log in with an npm user with the npm login command, this will ask you for a username, password and registered mail of npm.


```
npm login
```

Use the `npm publish` command to publish the latest package changes (Once the changes have been tested, you must move the package version to the next one depending on the criteria of the changes made, so as not to have errors when publishing inside the `package.json` file)

```
npm publish
```

Make sure to `git push` the changes made.

## How to publish locally

To facilitate the task of testing the packages locally we will use the **yalc** library, install it globally.

```
npm i -g yalc
```
Make sure you have generated the build.

```
npm run build
```

On the package root use the `yalc publish` command to publish the library locally.

```
yalc publish
```

In a test project use the following command to add the library to your project dependencies.

```
yalc add @pxp-nd/core
```

This way you will have a local version in your project where you can test your latest changes.

Having a separate structure can be complex to understand, you must use the lerna library, which will allow us to automate some tasks jointly for all packages. The configuration and use of lerna is still under investigation.

### **References:**
   - https://github.com/wclr/yalc
   - https://lerna.js.org/
   - https://docs.npmjs.com/creating-and-publishing-scoped-public-packages

  