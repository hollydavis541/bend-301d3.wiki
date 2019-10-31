**What is Regex and what is it used for?**

"A regular expression is a sequence of characters used for parsing and manipulating strings. They are often used to perform searches, replace substrings and validate string data." ([source](https://www.sitepoint.com/demystifying-regex-with-practical-examples/))

An everyday example of using regex would be to enforce password requirements. Let's say a user enters a new password into a field and you, the awesome programmer™, want to make sure that password meets the minimum requirements. There's a regex for that! [This article](https://www.sitepoint.com/demystifying-regex-with-practical-examples/) gives the following example:

Sample password requirements
- 6 to 12 characters in length
- Must have at least one uppercase letter
- Must have at least one lower case letter
- Must have at least one digit
- Should contain other characters

Regex pattern `^(?=.*[a-z])(?=.*[A-Z])(?=.*\d).{6,12}$`

Another password example and breakdown of what the regex pattern is doing can be found [here](https://www.thepolyglotdeveloper.com/2015/05/use-regex-to-test-password-strength-in-javascript/) (includes HTML and JavaScript code examples).

**Some Helpful Regex Resources**
- MDN: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_Expressions
- How to Use Regex in JavaScript: https://www.youtube.com/watch?v=6-5Se9Ym1E4
- JavaScript Regex Visualizer: https://jex.im/regulex/#!flags=&re=%5E(a%7Cb)*%3F%24
- Regex Examples Library: http://regexlib.com/
- https://hugogiraudel.com/2015/08/19/learning-regular-expressions-the-practical-way/ (informative article, plus it has a cat gif and comics in it 😄).
- https://regexone.com/ (Conor McCue told me about this helpful tutorial)
- https://medium.com/factory-mind/regex-cookbook-most-wanted-regex-aa721558c3c1
- https://regexr.com/
- https://www.rexegg.com/
- https://regex101.com/
