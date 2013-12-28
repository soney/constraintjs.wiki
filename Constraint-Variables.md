ConstraintJS uses *constrainable variables* — regular JavaScript variables with wrappers that allow constraints to be added to them.

Any JavaScript object or widget may be turned into a constrainable variable using the [`cjs`](http://cjs.from.so/api.html#cjs) function with the variable as a parameter. For example:

    var x = cjs(1); // x <- 1
Creates `x`, a constrainable variable whose value is `1`. The `.get()` function fetches the value of a constrainable variable and `.set(value)` sets its value:

    x.get();  // = 1
    x.set(2); // x <- 2
    x.get();  // = 2
Dynamically computed variables can be created by passing a function as the parameter:

    var y = cjs(function() {
        return x.get() + 1;   // y <- x + 1
    });
        
    x.get();  // = 2
    y.get();  // = 3
    x.set(9); // x <- 9
    y.get();  // = 10
##Variable Modifiers
Constrainable variables also have several built-in utility methods to create new dependent variables. For instance, the declaration of y above may seem cumbersome but the same thing can be achieved with:

    y = x.add(1);  // y <- x + 1
In this case, `.add()` is a built-in function that creates a new constrainable variable. Other built-in functions include:

- `.add(...)` — take the sum
- `.sub(...)` — take the difference
- `.mul(...)` — take the product
- `.div(...)` — take the quotient
- `.eq(x)` — returns if the constraint variable `== x`
- `.strictEq(x)` — returns if the constraint variable `=== x`
- `.gt(x)` — returns if the constraint variable `> x`
- `.ge(x)` — returns if the constraint variable `>= x`
- `.lt(x)` — returns if the constraint variable `< x`
- `.le(x)` — returns if the constraint variable `<= x`
- `.round()` — rounds the constraint variable to the nearest integer

For a full list, see the [cjs.Constraint API docs](http://cjs.from.so/api.html#cjs.Constraint).

[Next: ConstraintJS Internals](ConstraintJS-Internals)

[Previous: Using ConstraintJS](Using ConstraintJS)