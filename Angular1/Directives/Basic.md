# Directives basic info

Directives are implemented in the same way as servives ect., as a constructor function.

```javascript
angular.module('stockMarketApp', [])
    .directive('stockWidget', [function() {
    return {
    // Directive definition will go here
    };
}]);
```

In this case the `stockMarketApp` module will support a directive `stockWidget`.

The directive constructor returns an object with fields that control the directive's usage,
behaviour, and the appearance it renders.

The advantage a custom directive has over the use of `ng-include` etc. is that the literal
object returned by the constructor externalises the interface between the directive's
implementation and the call site.

**iMPORTANT** NAMING names of attributes in html are case insensitive. Angular converts
the `-` in html into camel case. So `stockWidget` (if it is an attribute or an element)
will be used like: `stock-widget` (any case can be used for the letters.)

## Directive fields

| field | usage | details | example | 
| --- | --- | --- | --- | --- |
| templateUrl | The url of the html fragment to display | | `return { templateUrl:some url path'}`| 
| template | a string representing the explicit html to use | incompatible with templateUrl | `return {template:'some html']`}| 
| restrict | string indicating usage. defaults to `A` | note that the options can be combined| `return { restrict:'AE'} `|
| | | A indicates that the directive can be used as an attribute | `return { restrict:'A '}`| 
| | | E indicates that the directive can be used as an element | this is not supported easily on IE8 |
| | | C the directive can be used as a class name| to pass values to a class directive: `<div class='stock-widget: someExpr;'></div>`|
| |*depricated* | M the directive can be used an a comment | `<!--directive: stock-widget -->` |
| link | a constructor function that returns an object literal that can be used to expose functions to the template | | `return { link: function($scope, $element, $attrs){/* add functions to $scope etc.*/}}` |
| | | `$scope` | is the javascript scope that will be accessed by the angular code in the template | |
| | | `$element` is the actual element declaration in the original html | |
| | | `$attrs` are the attributes on that element | |
| | | **Optional parameters dependent on other properties** | |
| | | `ctrl`||
| scope | the reach of the scope associated with the directive | the value defaults to `false` | `return { scope:false}`| 
| | | false | uses the scope enclosing the declaration. note that this will affect the scope it is embedded in and is not recommended | |
| | | true  | create a new (empty) scope for the directive | `return { scope:true}`|
| | | *object* | this creates a scope poulated from the attributes on the actual use of the declaration | `return { scope:{ stockData: '='}}`|
| | values:| `=` | the content of the attribute is an expression | `<stock-widget stockdata="ctrlr.property"/>` |
| |        | `@` | the content is a string, which may have binding expressions in it `{{}}` | `<stock-widget stockdata="Title = {{ctrlr.property}}"/>`|
| |        | `&` | the content is a function on some *controller* (see later) | `<stock-widget onSelect="ctrl.onSelect(param1, param2 /*etc*/)">`|


## scope when an object

the scope property of the object returned by the directive constructor describes a set of parameters that can be passed to the directive from the html.

the keys in the scope object are the names of the attributes on the element declaring the use of the directive, and also the property names
used to retrieve those values in the html fragment and in other functionality.

So if `stockWidget` returned `return { templateUrl:'someurl', restrict:'E', scope:{ stockData: '='}}` 
would mean that the consumer could use `<stock-widget stockData="controller.currentStock"></stock-widget>`

and if `currentStock` on the controller looked like `{name="stockX, price=123.67}` say,

and the template at `'someurl'` looked like:

```html
<div>
    <label for="name"> Stock Name</label>
    <input type="text" ng-model="stockData.name" id="name" ></input>
    <label for="price"> Price</label>
    <input type="text" ng-model="stockData.price" id="price | currency" ></input>
</div>
```

Then the directive would display the stock as you would expect.

## link
The link function allows the addition of functions to the scope the directive uses. It is recommended that the 
`scope:` is set to `true` or *object* to prevent any additions impacting the parent scope that would be used
for `false` (e.g. you could accidentally rename a method on the page's controller)

The link functions can have access to methods on objects in the parent scope.

for example: if `stockWidget` returned

```javascript
return { 
    /*as before without the scope part*/}, 
    scope:{ 
        stockData: '=', 
        onSelect='&'
    }, 
    link: function($scope, $element, $attrs){
        $scope.doSelect()  //the name here is used in the template
        {
            // the function name onSelect was declared on the scope property
            //and the implementation will be set in the actual use by the consuming code.
            $scope.onSelect({name: $scope.stockData.name, price: $scope.stockData.price});
        }
    }};
```
with a template

```html
<!-- as above -->
<button ng-click="doSelect();"></button>
```

would mean that the consumer could use `<stock-widget stockData="controller.currentStock" onSelect="ctrl.Selected(name)"></stock-widget>`

And when the user clicked the button in the html generated by the directive, the method `Selected` on the controller `ctrl` would
be called with the parameter `name`. Note that the definition in the link method passed an object with multiple fields. The
field name(s) would be matched to the parameter names (order does not matter) and passed as required.

Typically these method linkages will be used to update the object in the containing scope. The scope declaration creates new references
to the objects, and changing values inside the directive may not propogate well back to the container.


## Priority and Terminal
`priority:` is used to decide the order in which directives are evaluated when there are
multiple directives used on the same element. For example, when we use the ngModel
directive along with ngPattern or ngMinlength, we need to ensure that ngPattern or
ngMinlength executes only after ngModel has had a chance to execute. Thus, we can
give ngPattern a lower priority than ngModel to ensure it executes afterwards.
By default, any directive we create has a priority of 0. The larger the number, the higher
the priority, and higher priority directives are compiled and linked before lower priority
ones.
The `terminal:` keyword in a directive is used to ensure that no other directives are
compiled or linked on an element after the current priority directives are finished. Also,
children directives will not be touched or compiled when terminal is set to true. By
default, it is set to false. Any directives on an element at the same priority will execute,
because the order of execution of directives at the same priority is not defined.