Template Overview
ConstraintJS also allows HTML templates to be declared in the syntax of Handlebars.JS or Ember with values that update with the constraint variables. We extend the syntax of Handlebars by allowing states to be included in the template declaration. These templates accept snippets of HTML code with constraint variables that automatically update the values of parameters.

Using Templates
Templates are created with the `cjs.createTemplate(templ, env)` function. It has two parameters. templ is the template code as either a String or a link to an external template in the form of `#my_id` if there is an element declared as `<script type="cjs/template" id="my_id"></script>`. env is the set of variables to use as the environment. If no env variable is passed, `cjs.createTemplate()` returns a function that may be called to generate a template. `cjs.createTemplate()` otherwise returns a DOM element that may be added anywhere in the page.

    <script id="greeting" type="template/cjs">
        <div>Hello {{firstname}} {{lastname}}</div>
    </script>
    //...

    var fn = cjs("Mary"),
        ln = cjs("Parker");
    cjs.createTemplate("#greeting", {firstname: fn, lastname: ln});
             
###Variables
Variables are specified using double curly braces (`{{x}}` or `{{y[0]}}` to return the first element of an array `y`)

####Conditionals

    {{#if logged_in}}
        <div>Hello {{firstname}} {{lastname }}</div>
    {{#else}}
        <a href="login">Log in</a>
    {{/if}}

####States

    {{#fsm selected_lang}}
	{{#state english}}
            <div>Hello {{firstname}} {{lastname }}</div>
	{{#state french}}
            <div>Bonjour {{firstname}} {{lastname }}</div>
    {{/fsm}}

####Loops
    {{#each people}}
       <div>Hello {{this.firstname}} {{this.lastname }}</div>
    {{/each}}
* * *
[Previous: States & FSMs](States-&-FSMs)