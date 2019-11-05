**Terms**
- V8 engine: This is what allows JavaScript to be processed in your Chrome browser
- Node.js: A program that allows JavaScript to be processed independent of a browser
- npm: stands for "node package manger" (or "noodles, poodles, and more" if you look at the [npm site](https://www.npmjs.com/) today haha--they change the header daily because they are goofballs which I thoroughly approve of); npm is bundled with Node.js

**Server Creation Steps**
- in your command line confirm that node is already installed: $ node -v
- confirm npm is installed (should be if node is): $ npm -v
- create your project directory: $ mkdir awesomeproject
- go into the directory: $ cd awesomeproject
- open VS Code: $ code .
- CLI commands going forward should be executed inside the awesomeproject directory
- copy .eslintrc.json and .gitignore from Code 301 configs
- create your server file: $ touch server.js
- add "console.log("Hello, World!")" to your server.js file and save
- proof of life (the following should return "Hello, World!" in your CLI: $ node server.js
- install package: $ npm init -y
- a "package.json" file will appear
- create a .env file: $ touch .env
- add "PORT = 3000" to your .env file and save
- add the following to your server.js file and save

~~~
'use strict';

require('dotenv').config();
const express = require('express');
const cors = require('cors');
const PORT = process.env.PORT;
const app = express();
app.use(cors());

app.get('/', (request,response) => {
  response.send('Home Page!');
});

app.listen(PORT, () => console.log(`App is listening on ${PORT}`) );
~~~

- create express depdency: $ npm i express
- create express depdency: $ npm i cors
- create express depdency: $ npm i dotenv
- if you look at your package.json file at this point, you'll see these 3 dependencies listed at the end; also when you created the first dependency, a package-lock.json file is created as well as your node_modules folder
- Start Your Server! $ node server.js (will show what port it's running on)
- check it out: go to http://localhost:3000/ (or whatever port number you assigned in your browser and you should see "Home Page!"
