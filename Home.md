## Installing ##

Install using Composer:

```json
{
    "require": {
        "sidroberts/phalcon-cron": "dev-master"
    }
}
```

For more information on the available releases, check out the [Changelog](https://github.com/SidRoberts/phalcon-cron/releases).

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
