###Overview

There can be a potential issue with the task scheduler options, that the Task is initially configured to "run only when user is logged on", and so will fail to run every day unless you're logged in, generating errors as a result.

###Workaround

However, for now as a workaround, It's an easy enough fix:

1. Open your Task Scheduler

2. Click on the "Task Scheduler Library" entry on the tree on the left panel of the window

3. Select your "letsencrypt-win-simple..." task

4. On the bottom-right panel of the window, click "Properties".

5. Towards the bottom of the new window, select the option "Run whether user is logged on or not".

This screen is where you can also change under which user account the command runs.

You can also change the time of day/how often the task runs under the "Triggers" tab.

If you want to change the location of the executable, or the command-line parameters under which it runs, then you can do that under the "Actions" tab.

6. Click OK


Thanks to [Landale](https://github.com/Landale) for the [workaround](https://github.com/Lone-Coder/letsencrypt-win-simple/issues/42)