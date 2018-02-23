# The underscore library

According to the developers, Underscore is a utility-belt library for Node. It provides
a lot of extended JavaScript functionality that we’re used to with third-party libraries,
such as jQuery or Prototype.js.

typically it is used like this:

```JavaScript
var _ = require('underscore');
_.each(['apple','cherry'], function (fruit) { console.log(fruit); });
```

This can be an issue in the REPL environment, where `_` has a specific meaning
Its the result of the previous operation.

The Laternative is a library called `lodash`

In each case the methods provided are typically collection and basic type extensions.