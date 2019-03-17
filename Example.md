## Crontab ##

```
* * * * * /usr/bin/php /path/to/cli.php cron
```



## DI ##

```php
$di->set(
    "cron",
    function () {
        $cron = new \Sid\Phalcon\Cron\Manager();

        $cron->add(
            new \Sid\Phalcon\Cron\Job\Callback(
                "* * * * *",
                function () {
                    // ...
                }
            )
        );

        $cron->add(
            new \Sid\Phalcon\Cron\Job\Phalcon(
                "0 * * * *",
                [
                    "task"   => "task",
                    "action" => "action",
                    "params" => "params"
                ]
            )
        );

        $cron->add(
            new \Sid\Phalcon\Cron\Job\System(
                "* 0 * * *",
                "sh backup.sh"
            )
        );

        return $cron;
    }
);
```



## CLI Task #

```php
class CronTask extends \Phalcon\Cli\Task
{
    public function mainAction()
    {
        $this->cron->runInBackground();
    }
}
```
