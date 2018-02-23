# Compile 
Is a more complicated alternative to `link:`

compile allows directives to be written into the components "template", which will operate correctly.

Consider the following directive:

```javascript
angular.module('dynamicFormApp')
    .directive('formElement', [function() {
        return {
            restrict: 'E',
            require: '^form',
            scope: true,
            compile: function($element, $attrs) {

                var expectedInputAttrs = {
                    'required': 'required',
                    'ng-minlength': 'ngMinlength',
                    'ng-pattern': 'ngPattern'
                    // More here to be implemented
                };

                // Start extracting content from the HTML
                var validationKeys = $element.find('validation');
                var presentValidationKeys = {};
                var inputName = $attrs.name;
                angular.forEach(validationKeys, function(validationKey) {
                    validationKey = angular.element(validationKey);
                    presentValidationKeys[validationKey.attr('key')] =
                    validationKey.text();
                });

                // Start generating final element HTML
                var elementHtml = '<div>' +
                '<label>' + $attrs.label + '</label>';
                elementHtml += '<input type="' + $attrs.type +
                '" name="' + inputName +
                '" ng-model="' + $attrs.bindTo + '"';
                $element.removeAttr('type');
                $element.removeAttr('name');
                for (var i in expectedInputAttrs) {
                    if ($attrs[expectedInputAttrs[i]] !== undefined) {
                        elementHtml += ' ' + i + '="' +
                        $attrs[expectedInputAttrs[i]] + '"';
                    }
                    $element.removeAttr(i);
                }
                elementHtml += '>';
                elementHtml +=
                '<span ng-repeat="(key, text) in validators" ' +
                ' ng-show="hasError(key)"' +
                ' ng-bind="text"></span>';
                elementHtml += '</div>';
                $element.html(elementHtml);

                return function($scope, $element, $attrs, formCtrl) {
                    $scope.validators = angular.copy(presentValidationKeys);
                    $scope.hasError = function(key) {
                        return !!formCtrl[inputName]['$error'][key]; //return object is truthy as bool
                    };
                };
            }
        };
}]);
```

Note that compile returns a function that is similar in function to the `link:` result.

This directive creates `ng-model`, `ng-show` and other directives in the generated html.

Example use (note needs to be in a `form`)

```html
<form-element type="password"
    name="pwd"
    bind-to="mainCtrl.password"
    label="Password"
    required
    ng-pattern="/^[a-zA-Z0-9]+$/">
        <validation key="required">
            Please enter a password
        </validation>
        <validation key="pattern">
            Password must only be alphanumeric characters
        </validation>
</form-element>
```