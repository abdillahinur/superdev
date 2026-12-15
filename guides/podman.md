# Podman on macOS

## Check the virtual machine

```bash
podman machine list
```

If the default VM exists and is stopped, start it.

```bash
podman machine start
```

List containers once the machine is running.

```bash
podman ps -a
```

## Find the repo workflow

```text
Check the README, Makefile, Compose files and container build files. Tell me exactly how to start this stack, find the public API port, follow logs and reload one changed service. Distinguish container names from Compose service names. Don't change anything.
```

## If the repo uses Compose

Run from the documented directory. Follow the README if it uses a different command or profile.

```bash
podman compose ps
```

Start if needed.

```bash
podman compose up -d --build
```

## Watch one request

Replace CONTAINER with a name from podman ps. Ctrl+C stops following the log.

```bash
podman logs --tail 50 -f CONTAINER
```

If the port mapping is 127.0.0.1:8090->8080/tcp, use http://localhost:8090 in Postman. Check the actual mapping here.

```bash
podman port CONTAINER
```

## After edits

If the binary is built into the image, replace SERVICE with the Compose service name.

```bash
podman compose up -d --build SERVICE
```

Wait for readiness and replay the request. If Compose is unavailable, check the documented startup script and provider before installing anything. Avoid resetting volumes.

[Podman on Mac](https://docs.podman.io/en/stable/markdown/podman-machine-start.1.html) · [Compose](https://docs.podman.io/en/latest/markdown/podman-compose.1.html)
