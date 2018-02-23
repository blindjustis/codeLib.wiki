# Event Handlers
There are 3 ways to capture events in Javascript:

* Write an event handler invocation directly into the HTML
* Traditional DOM event handlers
* DOM event level2 listeners

In most browsers `this` is set to the control that raised the event
Except IE before 9, in shich case `this` is the window (!) 
## Direct HTML
add an attribute to the relevent element On`Event` where event is the 
event to react to. The content can call a Javascript function.
For some events returning false will cancel the event. e.g. submit

    <form OnSubmit='return validate();' ...

note that handlers usually have this set to the event raising control.

This method leads to poor separation between the Javascript and the 
HTML

## Traditional DOM event handlers
This method allows only one handler function per event source.

The handler is attached purely in Javascript.

typicaly

    var element = document.getElementById("theform");
    element.onsubmit = validate;

## DOM event level2 listeners

IE9+

Again this is a pure Javascript solution:

    var element = document.getElementById("theform");
    element.addEventListener('submit', validate, false);

the last parameter controlls whether the event is captured as
part of ther bubbling up (false, behaves like the other bindings
the most specific tag gets the event first.) or capturing order
(true, least specific first)

If you need parameters, rather than using a named function for
the action parameter, use an anonymous function that captures
the required value.

IE5 to 8
It has its own method called `attachEvent`. Note that the first 
argument is on`Event` not the event name so onsubmit not submit.

If you have to support this yourself:

    if(element.addEventListener)
        element.addEventListener('submit', validate, false);
    else
        element.attachEvent('onsubmit', validate);

note that it only supports bubbling.

## Event handler function parameter

The event handler function does receive a parameter. In usual
javascript fashion it can be ignored in the handlers parameter list
in the above example `function validation() {...}`. The parameter
is of type Event (IE9+). To get the eventy in IE8- you need to inspect
window.event. The properties are different however.

Note that if you are using an anonymous function  it must take the parameter
if you wish to use it (not sure you can use `arguments`, this might capture
the outer arguments...)

## Object Event

### Properties
    target      the element that raised the event
    type        the type of event fired
    cancelable  can the event's normal action be cancelled?

    screenX, screenY    //from top left of monitor screen
    pageX, pageY        //from top left of whole page ( may not be visible)
    clientX, clientY    //from top left of page viewport (page you can see)

in IE8- only the first two properties are available, and are called
srcElement and type.

### Methods
    preventDefault
    stopPropogation

returning false will have the same effect as both of the above. 

in IE8- these are implemented as properties: returnvalue and cancelBubble
expecting boolean values.

### IE8-

    function validation(e) {
        if(!e)
        {
            e = window.event;
        }

        var target = e.target || e.srcElement;

### New HTML 5 events
window or document
    DOMContentLoaded        //page is loaded, images may still be downloading
window
    hashchange              //navigated to a new # on the page
window
    beforeUnload            //can prevent navigation - 
    //e.g. have you saved changes

    

