#New in javascript

Best example
```javascript

    var obj = {

        x : function(){ 
            console.log("hello!");
        },

        y : function(){
            var self = this;
            this.msg = function(){console.log("This object is a Y!");}
        },

        z : new function(){
            var self = this;
            this.msg = function(){console.log("This object is a Z!");}           
        }
    };

```

in this example 

`obj.x` is a function you might use like `obj.x();`

`obj.y` is a constructor function:
```javascript
    var newY = new obj.y();
    newY.msg();
```
`obj.z` is an object that you can use like `obj.z.msg()`
