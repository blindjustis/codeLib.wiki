# Load Testing With JMeter

Note: if the right click menu does not appear, check any plugins are ok.
Note: VSTS usrrently only accepts scripts from v3.2

To use plugins the best option is to download the plugin manager: `jmeter-plugins-manager-0.19.jar` and put it in /lib/ext
It will add a menu item under Options: `Plugins Manager`

## Basic Usage
Right Click on the test plan and add `Threads/Thread Group`

Right Click on the new Thread Group and add a `Sampler/HTTP Request`

For REST, typically you need to Right Click the HTTP Request and add `Config Element/HTTP Header Manager` to add headers to the request

If the test is NOT being used on VSTS you can add a `Listener/View Results Tree` to see the responses

## OAUTH 2.0 with JWT
You will need to use the plugin manager to add the JSON plugin
If you use the test with VSTS, the plugin 
In your initial HTTP Request sampler, add a `Post processors/jp@gc - JSON Path Extractor` node

The `Destination Variable Name` is the variable name to insert the value in
The `JSONPath Expression` is the thing to select
The default value is the value if no match

### Selection examples

querying the following json:

```json
{
    "store": {
        "book": [
            {
                "category": "reference",
                "author": "Nigel Rees",
                "title": "Sayings of the Century",
                "price": 8.95
            },
            {
                "category": "fiction",
                "author": "Evelyn Waugh",
                "title": "Sword of Honour",
                "price": 12.99
            }
        ],
        "bicycle": {
            "color": "red",
            "price": 19.95
        }
    },
    "expensive": 10
}
```

| Path | Result |
| ------------------ | --------------------------- |
|$.store.book[*].author| 	The authors of all books|
|$..author| 	All authors|
|$.store.*| 	All things, both books and bicycles|
|$.store..price| 	The price of everything|
|$..book[0,1] |	The first two books|
|$..book[:2]| 	All books from index 0 (inclusive) until index 2 (exclusive)|
|$..book[2:] |	Book number two from tail|
|$..book[?(@.isbn)] |	All books with an ISBN number|
|$.store.book[?(@.price < 10)] |	All books in store cheaper than 10|
|$..book[?(@.price <= $[‘expensive’])] |	All books in store that are not “expensive”|
|$..book[?(@.author =~ /.*REES/i)]| 	All books matching regex (ignore case)|
|$..* |	Give me every thing|
|$..book.length() |	The number of books|

## Better JSON parsing

use a JSR223 PostProcessor with Groovy. Example extracts a random item from a returned array of object (array is the top level, object has an id property)

```groovy
def data = prev.getResponseDataAsString();
def selection = new groovy.json.JsonSlurper().parseText (data);
def count = selection.size();
log.info("Count was " + count.toString());

def index = Math.abs(new Random().nextInt() % count) + 1;
log.info("Index is " + index);

def selectedId = selection[index].id;

log.info("ID is " + selectedId);

vars.put("SELECTOR", selectedId);
```

`log.info` writes an info message to the jmeter log, and `vars.put` sets the value of a jmeter variable - the value must be a string.

In this example the next sampler could be an http sampler with the path `Counterparties/${SELECTOR}` for example.

## Each Thread a different user etc.

Add a CSV Data Set Config to the (top of the) thread group.

Parameters are: 

| parameter | value |
| --------------- | ----------------  |
|Filename |path to the csv file|
|Variable Names| comma separated list of variable names, one for each column |

Each thread will initialise the variables created from the next line in the csv file

so 

```csv
bob@contoso.com,FishDogRunsQuietlyOnIce
Janky@contoso.com,CornflakeForPresidentTomorrow
```

with variable names = `USERNAME,PASSWORD`

would provide a a diferent value for `${USERNAME}` and `${PASSWORD}` for each of two threads.