# Firewalls and Remote Access

## Why This Matters

Firewalls and SSH are everyday Linux administration tools. They also reveal whether someone can change access controls carefully without locking themselves or users out.

## What To Know

- SSH client and server basics
- Public key authentication
- SSH config files and known hosts
- Firewall concepts: zones, services, ports, stateful rules
- `firewalld` on RHEL-like systems
- `nftables` and legacy `iptables` awareness
- Safe remote-change habits

## Commands To Practice

- `ssh`, `scp`, `sftp`, `ssh-keygen`, `ssh-copy-id`
- `sshd -t`
- `firewall-cmd`
- `nft`
- `iptables`
- `journalctl -u sshd`

## Interview Signals

- Tests SSH config before restarting the daemon.
- Keeps an existing session open while changing remote access.
- Can explain key-based auth and file permission requirements.
- Understands opening a port is different from having a service listening.

## Practice Challenges

- Allow HTTP through `firewalld` permanently.
- Diagnose why SSH key authentication is failing.
- Change the SSH port safely.
- Explain the difference between runtime and permanent firewall rules.

## Notes

#### Allow HTTP
`sudo firewall-cmd --add-service http --permanent`

Bonus - Disable:
`sudo firewall-cmd --remove-service http --permanent`

---
#### Diagnose Key Auth Failure
I’d start with `ssh -vvv` from the client to see whether the expected key is offered and rejected. Then I’d verify server-side SSH config with `sshd -T`, confirm the public key exists in the target user’s `authorized_keys`, check ownership and permissions on the home directory and `.ssh` files, and finally inspect auth logs for the exact rejection reason.

---
#### Change SSH Port
Any modification to the SSH config should first be tested with `sudo sshd -t` before applying / restarting the service. Generally, it is good practice to create a backup `.bak` of the file as well.

This is pretty simple to do, open `/etc/ssh/ssh_config` and find this line:
`Port 22`
Usually it is commented, uncomment, test changes then restart the daemon.

---
#### Runtime vs. Permanent Changes
Pretty simple, runtime lasts until reboot while permanent changes persist. Useful for testing or temporary access.

