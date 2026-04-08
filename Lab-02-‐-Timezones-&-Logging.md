This Timezones and Logging Lab is meant to demonstrate adding timezones, timestamps, and additional time-related information to your log files.


## Timezones

As you can see in the following screenshot, there is no additional timestamp information to our log file:

[Insert Screenshot]

## On rw01
Edit the main rsyslog file and comment out the above line:
[Insert Screenshot]

Rsyslog will not use high-detail timestamps by default, so we have to turn them on.

Restart rysyslog:

```sudo systemctl restart rsyslog```

# Deliverable #1:
Show the log with the additional timestamp details.
[Insert Image]

## On web01

Make edits to the rsyslog.conf file:

```sudo nano /etc/rsyslog.conf```

[Insert Image]

Comment out the rsyslog line shown in the screenshot above:

```sudo systemctl restart rsyslog```

# Deliverable #2:
Show the log file with additional timestamp information on web01:
[Insert Image]

## On log01
Edit the rsyslog.conf file:
[Insert Image]
Once again, comment out the following line shown in the screenshot above:

```sudo systemctl restart rsyslog```

# Deliverable #3:

