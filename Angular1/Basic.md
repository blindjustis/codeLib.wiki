#Introduction to Angular

## A very basic example
In the following simple example there are two features:
* the use of ng-app to indicate the page uses angular for the whole page (in this case - it could be any container element).
* the use of double braces {{}} to get angular to realise a value(in this case 3).
* the model field `name` bound in the input box to the message below

```html
<!DOCTYPE html>
<html ng-app>
<head>
    <title>...</title>
</head>
<body>
    <h1> hello {{1 + 2}}</h1>
    <input type="text" ng-model="name" placeholder="enter your name">
    <h3>Hello <span ng-bind-name></span></h3>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.3.11/angular.js"></script>
</body>
</html>
```

## modules 
Angular code is "packaged" in modules that define controllers etc.
Modules can depend on other modules and use dependency injection to get access to them

The definition of a module is `angular.module('its name', [list, of, dependencies])`
e.g. `angular.module('notesApp', ['notesApp.UI'])` no dependencies are passed as `[]`

The module can then be used: `angular.module('its name')` note that this invocation does not have a dependency list.

### simple setup example
In this example the use of the module is in the ng-app declaration
It is an empty module.

```html
<!DOCTYPE html>
<html ng-app="notesApp">
<head>
    <title>...</title>
</head>
<body>
    <h1> hello {{1 + 2}}</h1>
    <input type="text" ng-model="name" placeholder="enter your name">
    <h3>Hello <span ng-bind-name></span></h3>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.3.11/angular.js"></script>
    <script type="text/javascript">
        angular.module('notesApp',[]);
    </script>
</body>
</html>
```

## controllers
A controller is like a model, a package of fumctionality.
Here is an example of a module with a simple controllers

It is a simple controller called MainCtrl that exposes two values: helloMsg, and goodbyMsg;
and a method that is activated by a button. Note that updating the vaule updates the page.

Older versions (1.2 and earlier creaet a variable $scope that is injected into the controller,
and the values are attached to the scope object in place of the controller.
The controller is not declared thei `as variableName` in older versions)

```html
<!DOCTYPE html>
<html ng-app="notesApp">
<head>
    <title>...</title>
</head>
<body ng-controller="MainCtrl as ctrl">
    {{ctrl.helloMsg}}
    <br/>
    {{ctrl.goodbyMsg}}

    <button ng-click="ctrl.changeMessage()">
        Change Message
    </button>

    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.3.11/angular.js"></script>
    <script type="text/javascript">
        angular.module('notesApp',[])
        .controller('MainCtrl', [
            function() {
                var self = this;
                self.helloMsg = "Hello.";
                self.goodbyMsg = "GoodBy.";

                self.changeMessage = function(){
                    self.helloMsg = 'Hello Clicker.';
                }
            }
        ])
    </script>
</body>
</html>
```

## models

using the attribute `ng-model` indicates a two way binding.
i.e. the value in the control, when changed by the user will update the field in the controller.

```html
    <input type="text" ng-model="ctrl.user.username"/>
```

typically the object with the data (`user` in this example) may not be declared in the javascript, and
will be created as vaules are added to it by angular:

```html
<!DOCTYPE html>
<html ng-app="notesApp">
<head>
    <title>Notes app</title>
</head>
<body ng-controller="MainCtrl as ctrl">

<form ng-submit='ctrl.submit()'>
    <input type="text" ng-model="ctrl.user.username"/>
    <input type="password" ng-model="ctrl.user.password"/>
    <input type="submit">Submit</input>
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

note that in this example the submit function is hooked up to the form with the `ng-submit` attribute.

## list properties

Here is an example that displays a list of data.
Note the two forms that can be used to bind the data ( {{}} and ng-bind ):

```html
<!DOCTYPE html>
<html ng-app="notesApp">
<head>
    <title>...</title>
</head>
<body ng-controller="MainCtrl as ctrl">

    <div ng-repeat="note in ctlr.notes">
        <span class="label"> {{note.label}} </span>
        <span class="status" ng-bind="note.done"></span>
    </div>

    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.3.11/angular.js"></script>
    <script type="text/javascript">
        angular.module('notesApp',[])
        .controller('MainCtrl', [
            function() {
                var self = this;
                
                self.notes = [
                    {id: 1, label: 'First Note', done: false},
                    {id: 2, label: 'Second Note', done: false},
                    {id: 3, label: 'Done Note', done: true},
                    {id: 4, label: 'Last Note', done: false}
                ];
            }
        ])
    </script>
