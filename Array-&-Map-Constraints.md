So far, all of the constraint variables we have discussed have been simple objects (constructed using [`cjs.constraint()`](http://cjs.from.so/api/#cjs_constraint). However, constraint variables can also be arrays or objects (maps).


Constrainable variables with arrays as values are treated the same as normal constraint variables; `cjs([1,2,3])` returns a constrainable variable whose value is the array `[1,2,3]` Still, ConstraintJS has several functions for dealing with constraints involving arrays.
* * *
[Next: States & FSMs](States-&-FSMs)

[Previous: Detecting Variable Changes](Detecting-Variable-Changes)