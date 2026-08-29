# Containers and Virtualization

## Why This Matters

Even traditional Linux roles increasingly touch containers, virtual machines, and the boundary between host and workload.

## What To Know

- Containers vs virtual machines
- Images, containers, registries
- Namespaces and cgroups at a high level
- Container networking and volumes
- Logs and process model inside containers
- Podman and Docker basics
- Systemd integration for containers

## Commands To Practice

- `podman ps`, `podman run`, `podman logs`, `podman exec`
- `podman images`, `podman pull`, `podman inspect`
- `docker ps`, `docker run`, `docker logs`, `docker exec`
- `virsh`
- `systemctl`

## Interview Signals

- Understands containers share the host kernel.
- Can inspect logs and running processes inside a container.
- Knows persistent data should not live only in a disposable container filesystem.
- Can reason about host ports vs container ports.

## Practice Challenges

- Run a web server container and expose it locally.
- Diagnose why a container exits immediately.
- Mount a host directory into a container.
- Explain how container isolation differs from VM isolation.

## Notes

#### Run a Webserver
`podman run -d --name mywebserver -p 8080:80 nginx:latest`

Then verify:
`podman ps`

and even further:
`curl http://localhost:8080`

---
#### Diagnose a Container
Check status, then inspect.

```
docker ps -a
docker inspect my-container
```

Then check the logs.

`docker logs --tail 50 my-container`

This, in my experience, has been enough to usually diagnose the issue.

#### Mount Host Directory
`docker run -v /host/path:/app/data nginx`

#### Container / VM Isolation
Containers share the hosts kernel, whereas VMs have their own isolated kernel within the machine. In essence, a container is borrowing resources from the host whereas a VM has its own allocated resources.