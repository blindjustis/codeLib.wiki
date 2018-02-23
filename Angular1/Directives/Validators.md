# Custom Validators

An html input with a custom validator called `custom-validator`:

```html
<form novalidate="" name="zipForm">
    <input type="text"
        name="zipField"
        ng-model="mainCtrl.zip"
        custom-validator>

    <div ng-show="zipForm.zipField.$error.zip">Zipcode is invalid</div>
</form>
```

Implementation

```javascript
angular.module('stockMarketApp')
    .controller('MainCtrl', [function() {
        this.zip = '';
    }])
    .directive('validZip', [function() {
        return {
            restrict: 'A',
            require: 'ngModel',
            link: function($scope, $element, $attrs, ngModelCtrl) {
                ngModelCtrl.$validators.zip = function(value) {
                return /*bool test of value here*/;
                };
            }
        };
}]);
```