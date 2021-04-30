## Installation

To install pxp-nd you have to follow these steps:

- First we have to have node.js installed, you can download it by clicking on the following link <https://nodejs.org/es/> you must download the version 12
 (
recommended for most users).

![](https://tutorialesdeaplicaciones.com/wp-content/uploads/2020/03/Screen-Shot-2020-03-02-at-11.53.24-768x202.png)

- Check the node version in the console.

   `node -v`

- Check the version of the npm in the console.

  `npm -v`


- Install typeorm globally with the following command in console.

  `npm install typeorm -g`

- Once you are ready you can start downloading the pxp-nd from the repository, executing the following command in the console.

  `git clone https://github.com/kplian/pxp-nd.git`

- We open the folder where pxp-nd is installed with the following command in console.

  `cd pxp-nd`

- In the latest versions of Node.js when we use npm to install or update a dependency we can have an error with the npm security audits and 
  vulnerabilities, we can avoid that error before installing the dependencies using the following command in the console.

   `npm npm cache clean --force`

- Inside the pxp-nd folder we execute the following command in the console, to begin the installation of all the dependencies.

   `npm install`

- End of installation