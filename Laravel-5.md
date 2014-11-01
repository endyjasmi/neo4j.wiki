1. [Install](#install)
2. [Setting up](#setting-up)
3. [Blending in](#blending-in)

This library is design to work natively with laravel 5. These's a lot of the library component that will blend beautifully into laravel 5 framework.

##Install
To use it with you laravel 5 framework. Just add;
```
"endyjasmi/neo4j": "2.*"
```
to your `require` section of the `composer.json` in the framework root.

After adding that, you can run `composer update --prefer-dist` to fetch the library.

##Setting up
While waiting for the fetch to be done, you can add
```
'EndyJasmi\Laravel\Neo4jServiceProvider'
```
to the `providers` section in the `config/app.php`.

If you want to use facade, you can also add the following
```
'EndyJasmi\Laravel\Facades\Neo4j'
```
to the `aliases` section in the `config/app.php`

Before you can use the library, you must provide the libary with database setting. To do this, go to `config/database.php` and copy and paste the following to the end of file but of course still within the array.

```
	/*
	|--------------------------------------------------------------------------
	| Neo4j Databases
	|--------------------------------------------------------------------------
	|
	| Neo4j is an open source graph database which is
	| very fast in traversing related data
	|
	*/

	'neo4j' => [
        'default' => 'development',

        'profiles' => [
            'development' => [
                'scheme' => 'http',
                'host' => 'localhost',
                'port' => 7474,
                'username' => '',
                'password' => ''
            ]
        ]
    ]
```

Do make sure that it is still a valid array by adding a comma `,` after the square bracket `]` of redis section.

You are good to go. Do make sure to tweak the setting to match your database configuration.

##Blending in
Most component in the library are implemented based on laravel 5 contracts. This make components like request, statement, response, result, status can be returned directly from the controller and it will be converted into json automatically.

The other part would be the events. You can listen to event `neo4j.query` in laravel because this is the event that will be fired everytime a statement in the library are resolved.