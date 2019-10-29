**Benefits of jQuery**
- easier to select elements using CSS-style selectors
- can perform several tasks in a single line of code
- allows for creation of event handlers that do not require additional fallback code because accounting for older browsers is built into the jQuery library (under the hood)

There are a lot of methods that can be used to locate and make changes to the DOM. Here are some handy cheatsheets:
- https://oscarotero.com/jquery/
- https://api.jquery.com/
- https://htmlcheatsheet.com/jquery/
- http://overapi.com/jquery

**Chaining Methods**
- "Chaining" allows you to use multiple methods on the same element query. You can do this either on a single line or on separate lines for better readability.
- methods that GET/RETRIEVE information CANNOT be chained
- most methods that SET/UPDATE information CAN be chained

**The .html() Method**
- When this method is used to GET/RETRIEVE information, it will only retrieve the HTML for the FIRST element of that query (and any HTML of that first element's descendants)
- When this method is used to SET/UPDATE information, it will update the HTML for ALL of the elements from that query

**The .text() Method**
- When this method is used to GET/RETRIEVE information, it will retrieve the text for ALL elements of that query (and any text of the elements' descendants)
- When this method is used to SET/UPDATE information, it will update the text for ALL of the elements from that query