CSS and DOM attributes may also be bound to variable values. There are several utility functions to modify their values:

- `.class(value)` — set the class name of a DOM object
- `.attr(attr_name,value)` — set any attribute of the DOM obj.
- `.css(attr_name,value)` — set a CSS attribute of the DOM obj.
- `.text(value)` — set the text value of a DOM obj.
- `.val(text)` — set the value of a text input obj.
- `.children(value)` — set the child nodes of a DOM obj. value may be an array.

For example:

    var bg_color = cjs("red");
    selected.css("background-color", bg_color); // Everything with class selected now has a red background
    bg_color.set("blue"); // Everything with class selected now has a blue background

[Next: Detecting Variable Changes](Detecting-Variable-Changes)

[Previous: ConstraintJS Internals](ConstraintJS-Internals)