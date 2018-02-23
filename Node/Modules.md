# Modules

loaded with  `var x = require(name)`  `name` is a path string without the js
use with `x.thingFromModule` to use `thingFromModule` that is in the module `name`

If the module is a built in or installed with npm, the path is not required.
For a node modile it looks in the node_modules directory: 
in project directory
in the home directory for the user
in the root directory
th global install location

If you need to know which module is being loaded use: `require.resolve(name)`

a name can be a subdirectory. In such a case node looks for a `package.json` in that subdirectory.

Modules are loaded once and then cached. the cache includes the path in the uniqueness criterion.

Note that items in the global scope are only global to the module they are declared in.

## Creating Modules

A module is just a javascript file.
(or several javascript files whith a package.json file
The json file object needs the following properties,
name is the name of the module, main is the first script to load,
and must contain all the exported objects.)

```json
{ 
    "name" : "mylibrary",
    "main" : "./mymodule/mylibrary.js"
}
```

object in the file are made available using the `exports` object.

e.x. to create a function and export it:

```javascript
exports.concatArray = function(str, array) {
    return array.map(function(element) {
        return str + ' ' + element;
    });
};
```

You can now :

```javascript
var fn = require(nameWithPath);
var s = fn.concatArray(hello', ['test1','test2']);
```

Not just functions are available for export.


