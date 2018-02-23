# Validating Angular Forms

Angular provides attributes to indicate validation for input fields:
note that the form is named and the form name is used in the ng-disabled
attribute.

Validation is tied in with the model.

```html
<!DOCTYPE html>
<html ng-app="notesApp">
<head>
    <title>Notes app</title>
</head>
<body ng-controller="MainCtrl as ctrl">

    <form ng-submit="ctrl.submit()" name="mainForm">

        <input type="text" 
                ng-model="ctrl.user.username"
                required
                ng-minlength="4"/>

        <input type="password" 
                ng-model="ctrl.user.password"
                required/>

        <input type="submit" 
                value="Submit"
                ng-disabled="mainForm.$invalid"/>
    </form>   

    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.3.11/angular.js"></script>
    <script type="text/javascript">

angular.module('notesApp', [])
    .controller('MainCtrl',[function(){
        var self = this;

        self.submit = function(){
            console.log('would submit: ', self.user);
        };
    } ])

    </script>
</body>
</html>
```

The validation attributes are a mixture of the standard html 5 attributes and angular specific ones:
| attrib | effect |
| --- | --- |
| required | the field must have a value |
| ng-required | the attribute takes a boolean reault to determine if the field is required and must be filled in. |
| ng-minlength | length of data >= to value to be valid |
| ng-maxlength | length of data <= to value to be valid |
| ng-pattern | the data must match the regular expression |
| type="email" | html 5 email validation |
| type="number" | html 5 number validation |
| type="date" | htmls 5 date validation |
| type="url" | html 5 url validation |

The form variable created for the named form has other attributes
(it also applied to the variables creaed for named input fields - see messages next):

| attrib | purpose |
| --- | --- |
| $invalid  | are the validation attributes on the form satisfied? |
| $valid | ! $invalid |
| $dirty | has any data been edited on the form |
| $pristine | !$dirty |
| $error | list of errors when $invalid |  

## validation messages

messages can be extracted for each field:

```html
<!DOCTYPE html>
<html ng-app="notesApp">
<head>
    <title>Notes app</title>
</head>
<body ng-controller="MainCtrl as ctrl">

<form ng-submit='ctrl.submit()' name="mainForm">
    <input type="text" 
            name = "username"
            ng-model="ctrl.user.username"
            required
            ng-minlength="4"/>
    <span ng-show="mainForm.username.$error.required">
        This is a required field
    </span>
    <span ng-show="mainForm.username.$error.minlength">
        The minimum length for this field is 4
    </span>

    <input type="password" 
            name="password"
            ng-model="ctrl.user.password"
            required/>
    <span ng-show="mainForm.password.$error.required">
        This is a required field
    </span>

    <input type="submit" 
            value="Submit"
            ng-disabled="mainForm.$invalid"/>
 </form>    
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.3.11/angular.js"></script>
    <script type="text/javascript">

angular.module('notesApp', [])
    .controller('MainCtrl',[function(){
        var self = this;

        self.submit = function(){
            console.log('would submit: ', self.user);
        };
    } ])

    </script>
</body>
</html>
```

## model options

Control can be exercized over when the validation functions are applied.

A field bound with `ng-model` can have options set on it using the ng-model-options attribute.
The value is typically a property of the controller theat exposes an object with the following fields:

| field | values | description |
| --- | --- | ---- |
| updateOn | default blur | which event will trigger binding, default is the default for the kind of control e.g. keypress for text, click for text box |
| | space separated list | |
| debounce | time in miliseconds | how long to wait after an event before triggereing. reset by next event |
| | value is an object with one field per updateOn| e.g. { default: 1000, blur:0}|
|allowInvalid | bool | the model value will only be set if the value in the bound field is valid |
|getterSetter | bool | the bond property is a function not a plain old property value|
||| see below |


Note that in 1.3x there is a bug: `{updateOn : 'default blur'}` will only do `blur` in some circumstances.
If they occur choose one and if it's default, don't even include updateOn.

## standardised messages
Angular povides functionality to simplify the production of standard messages, and allows inidividual
fields to override these vaules.

You need to: 
* Add a script ref to `angular-messages.js`.
* Pass the `ngMessages` dependency to the controller object.
* Create template messages in a script of type `text/ng-template`.
* Add markup to indicate the location of the error messages.
* In the added markup override any generic messages as requied.

ex (note that the template has an id, that is used by the error markup):

