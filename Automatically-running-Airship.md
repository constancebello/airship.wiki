This page describes various ways to automatically run Airship at different intervals in time.

#### Using `cron` (OS X and Linux)

You can schedule a `cron` job for running Airship on systems with `cron` installed.

In order to do this, run `crontab -e` as your user (**not** as root); this will start vim with your crontab file. Press `I` to enter insert mode and type this (depending on how often you'd like Airship to be run):

    */5 * * * * /usr/bin/env python /path/to/airship.py

Where `/path/to/airship.py` is the path to your installation of `airship.py`. Then press `ESC`, type `:x` and hit enter.

The `*/5` indicates how often we want to run Airship, in minutes. Note that your value must be divisible into 60; otherwise, it won't run when you expect. For example, if you'd like to run Airship every 15 minutes, replace `*/5` with `*/15`.