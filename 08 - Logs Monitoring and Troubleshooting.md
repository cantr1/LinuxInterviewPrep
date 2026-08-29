# Logs Monitoring and Troubleshooting

## Why This Matters

Strong Linux engineers are good observers. They can gather evidence, form hypotheses, test them, and explain what they found.

## What To Know

- System logs and application logs
- `journald` and traditional files under `/var/log`
- Boot logs and service-specific logs
- Monitoring basics: CPU, memory, disk, network
- Alert triage and incident communication
- Core troubleshooting flow: reproduce, inspect, isolate, verify

## Commands To Practice

- `journalctl`, `dmesg`
- `tail`, `less`, `grep`
- `uptime`, `top`, `free`
- `df`, `du`, `iostat`, `vmstat`
- `sar`
- `logger`

## Interview Signals

- Starts by clarifying symptoms and scope.
- Looks for recent changes.
- Uses timestamps to correlate events.
- Verifies the fix and describes prevention.

## Practice Challenges

- Find why a service failed after reboot.
- Investigate high CPU usage.
- Investigate high memory usage.
- Build a short incident timeline from logs.

## Notes

#### Service Failure after Reboot
First thing to check:
`sudo systemctl status service-name`
This verifies the service is indeed in a fail state.

Then verify is actually enabled
`sudo systemctl is-enabled service-name`

Next, use journalctl to view recent logs from the last boot (grep if logs are heavy)
`sudo journalctl -b 0 -u service-name`

`sudo journalctl -b -p warning..alert`
the above can work well to catch system wide boot problems, if the issue seems more widespread.

From here, with good logs you should be able to troubleshoot further given the specific situation.

---
#### Investigate High CPU Usage
Use something like top to verify that levels are indeed critically high, then start hunting down the processes that are eating up resources with something like:

`ps aux --sort=%cpu | tail`

With the PID, you can verify what it is doing:
```
ps -fp 1234
sudo lsof -p 1234
sudo systemctl status 1234
```

you can then use the kill command to gracefully or not so gracefully kill the process if necessary:

```
sudo kill -9 1234 #forceful
sudo kill -15 1234 #graceful
sudo kill -2 1234 #ctrl+c
```

---
#### High Memory Usage
Follow pretty much the same flow with the addition of checking swap memory. A decision can be made on if additional swap memory should be added, but this would only be done under more extreme circumstances (i.e. really high traffic during known busy times consistently)

commands:
```
free -h
ps aux --sort=-%mem | head
vmstat 1
swapon --show
```

---
#### Incident from Logs
Use a combination of all of the above, with the addition of dmesg if the kernel is suspected.

commands:
```
sudo journalctl --since "2026-08-26 09:00" --until "2026-08-26 10:00"
sudo journalctl -u service-name --since "1 hour ago"
sudo journalctl -k --since "1 hour ago"
last
who
```