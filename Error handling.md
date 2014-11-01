If any errors occur while executing statements, the server will rollback the transaction and return errors. The library will convert this errors into a valid php exception class and throws it. One of the advantage of doing so is it better represent the error throws from the server. I can also make better use of the class inheritance feature to generalize errors.

If for example the server return the following error;
```php
$errors = [
	{
	    "code" => "Neo.ClientError.Statement.InvalidSyntax",
	    "message" => "Invalid input 'T': expected <init> (line 1, column 1)\n\"This is not a valid Cypher Statement.\"\n ^"
	}
]
```

The libary will throws `EndyJasmi\Neo4j\Error\Neo\ClientError\Statement\InvalidSyntax`

which inherit `EndyJasmi\Neo4j\Error\Neo\ClientError\Statement`

which inherit `EndyJasmi\Neo4j\Error\Neo\ClientError`

which inherit `EndyJasmi\Neo4j\Error\Neo`

See what I did there? First I made the class name and namespace to be similar to the errors code returned from the server, second it inherited based on categorization.

Which means that one error can be caught by four different exception based on category.
```php
$neo4j = new EndyJasmi\Neo4j;

try {
	$result = $neo4j->statement($assumeValidQuery); // Assume it will throw error above
}

catch (EndyJasmi\Neo4j\Error\Neo\ClientError\Statement\InvalidSyntax $e) {
	// Caught here!
	throw $e;
}

catch (EndyJasmi\Neo4j\Error\Neo\ClientError\Statement $e) {
	// Caught here!
	throw $e;
}

catch (EndyJasmi\Neo4j\Error\Neo\ClientError $e) {
	// Caught here!
	throw $e;
}

catch (EndyJasmi\Neo4j\Error\Neo $e) {
	// Caught here!
}
```

This means that you can catch error by category of the error.
For a list of error status code, you can [refer here](http://neo4j.com/docs/stable/status-codes.html).