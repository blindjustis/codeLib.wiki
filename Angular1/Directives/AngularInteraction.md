# Directives often have to interact with the angular infrastructure.

## interactig with ng-model
Suppose there is a 3rd party, non angular ui component that is to be reused in 
an angular page.

As mentioned in the `basic.md` notes, the component needs to have it's 
interactions and view data synchronised with angular's model.

A an example consider [noUISlider](https://refreshless.com/nouislider/)
This component is javascript only and converts an element into a slider control.

Used directly without angular but with jquery the it would look like:

```javascript
$("#range-slider").noUiSlider({
	start: 40,
	range: {
		'min': 0,
		'max': 100
	}
});
```

It exposes an event `set` when the thumb is released and the value changes.
The elements value is set with `val(v)`.

```css
.slider {
    display: block;
    height: 20px;
    margin: 20px;
}
```

being used with

```html
<no-ui-slider class="slider"
    ng-model="mainCtrl.selectedValue"
    range-min="500"
    range-max="5000">
</no-ui-slider>
<!-- other stuff -->

<script src="http://code.jquery.com/jquery-1.11.1.js"></script>
<!-- this version of the component needs jquery -->
<script src="jquery.nouislider.min.js"></script>
<!-- the above before angular inclusion(!)-->
```

So we have a directive `no-ui-slider` which wraps the component `noUISlider` that needs to be
data bound (`ng-model="mainCtrl.selectedValue"`).

The directive looks like

```javascript
angular.module('sliderApp')
    .directive('noUiSlider', [function() {
        return {
            restrict: 'E',
            require: 'ngModel',
            link: function($scope, $element, $attr, ngModelCtrl) {
                $element.noUiSlider({
                    // We might not have the initial value in ngModelCtrl yet
                    start: 0,
                    range: {
                    // $attrs by default gives us string values
                    // nouiSlider expects numbers, so convert
                    min: Number($attr.rangeMin),
                    max: Number($attr.rangeMax)
                    }
                });
                // When data changes inside AngularJS
                // Notify the third party directive of the change
                ngModelCtrl.$render = function() {
                    $element.val(ngModelCtrl.$viewValue);
                };
                // When data changes outside of AngularJS
                $element.on('set', function(args) {
                // Also tell AngularJS that it needs to update the UI
                    $scope.$apply(function() {
                    // Set the data within AngularJS
                        ngModelCtrl.$setViewValue($element.val());
                    });
                });
            }
        };
}]);
```

So the directive requires `ngModel`. This is implemented a standard angular directive and has a controller.

we replace the `$render` method on the `ngModel` to set the val property on our directives element, with the
latest value from the model `ngModelCtrl.$viewValue` thus any changes in the model from inside angular e.g. 
a button that sets the value bound to the slider to the bottom of the range say, update the control.

Similarly, the binding to the `set` event of the element is triggered when the slider changes, and we use 
`$scope.$apply` to notify angular that things in this part of the tree have changed the model.


