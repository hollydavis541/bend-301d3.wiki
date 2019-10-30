Handlebars.js is a JavaScript library that you can [add to your page via a script tag](https://cdnjs.com/libraries/handlebars.js) that then allows you to add templates directly in your HTML that can pull in data passed to the {{handlebars}} you define. Note that you use a script tag at the end of (or just outside of) your `<body>` in order to bring in the library, and then you also use script tag(s) to put handlebar templates within your `<body>` as needed. The script tag for the actual templates will look like this: 

`<script id="address-template" type="text/x-handlebars-template"><p>Some text interspersed with {{data}} and {{moredata}}</p></script>`

NOTE: The type="text/x-handlebars-template" attribute needs to be in this tag or else the browser will try to read this as JavaScript. 

**Handlebars.js Helper Functions**
- This library allows you to create helper functions in your app.js (or what have you) JavaScript file that you can then {{call}} within your handlebar template(s) that are in your HTML.
- Helper function syntax: Handlebars.registerHelper('halp', function() {})
- The first parameter above is the descriptive name you will use to call the function in handlebar template in your HTML (i.e. using "{{halp}}" in your handlebar template will call the helper function)
- similarly, you can create block helper functions in your JavaScript file; when you call a block helper function, you will use opening and closing handlebars 
- there are also some built-in block helper functions readily available to you to you such as {{if condition}} do something {{/if}} https://handlebarsjs.com/builtin_helpers.html