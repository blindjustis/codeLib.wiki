# This is a template for a simple page with a controller

```html
<!DOCTYPE html>
<html ng-app="notesApp">
<head>
    <title>...</title>
</head>
<body ng-controller="MainCtrl as ctrl">


    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.3.11/angular.js"></script>
    <script type="text/javascript">
        angular.module('notesApp',[])
        .controller('MainCtrl', [
            function() {
                var self = this;
                
            }
        ])
    </script>
</body>
</html>
```