ConstraintJS automatically detects and manages dependencies (relationships) between constrainable variables. For instance, in the previous code snippet, a dependency from x to y was established, which we will illustrate conceptually with an arrow from variable `x` to `y`:

***
![y depends on x](http://cjs.from.so/tutorial/images/x_to_y_dependency.png)

`y` depends on `x` (think of `x`'s value as flowing to `y`)
***

This dependency lets ConstraintJS know that whenever x changes, ConstraintJS knows that y has also changed. When we call:

    x.set(9)
`y` and any other variables that depend on `x` are marked as invalid, which means that their values needs to be recomputed:

***
![y is invalidated after x changes](http://cjs.from.so/tutorial/images/x_to_invalid_y.png)

`y` is invalidated after `x` changes
***

To invalidate a variable manually, call it's `.invalidate` function.

ConstraintJS uses a "pull model" for constraints, meaning that `y` is not recomputed only when its value is requested; not as soon as it's invalidated. When `y`'s value is not invalid, ConstraintJS caches its value so that it isn't recomputed unnecessarily. To illustrate, consider the following snippet of code, where although `x`'s value changes three times, `y`'s value is only recomputed twice:

    var y = cjs(function() {
        console.log("recomputing y");
        return x.get() + 1;   // y <- x + 1
    });
            
    x.get();   // = 2
    y.get();   // = 3, "recomputing y" printed
    y.get();   // = 3, nothing printed
    x.set(9);  // x <- 9
    x.set(10); // x <- 10
    x.set(11); // x <- 11
    y.get();   // = 12, "recomputing y" printed
For more details on the exact algorithm, read this paper.

[Next: Detecting Variable Changes](Detecting-Variable-Changes)

[Previous: Constraint Variables](Constraint-Variables)