# Users Groups and Permissions

## Why This Matters

User and permission management is central to Linux administration, security, service operation, and troubleshooting access problems.

## What To Know

- Users, groups, UIDs, GIDs
- `/etc/passwd`, `/etc/shadow`, `/etc/group`, `/etc/sudoers`
- File permission bits: read, write, execute
- Directory permissions and sticky bit behavior
- `sudo` and privilege boundaries
- Default permissions with `umask`
- Special modes: setuid, setgid, sticky bit
- ACLs when basic Unix permissions are not enough

## Commands To Practice

- `id`, `whoami`, `groups`, `who`, `w`
- `useradd`, `usermod`, `userdel`
- `groupadd`, `groupmod`, `groupdel`
- `passwd`, `chage`
- `chmod`, `chown`, `chgrp`, `umask`
- `sudo`, `visudo`
- `getfacl`, `setfacl`

## Interview Signals

- Can reason through access using user, group, mode, and parent directory permissions.
- Understands why `chmod 777` is usually a bad answer.
- Knows how to grant limited admin access safely.
- Can explain service users and least privilege.

## Practice Challenges

- Create a user who can run one admin command with `sudo`.
- Diagnose why a user cannot write to a shared directory.
- Configure a shared directory where group members can collaborate.
- Explain what `chmod 2750` means.

## Notes

#### Create a User with Sudo Access to One Command
To create the user, we can run:
```
sudo useradd -m -s /bin/bash sudo_user
sudo passwd sudo_user -> password entered
sudo visudo
...
in /etc/sudoers
sudo_user ALL=/usr/sbin/reboot
...
sudo visudo -c
```

---
#### Diagnose Shared Directory Issue
Run Commands in this order:
```
ls -l /shared_dir -> check to see what group owns it, check if correct
sudo getent group wheel -> check to see if user is part of group, if not add them
if first time setup, check that perms are correct, for most dirs they have 755
chmod 775 /shared_dir
```

---
#### Share Directory 
Largely the same as above
```
create group -> sudo groupadd new_group
add users -> sudo usermod -aG new_group user
create dir -> sudo mkdir /shared_dir
change ownership -> sudo chown user:group /shared_dir
ensure correct perms -> sudo chmod 775 /shared_dir
apply SGID -> sudo chmod g+s /shared_dir
now all files should be owned by the group that are created
```

---
#### SGID Chmod
All members of the group have read x on the dir, and all subsequently created dirs / files within the shared dir.
SGID, user has full access and others have none