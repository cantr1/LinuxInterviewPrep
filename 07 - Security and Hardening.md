# Security and Hardening

## Why This Matters

Linux security is less about one magic tool and more about layers: identity, permissions, patching, services, network exposure, logs, and policy.

## What To Know

- Principle of least privilege
- Patch management and vulnerability response
- Service exposure and attack surface
- SSH hardening
- SELinux concepts: enforcing, permissive, contexts, booleans
- File integrity and auditing basics
- Secrets handling and environment risks

## Commands To Practice

- `getenforce`, `setenforce`, `sestatus`
- `ls -Z`, `restorecon`, `semanage`
- `auditctl`, `ausearch`
- `fail2ban-client`
- `sudo`, `visudo`
- `find` for setuid/setgid files

## Interview Signals

- Does not disable SELinux as a first resort.
- Can explain defense in depth practically.
- Knows how to reduce risk without blocking normal operations.
- Can discuss patching, rollback, and maintenance windows.

## Practice Challenges

- Diagnose an SELinux denial.
- Find world-writable directories.
- Find setuid binaries on a system.
- Describe how you would harden SSH on a public server.

## Notes

