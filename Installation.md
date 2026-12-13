# Installation

## Prerequisites

- **Docker** and **Docker Compose** (v2+)
- A running **[docker-mailserver](https://github.com/docker-mailserver/docker-mailserver)** instance (v16 or v17 recommended)
- The DMS container must be on a shared Docker network with the WebUI

## Quick Start

Add the WebUI service to your existing docker-mailserver `docker-compose.yml`:

```yaml
services:
  mailserver:
    image: ghcr.io/docker-mailserver/docker-mailserver:latest
    container_name: mailserver
    # ... your existing mailserver config ...
    volumes:
      - mail-state:/var/mail-state
      - mail-config:/tmp/docker-mailserver

  webui:
    image: harlekesp/docker-mailserver-webui:latest
    container_name: mail-webui
    restart: unless-stopped
    ports:
      - "80:80"
    volumes:
      - mail-state:/var/mail-state
      - mail-config:/tmp/docker-mailserver
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - webui-data:/app/data
    environment:
      - DMS_CONTAINER_NAME=mailserver
      - SECRET_KEY=change-me-use-openssl-rand-hex-32
      - ADMIN_EMAIL=admin@yourdomain.com
      - ADMIN_PASSWORD=YourSecurePassword123!
    depends_on:
      - mailserver

volumes:
  mail-state:
  mail-config:
  webui-data:
```

```bash
docker compose up -d
```

Open `http://your-server` in your browser and log in.

> **Important:** Generate a strong `SECRET_KEY` with `openssl rand -hex 32` and set a secure `ADMIN_PASSWORD` before deploying.

### Alternative registry

The image is also available from GitHub Container Registry:

```yaml
image: ghcr.io/surmod/docker-mailserver-webui:latest
```

## Environment Variables

All configuration is done via environment variables directly in `docker-compose.yml`. No `.env` file needed.

### Required

| Variable | Default | Description |
|----------|---------|-------------|
| `DMS_CONTAINER_NAME` | `mail-server` | Name of your docker-mailserver container |
| `SECRET_KEY` | (random) | JWT signing key. **Set a fixed value in production** |
| `ADMIN_EMAIL` | `admin@example.com` | Admin login email |
| `ADMIN_PASSWORD` | `ChangeMe123!` | Admin login password. **Change immediately!** |

### Optional

| Variable | Default | Description |
|----------|---------|-------------|
| `DATABASE_URL` | `sqlite:///./data/webui.db` | Database connection string |
| `ENCRYPTION_KEY` | — | Key for encrypting stored credentials (IMAPSync) |
| `RSPAMD_CONTAINER_NAME` | `mail-rspamd` | Rspamd container name |
| `REDIS_CONTAINER_NAME` | `mail-redis` | Redis/Valkey container name |
| `CLAMAV_CONTAINER_NAME` | `mail-clamav` | ClamAV container name |
| `RSPAMD_CONTROLLER_URL` | `http://mail-rspamd:11334/stat` | Rspamd stats endpoint |
| `RSPAMD_CONTROLLER_PASSWORD` | — | Rspamd controller password (if set) |
| `RSPAMD_WEB_HOST` | `mail-rspamd:11334` | Rspamd web UI host |
| `RSPAMD_DKIM_PATH` | `/var/lib/rspamd/dkim` | DKIM keys path inside Rspamd |
| `IMAPSYNC_CONTAINER_NAME` | `mail-imapsync` | IMAPSync container name |
| `COOKIE_SECURE` | `false` | Set `true` when using HTTPS |
| `LOG_LEVEL` | `INFO` | Logging verbosity |

> All settings can also be changed at runtime via **Settings > Application Settings** in the web panel.

## DMS v17 Configuration

docker-mailserver v17 runs Rspamd, Valkey, and ClamAV as internal services inside the same container. Point all container names to your DMS container:

```yaml
environment:
  - DMS_CONTAINER_NAME=mailserver
  - RSPAMD_CONTAINER_NAME=mailserver
  - REDIS_CONTAINER_NAME=mailserver
  - CLAMAV_CONTAINER_NAME=mailserver
  - RSPAMD_CONTROLLER_URL=http://mailserver:11334/stat
  - RSPAMD_WEB_HOST=mailserver:11334
```

## Optional: PostgreSQL

For larger deployments, you can use PostgreSQL instead of SQLite:

```yaml
services:
  webui:
    environment:
      - DATABASE_URL=postgresql+psycopg://dmswebui:dmswebui@db:5432/dmswebui

  db:
    image: postgres:17-alpine
    restart: unless-stopped
    volumes:
      - pgdata:/var/lib/postgresql/data
    environment:
      - POSTGRES_USER=dmswebui
      - POSTGRES_PASSWORD=dmswebui
      - POSTGRES_DB=dmswebui

volumes:
  pgdata:
```

## Docker Secrets

DMS WebUI supports [Docker secrets](https://docs.docker.com/engine/swarm/secrets/) for sensitive environment variables. Any file placed in `/run/secrets/` is automatically read and exported as an uppercase environment variable on container startup.

```yaml
services:
  webui:
    image: harlekesp/docker-mailserver-webui:latest
    secrets:
      - secret_key
      - admin_password
    environment:
      - DMS_CONTAINER_NAME=mailserver
      - ADMIN_EMAIL=admin@yourdomain.com

secrets:
  secret_key:
    file: ./secrets/secret_key.txt
  admin_password:
    file: ./secrets/admin_password.txt
```

The file `./secrets/secret_key.txt` contains the raw secret value (no newline). The container reads `/run/secrets/secret_key` and exports it as `SECRET_KEY`.

Supported secrets (filename → env var):

| Secret file | Environment variable |
|-------------|---------------------|
| `secret_key` | `SECRET_KEY` |
| `admin_password` | `ADMIN_PASSWORD` |
| `encryption_key` | `ENCRYPTION_KEY` |
| `database_url` | `DATABASE_URL` |
| `rspamd_controller_password` | `RSPAMD_CONTROLLER_PASSWORD` |

## Volume Mounts

| Mount | Purpose |
|-------|---------|
| `webui-data:/app/data` | SQLite database and persistent data |
| `/var/run/docker.sock` | Execute commands in DMS container (read-only) |
| `mail-state:/var/mail-state` | Shared with DMS for state access |
| `mail-config:/tmp/docker-mailserver` | Shared with DMS for configuration |

## Updating

```bash
docker compose pull webui
docker compose up -d webui
```

## Building from source

For development or custom builds:

```bash
git clone https://github.com/SurMod/docker-mailserver-webui.git
cd docker-mailserver-webui
docker compose build
docker compose up -d
```
