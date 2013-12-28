The previous sections have gone over some basic ways to create constrainable variables. Next, we're going to go over some ways to use them. The simplest way is with the c.onChange(callback, [maxInterval]) method, which calls callback whenever c changes:

var c = cjs(1);
c.onChange(function(new_val, old_val) {
	console.log("was :" + old_val +", now: " + new_val);
}); // was: null, now: 1

c.set(2); // was: 1, now: 2
.onChange accepts two parameters: callback — the callback function — and maxInterval — the minimum millisecond delay between calls to callback.

.onChange(callback) hooks can be removed with the .offChange(callback) function.

[Next: DOM Bindings](DOM-Bindings)

[Previous: ConstraintJS Internals](ConstraintJS-Internals)