ConstraintJS works in client-side browser JavaScript (in current versions of Chrome, Edge, Firefox, and Safari) and in server-side JavaScript (Node.js). It can be integrated into any codebase; your code could use 99% standard JavaScript and a single ConstraintJS constraint.

The easiest way to get started using ConstraintJS is to download and unzip the [latest package](https://github.com/soney/constraintjs/releases/latest).

#### Client-Side (Browser):

    <script src="/PATH/TO/cjs.min.js" type="text/javascript"></script>

#### Server-Side (Node.js) and bundlers:
Use npm to install the `constraintjs` package:

    npm install constraintjs

Then, in your code:

    var cjs = require('constraintjs');

or, with ES modules:

    import cjs from 'constraintjs';

## The `cjs` object

All of ConstraintJS's functionality is accessed through the [`cjs`](https://cjs.from.so/api/interfaces/ConstraintJS.html) object, which the `<script>` tag above makes global. [`cjs.noConflict()`](https://cjs.from.so/api/interfaces/ConstraintJS.html#noconflict) restores the previous value of the global `cjs` and returns the ConstraintJS object. This can be useful if there is a naming conflict.

    var ConstraintJS = cjs.noConflict();

Places all of the ConstraintJS functionality into the `ConstraintJS` variable and resets `cjs` to its previous value.
* * *
[Next: Constraint Variables](Constraint-Variables)

[Previous: Introduction](Introduction)
