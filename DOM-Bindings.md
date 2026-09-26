Constraint variables alone aren't useful until they are connected with some form of output. Usually, this will be in the form of a *DOM binding* to keep DOM properties in sync with variable values. There are several ways to create DOM bindings:

- [`cjs.bindAttr(elem, attr_name, value)`](https://cjs.from.so/api/interfaces/ConstraintJS.html#bindattr) — set any attribute of `elem`
- [`cjs.bindChildren(elem, value)`](https://cjs.from.so/api/interfaces/ConstraintJS.html#bindchildren) — set the child nodes of `elem`. `value` may be an array.
- [`cjs.bindClass(elem, value)`](https://cjs.from.so/api/interfaces/ConstraintJS.html#bindclass) — set the class name of `elem`
- [`cjs.bindCSS(elem, attr_name, value)`](https://cjs.from.so/api/interfaces/ConstraintJS.html#bindcss) — set a CSS property of `elem`
- [`cjs.bindHTML(elem, value)`](https://cjs.from.so/api/interfaces/ConstraintJS.html#bindhtml) — set the HTML contents of `elem`
- [`cjs.bindText(elem, value)`](https://cjs.from.so/api/interfaces/ConstraintJS.html#bindtext) — set the text of `elem`
- [`cjs.bindValue(elem, value)`](https://cjs.from.so/api/interfaces/ConstraintJS.html#bindvalue) — set the value of a text input `elem`

For example, suppose we have a DOM element named `my_elem` (`my_elem` can be a DOM element, a `NodeList`, a JavaScript array, a ConstraintJS array, or a jQuery object):

    var bg_color = cjs.constraint("red");
    var binding = cjs.bindCSS(my_elem, "background-color", bg_color); // my_elem has a red background
    bg_color.set("blue"); // my_elem now has a blue background

`bindAttr` and `bindCSS` also accept an object of names and values, as in `cjs.bindCSS(my_elem, {backgroundColor: bg_color})`.

Here, `binding` is a [binding object](https://cjs.from.so/api/classes/Binding.html). This binding object has several operations to modify how it works:

- [`.pause()`](https://cjs.from.so/api/classes/Binding.html#pause) - pauses the binding, can be resumed with:
- [`.resume()`](https://cjs.from.so/api/classes/Binding.html#resume) - resume a paused binding
- [`.destroy()`](https://cjs.from.so/api/classes/Binding.html#destroy) - remove the binding
- [`.throttle(ms)`](https://cjs.from.so/api/classes/Binding.html#throttle) - require at least `ms` milliseconds between updates to the DOM attribute

### Input Value Constraints
Related to bindings are *input value constraints*. Input value constraints are constraints whose values are bound to the value of an `<input>` element. [`cjs.inputValue(elem)`](https://cjs.from.so/api/interfaces/ConstraintJS.html#inputvalue) creates an input value constraint. For instance, suppose `my_input_elem` is an `<input>` element.

    var input_val = cjs.inputValue(my_input_elem);

The above code creates a constraint called `input_val` whose value is constrained to the value of `my_input_elem`.

* * *
[Next: Detecting Variable Changes](Detecting-Variable-Changes)

[Previous: ConstraintJS Internals](ConstraintJS-Internals)
