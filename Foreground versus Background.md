Running jobs in the foreground (sequential):

    Job1 -------->
    Job2          ----------------->
    Job3                            ---->

Running jobs in the background (parallel):

    Job1 -------->
    Job2 ----------------->
    Job3 ---->

For most applications it is recommended to use `->runInBackground()` as this is typical of a Cron implementation and is often quicker.
If you specifically need to access the output of each Cron Job, use `->runInForeground()`.

## Return types

`->runInBackground()` returns an array of [Process](https://github.com/SidRoberts/phalcon-cron/blob/1.0.x/src/Process.php) instances.

`->runInForeground()` returns an array of outputs.
