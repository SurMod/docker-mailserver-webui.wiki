# Production Deployment

## Security Checklist

Before exposing the WebUI:

- [ ] Generate a strong `SECRET_KEY`: `openssl rand -hex 32`
- [ ] Generate a strong `ENCRYPTION_KEY`: `openssl rand -hex 32`
- [ ] Change `ADMIN_PASSWORD` from the default
- [ ] Set `COOKIE_SECURE=true` (requires HTTPS)
- [ ] Set `CORS_ORIGINS` to your exact public URL
- [ ] Configure a reverse proxy with TLS
- [ ] Review Docker socket access

## Generate Secrets

```bash
# SECRET_KEY for JWT signing
openssl rand -hex 32

# ENCRYPTION_KEY for IMAPSync credential encryption
openssl rand -hex 32
```

## Reverse Proxy with TLS

The WebUI listens on port 80 internally. Use a reverse proxy to terminate TLS.

### Nginx

```nginx
server {
    listen 443 ssl http2;
    server_name mail.example.com;

    ssl_certificate     /etc/letsencrypt/live/mail.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/mail.example.com/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Caddy

```
mail.example.com {
    reverse_proxy localhost:8080
}
```

### Traefik (Docker labels)

```yaml
services:
  webui:
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.dms-webui.rule=Host(`mail.example.com`)"
      - "traefik.http.routers.dms-webui.tls.certresolver=letsencrypt"
      - "traefik.http.services.dms-webui.loadbalancer.server.port=80"
```

## Docker Socket Security

The WebUI mounts `/var/run/docker.sock` to execute commands in the DMS container via `docker exec`. This is a privileged operation.

**To reduce risk**, use a Docker socket proxy like [tecnativa/docker-socket-proxy](https://github.com/Tecnativa/docker-socket-proxy):

```yaml
services:
  docker-proxy:
    image: tecnativa/docker-socket-proxy
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
    environment:
      CONTAINERS: 1
      EXEC: 1
    networks: [dms-net]
```

Then mount the proxy socket in the WebUI instead of the real Docker socket.

## Backup Strategy

### SQLite Database

The SQLite database lives in the `webui_data` Docker volume:

```bash
# Find the volume path
docker volume inspect docker-mailserver-webui_webui_data

# Backup
docker run --rm -v docker-mailserver-webui_webui_data:/data -v $(pwd):/backup alpine \
  cp /data/webui.db /backup/webui-backup-$(date +%Y%m%d).db
```

### DMS Configuration

Use the built-in Backup page to download DMS configuration archives (accounts, aliases, DKIM keys).

## Environment Configuration

```env
# Production .env
SECRET_KEY=<your-64-char-hex-secret>
ENCRYPTION_KEY=<your-64-char-hex-secret>
ADMIN_EMAIL=admin@yourdomain.com
ADMIN_PASSWORD=<strong-password>
CORS_ORIGINS=https://mail.yourdomain.com
COOKIE_SECURE=true
DMS_CONTAINER_NAME=mailserver
```

## Log Mounting

Mount your mail logs to enable the log viewer:

```yaml
volumes:
  - /var/log/mail:/var/log  # Adjust path to your mail logs
```

## Security Warning

> **Never expose monitoring APIs to the public internet.**
>
> Rspamd, Prometheus, and other monitoring endpoints must only be accessible through internal networks or VPN. The WebUI proxies Rspamd safely through its authenticated API, but the underlying services should never be reachable from outside your infrastructure.

## Health Check

The backend exposes a health endpoint:

```bash
curl http://localhost:8080/api/auth/me
# Returns 401 if running but not authenticated
# Returns connection error if not running
```

## Updating in Production

```bash
cd /path/to/docker-mailserver-webui
docker compose pull webui
docker compose up -d webui
```

The SQLite database is preserved across updates via the `webui_data` volume.
