# Package Management and Software

## Why This Matters

Package management affects patching, security, service reliability, dependency troubleshooting, and repeatable system builds.

## What To Know

- RHEL-family package tools: `dnf`, `yum`, `rpm`
- Debian-family awareness: `apt`, `dpkg`
- Repositories and GPG keys
- Package installation, removal, updates, version locking
- Finding which package owns a file
- Building from source vs package manager tradeoffs

## Commands To Practice

- `dnf install`, `dnf remove`, `dnf update`
- `dnf search`, `dnf info`, `dnf history`
- `rpm -qa`, `rpm -qi`, `rpm -ql`, `rpm -qf`
- `apt install`, `apt remove`, `apt update`
- `dpkg -l`, `dpkg -S`

## Interview Signals

- Prefers managed packages for repeatability.
- Understands repository trust and GPG verification.
- Can roll back or inspect package history.
- Knows how package updates relate to change management.

## Practice Challenges

- Find which package installed `/usr/bin/curl`.
- Install and remove a package cleanly.
- Inspect package update history.
- Explain why building directly from source can create operations risk.

## Notes

