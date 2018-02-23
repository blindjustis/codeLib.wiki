#The DOM
More properly, this is about the top level object models.

Top level objects at the root of object models:
    window              The Browser

note that this object IS the global object, so for its method 
alert, you can call window.alert("Hello") or alert("Hello")

Which has a reference to:
    document            The curent page => the DOM

## Properties
    history
    hocation
    havigator
    screen

## Methods
    print()             open the print dialog
    open(url)
    alert(text)

## Events
    resize
    scroll


In addition, there are the global javacript model objects:
    String
    Number
    Boolean
    Date
    Math
    Regex

see the javascript folder for more information.

## Object: document
since the window is the global object, the document can be accessed
by window.document or just document. 
Note it has most of the same events as an element.

### Properties
    URL
    lastModified
    title

### Events
    load
    unload      //before a new page loads
    click
    keyPress
    error       //unhandled error

### Methods
    write               //only really valid during load - overwrites page after
    getElementById(id)
    querySelector(query)        //seach for first element by css selector
    querySelectorAll(query)     //search for elements by css selector => []
    getElementsByClasssName     // => []
    getElementsByTagName        //element type e.g 'li'
    createElement(element)
    createTextNode(text)

getElementById etc. return an object of type HTMLElement

## Object HTMLElement
### Properties
    id
    className       the css class(s) as string , use classList for collection
    textContent     the text (IE => 9+) use instead of innerText
    parentNode
    previousSibling
    nextSibling
    firstChild
    lastChild
    innerHTML

### Events
    click
    dblclick
    mousedown
    mouseup
    //the following are not raised by touchscreens
    mousemove
    mouseover
    mouseout

    focus / focusin         //focusin/focusout events bubble up
                            // (not available in firefox)
                            //should occur before focus is lost (?)
    blur    /   focusout    //blur/focus events don't

#### Form elements
raise the following events in addition
    input   //input or textarea value changes (IE9+) 
            //also applies to elements with contenteditable attribute

    change  //select, check or radio changes (IE9+)
    submit
    reset   //on form
    cut
    copy
    paste
    select  //user selects text in control

There are events raised when the DOM tree changes. This mechanism will
change soon.

### Methods
Note that the create* methods don't put the object in the tree
they return the new object, you need to call appendChild to add 
them to the tree
    createElement                   // for <a></a> => <a><img /></a>
    createTextNode                  //for <a></a> => <a>text</a>

    //typically use document.createElement etc rather than a specific node.

    appendChild                     //a node can only exist in one location
                                    //so node.appendChild(node.firstChild)
                                    //would move it to the end.
    removeChild

    //to change the order of children, you typically have to remove them
    //and add them in the required order. This is better than using
    //innerHTML as the handlers (if any) will stay attached.
    //for one offs:
    insertBefore(newItem, target)
    replaceChild(newItem, target)


    hasAttribute
    getAttribute
    setAttribute
    removeAttribute

note that in html 5 attributes starting data- can be added. This can be used
as state storage, both written into the html and dynamically.    

Note that the firstChild etc can be a text node
note that all browsers apart from IE treat the whitespace
between tags as test nodes. IE ignores them.

## Object  Textnode
### Properties
    nodeValue

