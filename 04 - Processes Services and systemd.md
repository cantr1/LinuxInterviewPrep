# Processes Services and systemd

## Why This Matters

Production Linux work often means understanding what is running, why it started, why it stopped, and how to control it without making the system worse.

## What To Know

- Processes, PIDs, parent-child relationships
- Signals and process termination
- Foreground and background jobs
- Service lifecycle with systemd
- Unit files, dependencies, targets
- Resource pressure: CPU, memory, load average
- Scheduled jobs with cron and systemd timers

## Commands To Practice

- `ps`, `pgrep`, `pstree`
- `top`, `htop`, `uptime`
- `kill`, `pkill`, `killall`
- `nice`, `renice`
- `systemctl`, `journalctl`
- `crontab`, `at`
- `free`, `vmstat`, `iostat`

## Interview Signals

- Checks service status and logs before restarting.
- Understands graceful vs forceful process termination.
- Can explain load average without treating it as just CPU percent.
- Knows the difference between enabling and starting a service.

## Practice Challenges

- Diagnose why a service failed to start.
- Create a simple systemd service for a script.
- Find the top memory-consuming process.
- Explain what happens when you run `systemctl enable nginx`.
- Explain Linux signals

## Notes
#### Diagnose Service Start Failure
First, use the `systemctl status <service_name>` command
This is simple output, but it can sometimes give you what you need without having to get into the weeds.

For deeper analysis, use journalctl to get more detailed logs from this current boot. 
`journalctl -u service_name -b --no-pager`
Also useful is to use -f and restart the service

To go even further, dmesg will contain some information.

Useful commands:
```
systemctl status <service>
journalctl -u <service> -b
systemctl cat <service>
systemctl list-dependencies <service>
systemctl is-enabled <service>****
```

---
#### Simple Systemd Service
Let's write the simple script first:
```
#!/bin/bash
# Every sec send a single packet to google dns, then sleep 1 sec
while true; do
	echo "Test ping"
	ping -c 1 -W 1 8.8.8.8
	sleep 1
done
```

_Useful bit for newbies:_ you can test something like the above by directly copy pasting to the shell.

Now, to make it a service, we write the systemd file. I can never remember off the top of my head the exact syntax, so what I do is use `systemctl cat some_servicename` (usually firewalld or something like it) so that I have a template to work with.

```
# /etc/systemd/system/simple_script.service
[Unit]
Description=My Simple Service
Wants=network.target #targets are a convo for another time

[Service]
Type=simple
ExecStart=/usr/bin/bash /my_script/location/script.sh
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

Then run `systemctl daemon-reload` and enable / start your service.

---
#### Top Memory Consuming Process

the `ps` command is great for capturing resource usage at that moment in time.
Using the combination of filters, you can create something like:
`ps -eo pid,%cpu,%mem,comm --sort=%mem | tail`

This will show the most resource intensive processes by memory usage.

You can also use the `pgrep` command to find the process id's linked to a service, such as:
`pgrep -a firewalld`

Useful Commands:
For mem: `ps -eo pid,ppid,user,%mem,rss,vsz,comm,args --sort=-%mem | head -20`
For cpu: `ps -eo pid,ppid,user,%cpu,%mem,etime,comm,args --sort=-%cpu | head -20`

---
#### What Happens When Systemd Enables
In short, a symlink is created (from the unit file into a target’s `.wants/` or `.requires/` directory, based on the unit’s `[Install]` section) so that systemd sees the unit file when starting up a target level and initiates the service.

---
#### Linux Signals
The following:

```
SIGTERM  15  polite request to terminate
SIGKILL   9  force kill, cannot be caught or ignored
SIGHUP    1  terminal hangup; often used to reload config
SIGINT    2  interrupt, like Ctrl+C
SIGSTOP  19  pause process, cannot be caught or ignored
SIGCONT  18  continue paused process
```

These are sent to a process with the kill command:
`kill -9 <pid>`