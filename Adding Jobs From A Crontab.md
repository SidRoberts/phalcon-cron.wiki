You can also add jobs from a Crontab file, such as this one:

```
* * * * * /usr/bin/php /path/to/cli.php cron
```

```php
$cron = new \Sid\Phalcon\Cron\Manager();

$cron->addCrontab("/path/to/crontab");
```

To get an array of [System Job](https://github.com/SidRoberts/phalcon-cron/blob/1.0.x/src/Job/System.php) instances from the Crontab:

```php
$crontab = new \Sid\Phalcon\Cron\CrontabParser("/path/to/crontab");

$jobs = $crontab->getJobs();
```
