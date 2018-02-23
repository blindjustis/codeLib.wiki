# Coded module bootstrap

If you need to take over the bootstrap process

```html
<!DOCTYPE html>
<html>
<head>
    <title>...</title>
</head>
<body>
    <h1> hello {{1 + 2}}</h1>
    <input type="text" ng-model="name" placeholder="enter your name">
    <h3>Hello <span ng-bind-name></span></h3>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.3.11/angular.js"></script>
    <script type="text/javascript">
        angular.module('notesApp',[])
        angular.element(document).ready( function(){
            angular.bootstrap(document, ['notesApp']);
        })
    </script>
</body>
</html>
```