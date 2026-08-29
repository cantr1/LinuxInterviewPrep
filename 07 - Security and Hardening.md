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
- Describe how you would harden SSH on a public server.
- Find files with setguid in `/etc`
- Setup /opt/webserver to serve http content

## Notes

#### Diagnose SELinux Denial
First, always check the normal Linux permissions issues such as user / group ownership & numeric permissions.

A way to confirm if SELinux is involved is to temporarily disable with 
`sudo setenforce 0`
This will allow you to validate that the issue is linked to SELinux.

Reenable and attempt the action again. You can now review logs with 
`sudo ausearch -m AVC -ts recent`
This will allow you to view the precise issue.

#### Harden SSH
Two simple things would be my first move:
- Move from default port 22 to an arbitrary port
- Only allow key based authentication

#### Find Files with SGID
`find /etc -perm /6000 -type f -ls 2>/dev/null`

This will find files with either 4000 or 2000 set as their permissions.

#### Setup Directory for HTTP Content
The following process flow works to setup a new directory to server web content:
```
sudo semanage fcontext -a -t httpd_sys_content_t "/opt/webserver/(/.*)?"
sudo restorecon -Rv /opt/webserver
ls -Z /opt/webserver # verify the result
```