# Functions

declaration:
    function square(x){
        return x*x;
    };

note to get multiple out parameters, a typical idiom is to return
an Array

Note that the declaration is equivalent to:

    var square = function (x) { return x * x;};

They not only allow calling square, 
but they create a variable of type function called square.
So, as a function is also of type object, you can add 'static' properties

    function counter(){ counter.count++;}
    counter.count = 0;
    counter();
    counter();
    console.log(counter.count);

note that parameters don't have to be declared. There is an array
arguments that can be used to access the actual arguments passed
to the invokation.

    function square(){
        return arguments[0] * arguments[0];
    };

A function can be executed immediately:

    var square6 = (function (x) { return x * x;}(6)); //the value 36

### Methods

    call(a,....)    for a function foo(i), foo.call(x,6) say would pass
                    6 as i. x would be 'this' inside foo. call takes
                    separate arguments
                
    apply(a,[])     is like call, but the arguments are supplied as an
                    array. the call example would be foo.apply(x,[6])
                    this can be useful as a function has the 'variable'
                    arguments, which is an array of the arguments passed.
                    thus arb. parameters can be passed on by a wrapper.

    bind            see this.md

## Objects   
objects are also dictionaries. The following is a literal object.

    var o = {
        name: 'fred';
        address: '15 accacia ave.'
        };

This object has properties o.name and o.address.
These can also be accessed as o['name'] and o['address']

object properties can also be functions so: 

    var o = {
        name: 'fred';
        address: '15 accacia ave.'
        nameAndAddress: function () { return this.name + this.address; }
        };

note that the use of this is very different in Javascript, this may not
do what you expect...

You can also use a constructor:

    var o = new Object();
    o.name = 'fred';  //etc.

note that `var o = {}` is equivalent;

## Constructor functions
A function can become an object. The function becomes the constructor 
for the 'class'.

function Person (name, address){
    this.name = name;
    this.address = address;
    };

so you can create multiple people objects by calling new Person(...) and assigning
the results.

    var fred = new Person('fred', '15 accacia ave.');

note that for fred, the this variable is bound to fred.
note also that *unless the function returns something*, the invokation
returns a reference to a new instance of that function as an object

##Lambda

functions also have a lambda syntax (ES6):

    var square = (x) => x * x; // or { x * x; } - use for multi line versions



