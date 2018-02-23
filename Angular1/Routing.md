# Angular routing

The following script needs to be available:

`<script src="https://ajax.googleapis.com/ajax/libs/angularjs/{VERSION}/angular-route.js"></script>`

In the body of the page, the area that will be replaced by views is marked:

`<div ng-view></div>`

The module is configured as follows:

```javascript
angular.module("moduleName",['ngRoute'])
    .config( ['$routeProvider' , function($routeProvider){

        $routeProvider.when('route0' , {options})
            .when('route1' , {options})
            // ...
            .otherwise({options})
    }]);
```

## Route Urls
the routes are url after the `#` or `#!` so a route of `http://mysite/Index.html/#!/Add` would be
a routing url of `/Add`.

A route url can have variable parts indicated by a `:` prefix
e.g. `/Edit/:id` where :id is the key of the item to edit.

The actual link url in the page e.g. `<a href="http://mysite/Index.html/#!/Add?type=boojam">Add</a>`
can have (as in this example) query string parameters.

these is passed to the controller using the `$routeParams` service.

```javascript
.controller("name", [ '$routeParams' , function($routeParams){
    this.identifier = $routeParams.id;  //in the Edit/:id case
    this.queryString = $routeParams.q;  //the query string example
}])
//...
```

## Options

the `{options}` object has the following fields:

| field | value |
| --- | --- |
| template | string, the html to put in the view |
| templateUrl | string, th url to download the template from. The results are cached. |
| | Note that the controller is not decalred in the template file |
| controller | string e.g. 'MainCtrl as ctrl' same as ng-controller attribute |
| | can be an inline definition of the function |
| | can be just the name with a further controlerAs: to indicate the variable name |
| controllerAs | string, the variable name for the controller in the template |
| redirect | string, the angular route to use instead |
| resolve | object, see next section, functions that act as config or checks for the route mapping |

## Resolve 
The resolve object has keys defined by the developer, they are not constrained by angular.
the format of the value however is just like an angular component: an array of dependency names
followed by a function (in the array).

The keys are expressed in the definition of the controller, which receives the results of the function.
The function results may be values or promises, in the case of a promise the angular infrastructure
waits on the result.

All the async calls will execute in parallel, and angular waits on all of them.
If an error occurrs, the route does not fire.

Example route with an inline controller to show the resolve in action

```javascript
}).when('/protected', {
    template: '<h2>Protected Page</h2>',
    resolve: {
    immediate: ['Constant', function(Constant) {
        return Constant.MAGIC_NUMBER * 4;
    }],
    async: ['$http', function($http) {
        return $http.get('/api/hasAccess');
    }]
    },
    controller: ['$log', 'immediate', 'async',
        function($log, immediate, async) {
            $log.log('Immediate is ', immediate);
            $log.log('Server returned for async', async);
        }]
})
```

To handle errors with async routing - a more complete route example:
Note that resolve is more of a guard than a means for getting data into the 
selected controller. The controller would just use dependency injection to get the 
relevent service - in this case the `FifaService` (see controller below this route).

```javascript
.when('/team/:code', {
    templateUrl: 'views/team_details.html',
    controller:'TeamDetailsCtrl as teamDetailsCtrl',
    resolve: {
        auth: ['$q', '$location', 'UserService',
            function($q, $location, UserService) {
                return UserService.session()
                    .then(
                        function(success) {},
                        function(err) {
                            //the next two lines direct the browser to /Error
                            //and make sure that the original url: /team/:code
                            //does not end up in the browser history
                            //also setting the .path => path after the #!
                            //this is an angular route not a server side one.
                            $location.path('/Error');
                            $location.replace();
                            // note that we want to indicate to routing that there is an error
                            // so don't load the page. this function has handled the error
                            // do we need to return a rejected promise.
                            return $q.reject(err);
                        }
                    );
            }]
    }
})
```

the matching controller is:

```javascript
.controller('TeamDetailsCtrl',
    ['$location', '$routeParams', 'FifaService',
        function($location, $routeParams, FifaService) {
            var self = this;
            self.team = {};
            FifaService.getTeamDetails($routeParams.code)
            .then(
                function(resp){
                    self.team = resp.data;
                }, 
                function(error){
                    $location.path('/Error');
            });
        }
    ]
);
```

And the UserService is:
(remember that the error handler part of a promise chains, so no error leg in this service
results in the error being caught by the )

```javascript
.factory('UserService', ['$http', function($http) {
    var service = {
        isLoggedIn: false,
        session: function() {
            return $http.get('/api/session')  //fetch the session key effectively
            .then(
                function(response) {
                    service.isLoggedIn = true;
                    return response;
                });
            }
    };
    return service;
}])
```



