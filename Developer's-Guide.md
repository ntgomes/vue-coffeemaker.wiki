Welcome to the VueCoffeeMaker wiki! <br />
This wiki page will provide a high-level explanation of how VueCoffeeMaker works behinds the scenes.<br/>
_A little knowledge in HTML, CSS, and JavaScript is recommended for reading this guide, but not required._ 

# Table of Contents
* [Getting Started](https://github.com/ntgomes/vue-coffeemaker/wiki/Developer%27s-Guide/#getting-started)
* Frontend
    * The Gateway into Vue
    * App.vue : The Centerpiece of Structure in VueCoffeeMaker
    * The Components of VueCoffeeMaker
    * Connecting the Components and the Centerpiece
* Backend
    * server.js : Working with Node.js
    * api.js : Work with REST API

# Getting Started
Before looking at the code, it would be helpful to know how the project was initially set up. VueCoffeeMaker was created using `vue-cli`, which is a fast command-line program for easily creating a template for VueJS projects.<br/>

To get `vue-cli`, you must first have `npm` installed on your computer. `npm` stands for Node Package Manager, and is the standard for importing modules and libraries within your JavaScript code. With over hundreds of thousands of packages today, `npm` serves as a repository for functionality that you want in your program that someone else has already coded for you.<br/>
To install `npm`, you should ensure that Node.js is installed on your computer. The download link for that can be found here: [https://nodejs.org/en/download/](https://nodejs.org/en/download/). Node.js will be covered later in this guide.

Once Node.js is installed, you can go into a directory of your choice and open Command Prompt/Terminal at that location. Then type in the following:<br/>
`npm install -g @vue/cli`<br>
You can verify that vue is installed by typing in the following:<br>
`vue --version`

This leads us back to how VueCoffeeMaker was made; these set of commands (along with the default values for `vue init`) were used:
```bash
# For the sake of this guide, the purpose of 'pwa' in the next line is to make the application work on any browser 
vue init pwa vue-coffeemaker
# Accept all of the default values for the prompts

# After creating the project, navigate to the project folder
cd ./vue-coffeemaker
# Install all packages stated in the package.json file present in the project folder
npm install
# Test run the website
npm run dev
```
And that is how VueCoffeeMaker was initialized! <br>
As an aside, it's helpful to know how `npm` installed all of the required components for your program. As noted above, `npm` uses a file called 'package.json' in your project folder to figure out what it needs to install. In particular, there is a section, called `dependencies`, that the file contains to indicate installed packages. Below is the `dependencies` section for VueCoffeeMaker's package.json file:

```json
   "dependencies": {
    "@okta/jwt-verifier": "^1.0.0",
    "@okta/okta-vue": "^1.3.0",
    "@vue/cli-service": "^4.2.2",
    "@vue/eslint-config-standard": "^5.1.1",
    "axios": "^0.19.2",
    "body-parser": "^1.19.0",
    "bootstrap": "^4.4.1",
    "bootstrap-vue": "^2.4.0",
    "cors": "^2.8.5",
    "eslint-plugin-promise": "^4.2.1",
    "eslint-plugin-standard": "^4.0.1",
    "eslint-plugin-vue": "^6.1.2",
    "finale-rest": "^1.1.1",
    "jwt-verifier": "^1.0.1",
    "mysql2": "^2.1.0",
    "properties-reader": "^1.0.0",
    "sequelize": "^5.21.4",
    "vue": "^2.5.2",
    "vue-router": "^3.0.1"
  }
```
Therefore, whenever you call `npm install` in your project folder, `npm` will look for what's in the `dependencies` section of your package.json file and download and install from a network the indicated packages into your project. There's also the `dev-dependencies` section of package.json, but that's mostly automatically created when running `vue init` like shown before. <br>
What this does for you while you are implementing your web application is letting you know which packages/libraries you can import into your code. If you are familiar with Maven when developing in Java, then npm's 'package.json' is much like JavaScript's version of Maven's 'pom.xml'. <br />

Now that you know how VueCoffeeMaker was set up, let's dive in to the source code and figure out how VueCoffeeMaker (and how Vue itself) works behind the scenes. 