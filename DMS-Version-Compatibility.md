# DMS Version Compatibility

DMS WebUI supports multiple versions of [docker-mailserver](https://github.com/docker-mailserver/docker-mailserver). The WebUI automatically detects the DMS version and adapts its behavior.

## Compatibility Matrix

| Feature | v17 | v16 | v15 | v14 |
|---------|-----|-----|-----|-----|
| Accounts (CRUD) | Full | Full | Full | Full |
| Aliases (CRUD) | Full | Full | Full | Full |
| Domains | Full | Full | Full | Full |
| DKIM (Rspamd) | Full | Full | - | - |
| DKIM (OpenDKIM) | - | - | Partial | Partial |
| DNS Wizard | Full | Full | Full | Full |
| Fail2Ban | Full | Full | Full | Full |
| Rspamd UI | Full | Full | - | - |
| Observability | Full | Full | Partial | Partial |
| Mail Queue | Full | Full | Full | Full |
| Logs | Full | Full | Full | Full |
| Backup | Full | Full | Full | Full |
| IMAPSync | Full | Full | Full | Full |
| Settings (DMS env) | Full | Full | Full | Full |
| 2FA/TOTP | Full | Full | Full | Full |

## Version Details

### v17 — Full Support

- **Internal services**: Rspamd, Valkey (replaces Redis), and ClamAV run inside the mailserver container
- **Valkey**: Automatically detected instead of Redis (`ENABLE_RSPAMD_VALKEY`)
- **New DKIM paths**: `/var/lib/rspamd/dkim` (auto-detected)
- **Supervisor**: Uses `supervisorctl` for service restarts
- **Configuration**: Set all container names (`RSPAMD_CONTAINER_NAME`, `REDIS_CONTAINER_NAME`, `CLAMAV_CONTAINER_NAME`) to the same value as `DMS_CONTAINER_NAME`

### v16 — Full Support

- **Redis**: External Redis container for Rspamd
- **Dovecot 2.4**: Updated Dovecot with new features
- **Debian 13 (Trixie)**: Updated base image
- **Rspamd**: Separate container with standard DKIM paths
- **Standard setup**: Separate containers for each service

### v15 — Partial Support

- Basic features (accounts, aliases, domains, queue, logs) work normally
- **OpenDKIM**: Not supported by the WebUI (only Rspamd DKIM)
- Rspamd features may not be available depending on configuration
- Observability features may have reduced functionality

### v14 — Partial Support

- Basic features (accounts, aliases, domains, queue, logs) work normally
- `supervisor-app.conf` was renamed in later versions — auto-detected
- Some supervisor commands may differ
- Rspamd integration limited

## Auto-Detection

The WebUI automatically detects the DMS version using this priority:

1. **`DMS_RELEASE` environment variable** — Read from inside the DMS container
2. **Docker image label** — Reads `org.opencontainers.image.version` from the container image
3. **Image tag** — Parses the version from the Docker image tag

Based on the detected version, the WebUI automatically:
- Selects the correct DKIM key path
- Chooses Redis or Valkey for Rspamd
- Uses the appropriate supervisor configuration
- Adjusts service restart commands
- Adapts feature availability in the UI
