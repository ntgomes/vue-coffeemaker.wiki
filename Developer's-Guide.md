Welcome to the VueCoffeeMaker wiki! <br />
This wiki page will provide a high-level explanation of how VueCoffeeMaker works behinds the scenes.<br/>
_A little knowledge in HTML, CSS, and JavaScript is recommended for reading this guide, but not required._ 

# Table of Contents
* Getting Started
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
To install npm, you should ensure that Node.js is installed on your computer. The download link for that can be found here: [https://nodejs.org/en/download/](https://nodejs.org/en/download/). Node.js will be covered later in this guide.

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
And that is how VueCoffeeMaker was made! 