</body>
</html>
```

Note that with ng-bind, prefixing the variable name with `::` means that the value will only be bound once,
and is not expected to update (it won't). This saves resources for large lists.

`ng-repeat` can also iterate over a javascript object.  
for example, if the collection was an object being used as a dictionary:

`ng-repeat="(author, note) in ctrl.notes"` with notes like:
```javascript
self.notes = {
    shyam: {
        id: 1,
        label: 'First Note',
        done: false
    },
    Misko: {
        id: 3,
        label: 'Finished Third Note',
        done: true
    },
    brad: {
        id: 2,
        label: 'Second Note',
        done: false
    }
};
```
author would take the values shyam, Misko, brad
note would take the value of those properties.

in addition, the `ng-repeat` directive creates a set of variables describing the current value:
| variable | Type |
|---|---|
|$first| bool|
|$middle| bool|
|$last| bool|
|$even| bool|
|$odd| bool|
|$index| int|

### Track by id
Angular typically creates a new DOM element for each object with `ng-repeat`. It decides objects 
identity based on a hash of their values by default. Multiple trips to the database by ajax
may mean we wish to treat two objects as the same object based on some key to reuse the DOM elements.

This is achived by addin `track by` to the value : `ng-repeat="note in ctrl.notes2 track by note.id"`
in this case the note's id property would be used in identity comparisons.

### filter
The list used to generate elements can be filtered:

with a select control:

```html
<select id="direction" name="direction" ng-model="alertListCtrl.acctId" ng-options="c.id as c.accountName for c in alertListCtrl.bankAccountList" class="form-control" required></select>
```

it can filter the rows in a table so that the data has the bankAccountId selected in the select list:

```html
 <tr ng-repeat="alert in alertListCtrl.alertList | filter: {bankAccountId: alertListCtrl.acctId } track by alert.id">
                    <td ng-bind="alert.displayDate | ansiDate"></td>
                    <td>{{alert.narrative}}</td>
                    <td>{{alert.direction}}</td>
                    <td ng-bind="alert.amount.amount | pounds"></td>
                    <td><a href="#/alert/{{alert.bankAccountId}}/edit/{{alert.id}}" class="btn btn-default">Edit</a></td>
                    <td><a href="#/alert/{{alert.bankAccountId}}/delete/{{alert.id}}" class="btn btn-danger">Delete</a></td>
                </tr>
```

### Generating multiple children with no common container
ex. generating two `TR` elements per item.
Mark the first element in the set with `ng-repeat-start` and the last element with `ng-repeat-end` 

```html
<tr ng-repeat-start="note in ctrl.notes">
<td>{{note.label}}</td>
</tr>
<tr ng-repeat-end>
<td>Done: {{note.done}}</td>
</tr>
```

## Other Directives
In this example the directives `ng-show` and `ng-class` are used.
Note that the value of `ng-class` uses a method on the controller to calculate the class name.
The result for `ng-show` are based on the truthiness of teh value.

```html
<!DOCTYPE html>
<html ng-app="notesApp">
<head>
  <title>Notes App</title>
  <style>
    .done {
      background-color: green;
    }
    .pending {
      background-color: red;
    }
  </style>
</head>

<body ng-controller="MainCtrl as ctrl">

  <div ng-repeat="note in ctrl.notes"
       ng-class="ctrl.getNoteClass(note.done)">
      <span class="label"> {{note.label}}</span>
      <span class="assignee"
            ng-show="note.assignee"
            ng-bind="note.assignee">
      </span>
  </div>

<script
  src="https://ajax.googleapis.com/ajax/libs/angularjs/1.3.11/angular.js">
</script>
<script type="text/javascript">
  angular.module('notesApp', []).controller('MainCtrl', [
    function() {
      var self = this;
      self.notes = [
        {label: 'First Note', done: false, assignee: 'Shyam'},
        {label: 'Second Note', done: false},
        {label: 'Done Note', done: true},
        {label: 'Last Note', done: false, assignee: 'Brad'}
      ];

      self.getNoteClass = function(status) {
        return {
            done: status,
            pending: !status
        };
      };
  }]);
</script>
</body>
</html>
```

## Links

Links which have the `href` bound to a controller should use `ng-href` in place of `href`
a link with `href='{{somevalue}}'` could concievably be cliecked on before angular has loaded,
so the url would be `{{somevalue}}` - not nice.
wheras ng-href will do nothing until angular has loaded