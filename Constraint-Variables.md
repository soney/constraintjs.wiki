ConstraintJS relies on *constraint variables* —-- small wrappers around regular JavaScript objects that allow constraints to be added to them. Any JavaScript object or widget can be turned into a constraint variable using the [`cjs.constraint`](http://cjs.from.so/api/#cjs_constraint) function. For example:

    var x = cjs.constraint(1); // x <- 1
Creates `x`, a constraint variable whose value is `1`. [`.get()`](http://cjs.from.so/api/#cjs_Constraint_prototype_get) fetches the value of a constrainable variable and [`.set(value)`](http://cjs.from.so/api/#cjs_Constraint_prototype_set) sets its value:

    x.get();  // = 1
    x.set(2); // x <- 2
    x.get();  // = 2
Dynamically computed variables can be created by passing a function as the parameter:

    var y = cjs.constraint(function() {
        return x.get() + 1;   // y <- x + 1
    });
        
    x.get();  // = 2
    y.get();  // = 3
    x.set(9); // x <- 9
    y.get();  // = 10

##Variable Modifiers
Constrainable variables also have several built-in utility methods to create new dependent variables. For instance, the declaration of y above may seem cumbersome but the same thing can be achieved with:

    y = x.add(1);  // y <- x + 1
In this case, [`.add()`](http://cjs.from.so/api/#cjs_Constraint_prototype_add) is a built-in function that creates a new constraint variable. Other built-in functions include:

- [`.add(...)`](http://cjs.from.so/api/#cjs_Constraint_prototype_add) — take the sum
- [`.sub(...)`](http://cjs.from.so/api/#cjs_Constraint_prototype_sub) — take the difference
- [`.mul(...)`](http://cjs.from.so/api/#cjs_Constraint_prototype_mul) — take the product
- [`.div(...)`](http://cjs.from.so/api/#cjs_Constraint_prototype_div) — take the quotient
- [`.or(...args)`](http://cjs.from.so/api/#cjs_Constraint_prototype_or) — Returns the first truthy value in the array `[this].concat(args)` or `false
- [`.and(...args)`](http://cjs.from.so/api/#cjs_Constraint_prototype_and) — Returns the last value in the array `[this].concat(args)` if every value is truthy. Otherwise, returns `false`.
- [`.eq(...)`](http://cjs.from.so/api/#cjs_Constraint_prototype_eq) — returns if the constraint variable `== x`
- [`.eqStrict(x)`](http://cjs.from.so/api/#cjs_Constraint_prototype_eqStrict) — returns if the constraint variable `=== x`
- [`.gt(x)`](http://cjs.from.so/api/#cjs_Constraint_prototype_gt) — returns if the constraint variable `> x`
- [`.ge(x)`](http://cjs.from.so/api/#cjs_Constraint_prototype_ge) — returns if the constraint variable `>= x`
- [`.lt(x)`](http://cjs.from.so/api/#cjs_Constraint_prototype_lt) — returns if the constraint variable `< x`
- [`.le(x)`](http://cjs.from.so/api/#cjs_Constraint_prototype_le) — returns if the constraint variable `<= x`
- [`.round()`](http://cjs.from.so/api/#cjs_Constraint_prototype_round) — rounds the constraint variable to the nearest integer
- [`.sin()`](http://cjs.from.so/api/#cjs_Constraint_prototype_sin) — returns `Math.sin(this)`

For a full list of modifier functions, see the [cjs.Constraint API docs](http://cjs.from.so/api.html#cjs_Constraint).
* * *
[Next: ConstraintJS Internals](ConstraintJS-Internals)

[Previous: Using ConstraintJS](Using ConstraintJS)