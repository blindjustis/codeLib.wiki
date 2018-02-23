# Console

the console provides the methods:
.log        write to stdout
.info
.warn       write to stderr
.error

Objects will be stringified but only to a depth of 2 levels
explicitly stringify them with `JSON` if more levels are required.

```javascript

```

it also supports printf like formatting:

```javascript
var val = 10.5;
var str = 'a string';

//use %j for json and %% for % symbol
console.log('The value is %d and the string is %s', val, str);
```

this can be replicated inside the project with the util module:

```javascript
var util = require('util');
var val = 10.5,
str = 'a string';
var msg = util.format('The value is %d and the string is %s',val,str);
```

## timing scripts
`console.time(name)`
themn do stuff
`console.timeEnd(name)`


