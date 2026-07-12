# Information
Web Development using container services. Satire, I know it might be slow on non linuxOS, but you will gain a lot experiences running a services using containers. trust me.

*Current Stack* : `Nginx + PHP 7.1 & 8.4 + Oracle + PostgreSSQL`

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

## Run Containers
**podman** *(start, stop, remove)*
```bash
podman compose up -d
```
```bash
podman compose stop
```
```bash
podman compose down
```
**docker** *(start, stop, remove)*
```bash
docker compose -f container-compose.yml up -d
```
```bash
docker compose -f container-compose.yml stop
```
```bash
docker compose -f container-compose.yml down
```
## Guide / Helpers
Allow access port 80 & 443 (rootless podman), because linux blocks non-root users from binding ports < 1024. Run once:

```bash
sudo sh -c 'echo "net.ipv4.ip_unprivileged_port_start=80" > /etc/sysctl.d/90-unprivileged-ports.conf'
sudo sysctl --system
```
This persists across reboots. Alternatively use higher ports (e.g. 8080/8443).