# Backup Recovery and Resilience

## Why This Matters

A mature Linux engineer thinks about reversibility. Backups, recovery steps, and validation are what turn administration into reliable operations.

## What To Know

- Backup types: full, incremental, differential
- File-level vs block-level backups
- Restore testing
- Recovery point objective and recovery time objective
- Snapshots and their limits
- Config backups before system changes
- Disaster recovery runbooks

## Commands To Practice

- `tar`, `gzip`, `xz`
- `rsync`
- `scp`, `sftp`
- `dd`
- `systemctl`
- `crontab`

## Interview Signals

- Talks about restore testing, not just backup creation.
- Takes config backups before risky edits.
- Can define RPO and RTO in practical terms.
- Understands backups have security implications too.

## Practice Challenges

- Back up `/etc` and verify the archive contents.
- Restore a deleted config file from backup.
- Use `rsync` to mirror a directory safely.
- Explain why snapshots are not always a backup strategy.

## Notes

