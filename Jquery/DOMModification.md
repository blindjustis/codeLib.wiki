# JQuery DOM Modification

| Action 	            |   Effect |
| --- | ---|
| insertBefore(selector)|  	Adds the new element, | 
|                       |   composed of typically of the html in the initial selector | 
|                       |   as the previous sibling of the element(s) | 
|                       |   selected by the selector parameter| 
| insertAfter(selector) | 	Adds the new element, composed of typically of the html | 
|                       |   in the initial selector as the next sibling of the element(s) | 
|                       |  selected by the selector parameter | 
| prependTo(selector) 	| Inserts the new element, composed of typically of the html | 
|                       |   in the initial selector as the first child of the element(s) | 
|                       |   selected by the selector parameter | 
| appendTo(selector) 	|     Adds the new element, composed of typically of the html in | 
|                       |   the initial selector as the last child of the element(s) | 
|                       |   selected by the selector parameter | 
| text(string) 	        | Replace the innerHTML of the selected elements with the html | 
|                       |   escaped contents of string | 
| html(string) 	        | Replace the innerHTML of the selected elements with the | 
|                       |   contents of string | 
| remove() 	            | Remove the selected elements completely | 
| detach() | remove but keeps a copy of selection in memory to re-add|
| empty() | delete children|
| unwrap() | remove parent(s) and promote selection to children of grandparents|
| clone() | nex deep copy of selection|

## JQuery DOM Navigation
many of the following take a selector as an optional argument - restricting the result

| Action 	|Effect|
| --- | ---|
| next() 	|Select the next sibling in the DOM|
| previous() 	|Select the previous sibling in the DOM|
| find(selector) | filter the decendents of a selection |
| filter(selector) | filter the current selection collection|
| closest(selector) | first ancestor that is match for selection|
| parent()|  |
| parents() | all parents of current selection| 
| nextAll () |  |
| prevAll() | |
| not(selector) | method version of :not |
| has(selector) | seach for elements in selection with decendents matching selector method version of :has |
| contains( text) | all elements containing text |
| each(f) | apply f to each item. Note that `this` will be the item use $(this) to turn the control into a JQuery selection |