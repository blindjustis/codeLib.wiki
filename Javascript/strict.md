# Strict mode
strict mode is invoked by the statement:

    'use strict';

It can be at the top of a script in which case it applies to the whole script,
or it can be the first stement in a function, in which case it applies to the
function. For scripts be careful of loading strict and non strict scripts...

Best in general to use functions to namespace your code anyway.

## Changes invoked
 * can't use undeclared variables.
 * global objects cant be 'this' - it is the strict mode of the 
 function that counts, not the strict mode of the call site.
 * cant assign to a get only variable without error
 * attempting to delete a non deleteable property => error
 * non unique function parameter names => error
 * set property on primative value => error e.g. true.name = 'fred'
 * can't use octal numbers (lead 0. not javascript but browser supported)
 ES6 use 0onumber for octal.

 Note that these errors are thrown when the function is called(!)