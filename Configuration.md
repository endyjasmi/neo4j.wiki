1. [Directory structure](#directory-structure)
2. [Configuration file content](#configuration-file-content)

##Directory structure
The library load configuration from a file called `database.php`. In order to use custom setting, it is best to create a folder called `config` at the project root. In that directory, create a file called `database.php`. All the custom setting will go in here.

Before we proceed, let's take a look at an example file directory structure. Of course, this is assuming that our project run from a single file called `index.php`
```
project/
-index.php
-composer.json
-composer.lock
-config/
--database.php
-vendor/ # Ignore if you dont know what it is
--...
```

##Configuration file content
After you have the directory structure, it's time to fill in the database with the following content.
```php
<?php
return [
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
];
```

The `neo4j` index serve as a namespacing purposes within the configuration file. It will blend in beautifully if you use laravel. If not, no harm done.

Inside the `neo4j` object, there is two options, one is `default` which represent the default profile to use when you magic calling. Bear with me for now, you'll see the magic in the [next section](https://github.com/endyjasmi/neo4j/wiki/Basic-usage).
The other option within the `neo4j` object is the profiles object which store configuration for multiple profile. It is designed this way to, _wait for it_, support multiple profile at the same time. Usually used when you setup you database in master slave configuration where you'll write to master and read from slave.