## Version Requirements

[![](https://img.shields.io/badge/Phalcon-%3E%3D%205.0.0-76C39B?style=for-the-badge)]()

[![](https://img.shields.io/badge/PHP-%3E%3D%208.0.0-777BB3?style=for-the-badge)]()



## Installing

Install using Composer:

```bash
composer require sidroberts/phalcon-cron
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
