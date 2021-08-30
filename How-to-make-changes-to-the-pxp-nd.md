### How to make changes to the @ pxp-nd

In pxp-nd in the main branch is packages, where we have all the packages that are in pxp-nd. Inside the `node_modules/pxp-nd/common/dis/entities/index.ts` file. To facilitate the task of testing the packages locally we will use the yalc library, install it globally.

```
npm i -g yalc
```

On the package root use the yalc publish command to publish the library locally.

```
yalc publish
```

In a test project use the `yalc add @pxp-nd/core` command to add the library to your project dependencies

```
yalc add @pxp-nd/core
```

This way you will have a local version in your project where you can test your latest changes.


It's where we first import the entities and then export them, we do the same for the controllers.

### How to post a change

In the console we go to `pxp-nd/packages/common`, first we do an `npm run build` to generate the javascripts and then `npm publish` if they are not logged in will ask them to log in with an account in npm, they have to create an account in **npm** to be able to publish.

```
npm run build
```

Before doing npm publish we must change the version so as not to have any errors, you must move the version of the package to the next one depending on the criteria of the changes made in the package.json for example `" version ":" 1.1.8 "`

```
npm run publish
```

Once published we can upload our changes with `git add`, `git commit` and `git push origin main`



  The npm run build command should be used to test that the build of changes is successful. As it is an independent package, it is difficult to test the latest changes made without having to publish the library in npm.



  Having a separate structure can be complex to understand, you must use the **lerna **library, which will allow us to automate some tasks jointly for all packages. The configuration and use of **lerna **is still under investigation.

**References:**
   - https://github.com/wclr/yalc
   - https://lerna.js.org/
   - https://docs.npmjs.com/creating-and-publishing-scoped-public-packages

  