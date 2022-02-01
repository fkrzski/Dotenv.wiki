# Installation

## Via composer CLI
```shell
composer require fkrzski/dotenv
```

## Via composer.json
```json
"require": {
    "fkrzski/dotenv": "^1.1",
},
```


# Quick start
> ***Quick start*** only for newest version (Currently 1.1)

## Basic setup
For use this package you must include ***autoload.php*** file from composer ***/vendor*** directory
```php
// file.php
require "./vendor/autoload.php";
```

Nextly you must use `Dotenv` class in your file.
```php
// file.php
require "./vendor/autoload.php";

use fkrzski\Dotenv\Dotenv;
```

## `.env` file and variables
First you need to create a `.env` file and put some variables in it
```shell
# .env file
FOO="bar"
BAR=foo
VAR=value
```

Then load variables from this file into your project 
```php
// file.php
require "./vendor/autoload.php";

use fkrzski\Dotenv\Dotenv;

$dotenv = new Dotenv('path\to\your\file\.env'); 
$dotenv->start();

echo getenv('FOO');   // Output: bar
echo $_SERVER['BAR']; // Output: foo
echo $_ENV['VAR'];    // Output: value
```

Taht's all!