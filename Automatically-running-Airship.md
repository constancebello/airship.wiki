This page describes various ways to automatically run Airship at different intervals in time.

#### Using `cron` (OS X and Linux)

You can schedule a `cron` job for running Airship on systems with `cron` installed.

In order to do this, first run [packageslocation.py](https://gist.githubusercontent.com/aarzee/c64eed0d696a1daa9f62/raw/f51a9d808a8f0d04fcaf711263efd22d781193d0/packageslocation.py) and copy the result to a notepad or similar. Then copy-paste the following command into the notepad:

    (crontab -l 2>/dev/null; echo "*/15 * * * * PYTHONPATH=YOUR_PATH /usr/bin/env airship" ) | crontab -

Replace `YOUR_PATH` with the result of the first command. The `*/15` indicates how often we want to run Airship, in minutes. Note that your value must be divisible into 60; otherwise, it won't run when you expect. For example, if you'd like to run Airship every 5 minutes, replace `*/15` with `*/5`.

Once you've modified the command to fit your preferences, copy-paste the command into a terminal and run it as the user which you want Airship to run on (**not** as root).