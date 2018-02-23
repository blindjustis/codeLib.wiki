# Angular Services.

## Factory
An angular factory is a service that can be used to share data between sontrollers.

It is created by calling `.factory` in a simmilar manner to creating a controller.
(note that the constructor function also allows for dependencies)

ex.

```javascript
    angular.module('notesApp', [])
    //.controller creations
   .factory('ItemService', [function () {
        var items = [
            { id: 1, label: 'Item 0' },
            { id: 2, label: 'Item 1' }
        ];
        return {
            list: function () {
                return items;
            },
            add: function (item) {
                items.push(item);
            }
        };
    }])
```

It is accessed by passing it as a dependency (see above for factory definition):

```javascript
    .controller('SubCtrl', ['ItemService',
        function (ItemService) {
            var self = this;
            self.list = function () {
                return ItemService.list();
            };
            self.add = function () {
                ItemService.add({
                    id: self.list().length + 1,
                    label: 'Item ' + self.list().length
                });
            };
        }])
```

note the controller definition is `[list of service names, function(list of params one for each service)]`

## alt implementations

One way is to use the `.service` function.

here the service constructor is defined separately:

```javascript
function ItemService() {
    var items = [
        {id: 1, label: 'Item 0'},
        {id: 2, label: 'Item 1'}
    ];
    this.list = function() {
        return items;
    };
    this.add = function(item) {
        items.push(item);
    };
}
```

In this case the service is created with (and used as above):

```javascript
angular.module('notesApp', [])
    .service('ItemService', [ItemService])
```

A final alternative is to write the function as a provider:

```javascript
function ItemService(opt_items) {
    var items = opt_items || [];

    this.list = function() {
        return items;
    };

    this.add = function(item) {
        items.push(item);
    };
}
```

This is used with the `.provider` function:

```javascript
angular.module('notesApp', [])
    .provider('ItemService', function() {
        var haveDefaultItems = true;
            this.disableDefaultItems = function() {
            haveDefaultItems = false;
        };
        // This function gets our dependencies, not the
        // provider above
        this.$get = [function() {
            var optItems = [];
            if (haveDefaultItems) {
                optItems = [
                    {id: 1, label: 'Item 0'},
                    {id: 2, label: 'Item 1'}
                ];
            }
            return new ItemService(optItems);
        }];
    })
    .config(['ItemServiceProvider',
        function(ItemServiceProvider) {
            // To see how the provider can change
            // configuration, change the value of
            // shouldHaveDefaults to true and try
            // running the example
            var shouldHaveDefaults = false;
            // Get configuration from server
            // Set shouldHaveDefaults somehow
            // Assume it magically changes for now
            if (!shouldHaveDefaults) {
            ItemServiceProvider.disableDefaultItems();
            }
        }])
    .controller('SubCtrl', ['ItemService', function(ItemService) {
        var self = this;
        self.list = function() {
            return ItemService.list();
        };

        self.add = function() {
            ItemService.add({
                id: self.list().length + 1,
                label: 'Item ' + self.list().length
            });
        };
    }]);
```

