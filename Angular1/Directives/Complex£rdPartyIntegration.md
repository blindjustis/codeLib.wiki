# Integration with google charts example.

```html
<html>
<head>
  <title>Google Chart App</title>
</head>
<body ng-app="googleChartApp">

  <div ng-controller="MainCtrl as mainCtrl">
    <div>
      <button ng-click="mainCtrl.changeData()">
        Change Pie Chart Data
      </button>
    </div>
    <div pie-chart
         chart-data="mainCtrl.pieChartData"
         chart-config="mainCtrl.pieChartConfig">
    </div>
  </div>

  <script src="http://www.google.com/jsapi"></script>
  <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.3.11/angular.js"></script>
  <script src="app.js"></script>
  <script src="googleChartLoader.js"></script>
  <script src="pieChart.js"></script>
</body>
</html>
```

app.js

```javascript
angular.module('googleChartApp', [])
  .controller('MainCtrl', [function() {
    var self = this;
    self.pieChartData = [
      {label: 'First', value: 25},
      {label: 'Second', value: 54},
      {label: 'Third', value: 75}
    ];

    self.pieChartConfig = {
      title: 'One Two Three Chart',
      firstColumnHeader: 'Counter',
      secondColumnHeader: 'Actual Value'
    };

    self.changeData = function() {
      self.pieChartData[1].value = 25;
    };
  }]);
  ```

  googleChartLoader.js
  This service is required by the directive to asynchronously load the google charts package.

  ```javascript
angular.module('googleChartApp')
  .factory('googleChartLoaderPromise', ['$q', '$rootScope', '$window', function($q, $rootScope, $window) {
    // Create a Deferred Object
    var deferred = $q.defer();

    // Load Google Charts API asynchronously
    $window.google.load('visualization', '1',
      {
        packages: ['corechart'],
        callback: function() {
          // Once loaded, trigger the resolve,
          // but inside a $apply as the event happens
          // outside of AngularJS lifecycle
          $rootScope.$apply(function() {
            deferred.resolve();
          });
        }
      });

    // Return the promise object for the directive
    // to chain onto.
    return deferred.promise;
  }]);
  ```

pieChart.js
The directive. note that it watches the data for changes
The watch function must run on first bind to draw the chart.

  ```javascript
  angular.module('googleChartApp')
  .directive('pieChart', ['googleChartLoaderPromise',function(googleChartLoaderPromise) {

    //local function to convert data to the required format
    var convertToPieChartDataTableFormat = function(firstColumnName, secondColumnName, data) {
        var pieChartArray = [[firstColumnName, secondColumnName]];
        for (var i = 0; i < data.length; i++) {
            pieChartArray.push([data[i].label, data[i].value]);
        }
        return google.visualization.arrayToDataTable(
            pieChartArray);
    };

    return {
      restrict: 'A',
      scope: {
        chartData: '=',
        chartConfig: '='
      },
      link: function($scope, $element) {
        //add what we want done to the successful conclusion of the promise
        //i.e. when the package is loaded
        googleChartLoaderPromise.then(function() {
        
            var chart = new google.visualization.PieChart($element[0]);

            $scope.$watch('chartData', function(newVal, oldVal) {
                var config = $scope.chartConfig;
                if (newVal) {
                chart.draw(
                    convertToPieChartDataTableFormat(
                    config.firstColumnHeader,
                    config.secondColumnHeader,
                    newVal),
                    {title: $scope.chartConfig.title});
                }
            }, true);  //true meens a deep watch
        });
      }
    };
  }]);
```


