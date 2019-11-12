**What are partials?**

Partials are .ejs files that contain code snippets that can be reused in other .ejs files. This is useful for HTML that repeats on different pages such as headers and footers.  

**How do I use partials?** 

You can add your snippets to the HTML in your .ejs files by putting "include('filePathOfPartial')" between the EJS template delimiters:  
`<%- include('partials/navigation') %>`

**Why is there a dash on the opening delimiter?**

The dash in <%- is what allows the output of unescaped HTML. If you don't include the dash, HTML tags will be escaped. 