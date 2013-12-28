CSS and DOM attributes may also be bound to variable values. First, select the elements to be modified using cjs.$(selector). For instance:

var selected = cjs.$(".selected");
After the DOM elements are selected, there are several utility functions to modify their values:

.class(value) — set the class name of a DOM object
.attr(attr_name,value) — set any attribute of the DOM obj.
.css(attr_name,value) — set a CSS attribute of the DOM obj.
.text(value) — set the text value of a DOM obj.
.val(text) — set the value of a text input obj.
.children(value) — set the child nodes of a DOM obj. value may be an array.
For example:
var bg_color = cjs("red");
selected.css("background-color", bg_color); // Everything with class selected now has a red background
bg_color.set("blue"); // Everything with class selected now has a blue background

[Next: Array Constraints](Array-Constraints)

[Previous: Detecting Variable Changes](Detecting-Variable-Changes)