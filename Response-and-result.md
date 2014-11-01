1. [Result](#result)
2. [Status](#status)
3. [Response](#response)

##Result
Every time you run a `statement`, the library will return an instance of result. Basically result is a collection of rows. It is safe to assume that the result data structure like so;
```php
$result = [
	[
		'columnOne' => 'value',
		'columnTwo' = > 'value'
	],
	[
		'columnOne' => 'value',
		'columnTwo' = > 'value'
	],
	[
		'columnOne' => 'value',
		'columnTwo' = > 'value'
	]
];
```
where in this case, the result contains three rows and each rows contains two column, `columnOne` and `columnTwo`.

You can then access the value like so;
```php
echo $result[0]['columnOne'];

var_dump($result[1]); // To return the array map
```
Even though you can access the result instance like an array, I assure you that it is not. It is still an object with some helper method. In order to convert it to true array, you can do so;
```php
var_dump($result->toArray());
```
or if you want, you can even convert it to json string like so;
```php
echo $result->toJson();
```

##Status
There are also extra pieces of information you can get from each statement result by calling the `getStatus` method which return the status instance.
```php
$status = $result->getStatus();
```

The status instance assume the following data structure;
```php
$status = [
    'constraints_added' => 0,
    'constraints_removed' => 0,
    'contains_updates' => false,
    'indexes_added' => 0,
    'indexes_removed' => 0,
    'labels_added' => 0,
    'labels_removed' => 0,
    'nodes_created' => 0,
    'nodes_deleted' => 0,
    'properties_set' => 0,
    'relationship_deleted' => 0,
    'relationships_created' => 0
];
```
where you can access each piece of information by doing so;
```php
var_dump($status['constraints_added']);

// or if you prefer object oriented style

var_dump($status->constraintsAdded);
```
notice how the property name are in camel case.

Again, status is an object instance where you can convert it to array or json with the same `toArray` and `toJson` method.

##Response
Response is an instance which is returned when you send multiple query over a single request. It is safe to assume the data structure for response instance are that of an array of result following the sequence of query. For example;
```php
$neo4j = new EndyJasmi\Neo4j;

$response = $neo4j->createRequest()
	->statement($queryOne)
	->statement($queryTwo)
	->commit();

$resultForQueryOne = $response[0];
$resultForQueryTwo = $response[1];
```

As with both result and status, response is an object which can be converted to array or json string with, you got it, `toArray` and `toJson` method.