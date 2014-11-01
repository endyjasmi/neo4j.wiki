##Using the configuration
For the rest of the documentation, I'll assume that the project run from the `index.php` in the project root. Again, I'll omit the `<?php` tag for each code example.

I'm a strong advocate of learning by example so let's start with example code and I'll explain it below.

To use the library with default configuration:
```php
$neo4j = new Neo4j;
```

To use the library with you custom configuration:
```php
$configPath = __DIR__ . DIRECTORY_SEPARATOR . 'config';

$neo4j = new Neo4j($configPath);
```
`$configPath` is the path to the configuration folder.

##Sending query
To send a single query to the server:
```php
$neo4j = new Neo4j;

$result = $neo4j->statement('match (n) return n');
```
You can just send the query with `statement` method and it will return a result instance. For more information on the result do [refer to the next section](https://github.com/endyjasmi/neo4j/wiki/Response-and-result).