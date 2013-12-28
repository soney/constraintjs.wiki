ConstraintJS works in both client-side browser JavaScript (e.g. Chrome, IE, & Firefox) and server-side JavaScript (e.g. Node.JS) It can be integrated into any codebase; your code could use 99% standard JavaScript and a single ConstraintJS constraint.

The easiest way to get started using ConstraintJS is to download and unzip the [latest package](https://github.com/soney/ConstraintJS/releases/latest). ConstraintJS can be included in client-side code:

    <script src="/PATH/TO/cjs.min.js" type="text/javascript"></script>
or server-side code:

    var cjs = require("PATH/TO/cjs");

All of ConstraintJS's functionality is accessed through the global `cjs` object. The `cjs.noConflict()` function allows developers to change the name of the ConstraintJS global object if there is a name conflict. For example:

    var ConstraintJS = cjs.noConflict();

Places all of the ConstraintJS functionality into the `ConstraintJS` variable and resets the `cjs` variable to its previous value.

[Next: Constraint Variables](Constraint-Variables)

[Previous: Introduction](Introduction)