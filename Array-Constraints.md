Constrainable variables with arrays as values are treated the same as normal constraint variables; cjs([1,2,3]) returns a constrainable variable whose value is the array [1,2,3] Still, ConstraintJS has several functions for dealing with constraints involving arrays. The .map() function creates an array whose values depend on the values of a constraint based on another array. For instance:

var x = cjs([1,2,3]);
var y = x.map(function(val) {
                 return val + 1;
             });
y.toArray(); // = [2,3,4]
When the source array (x) changes, .map() computes the difference from the previous value in terms of items removed, items added, and items moved. If the value of x changes to [3,4], then y should get the value [4, 5]. .map() will detect that 3 was already in the source array and so it only computes the mapped value for 4. The same difference mechanism is used in the .children() method (described above in "Constraining DOM objects to variables") to avoid removing and re-adding DOM child nodes unnecessarily.

Changes to the variable's value can be detected with .onChange(callback), just as before, but ConstraintJS also includes .onAdd(callback), .onMove(callback), and .onRemove(callback) utility functions for detecting array changes. These hooks may be removed with .offAdd(callback), .offMove(callback), and .offRemove(callback) respectively.

[Next: Map Constraints](Map-Constraints)

[Previous: DOM Bindings](DOM-Bindings)