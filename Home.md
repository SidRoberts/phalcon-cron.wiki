## Installing ##

Install using Composer:

```json
{
    "require": {
        "sidroberts/phalcon-cron": "dev-master"
    }
}
```

You'll also need to add the `console` to the DI:

```php
$di = new \Phalcon\Di();

// ...

$console = new \Phalcon\Cli\Console();

// ...

$di->setShared("console", $console);

// ...

$console->handle($arguments);
```
