# Installation

## Prerequisites

- **Docker** and **Docker Compose** (v2+)
- A running **[docker-mailserver](https://github.com/docker-mailserver/docker-mailserver)** instance (v16 or v17 recommended)
- The DMS container must be on a shared Docker network with the WebUI

## Quick Start

### 1. Clone the repository

```bash
git clone https://github.com/SurMod/docker-mailserver-webui.git
cd docker-mailserver-webui
```

### 2. Configure environment

```bash
cp .env.example .env
```

Edit `.env` with your settings:

| Variable | Default | Description |
|----------|---------|-------------|
| `DATABASE_URL` | `sqlite:///./data/webui.db` | Database connection string |
| `SECRET_KEY` | — | **Required.** Random secret for JWT signing. Generate with `openssl rand -hex 32` |
| `ENCRYPTION_KEY` | — | Key for encrypting stored credentials (IMAPSync) |
| `DMS_CONTAINER_NAME` | `mail-server` | Name of your docker-mailserver container |
| `CORS_ORIGINS` | `http://localhost:8080` | Allowed origins (your WebUI URL) |
| `ADMIN_EMAIL` | `admin@example.com` | Admin login email |
| `ADMIN_PASSWORD` | `ChangeMe123!` | Admin login password. **Change immediately!** |
| `RSPAMD_CONTAINER_NAME` | `mail-rspamd` | Rspamd container name |
| `REDIS_CONTAINER_NAME` | `mail-redis` | Redis/Valkey container name |
| `CLAMAV_CONTAINER_NAME` | `mail-clamav` | ClamAV container name |
| `RSPAMD_CONTROLLER_URL` | `http://mail-rspamd:11334/stat` | Rspamd stats endpoint |
| `RSPAMD_CONTROLLER_PASSWORD` | — | Rspamd controller password (if set) |
| `RSPAMD_WEB_HOST` | `mail-rspamd:11334` | Rspamd web UI host |
| `RSPAMD_DKIM_PATH` | `/var/lib/rspamd/dkim` | DKIM keys path inside Rspamd |
| `STACK_BASE_PATH` | `/srv/apps/mailserver` | Base path for DMS stack on host |
| `MAILSERVER_ENV_PATH` | `/config/mailserver.env` | Path to mailserver.env inside WebUI container |
| `IMAPSYNC_CONTAINER_NAME` | `mail-imapsync` | IMAPSync container name |
| `COOKIE_SECURE` | `false` | Set `true` when using HTTPS |

### 3. Start the WebUI

```bash
docker compose up -d
```

### 4. Access the panel

Open `http://localhost:8080` in your browser and log in with your `ADMIN_EMAIL` and `ADMIN_PASSWORD`.

## DMS v17 Configuration

docker-mailserver v17 runs Rspamd, Valkey, and ClamAV as internal services inside the same container. Set all container names to your DMS container name:

```env
DMS_CONTAINER_NAME=mailserver
RSPAMD_CONTAINER_NAME=mailserver
REDIS_CONTAINER_NAME=mailserver
CLAMAV_CONTAINER_NAME=mailserver
RSPAMD_CONTROLLER_URL=http://mailserver:11334/stat
RSPAMD_WEB_HOST=mailserver:11334
```

## Optional: PostgreSQL

For larger deployments, you can use PostgreSQL instead of SQLite:

```bash
# In .env:
DATABASE_URL=postgresql+psycopg://dmswebui:dmswebui@db:5432/dmswebui

# Start with the postgres profile:
docker compose --profile postgres up -d
```

## Docker Network

The WebUI needs to be on the same Docker network as your DMS stack. The default network name is `mailserver-network`. Override with:

```env
DMS_NETWORK=your-network-name
```

## Volume Mounts

The `docker-compose.yml` mounts:

| Mount | Purpose |
|-------|---------|
| `webui_data:/app/data` | SQLite database and persistent data |
| `/var/run/docker.sock` | Execute commands in DMS container |
| `./logs:/var/log` | Log files for the log viewer |
| `mailserver.env:/config/mailserver.env` | DMS environment file for settings editor |

## Updating

```bash
docker compose pull webui
docker compose up -d webui
```
