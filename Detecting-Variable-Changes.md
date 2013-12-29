Constraint variables alone aren't useful until they are connected with some form of output. Usually, this  will be in the form of a *DOM binding* to update DOM properties (discussed [next section](DOM-Bindings)).

The previous sections have gone over some basic ways to create constrainable variables. Next, we're going to go over some ways to use them. The simplest way is with the `c.onChange(callback, [thisArg])` method, which calls callback whenever `c` changes:

    var c = cjs(1);
    c.onChange(function(new_val, old_val) {
        console.log("was :" + old_val +", now: " + new_val);
    }); // was: null, now: 1

    c.set(2); // was: 1, now: 2
`.onChange` accepts a `callback` function.

`.onChange(callback)` hooks can be removed with the `.offChange(callback)` function.

[Next: DOM Bindings](DOM-Bindings)

[Previous: ConstraintJS Internals](ConstraintJS-Internals)