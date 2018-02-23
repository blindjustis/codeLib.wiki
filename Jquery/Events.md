# JQuery Event Handlers
|Action 	|Effect|
| --- | --- |
| explicit | |
| click( function) 	|Execute function when element is clicked|
| mouseover(function) 	|Execute function when mouse enters element|
| mouseout(function) 	|Execute function when mouse exits element|
| hover(mouseoverFunction,mouseoutFunction) 	|Combination of mouseover/out|
| ready(function) 	|$(document).ready executes functionwhen the DOM is fully loaded|
| preferred | |
| on('*event*', fndef) | on event *event* do fn - function fn(e) e is the event object. can be multiple space separated events |
| on('*event*', selector, data, fndef) | on event *event* do fn, in this case only if selection is met, and pass data in event object (see below) |

##supported events for on

| area | events |
| --- | --- |
| ui | focus blur change |
| keyboard| input keydown keyup keypress |
| mouse| click dblclick mouseup mousedown mouseover mousemove mouseout hover|
| form|submit select change|
| document | ready load unload|
| browser | resize scroll error|

## Jquery event object

| property | value |
| --- | --- |
| type | event |
| which | key pressed etc.|
| data | |
| target | source of event |
| pageX , pageY | mouse position in viewport|
| timestamp | millis, not Firefox|

in the method, `this` is set to the object that the handler was attached to.
use `var $this = $(this);` if you need the element as a jquery selection (to call jquery methods on it.

| method | result |
| --- | --- |
| preventDefault() | stop default action e.g. submit |
| stopPropagation() | stop bubbling |