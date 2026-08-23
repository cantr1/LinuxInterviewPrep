# Networking

## Why This Matters

Networking is one of the highest-signal Linux interview areas. Good candidates can move from symptoms to layers: interface, IP, route, DNS, port, service, firewall, remote host.

## What To Know

- Interfaces, IP addresses, subnets, gateways
- Routing tables and default routes
- DNS resolution flow
- TCP vs UDP basics
- Listening ports vs established connections
- Common ports: SSH, HTTP, HTTPS, DNS, SMTP, NTP
- NetworkManager basics on RHEL-like systems

## Commands To Practice

- `ip addr`, `ip route`, `ip link`
- `nmcli`
- `ss`, `lsof`
- `ping`, `traceroute`, `tracepath`
- `dig`, `nslookup`, `host`
- `curl`, `wget`
- `tcpdump`

## Interview Signals

- Troubleshoots from local to remote and from lower layers upward.
- Separates DNS failure from connection failure.
- Checks whether a service is listening locally before blaming the network.
- Can explain what a subnet mask and default gateway do.

## Practice Challenges

- Diagnose "server cannot reach website."
- Diagnose "I can ping an IP but not a hostname."
- Find which process is listening on port 8080.
- Explain the difference between `0.0.0.0:80` and `127.0.0.1:80`.

## Notes

#### Diagnose Unreachable Website
First, check that the device is `up` and that it has an active configuration with a command like:
`ip a`
If issue is here, use either nmcli / nmtui to setup the config proper.

If device is up and configured properly, I usually attempt a ping to google dns to confirm internet connectivity:
`ping 8.8.8.8`
If issue is here, check that the default route is correct according to your network configuration with `ip route`
If default route is incorrect:
`ip route add default via <gateway> dev <active interface, eth0 etc...>`
This is temporary and to test. If this resolves the issue, you can add a static route with 
`sudo nmcli connection modify "ConnectionName" +ipv4.routes "192.168.50.0/24 10.0.0.2"`
I
f default route is not the issue, you can run a traceroute to the target and see if there is perhaps a misconfig on an upstream networking device - pinpoint the point of failure in the path.
If you can trace to the target, the `curl` command can be used to get a bit more data than a typical website can generate.

If you have internet connectivity, it's time to look at the dreaded DNS. For something internal, you can add an entry to `/etc/resolv.conf` to temporarily test if DNS resolution is the problem.
With network manager, you can add a server with something like:
`nmcli con mod em1-1 +ipv4.dns 8.8.4.4`
or use nmtui for a GUI based thing.

You can also use commands like `dig` to test resolution - this can show if your DNS server is working and help determine if an entry is needed on the server for the host you are targeting.

---
#### Ping IP not Hostname
Pretty much the same as the above DNS stuff. It should also be noted in both circumstances that if the target is something internal that does not necessarily require a DNS entry, you can add it to `/etc/hosts` to allow easy access - I do this for my VM servers, switches, other hosts and so on.

---
#### Find Process on Port 8080
`sudo ss -tulnp`
will output ports that are being used and also give the user / PID that is occuping it.

---
#### `0.0.0.0:80` vs `127.0.0.1:80`
The 127... is localhost and thus means it is only reachable via the local machine - no other machine can reach that port.

I learned this from designing APIs and wondering why the port bind looked good initially but was not working as expected.


