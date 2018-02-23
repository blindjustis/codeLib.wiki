#Advanced directives
Some of the advanced uses of directives require an understanding of the angular lifecycle.

The modt importan feature is that declarations that will update the data are wrapped in
a call to `$scope.$apply(/* some function doing the update*/)`

this results in the digest cycle kicking off that will propogate the changes until the 
model is stable, and will then render the result.

That is why using say `$timeout` rather than the raw javascript `setTimeout()` as the
angular version will wrap the function in a `$apply` so that when it executes the 
ui will be updated.

On use of directives is wrapping up non-angular html components. This means that the 
directive must a) use $apply to update the angular model when the value in the components
changes, and b) update the component when anything in angular model it is interested in 
changes.

## Transclusions
### Simple
Some directives will require layout from the consumer. A simple example from angular its self
is the ng-repeat directive.

The simplest transclusion is implemented by adding the key `transclude: true` to the object
returned by the directive constructor.

This allows the template to include the directive `ng-transclude` e.g. `<span ng-transclude></span>`.
the content included in the consumers use of the directive will be included at that point e.g.:

```html
<stock-widget>
    The recommendation for the stock is: {{ctrl.recommendation(stock.id)}}

    <!-- other stuff -->
</stock-widget>
```

**note** that the scope that the bound value `stock.id` comes from is the scope containing the directive.
The same for the controller `ctrl`. The html is then displayed as is in the directives render.

### complex
A more complex transclusion is where the template that is transcluded is to be used as a template by the 
directive rather than just being diplayed literaly.

consider the following usage:

```html
<div simple-stock-repeat="mainCtrl.stocks">
We found {{stock.name}} at {{currentIndex}}
</div>
```

where the paramer is a list of stocks.

In this case the object returned by the directive's constructor function would return `transclude: 'element'`.

This changes the signature of the `link:` constructor, it becomes: `link: function($scope, $element, $attrs, ctrl, $transclude){ /*implementation*/}`

The implementation function needs to create the html that will be rendered.

In this case the list of stocks would be avaliable with `$scope.$eval($attrs.simpleStockRepeat);`
The directive constructor would need to create an element to contain the result on the page, say: `var container = angular.element('<div class="container"></div>');`

and then inside the container add an element(s) for each item in the array. 
For each of these items it would also create a scope, and the resulting item needs to be added ot the container.

```javascript
for (var i = 0; i < myArray.length; i++) {
    // Create an element instance with a new child
    // scope using the clone linking function
    var instance = $transclude($scope.$new(),
                        function(clonedElement, newScope) {
                            // Expose custom variables for the instance
                            newScope.currentIndex = i;
                            newScope.stock = myArray[i];
                        });
    container.append(instance);
}
```

Note that the transcluded html will have the scope created by the directive and the bound values will come from that scope.

**IMPORTANT** finally the container needs to be added ot the page. `$element.after(container);`
This bit is easily missed and will mean nothing is rendered.

## Complex Nested directives

Nested directives allow important functionality to be reused, as well as allowing more complex constructions of custom directives.
Complex nested directives are where some coordination is required between the directives. This is achieved by adding a `controller` 
to the parent directive.

As an example, consider a tab strip functionality:

```javascript
angular.module('stockMarketApp')
    .directive('tabs', [function() {
        return {
            restrict: 'E',
            transclude: true,
            scope: true,
            template: '<div class="tab-headers">' +
            ' <div ng-repeat="tab in tabs"' +
            ' ng-click="selectTab($index)"' +
            ' ng-class="{selected: isSelectedTab($index)}">' +
            ' <span ng-bind="tab.title"></span>' +
            ' </div>' +
            '</div>' +
            '<div ng-transclude></div> ',
            controller: function($scope) {
                var currentIndex = 0;
                $scope.tabs = [];
                this.registerTab = function(title, scope) {
                    if ($scope.tabs.length === 0) {
                        scope.selected = true;
                    } else {
                        scope.selected = false;
                    }
                    $scope.tabs.push({title: title, scope: scope});
                };
                $scope.selectTab = function(index) {
                    currentIndex = index;
                    for (var i = 0; i < $scope.tabs.length; i++) {
                        $scope.tabs[i].scope.selected = currentIndex === i;
                    }
                };
                $scope.isSelectedTab = function(index) {
                return currentIndex === index;
                };
            }
        };
}]);
```

and

```javascript
angular.module('stockMarketApp')
    .directive('tab', [function() {
        return {
            restrict: 'E',
            transclude: true,
            template: '<div ng-show="selected" ng-transclude></div>',
            require: '^tabs',
            scope: true,
            link: function($scope, $element, $attr, tabCtrl) {
                tabCtrl.registerTab($attr.title, $scope);
            }
        };
}]);
```

The `require` key with the value `^tabs` means that the directive can only be used if there is a `tabs`
parent in the html tree it is in. The `require` key allows multiple requirements, where the value is an 
array instead of a single string. The items in the array (or the single value) use a prefix to indicate
the relationship. `^` indicates that it must be a parent, and no prefix means it must be the same element.
These requrirements can be optional. This is indicated by prefixing the value with a `?`.

Note that once again the signature of the link function changes. It has a 4th parameter.
If the `require` key has multiple items, the value of the 4th parameter is an array. The values in the array
are in the order of the `require` items, and any optional items that are not present will be passed as `null`.

Here the controller both acts as a normal angular controller for the `tabs` directive,
and is accessable as a parameter in the individual `tab` directives (that 4th parameter). In this case they simply
use it to register themselves with the `tabs`.

If the tabs look like this:

```html
<tabs>
    <tab title="First Tab">
    This is the first tab.
    The app started at {{mainCtrl.startedTime | date}}
    </tab>
    <tab title="Second Tab">
    This is the second tab
    <div ng-repeat="stock in mainCtrl.stocks">
    Stock Name: {{stock.name}}
    </div>
    </tab>
</tabs>
```

note that the `tab` directive uses simple transclusion, and their *template* references the scope property `selected`
to control their visibility. (As well as including the transcluded html.)

The `selected` property and its value are added to the scope used, by the controller, and
and that scope is made available to the controler when the tab is created and calles `registerTab`.





