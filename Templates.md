ConstraintJS also allows HTML templates to be declared in the syntax of Handlebars.JS with values that update with the constraint variables. Templates are created with [`cjs.createTemplate(templ, context)`](https://cjs.from.so/api/interfaces/ConstraintJS.html#createtemplate). It has two parameters: `templ` is the template code as either a String or a DOM element whose contents are the template (like `<script type="template/cjs"></script>`); `context` is the set of variables to use as the environment. If no `context` is passed in, `cjs.createTemplate()` returns a function that may be called with a context to generate a template. `cjs.createTemplate()` otherwise returns a DOM element that may be added anywhere in the page.

    <script id="greeting" type="template/cjs">
        <div>Hello {{firstname}} {{lastname}}</div>
    </script>
    //...

    var fn = cjs("Mary"),
        ln = cjs("Parker");
    var greeting = cjs.createTemplate(document.getElementById("greeting"), {firstname: fn, lastname: ln});
    document.body.appendChild(greeting);

Templates can be destroyed with [`cjs.destroyTemplate(elem)`](https://cjs.from.so/api/interfaces/ConstraintJS.html#destroytemplate), paused with [`cjs.pauseTemplate(elem)`](https://cjs.from.so/api/interfaces/ConstraintJS.html#pausetemplate), and resumed with [`cjs.resumeTemplate(elem)`](https://cjs.from.so/api/interfaces/ConstraintJS.html#resumetemplate).

# Template Syntax
ConstraintJS templates use a syntax based on [Handlebars](https://handlebarsjs.com/).

## Basics
ConstraintJS templates take standard HTML and add some features

### Constraints
Unary handlebars can contain expressions.

     <h1>{{title}}</h1>
     <p>{{subtext.toUpperCase()+"!"}}</p>

called with `{ title: cjs('hello'), subtext: 'world'}`:

    <h1>hello</h1>
    <p>WORLD!</p>

### Literals
If the tags in a node should be treated as HTML, use triple braces: `{{{ literal_val }}}`.

     <h1>{{title}}</h1>
     <p>{{{subtext}}}</p>

called with `{ title: cjs('hello'), subtext: '<strong>steel</strong> city'}`:

    <h1>hello</h1>
    <p><strong>steel</strong> city</p>


## Comments

    {{! comments will be ignored in the output}}

## Constraint output

To call `my_func` on event `(event-name)`, give any targets the attribute:

    data-cjs-on-(event-name)=my_func

For example:

    <div data-cjs-on-click=update_obj />

Will call `update_obj` (a property of the template's context) when this div is clicked.

To add the value of an input element to the template's context, use the property `data-cjs-out`:

    <input data-cjs-out=user_name />
    <h1>Hello, {{user_name}}</h1>

## Block Helpers

### Loops

To create an object for every item in an array or object, you can use the `{{#each}}` block helper.
`{{this}}` refers to the current item, and `@index` and `@key` refer to its index (in an array) or its key
(in an object).

    {{#each obj_name}}
        {{@key}}: {{this}}
    {{/each}}

    {{#each arr_name}}
        {{@index}}: {{this}}
    {{/each}}

If the length of the array is zero (or the object has no keys) then an `{{#else}}` block can be used:

    {{#each arr_name}}
        {{@index}}: {{this}}
        {{#else}}
            <strong>No items!</strong>
    {{/each}}

### Conditions
The `{{#if}}` block helper can vary the content of a template depending on some condition.
This block helper can have any number of sub-conditions with the related `{{#elif}}` and `{{#else}}` tags.

    {{#if cond1}}
        Cond content
    {{#elif other_cond}}
        other_cond content
    {{#else}}
        else content
    {{/if}}

The opposite of an `{{#if}}` block is `{{#unless}}`:

    {{#unless logged_in}}
        Not logged in!
    {{/unless}}

### State

The `{{#fsm}}` block helper can vary the content of a template depending on an FSM state

    {{#fsm my_fsm}}
        {{#state state1}}
            State1 content
        {{#state state2}}
            State2 content
        {{#state state3}}
            State3 content
    {{/fsm}}

### With helper

The `{{#with}}` block helper changes the context in which constraints are evaluated.

    {{#with obj}}
        Value: {{x}}
    {{/with}}

when called with `{ obj: {x: 1} }` results in `Value: 1`

## Partials

Partials allow templates to be nested.

    var my_temp = cjs.createTemplate(...);
    cjs.registerPartial('my_template', my_temp);

Then, in any other template,

    {{>my_template context}}

Nests a copy of `my_template` in `context`
* * *
[Previous: States & FSMs](States-&-FSMs)