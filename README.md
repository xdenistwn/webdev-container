# webdev-container
web development based on podman container.

## Build Images
*podman*
```bash
podman compose -f container-compose.build.yml build
```

*docker*
```bash
docker compose -f container-compose.build.yml build
```

Auto-detects host arch (amd64/arm64) and downloads the correct Oracle Instant Client & wkhtmltopdf.

## Run Container
*podman*
```bash
podman compose up -d
```

*docker*
```bash
docker compose up -d
```
## Helper

Allow access port 80 & 443 (rootless podman), because linux blocks non-root users from binding ports < 1024. Run once:

```bash
sudo sh -c 'echo "net.ipv4.ip_unprivileged_port_start=80" > /etc/sysctl.d/90-unprivileged-ports.conf'
sudo sysctl --system
```
This persists across reboots. Alternatively use higher ports (e.g. 8080/8443).