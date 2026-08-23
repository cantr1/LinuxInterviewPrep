# Filesystems and Storage

## Why This Matters

Many production incidents eventually involve disk space, mounts, permissions, inode exhaustion, or unclear storage layout. A strong Linux candidate can inspect storage safely before changing it.

## What To Know

- Filesystems, partitions, block devices, mount points
- Persistent mounts with `/etc/fstab`
- Disk usage vs inode usage
- Symbolic links vs hard links
- File ownership, modes, and extended attributes
- LVM concepts: physical volumes, volume groups, logical volumes
- Swap basics

## Commands To Practice

- `df`, `du`, `lsblk`, `blkid`
- `mount`, `umount`, `findmnt`
- `fdisk`, `parted`
- `mkfs`, `fsck`
- `ln`, `stat`, `file`
- `tar`, `rsync`
- `pvdisplay`, `vgdisplay`, `lvdisplay`, `lvextend`
- `swapon`, `swapoff`, `free`

## Interview Signals

- Checks `df -h` and `df -i` when disk issues appear.
- Understands that deleting an open file may not free space immediately.
- Knows to verify mount state before editing `/etc/fstab`.
- Can explain storage changes in terms of risk and rollback.

## Practice Challenges

- Diagnose why a system reports "No space left on device."
- Create and mount a new filesystem persistently.
- Find the largest directories under `/var`.
- Explain the difference between a symlink and a hard link.

## Notes

#### Diagnose No Space

The opening checks are to use commands like `lsblk` and `df -h` to check which block device is full, and by how much (verify)

Then use commands like:
sudo du -xh /var | sort -h | tail -20
to see what files are taking up most of the space

Then something like:
sudo lsof +L1
can check if a deleted file is still holding a ton of space (usually requires reboot)

Logs are the usual culprit, this can check systemd related logs, useful if you have a bunch of custom systemd services
```
journalctl --disk-usage
```

_Bonus Notes: Inodes_
inodes are very much like pointers (although store more than address locations) to the data in block storage

so exhaustion means that a system literally cannot create any more files (usually when there are millions of tiny files)

---
#### Create and Mount FS
I used fdisk on /dev/sdb -> 5G part on /dev/sdb1  
I then used pvcreate /dev/sdb1 -> physical device for vg's  
vgcreate vg_data /dev/sdb1  
lvcreate -l +100%FREE lv_data vg_data

with lv created, I then made a FS  
sudo mkfs.xfs /dev/mapper/vg_data-lv_data

Then made the /mnt/data dir

mounted: sudo mount /dev/mapper/vg_data-lv_data /mnt/data

so to persist, I modified fstab:  
UUID=359aae26-c57c-4dcf-9e0a-91007f96e400 /mnt/data xfs defaults 0 2

##### _Bonus Points - Resize the LV_
fdisk, pvcreate as usual

sudo vgextend vg_data /dev/sdb2

sudo lvextend -l +100%FREE /dev/mapper/vg_data-lv_data

and then, most important, resize the filesystem
sudo xfs_growfs /mnt/data

the FS had to be mounted for the growfs command to work

---

#### Find Largest Dirs in /var

du is a very powerful command, you can run something like

`du -xhd1 /var | sort -h`

this will stay in the same filesystem (-x) and only go one level deep (d1). The sort will organize based on size.

---

#### Symlink vs. Hardlink
Difference is inodes (inodes are very much like pointers* to the physical block address of the data (*useful analogy, but not perfect))

Symlink inodes point to the file location of the source whereas a hardlink both files have the same inodes.

Delete the source of a symlink and the data is not available - delete a hardlink and the second file is unaffected.