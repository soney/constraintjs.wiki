So far, all of the constraint variables we have discussed have been simple objects (constructed using [`cjs.constraint()`](https://cjs.from.so/api/interfaces/ConstraintJS.html#constraint)). However, constraint variables can also be arrays or objects (maps).

#### Arrays
[`cjs.array({value: arr})`](https://cjs.from.so/api/interfaces/ConstraintJS.html#array) creates an [Array constraint](https://cjs.from.so/api/classes/ArrayConstraint.html), which adds a constraint wrapper to all of the standard `Array.prototype` methods, including [`.pop()`](https://cjs.from.so/api/classes/ArrayConstraint.html#pop), [`.push()`](https://cjs.from.so/api/classes/ArrayConstraint.html#push), etc.

It also includes the special methods:
- [`.length()`](https://cjs.from.so/api/classes/ArrayConstraint.html#length) to get the array's length
- [`.item(index)`](https://cjs.from.so/api/classes/ArrayConstraint.html#item) to **get** the item at `index`
- [`.item(index, val)`](https://cjs.from.so/api/classes/ArrayConstraint.html#item) to **set** the item at `index` to `val`
- [`.itemConstraint(index)`](https://cjs.from.so/api/classes/ArrayConstraint.html#itemconstraint) to create a constraint whose value is always the array's value at `index`
- [`.toArray()`](https://cjs.from.so/api/classes/ArrayConstraint.html#toarray) converts this array to a JavaScript array

Example:

    var arr = cjs.array({
                  value: [1,2,3]
              });
    arr.push(4);
    arr.length(); // 4
    arr.toArray(); // [1,2,3,4]

#### Maps
[`cjs.map({value: obj})`](https://cjs.from.so/api/interfaces/ConstraintJS.html#map) creates a [Map constraint](https://cjs.from.so/api/classes/MapConstraint.html), which adds a constraint wrapper to a standard object with key/value pairs. It contains a number of [methods](https://cjs.from.so/api/classes/MapConstraint.html), including:

- [`.clear()`](https://cjs.from.so/api/classes/MapConstraint.html#clear) to clear every key/value pair
- [`.keys()`](https://cjs.from.so/api/classes/MapConstraint.html#keys) to fetch an array of keys
- [`.values()`](https://cjs.from.so/api/classes/MapConstraint.html#values) to fetch an array of values
- [`.forEach(callback)`](https://cjs.from.so/api/classes/MapConstraint.html#foreach) to loop through every key/value pair
- [`.has(key)`](https://cjs.from.so/api/classes/MapConstraint.html#has) to check if `key` is a key in the object
- [`.item(key)`](https://cjs.from.so/api/classes/MapConstraint.html#item) to **get** the value associated with key `key`
- [`.item(key, val)`](https://cjs.from.so/api/classes/MapConstraint.html#item) to **set** the value associated with key `key` to `val`
- [`.remove(key)`](https://cjs.from.so/api/classes/MapConstraint.html#remove) to unset the value for key `key`
- [`.size()`](https://cjs.from.so/api/classes/MapConstraint.html#size) to get the number of entries
- [`.toObject()`](https://cjs.from.so/api/classes/MapConstraint.html#toobject) to convert the map to a JavaScript object

Example:

    var m = cjs.map({
                value: {x: 1, y: 2}
            });
    m.item('x'); // 1
    m.item('z', 3);
    m.keys(); // ['x','y','z']

`cjs([1,2,3])` and `cjs({x: 1, y: 2})` are shorthand for `cjs.array({value: [1,2,3]})` and `cjs.map({value: {x: 1, y: 2}})`.
* * *
[Next: States & FSMs](States-&-FSMs)

[Previous: Detecting Variable Changes](Detecting-Variable-Changes)