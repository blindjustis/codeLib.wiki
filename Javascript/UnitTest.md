#Unit testing javascript

## Jasmine (test framework)

install with `npm install Jasmine --save-dev`

## Karma (test runner)

install with `npm install karma karma-jasmine karma-chrome-launcher --save-dev`
and to make using it easier (once for the whole system)
`npm install -g karma-cli` (You will need `sudo` in a unix environment)

The karma configuration is created with `karma init`
(This is interactive.)

It creates a configuration file called `karma.conf.js`:

```javascript
module.exports = function(config){
    config.set({
        basePath: '',
        frameworks: ['jasmine'],
        files:[
            'angular.min.js',
            'angular-mocks.js',
            'controller.js',
            'simpleSpec.js',
            'controllerSpec.js'
        ],
        exclude: [],
        port: 8080,
        logLevel: config.LOG_INFO,
        autowatch: true,
        browsers: ['Chrome'],
        singleRun: false
    });
};
```
Note that the files attribute lists all the files to run. In this case
the tests are for an angular controller so load the library files first.
`controller.js` is the file containing the code to bet tested.
`simpleSpec.js` and `controllerSpec.js` are the tests.


The karma environment is started with `karma start`. This will keep running.

If you choose not to automatically run the tests in creating the init file,
you run the tests with `karma run`. The results will be reported in this command window.

It will run the tests from the directory(s) listed in the karma configuraiton creation.

## Tests using Jasmine
Here is an example of a very simple pair of Jasmine tests.

```javascript
describe('My Function', function() {
	var t;
	
	// Similar to setup
	beforeEach(function() {
		t = true;
	});
	
	afterEach(function() {
		t = null;
	});
	
	it('should perform action 1', function() {
		expect(t).toBeTruthy();
	});
	
	it('should perform action 2', function() {
		var expectedValue = true;
		expect(t).toEqual(expectedValue);
	});
});
```

### available asserts
| assert | description |
| --- | --- |
|toEqual | The most basic of Jasmine matchers, the toEqual takes a second value and does a deep equality check between the two objects. In the case of an object, all the fields have to match. In the case of an array, all the array elements have to match.|
|toBe |The toBe matcher checks for reference, and expects both items passed to the expect and the matcher to be the exact same object reference.|
|toBeTruthy | Checks the value passed to the matcher to pass the JavaScript concept of true. Nonnull objects, nonempty strings, nonzero numbers, and the Boolean true all evaluate to be truthy in JavaScript.|
|toBeFalsy |Checks the value passed to the matcher to pass the JavaScript concept of false. Null values, undefined variables, empty strings, zero, and false all evaluate to be falsy in JavaScript.|
|toBeDefined |Ensures the reference passed to the expect is defined (a value is assigned to the reference, that is).|
|toBeUndefined |Checks if the reference passed to the expect is undefined or not set.|
|toBeNull |Checks if the reference passed to the expect is null.|
|toContain |Checks if the array passed to the expect contains the element passed to the matcher, toContain.|
|toMatch |Used for regular expression checks when the first argument to the expect is a string that needs to match a specific regular expression pattern.|
