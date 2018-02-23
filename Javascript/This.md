#The keyword 'this' in javascript
Consider the following code:

    var width = 600;
    var shape = { width: 300};
    var showWidth = function() { alert(this.width);};

    shape.getWidth = showWidth;

    showWidth();  //alerts 600
    shape.getWidth(); //alerts 300

The keyword `this` depends on the calling scope.
In calling the function directly - it uses the global scope.
As a method assigned to an object - it uses the object scope.

note that with the above example:

    var tmp = shape.getWidth;

tmp is a reference to the function showWidth. So 

    tmp(); //alerts 600 !!

NOTE this applies if you pass a reference to a method on an object
as a callback function - you pass a reference to the function, so
when the callback is executed, it uses the this of the call site
executing it.

Some library functions will use .call and coerce the this to be
something unexpected -- event handlers will often set this to be
the element raising the event.

Note also that the implicit binding in an object can be overridden:
    function square(){
        return this.a;
    };


    var o1 = { a: 1, m : square};
    var o2 = { a: 2, m : square};

    console.log(o1.m.call(o2));

will display 2 !

## Guarenteeing this in callbacks

you can use the following function to create a wrapper for the
method on an object to fix the value of this:

    function bind(fn, obj) {
        return function(){
            return fn.apply(obj, arguments);
        }
    }

example:

    function foo(x){
        //do something with this.a
    }

    var obj = { a:2 };

    var safe = bind(foo, obj);

safe can now be used provide foo as a callback with this === obj

Note there is a library function in ES5 and later called bind 
that does this:

    var safe = foo.bind(obj);

Note that `new` has a higher precedence than `bind`:

    function foo(x){
        this.a = x;
    }

    var obj = {};

    bar = foo.bind(obj);
    bar(2);
    console.log(obj.a);     // results in 2

    var baz = new bar(3);
    console.log(baz.a);     //results in 3
    console.log(obj.a);     //results in 2

so baz used as a constructor, returned a new object 
constructed by foo, which used the new object as this(!)
not obj. bind provided by the prototype is much more
sophisticated than the example above.

##lambda

ex:

    function foo() 
    {
        return (a) => {console.log(this.a);};
    }

    var obj1 = {a : 1};
    var obj2 = {a : 2};

    var bar = foo.call(obj1);
    bar.call(obj2); // displays 1 !

note that in this case the creation of the lambda captured the 
`this` of the invocation of foo. This is not overridden by `new`.

Thus another 'safe' callback is:

    function foo() {
        setTimeout( () => console.log(this.a); ,100);
    }

    var obj = {a:2};
    foo.call(obj);  //result is 2

## self
In older versions (pre ES6) without the lambda:

    function foo(){
        var self = this;  //capture this at the point of invocation
        setTimeout( function() { console.log(self.a) }, 100);
    }

    var obj = { a: 1};

    foo.call(obj);
