ConstraintJS relies on *constraint variables* — small wrappers around regular JavaScript objects that allow constraints to be added to them. Any JavaScript object or widget can be turned into a constraint variable using the [`cjs.constraint`](https://cjs.from.so/api/interfaces/ConstraintJS.html#constraint) function. For example:

    var x = cjs.constraint(1); // x <- 1

Creates `x`, a constraint variable whose value is `1`. [`.get()`](https://cjs.from.so/api/classes/Constraint.html#get) fetches the value of a constrainable variable and [`.set(value)`](https://cjs.from.so/api/classes/Constraint.html#set) sets its value:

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

## Variable Modifiers
Constrainable variables also have several built-in utility methods to create new dependent variables. For instance, the declaration of y above may seem cumbersome but the same thing can be achieved with:

    y = x.add(1);  // y <- x + 1

In this case, [`.add()`](https://cjs.from.so/api/classes/Constraint.html#add) is a built-in function that creates a new constraint variable. Other built-in functions include:

- [`.add(...)`](https://cjs.from.so/api/classes/Constraint.html#add) — take the sum
- [`.sub(...)`](https://cjs.from.so/api/classes/Constraint.html#sub) — take the difference
- [`.mul(...)`](https://cjs.from.so/api/classes/Constraint.html#mul) — take the product
- [`.div(...)`](https://cjs.from.so/api/classes/Constraint.html#div) — take the quotient
- [`.or(...args)`](https://cjs.from.so/api/classes/Constraint.html#or) — Returns the first truthy value in the array `[this].concat(args)` or `false`
- [`.and(...args)`](https://cjs.from.so/api/classes/Constraint.html#and) — Returns the last value in the array `[this].concat(args)` if every value is truthy. Otherwise, returns `false`.
- [`.eq(...)`](https://cjs.from.so/api/classes/Constraint.html#eq) — returns if the constraint variable `== x`
- [`.eqStrict(x)`](https://cjs.from.so/api/classes/Constraint.html#eqstrict) — returns if the constraint variable `=== x`
- [`.gt(x)`](https://cjs.from.so/api/classes/Constraint.html#gt) — returns if the constraint variable `> x`
- [`.ge(x)`](https://cjs.from.so/api/classes/Constraint.html#ge) — returns if the constraint variable `>= x`
- [`.lt(x)`](https://cjs.from.so/api/classes/Constraint.html#lt) — returns if the constraint variable `< x`
- [`.le(x)`](https://cjs.from.so/api/classes/Constraint.html#le) — returns if the constraint variable `<= x`
- [`.round()`](https://cjs.from.so/api/classes/Constraint.html#round) — rounds the constraint variable to the nearest integer
- [`.sin()`](https://cjs.from.so/api/classes/Constraint.html#sin) — returns `Math.sin(this)`

For a full list of modifier functions, see the [Constraint API docs](https://cjs.from.so/api/classes/Constraint.html).
* * *
[Next: ConstraintJS Internals](ConstraintJS-Internals)

[Previous: Using ConstraintJS](Using-ConstraintJS)