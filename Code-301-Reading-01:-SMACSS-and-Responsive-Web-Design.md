**Takeaways from [Intro to Responsive Web Design by Shay Howe](https://learn.shayhowe.com/advanced-html-css/responsive-web-design/)**

Responsive web design is an approach that seeks to change the layout of a website based on the size of the viewport and other factors, in order to make the site easy to use and visually appealing across a variety of devices. One part of making a site responsive is to style the element size based on percentages or [ems](https://en.wikipedia.org/wiki/Em_(typography)) instead of fixed pixel sizes. In addition, media queries can be used to specify styles based on factors such as a device's viewport width, its current orientation (portrait or landscape), the device's screen resolution, or what a physical printout of the page should look like. 

NOTE: Howe mentions the following: "Your instinct might be to write media query breakpoints around common viewport sizes as determined by different device resolutions, such as 320px, 480px, 768px, 1024px, 1224px, and so forth. This is a bad idea." Howe then goes on to show the following example wherein they do not use specific device widths, but instead 4 generic viewport widths to cover most situations.*

<pre><code>@media screen and (min-width: 400px)  {...}
@media screen and (min-width: 600px)  {...}
@media screen and (min-width: 1000px) {...}
@media screen and (min-width: 1400px) {...} </code></pre>

*It looks like there's some debate about breakpoints vs. min-width. I found some interesting articles if you would like to read more about this:
- https://css-tricks.com/snippets/css/media-queries-for-standard-devices/
- https://responsivedesign.is/articles/why-you-dont-need-device-specific-breakpoints/

NOTE: There are 4 media query types: all, screen, print, and speech (https://developer.mozilla.org/en-US/docs/Web/CSS/Media_Queries/Using_media_queries)

Howe's article also mentions that it is a good practice to have the mobile design be your starting point/default, with media queries then added to your CSS for larger viewports. This means that a mobile device will not have to spend processing time readjusting for its smaller viewport.

Another interesting point from this article was the explanation of the viewport meta tag. When you enter either "!" or "HTML:5" in VS Code, [Emmet](https://medium.com/@kartik2406/web-development-with-vs-code-part-1-emmet-6af80f0f630c) will pre-fill the meta information. One of the auto-populated tags is `<meta name="viewport" content="width=device-width, initial-scale=1.0">`. From the article, the reason that we would explicitly set the width to the device's width is that "many mobile devices still do not know the initial width or scale of the website. Therefore, they may not interrupt[sic--I think this is meant to say "interpret"] media queries." And specifying "initial scale" to 1 lets the browser know to not set the _initial view_ of the site as zoomed in or out (though a user can certainly zoom in or out once they're on the site as long as you don't explicitly disable this option--you wouldn't want to do this anyway for accessibility reasons).

**Highlights from [All About Floats by Chris Coyier](https://css-tricks.com/all-about-floats/)**
- when a parent element only contains elements within it that have a "float" style set on them, the height of the parent element "collapses" to zero
- in order to adjust the height of the parent element to the height of the floated elements it contains, there are a few different "clearing" approaches that can be used, one of which is to create an empty div element and then apply the `clear: both` style to it so that it clears (goes below) left and right floated elements (if that is your desired outcome)

**Highlights from [Don’t Overthink It Grids by Chris Coyier](https://css-tricks.com/dont-overthink-it-grids/)**
- regarding the `[class*='col-']` example, I didn't realize you could use a the `*` wildcard to select classes that contain a part of a class name, very cool
- this article made me aware of the `box-sizing: border-box` style that allows an element to stay the width that you set it, and if you set the border and padding it will automatically resize itself to fit within the overall size you set (more on this [here](https://developer.mozilla.org/en-US/docs/Web/CSS/box-sizing))

**Highlights from [CSS Floats Explained By Riding An Escalator by Kevin Kononenko]( https://www.freecodecamp.org/news/css-floats-explained-by-riding-an-escalator-57fa55232333/)**
- a good visual for explaining how the `clear: both` style essentially resets the flow of floated elements so that the cleared element fills the space below the floated elements above it
- a cleared element essentially draws a line in the sand so that the flow of any floated elements that follow it will be restarted

**Highlights from [Scalable and Modular Architecture for CSS ("SMACSS") by Jonathan Snook](http://smacss.com/book/)**
- Snook recommended something I hadn't thought of before which is to **always specify a body background color because some users may define their own background as something other than white.** 
- Snook favors the use of class selectors over ID selectors in order to decrease unnecessary specificity (though Snook acknowledges that IDs come in handy for use in JavaScript).
- Module rules are used to style standalone components. These rules makes it easier to move modules around in the HTML structure without breaking the layout because they are not dependent on parent elements. In order to do this, Snook says to only use well-named _**classes**_ (no IDs or element selectors). 
- Snook also talks about limiting the use of multi-level selectors in your CSS because this "forces a much greater dependency on a particular HTML structure" which then makes it harder to restructure your HTML.
