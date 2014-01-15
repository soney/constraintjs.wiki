So far, all of the constraint variables we have discussed have been simple objects (constructed using [`cjs.constraint()`](http://cjs.from.so/api/#cjs_constraint). However, constraint variables can also be arrays or objects (maps).

####Arrays
[`cjs.array(arr)`](http://cjs.from.so/api/#cjs_array) creates an [Array constraint](http://cjs.from.so/api/#cjs_ArrayConstraint), which adds a constraint wrapper to all of the standard `Array.prototype` methods, including [`.pop()`](http://cjs.from.so/api/#cjs_ArrayConstraint_prototype_pop), [`.push()`](http://cjs.from.so/api/#cjs_ArrayConstraint_prototype_push), etc.

It also includes the special methods:
- [`.length()`](http://cjs.from.so/api/#cjs_ArrayConstraint_prototype_length) to get the array's length
- [`.item(index)`](http://cjs.from.so/api/#cjs_ArrayConstraint_prototype_item) to **get** the item at `index`
- [`.item(index, val)`](http://cjs.from.so/api/#cjs_ArrayConstraint_prototype_item) to **set** the item at `index` to `val`
- [`.itemConstraint(index)`](http://cjs.from.so/api/#cjs_ArrayConstraint_prototype_itemConstraint) to create a constraint whose value is always the array's value at `index`
- [`.toArray()`](http://cjs.from.so/api/#cjs_ArrayConstraint_prototype_toArray) converts this array to a JavaScript array

Example:

    var arr = cjs.array({
                  value: [1,2,3]
              });
    arr.push(4);
    arr.length(); // 4
    arr.toArray(); // [1,2,3,4]
####Maps
[`cjs.map(obj)`](http://cjs.from.so/api/#cjs_map) creates a [Map constraint](http://cjs.from.so/api/#cjs_MapConstraint), which adds a constraint wrapper to a standard object with key/value pairs. It contains a number of [methods](http://cjs.from.so/api/#cjs_MapConstraint), including:

- [`.clear()`](http://cjs.from.so/api/#cjs_ArrayConstraint_prototype_clear) to clear every key/value pair
- [`.keys()`](http://cjs.from.so/api/#cjs_ArrayConstraint_prototype_keys) to fetch an array of keys
- [`.values()`](http://cjs.from.so/api/#cjs_ArrayConstraint_prototype_values) to fetch an array of values
- [`.forEach(callback)`](http://cjs.from.so/api/#cjs_ArrayConstraint_prototype_forEach) to loop through every key/value pair
- [`.has(key)`](http://cjs.from.so/api/#cjs_MapConstraint_prototype_has) to check if `key` is a key in the object
- [`.item(key)`](http://cjs.from.so/api/#cjs_MapConstraint_prototype_item) to **get** the value associated with key `key`
- [`.item(key, val)`](http://cjs.from.so/api/#cjs_MapConstraint_prototype_item) to **set** the value associated with key `key` to `value`
- [`.remove(key)`](http://cjs.from.so/api/#cjs_MapConstraint_prototype_remove) to unset the value for key `key`
- [`.size()`](http://cjs.from.so/api/#cjs_MapConstraint_prototype_size) to get the number of entries
- [`.toObject()`](http://cjs.from.so/api/#cjs_MapConstraint_prototype_toObject) to convert the map to a JavaScript object

Example:

    var m = cjs.map({
                value: {x: 1, y: 2}
            });
    m.item('x'); // 1
    m.item('z', 3);
    m.keys(); // ['x','y','z']
* * *
[Next: States & FSMs](States-&-FSMs)

[Previous: Detecting Variable Changes](Detecting-Variable-Changes)