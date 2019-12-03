What is JQUERY?
jQuery is a JavaScript file that you include in your web pages. It lets you find elements using CSS selectors and then do something with the elements using jQuery methods.
Typically instead of writing out jQuery() you will use shorthand $().
In order to use jQuery the first thing you have to do is include the script in your HTML page. This is done at the end of the page before the closing </body> tag. You must include BOTH the script tag for the jQUERY and the script tag for a second JS file that actually uses the jQuery selectors and methods to update the content of the HTML page.

Why use jQuery?
Not all browsers support the latest methods of selecting elements (IE doesn't treat white space between elements as text nodes, wile other browsers do)
Rather then learn a new why to do the same old stuff jQuery uses a language that is already familiar to front-end developers.

jQuery:
uses CSS selectors which are faster at selecting elements
can be more accurate at which elements to select
require a lot less code then DOM methods
are already used by most if not all front end developers
offers developers simpler ways to;
loop through elements
add/remove elements through the DOM tree
handle events
fade elements into/ out of view
chaining of methods
cross browser compatibility

***there are two versions of jQuery currently running (jQuery 1.9+ and jQuery2.0+) therefore the the jQuery file name should include the version number in it, if you do not the browser might try and use a cached version of the file that has unintended outcomes to your code.***

PAIR PROGRAMING


