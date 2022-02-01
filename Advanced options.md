## Multiple `.env` files
```shell
# .env
FOO=BAR
```

```shell
# another.env
BAR=FOO
```

```php
$dotenv = new Dotenv('/path/to/.env', '/path/to/another.env', ...);
$dotenv->start();

echo getenv('FOO'); // Output: BAR
echo getenv('BAR'); // Output: FOO
```
## Overwriting variables
```shell
# .env
FOO=BAR
FOO=FOO

BAR=FOO
BAR=BAR

FOOBAR=FOOBAR
FOOBAR=FOOBARFOOBAR
```

```php
$dotenv = new Dotenv('/path/to/.env');
$dotenv->start(['FOO', 'BAR']);


echo getenv('FOO');    // Output: BAR
echo getenv('BAR');    // Output: FOO
echo getenv('FOOBAR'); // Output: FOOBAR 
```


## Putting single value without creating object
### Without overwrite permissions
```php
Dotenv::single('FOO', 'BAR');

echo getenv('FOO'); // Output: BAR
```

### With overwrite permissions
```php
Dotenv::single('FOO', 'BAR');
Dotenv::single('FOO', 'FOO', true);

echo getenv('FOO'); // Output: FOO
```