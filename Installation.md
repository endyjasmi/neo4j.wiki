#Installation
1. [Requirement](#requirement)
2. [Install with composer](#install-with-composer)

##Requirement
1. PHP 5.4 and above
2. Neo4j 2.0 and above
3. PHP Curl extension gi(highly recommended but optional)

If you are going to generate documentation with phpdocumentor (yes, it is integrated into the library) make sure that your machine can run phpdocumentor. [Here is a list of requirement for phpdocumentor](http://phpdoc.org/docs/latest/getting-started/installing.html).

##Install with composer
If you are new to composer, [first install composer first](https://getcomposer.org/).
After you have installed composer, create a `composer.json` file in your project directory with the following contents.
```json
{
    "require": {
        "endyjasmi/neo4j": "2.*"
    }
}
```
After that, you can run `composer install` from the command line at the project directory.

To start using the library, just include the composer autoload (`vendor/autoload.php`) in your file.