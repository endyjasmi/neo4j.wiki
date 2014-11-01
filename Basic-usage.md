1. [Using the configuration](#using-the-configuration)
2. [Sending query](#sending-query)
3. [Sending multiple query with single request](#sending-multiple-query-with-signle-request)
4. [Other connection profile](#other-connection-profile)
5. [Query events](#query-events)

##Using the configuration
For the rest of the documentation, I'll assume that the project run from the `index.php` in the project root. Again, I'll omit the `<?php` tag for each code example.

I'm a strong advocate of learning by example so let's start with example code and I'll explain it below.

To use the library with default configuration:
```php
$neo4j = new EndyJasmi\Neo4j;
```

To use the library with your custom configuration:
```php
$configPath = __DIR__ . DIRECTORY_SEPARATOR . 'config';

$neo4j = new EndyJasmi\Neo4j($configPath);
```
`$configPath` is the path to the configuration folder.

##Sending query
To send a single query to the server:
```php
$neo4j = new EndyJasmi\Neo4j;

$result = $neo4j->statement('match (n) return n');
```
You can just send the query with `statement` method and it will return a result instance. For more information on the result instance, do [refer to the next section](https://github.com/endyjasmi/neo4j/wiki/Response-and-result).

To send a query with parameters:
```php
$neo4j = new EndyJasmi\Neo4j;

$query = 'create (n:Person {person}) return n';
$parameters = [
	'person' => [
		'name' => 'Endy Jasmi',
		'age' => 24
	]
];

$result = $neo4j->statement($query, $parameters);
```
##Sending multiple query with single request
For the last example, each time you execute `statement` method, the application will execute a http request. In cases where you wish to send multiple query to the server with a single http request to save the extra http request overhead, you can do the following.
```php
$neo4j = new EndyJasmi\Neo4j;

$queryOne = '...'; // Assume that this
$queryTwo = '...'; // is a valid cypher query

$response = $neo4j->createRequest()
	->statement($queryOne)
	->statement($queryTwo)
	->commit()
```
Notice the returned object for this is response rather then result. For more information on the response instance, do [refer to the next section](https://github.com/endyjasmi/neo4j/wiki/Response-and-result).

One more thing, you can also embed extra parameter to each `statement` method just like previous example.

##Other connection profile
Remember that from the configuration file, the libary support multiple profile, you can create connection for each profile like so:
```php
$neo4j = new EndyJasmi\Neo4j;

$queryOne = '...'; // Assume that this
$queryTwo = '...'; // is a valid cypher query

$resultOne = $neo4j->connection('read')
	->statement($queryOne); // Send to first database

$resultTwo = $neo4j->connection('write')
	->statement($queryTwo); // Send to second database
```

So basically every time you ommit the connection method and do this;
```php
$result = $neo4j->statement($assumeValidQuery);
```
It really is the same as this;
```php
$result = $neo4j->connection('development')
	->statement($assumeValidQuery);
```
where the `development` profile is the default profile define in the `database.php` file. That's the magic I'm talking about in the last section.

##Query events
For reason like logging the query sent to the server, you can bind a `callable` to the `listen` method in the connection like so;
```php
$neo4j = new EndyJasmi\Neo4j;

$neo4j->listen(
	function ($query, $parameters, $time) {
		var_dump($query, $parameters, $time);
	}
);

$result = $neo4j->statement($assumeValidQuery, $assumeValidParameter);
```
After every query is fullfilled successfully, the callback will be executed.

That's all for now, [proceed to the next section](https://github.com/endyjasmi/neo4j/wiki/Response-and-result) where I'll tell you how to use the response and result instance.