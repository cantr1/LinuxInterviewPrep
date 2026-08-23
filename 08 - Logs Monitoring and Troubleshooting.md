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

