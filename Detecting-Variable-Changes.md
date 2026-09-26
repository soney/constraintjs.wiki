### onChange
When constraints affect some non-DOM property (e.g. RaphaelJS objects or SVG objects), a more general mechanism can be used. [`.onChange(callback)`](https://cjs.from.so/api/classes/Constraint.html#onchange), for instance, specifies to call `callback` whenever a constraint's value is invalidated (see the ["Internals"](ConstraintJS-Internals) section for a discussion on invalidation). `callback` can then perform any necessary updates.

    var c = cjs.constraint(1);
    c.onChange(function() {
        console.log("now: " + c.get());
    });

    c.set(2); // now: 2

`.onChange(callback)` hooks can be removed with the [`.offChange(callback)`](https://cjs.from.so/api/classes/Constraint.html#offchange) function.

### liven
[`cjs.liven(func)`](https://cjs.from.so/api/interfaces/ConstraintJS.html#liven) calls `func` right away, and again whenever any constraints that `func` fetches are invalidated. For instance:

    var x = cjs.constraint(0),
        y = cjs.constraint(0);
    var live_fn = cjs.liven(function() {
        var x_val = x.get(),
            y_val = y.get();

        some_other_library.setPosition(x_val, y_val);
    });

The above snippet will automatically call `some_other_library.setPosition` whenever `x` or `y` changes. `live_fn.destroy()` stops it.

* * *
[Next: Array & Map Constraints](Array-&-Map-Constraints)

[Previous: DOM Bindings](DOM-Bindings)
