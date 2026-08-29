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

#### Create a Backup
Tar is your friend here:
`tar -czvf my_etc_backup$(date +%F) /etc`

---
#### Restore a Deleted File
The key instinct here is to first restore to a temp location, verify all looks as it should, then copy the file & restart services.

```
mkdir /tmp/backup_tmp
tar -xzvf etc_backup -C /tmp/backup_tmp
sudo diff /tmp/etc_backup/config /etc/config
```

then if all looks well copy over

---
#### Rsync to a Mirror
```
rsync -av --delete /source /destination/
```

---
#### Snapshots as Backup Strategy
Snapshots are not always a backup strategy because they often depend on the same storage system as the original data. If the disk, volume, filesystem, storage account, or provider is lost or corrupted, the snapshot may be lost too. Snapshots can also preserve bad states, such as deleted files, corrupted data, or encrypted ransomware data. A backup strategy should include restore testing, retention, separation from the source system, and protection against accidental or malicious deletion.