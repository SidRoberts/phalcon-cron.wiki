You can also add jobs from a Crontab file, such as this one:

```
* * * * * /usr/bin/php /path/to/cli.php cron
```

```php
$cron = new \Sid\Phalcon\Cron\Manager();

$cron->addCrontab("/path/to/crontab");
```

To get an array of System Job instances from the Crontab:

```php
$crontab = new \Sid\Phalcon\Cron\CrontabParser("/path/to/crontab");

$jobs = $crontab->getJobs();
```
