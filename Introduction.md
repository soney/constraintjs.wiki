ConstraintJS is a JavaScript library for creating *constraints* — relationships between variables that are declared once and automatically maintained. An example of a simple constraint is: `y` is always `x + 1`. Setting `var y = x + 1` in standard JavaScript won't work because as soon as `x` changes, `y` would be *invalid*.

With ConstraintJS, this relationship would be expressed by declaring `x` as a *constraint variable* and declaring `var y = x.add(1)`. Now, whenever `x` changes, `y`'s value automatically updates with it. ConstraintJS allows constraints to be declared between variables, DOM attributes, CSS properties, and more.

[Next: Using ConstraintJS](Using-ConstraintJS)