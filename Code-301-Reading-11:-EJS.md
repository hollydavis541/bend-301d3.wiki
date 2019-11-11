**What is EJS?**

EJS stands for Embedded JavaScript. It is a templating engine used by node.js that allows you to create HTML templates using JavaScript. The general syntax for the template is <% %>, but there are various modifications to this depending on what you are trying to do. For example, to put an if statement into your template would look like the following: 
```
<% if (dog) { %>
  <h1><%= dog.name %></h1>
<% } %>
```
The various options for templating can be found [here](https://www.npmjs.com/package/ejs).

[Layouts](https://www.npmjs.com/package/express-ejs-layouts) provides a useful wrapper for templates. This feature is not native to EJS, so you have to install this package using the following command:  
$ npm i express-ejs-layouts. The to use them add the following to your server.js  

And then to require/use it in your server.js:  
var expressLayouts = require('express-ejs-layouts');
app.use(expressLayouts);