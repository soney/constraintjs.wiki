Many applications are state-oriented — appearing and behaving differently in different states. ConstraintJS integrates Finite-State Machines (FSMs.)

Creating FSMs
A new FSM is created when `cjs.fsm()` is called:

    var my_fsm = cjs.fsm();
creates an FSM called my_fsm.

###Adding States
States may be added to an FSM with the .add_state(state_name) function:

    my_fsm.add_state("idle");
`.starts_at(state_name)` specifies the initial state of the FSM. `.add_state` returns the original FSM (`my_fsm` in the above example.)

Transition Events
Transition events — or events on which transitions occur — are created with the cjs.on(event_name, dom_element) function. event_name is a standard JavaScript DOM event and dom_element is the DOM element to which that event is occurring. For example: `cjs.on("mousedown", my_div)`

Guards — conditions on which the transition event may occur may be added with .guard(condition_func). For example: `cjs.on("mousedown", my_div).guard(function(event) { return false;})` would never fire because the guard always returns false.

Transition events are functions that accept a parameter to perform the transition, allowing custom transition events to be created. For example, `cjs.on("mousedown", my_div)` is equivalent to:

    function(do_transition) {
	my_div.addEventListener("mousedown", do_transition);
    }

###Switching States & Adding Transitions
Although states may be added manually with .set_state(state_name), the encouraged way of transitioning between states is with transitions — pre-defined state changes that take place after some event. fsm.add_transition(event, to_state) adds a transition from the last state added to to_state (string) when the event transition event (described above) occurs:

    var my_fsm = cjs.fsm()
                    .add_state("idle");

    my_fsm.add_transition(cjs.on("mouseover", block_a));

`.add_transition` returns the original FSM (my_fsm in the above example.)

###Chaining
ConstraintJS's FSM syntax is designed to support "chaining," a convention in JavaScript where an object property performs an operation on that object and returns the object back. For instance:

    var my_fsm = cjs.fsm()
                    .add_state("idle")
                    .add_transition(cjs.on("mouseover", block_a), "myhover")        
                    .add_state("myhover")
                    .add_transition(cjs.on("mouseout", block_a), "idle")
                    .starts_at("idle");
###FSM Constraints
Constraint variables may depend on FSMs. To create an FSM-dependent constraint, pass the FSM as the first parameter to [cjs.inFSM(fsm, values)](http://cjs.from.so/api/#cjs_inFSM) and an object with states and their values as the second parameter:

    var color = cjs.inFSM(my_fsm, {
               idle:    "black", 
               myhover: "yellow"
            });
* * *
[Next: Templates](Templates)

[Previous: Array & Map Constraints](Array-&-Map-Constraints)