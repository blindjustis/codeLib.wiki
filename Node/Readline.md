# Readline

Note that requireing the readline module means the node program 
will not automatically exit at the end of the code.

```javascript
var readline = require('readline');
var rl = readline.createInterface(process.stdin, process.stdout);
rl.setPrompt(">> ");
rl.prompt();

rl.on('line', function(cmd) {
    //handle input
    rl.prompt();  //next prompt
});
```

you can add a question, and handle the response to the prompt, with (trivial example):

```javascript
rl.question(">>What is the meaning of life? ", function(answer) {
    console.log("About the meaning of life, you said: " + answer);
    rl.prompt();
});
```