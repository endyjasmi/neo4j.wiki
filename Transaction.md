You send multiple query to the server. When all the query are executed then only you want the record to be persisted. In cases where even a single execution failed, you want all the other query to fail. Familiar with this? It's called transaction. Neo4j server only until recently support this. Before this it's batch. Anyway, let's move on.

Transaction example;
```php
$neo4j = new EndyJasmi\Neo4j;

$transaction = $neo4j->beginTransaction();

try {
	$resultOne = $transaction->statement($assumeQueryOne);

	$resultTwo = $transaction->statement($assumeQueryTwo);

	$transaction->commit();
}

catch (EndyJasmi\Neo4j\Error\Neo $error) {
	$transaction->rollback();
}
```

More advance transaction example;
```
$neo4j = new EndyJasmi\Neo4j;

$transaction = $neo4j->createRequest()
	->statement($queryOne)
	->statement($queryTwo)
	->beginTransaction();

try {
	$executeResponse = $transaction->createRequest()
		->statement($queryThree)
		->statement($queryFour)
		->execute();

	$commitResponse = $transaction->createRequest()
		->statement($queryFive)
		->statement($querySix)
		->commit();
}

catch (EndyJasmi\Neo4j\Error\Neo $error) {
	$transaction->rollback();
}

$resultOne = $transaction[0];
$resultTwo = $transaction[1];
$resultThree = $executeResponse[0];
$resultFour = $executeResponse[1];
$resultFive = $commitResponse[0];
$resultSix = $commiteResponse[1];
```
From this example, you can see that `beginTransaction`, `execute`, `commit` methods return response instance. You can [deal with response instance](https://github.com/endyjasmi/neo4j/wiki/Response-and-result) the same way as before.

I have no more idea on how to continue with this page, if you have any question, just ask me. Refer to the contact information below.