# Commander manages command line parameters

install with `npm install commander --save`

With commander you create a description of the command line arguments.

```javascript
var program = require('commander');
program
    .version ('0.0.1')
    .option ('-s, --source [web site]', 'Source web site')
    .option ('-f, --file [file name]', 'File name')
    .parse(process.argv);

//if successfull use the parsed values
console.log(program.source);
console.log(program.file);
```

In the above example, if you run the program with -h the program will print:

    Usage: options [options]
    Options:
        -h, --help output usage information
        -V, --version output the version number
        -s, --source [web site] Source web site
        -f, --file [file name] File name

options can be concatenated; in this example say -sf 

An option can coerce the value to a specific type e.g.

`.option('-i, --integer <n>', 'An integer argument', parseInt)`

And matching regular expressions:

`.option('-d --drink [drink]', 'Drink', /^(coke|pepsi|izze)$/i)`






