The database cypher query builder provides a convenient method to create and run database queries. It supports most of cypher query clauses out of the box.

Do note that the method follows cypher clauses closely. This means that `MATCH` clause in cypher is equivalent to `match` method. This hold true for all clause except `return` clause which is represented by `output` method. Reason being that `return` keyword are reserved in php.

Example shown belows includes every builder method available to the library.

##Example 1
PHP:
```php
$result = $neo4j->with('[1, 1, 2, 2]', 'array')
	->output('array', n)
	->run();
```
Cypher:
```
WITH [1, 1, 2, 2] AS array
RETURN array AS n
```

##Example 2
PHP:
```php
$result = $neo4j->match('n')
	->optionalMatch('(n)-[r]->()')
	->delete('n')
	->delete('r')
	->run();
```
Cypher:
```
MATCH n
OPTIONAL MATCH (n)-[r]->()
DELETE n, r
```

##Example 3
PHP:
```php
$result = $neo4j->match('(n:Malaysian)')
	->usingIndex('n:Malaysian(name)')
	->where('n.name = {name}', ['name' => 'Endy Jasmi'])
	->output('n', 'person')
	->run();
```
Cypher:
```
MATCH (n:Malaysian)
USING INDEX n:Malaysian(name)
WHERE n.name = {name}
RETURN n AS person
```

##Example 4
PHP:
```php
$result = $neo4j->match('(n:Malaysian)')
	->usingScan('n:Malaysian')
	->where('n.name = {name}', ['name' => 'Endy Jasmi'])
	->output('n', 'person')
	->run();
```
Cypher:
```
MATCH (n:Malaysian)
USING SCAN n:Malaysian
WHERE n.name = {name}
RETURN n AS person
```

##Example 5
PHP:
```php
$result = $neo4j->match('(n:Person:Malaysian {name: {name}})', ['name' => 'Endy Jasmi'])
	->usingIndex('n:Person(name)')
	->usingScan('n:Malaysian')
	->output('n', 'endy')
	->run();
```
Cypher:
```
MATCH (n:Person:Malaysian {name : {name}})
USING INDEX n:Person(name)
USING SCAN n:Malaysian
RETURN n AS endy
```

##Example 6
```php
$result = $neo4j->match('n')
	->output('n')
	->orderBy('n.name')
	->orderBy('n.age', 'desc')
	->skip(0)
	->limit(200)
	->run();
```
Cypher:
```
MATCH n
RETURN n
ORDER BY n.name, n.age DESC
SKIP 0
LIMIT 200
```

##Example 7
```php
$result = $neo4j->create(
	'(n:Person {person}',
	[
		'person' => [
			'name' => 'Endy Jasmi',
			'age' => 24
		]
	]
)
	->output('n', 'person')
	->run();
```
Cypher:
```
CREATE (n:Person {person})
RETURN n AS person
```

##Example 8
```php
$result = $neo4j->merge(
	'(n:Person {person})',
	[
		'person' => [
			'name' => 'Endy Jasmi',
			'age' => 24
		]
	]
)
	->output('n', 'person')
	->run();
```
Cypher:
```
MERGE (n:Person {person})
RETURN n AS person
```

##Example 9
```php
$result = $neo4j->match('(n:Person)')
	->set('n.type = {type}', ['type' => 'human'])
	->output('n', 'person')
	->run();
```
Cypher:
```
MATCH (n:Person)
SET n.type = {type}
RETURN n AS person
```

##Example 10
```php
$result = $neo4j->match('(n:Person)')
	->remove('n.type')
	->run();
```
Cypher:
```
MATCH (n:Person)
REMOVE n.type
```

##Example 11
```php
$result = $neo4j->match('(endy:Person { name: {endy} })', ['endy' => 'Endy Jasmi'])
	->match('(jeffrey:Person { name: {jeffrey} })', ['jeffrey' => 'Jeffrey Jasmi'])
	->createUnique('(endy)-[:follow]->(jeffrey)')
	->run();
```
Cypher:
```
MATCH (endy:Person { name: {endy} }), (jeffrey:Person { name: {jeffrey} })
CREATE UNIQUE (endy)-[:follow]->(jeffrey)
```

##Example 12 (Auto increment)
```php
$neo4j->merge('(id:UniqueId { name: 'Person' })')
	->onCreate()
	->set('id.count = 1')
	->onMatch()
	->set('id.count = id.count + 1')
	->with('id.count', 'uid')
	->create('(person:Person { id: uid, name: "Endy Jasmi" })')
	->output('person')
	->run();
```
Cypher:
```
MERGE (id:UniqueId { name: 'Person' })
ON CREATE SET id.count = 1
ON MATCH SET id.count = id.count + 1
WITH id.count AS uid
CREATE (person:Person { id: uid, name 'Endy Jasmi' })
RETURN person
```