### for version 1.5
```html
<!DOCTYPE html>
<html ng-app="notesApp">
<head>
    <title>Notes app</title>
    <style>
    input.ng-dirty.ng-invalid {
    background-color: lightpink;
    }

    input.ng-dirty.ng-invalid-required {
    background-color: red;
    }
    input.ng-dirty.ng-invalid-minlength {
    background-color: blue;
    }
   </style>
</head>
<body ng-controller="MainCtrl as ctrl">

<form ng-submit='ctrl.submit()' name="mainForm">

    <input type="email" 
            name = "username"
            ng-model="ctrl.user.username"
            ng-model-options="ctrl.modelOptions"
            required
            ng-minlength="6"/>
    <div ng-messages="mainForm.username.$error"  role="alert">
        <div ng-message="required">Please enter a valid email address for the username.</div>
        <div ng-messages-include="error-messages"></div>
    </div> 
    <div>You typed : {{ctrl.user.username()}}</div>

    <input type="password" 
            name="password"
            ng-model="ctrl.user.password"
            ng-model-options="ctrl.modelOptions"
            required/>
    <div ng-messages="mainForm.password.$error"  role="alert">
        <div ng-messages-include="error-messages"></div>
    </div>
    <div>You typed : {{ctrl.user.password()}}</div>

    <input type="submit" 
            value="Submit"
            ng-disabled="mainForm.$invalid"/>
 </form>    

<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.5.8/angular.js"></script>
<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.5.8/angular-messages.js"></script>

<script type="text/ng-template" id="error-messages">
    <div ng-message="required">This field is mandatory.</div>
    <div ng-message="minlength">Minimum length not met.</div>
    <div ng-message="email">Please enter a valid email address.</div>
</script>

<script type="text/javascript">

angular.module('notesApp', ['ngMessages'])
    .controller('MainCtrl',[function(){
        var self = this;

        this.user = new function(){
            var self = this;
            var _username = '';
            var _password = '';

            this.username = function(text)
            {
                if(angular.isDefined(text))
                    _username = text;
                else
                    return _username;
            };

            this.password = function(text)
            {
                if(angular.isDefined(text))
                    _password = text;
                else
                    return _password;
            };

            this.toObjectx = function(){
                var obj = {
                    username: self.username(),
                    password: self.password()
                };
                return obj;
            };
        };


        this.modelOptions = {
            updateOn: 'default blur',
            debounce: {
                default: 1000 ,
                blur: 0
            },
            getterSetter: true,
            allowInvalid: true
        };

        self.submit = function(){
            console.log('would submit: ', self.user.toObjectx());
        };

    } ]);

</script>
</body>
</html>
```

### for version 1.3 (this one has no options set.)
```html
<!DOCTYPE html>
<html ng-app="notesApp">
<head>
    <title>Notes app</title>
</head>
<body ng-controller="MainCtrl as ctrl">

<form ng-submit='ctrl.submit()' name="mainForm">

    <input type="email" 
            name = "username"
            ng-model="ctrl.user.username"
            required
            ng-minlength="6"/>
    <div ng-messages="mainForm.username.$error" ng-messages-include="error-messages">
        <div ng-message="required">Please enter a valid email address for the username.</div>
    </div>

    <input type="password" 
            name="password"
            ng-model="ctrl.user.password"
            required/>
    <div ng-messages="mainForm.password.$error" ng-messages-include="error-messages"></div>

    <input type="submit" 
            value="Submit"
            ng-disabled="mainForm.$invalid"/>
 </form>    
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.3.11/angular.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.3.11/angular-messages.js"></script>

    <script type="text/ng-template" id="error-messages">
        <div ng-message="required">This field is mandatory.</div>
        <div ng-message="minlength">Minimum length not met.</div>
        <div ng-message="email">Please enter a valid email address.</div>
    </script>

    <script type="text/javascript">

angular.module('notesApp', ['ngMessages'])
    .controller('MainCtrl',[function(){
        var self = this;

        self.submit = function(){
            console.log('would submit: ', self.user);
        };
    } ])

    </script>
</body>
</html>
```

## Styling errors with css
with the above code in place, angular adds and removes the following styles as appropriate
from the form and the input fields:
* `ng-invalid`
* `ng-valid`
* `ng-dirty`
* `ng-pristine`

For fields we also get:

| validator attribute | classes |
| --- | --- |
|required |ng-valid-required or ng-invalid-required|
|min |ng-valid-min or ng-invalid-min|
|max |ng-valid-max or ng-invalid-max|
|minlength |ng-valid-minlength or ng-invalid-minlength|
|maxlength |ng-valid-maxlength or ng-invalid-maxlength|
|pattern ng-valid-pattern or ng-invalid-pattern|
|url |ng-valid-url or ng-invalid-url|
|email |ng-valid-email or ng-invalid-email|
|date |ng-valid-date or ng-invalid-date|
|number |ng-valid-number or ng-invalid-number|

note that these classes can be combined to diplay error styles only when updated, eg.:

```css
    input.ng-dirty.ng-invalid {
        background-color: lightpink;
    }
```






