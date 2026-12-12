# Troubleshooting

## Container won't start

**Symptom:** WebUI container exits immediately or keeps restarting.

**Check:**
- Ensure `SECRET_KEY` is set in `.env` (required, no default)
- Check container logs: `docker logs dms-webui`
- Verify the Docker network exists: `docker network ls | grep mailserver`

## Can't login

**Symptom:** Login page shows "Invalid credentials" or similar error.

**Check:**
- Verify `ADMIN_EMAIL` and `ADMIN_PASSWORD` in `.env` match what you're typing
- The admin account is created on first startup — if you changed the password in `.env` after first run, it won't update. Change it through the Settings page instead, or delete the database to reset:
  ```bash
  docker compose down
  docker volume rm docker-mailserver-webui_webui_data
  docker compose up -d
  ```

## Pages show errors or empty data

**Symptom:** Pages load but show errors or no data.

**Check:**
- `DMS_CONTAINER_NAME` must match your docker-mailserver container name exactly
- The DMS container must be running and on the same Docker network
- Test connectivity:
  ```bash
  docker exec dms-webui ping -c1 <your-dms-container-name>
  ```

## DKIM not working

**Symptom:** DKIM page shows no keys or can't generate.

**Check:**
- Verify `RSPAMD_DKIM_PATH` matches your DMS version:
  - v17: `/var/lib/rspamd/dkim` (default)
  - v16: `/var/lib/rspamd/dkim`
  - Older: May vary
- The Rspamd container must be accessible
- Check Rspamd container name: `RSPAMD_CONTAINER_NAME`

## Rspamd page empty

**Symptom:** Rspamd UI tabs show no data or errors.

**Check:**
- `RSPAMD_CONTAINER_NAME` must be correct
- `RSPAMD_CONTROLLER_URL` must be reachable from the WebUI container
- `RSPAMD_WEB_HOST` must be set for the web UI proxy
- If using DMS v17, all services are inside the mailserver container:
  ```env
  RSPAMD_CONTAINER_NAME=mailserver
  RSPAMD_CONTROLLER_URL=http://mailserver:11334/stat
  RSPAMD_WEB_HOST=mailserver:11334
  ```

## IMAPSync credentials error

**Symptom:** IMAPSync jobs fail with encryption/decryption errors.

**Check:**
- `ENCRYPTION_KEY` must be set and consistent. If you change it, existing encrypted credentials become unreadable
- Generate a key: `openssl rand -hex 32`
- If the key was lost, delete and recreate the sync jobs

## CSRF errors

**Symptom:** Actions fail with "CSRF token missing" or "CSRF validation failed".

**Check:**
- `CORS_ORIGINS` must exactly match the URL you use to access the WebUI (including protocol and port)
  ```env
  # Correct
  CORS_ORIGINS=https://mail.example.com
  
  # Wrong (trailing slash, wrong port, wrong protocol)
  CORS_ORIGINS=https://mail.example.com/
  CORS_ORIGINS=http://mail.example.com
  ```

## DMS v17 services not detected

**Symptom:** Rspamd, Redis/Valkey, or ClamAV not detected on DMS v17.

**Explanation:** DMS v17 runs these services internally (no separate containers). Set all container names to the same value:

```env
DMS_CONTAINER_NAME=mailserver
RSPAMD_CONTAINER_NAME=mailserver
REDIS_CONTAINER_NAME=mailserver
CLAMAV_CONTAINER_NAME=mailserver
RSPAMD_CONTROLLER_URL=http://mailserver:11334/stat
RSPAMD_WEB_HOST=mailserver:11334
```

## Observability page incomplete

**Symptom:** Some services show as "unknown" or supervisor list is empty.

**Check:**
- The WebUI uses `docker exec` to run commands inside the DMS container
- Verify Docker socket is mounted: `-v /var/run/docker.sock:/var/run/docker.sock`
- For supervisor processes, `supervisorctl` must be available inside the DMS container

## Database locked (SQLite)

**Symptom:** "database is locked" errors.

**Check:**
- SQLite supports one writer at a time. Under high load, consider switching to PostgreSQL:
  ```env
  DATABASE_URL=postgresql+psycopg://dmswebui:dmswebui@db:5432/dmswebui
  ```
  Then start with `docker compose --profile postgres up -d`

## Logs not showing

**Symptom:** Log viewer shows empty or "log file not found".

**Check:**
- Mail logs must be mounted into the WebUI container at `/var/log`
- Verify the volume mount in `docker-compose.yml`:
  ```yaml
  volumes:
    - ./logs:/var/log
  ```
- For the mailserver log, the DMS container must expose its logs

## Still stuck?

1. Check container logs: `docker logs dms-webui`
2. Try the FastAPI auto-docs (dev only): `http://localhost:8080/docs`
3. Open an issue on [GitHub](https://github.com/SurMod/docker-mailserver-webui/issues)
