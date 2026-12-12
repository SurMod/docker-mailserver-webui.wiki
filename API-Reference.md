# API Reference

All endpoints are prefixed with `/api`. Authentication is required for all endpoints except login. Mutation endpoints (POST, PUT, DELETE) require a valid `X-CSRF-Token` header.

## Authentication

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/auth/login` | Login with email and password |
| `POST` | `/api/auth/logout` | Logout (clears JWT cookie) |
| `GET` | `/api/auth/me` | Get current authenticated user |
| `PUT` | `/api/auth/password` | Change admin password |
| `POST` | `/api/auth/totp/setup` | Initialize TOTP 2FA setup |
| `POST` | `/api/auth/totp/verify` | Verify and activate TOTP |
| `POST` | `/api/auth/totp/disable` | Disable TOTP 2FA |

## Accounts (DMS)

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/dms/accounts` | List all email accounts |
| `POST` | `/api/dms/accounts` | Create a new account |
| `DELETE` | `/api/dms/accounts` | Delete an account |
| `PUT` | `/api/dms/accounts/password` | Change account password |
| `PUT` | `/api/dms/accounts/quota` | Set account quota |
| `PUT` | `/api/dms/accounts/notes` | Update account notes |

## Aliases (DMS)

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/dms/aliases` | List all aliases |
| `POST` | `/api/dms/aliases` | Create a new alias |
| `DELETE` | `/api/dms/aliases` | Delete an alias |
| `PUT` | `/api/dms/aliases/notes` | Update alias notes |

## Domains (DMS)

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/dms/domains` | List all domains |
| `POST` | `/api/dms/domains` | Add a managed domain |
| `DELETE` | `/api/dms/domains` | Remove a domain |

## DKIM

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/dkim` | List DKIM keys |
| `GET` | `/api/dkim/{domain}` | Get DKIM key for domain |
| `POST` | `/api/dkim/scan` | Scan for existing DKIM keys |
| `POST` | `/api/dkim/generate` | Generate DKIM key for domain |
| `DELETE` | `/api/dkim/{domain}` | Delete DKIM key |

## IMAPSync

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/imapsync` | List all sync jobs |
| `POST` | `/api/imapsync` | Create a sync job |
| `PUT` | `/api/imapsync/{job_id}` | Update a sync job |
| `DELETE` | `/api/imapsync/{job_id}` | Delete a sync job |
| `POST` | `/api/imapsync/{job_id}/run` | Run a sync job |

## Monitoring

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/dashboard` | Dashboard summary data |
| `GET` | `/api/observability` | Service status overview |
| `GET` | `/api/logs/{log_type}` | Fetch logs (mailserver, fail2ban, rspamd, clamav, freshclam, imapsync, webui) |
| `GET` | `/api/mailq` | Postfix mail queue summary |
| `GET` | `/api/supervisorctl` | Supervisor process list |
| `GET` | `/api/doveadm/who` | Active Dovecot sessions |
| `GET` | `/api/version` | DMS version info |

**Log query parameters:**
- `lines` (int) — Number of lines to return (default: 100)
- `search` (string) — Server-side keyword search

## Integrations

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/integrations/status` | Service status check |
| `POST` | `/api/integrations/{service_name}/restart` | Restart a service (postfix, dovecot, rspamd, clamav, fail2ban) |

## Fail2Ban

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/fail2ban/status` | Fail2Ban status and banned IPs |
| `GET` | `/api/fail2ban/log` | Fail2Ban log |
| `POST` | `/api/fail2ban/{jail}/ban` | Ban an IP |
| `POST` | `/api/fail2ban/{jail}/unban/{ip}` | Unban an IP |
| `POST` | `/api/fail2ban/{jail}/ignore` | Add IP to ignore list |
| `POST` | `/api/fail2ban/{jail}/consider` | Remove IP from ignore list |
| `POST` | `/api/fail2ban/unban-all` | Unban all IPs |

## Mail Queue

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/queue/status` | Queue status and messages |
| `POST` | `/api/queue/flush` | Flush the mail queue |
| `POST` | `/api/queue/{queue_id}/delete` | Delete a queued message |
| `POST` | `/api/queue/{queue_id}/hold` | Hold a queued message |
| `POST` | `/api/queue/{queue_id}/release` | Release a held message |
| `POST` | `/api/queue/delete-all` | Delete all queued messages |

## Mail Stats

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/mail-stats` | Aggregated mail traffic statistics |

## Backup

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/backup/download` | Download configuration backup |
| `POST` | `/api/backup/restore` | Restore from backup file |

## Settings

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/settings/` | Get application settings |
| `PUT` | `/api/settings/` | Update application settings |
| `GET` | `/api/settings/dms-env` | Read mailserver.env variables |
| `PUT` | `/api/settings/dms-env` | Update mailserver.env variables |

## DNS Wizard

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/dns-wizard/{domain}` | Get DNS records for domain |

## Mail Profile

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/mail-profile/{domain}` | Get mail client settings |
| `GET` | `/api/mail-profile/{domain}/autoconfig.xml` | Thunderbird autoconfig |
| `GET` | `/api/mail-profile/{domain}/ios.mobileconfig` | Apple profile download |

## Relay Hosts

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/relay` | List relay configurations |
| `POST` | `/api/relay` | Add relay host |
| `POST` | `/api/relay/auth` | Set relay authentication |
| `DELETE` | `/api/relay` | Remove relay host |
| `POST` | `/api/relay/exclude` | Exclude domain from relay |

## Rspamd

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/rspamd/stat` | Rspamd statistics |
| `GET` | `/api/rspamd/actions` | Action statistics |
| `GET` | `/api/rspamd/history` | Scan history |
| `POST` | `/api/rspamd/learn/spam` | Train as spam |
| `POST` | `/api/rspamd/learn/ham` | Train as ham |
| `GET` | `/api/rspamd/errors` | Rspamd errors |
| `GET` | `/api/rspamd/maps` | List Rspamd maps |
| `GET` | `/api/rspamd/maps/{map_id}` | Read a map |
| `PUT` | `/api/rspamd/maps/{map_id}` | Update a map |

## Email Restrictions

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/email-restrict` | List restrictions |
| `POST` | `/api/email-restrict` | Add restriction |
| `DELETE` | `/api/email-restrict` | Remove restriction |

## Security Notes

- All endpoints require a valid JWT token (sent as HttpOnly cookie)
- Mutation endpoints (POST, PUT, DELETE) require `X-CSRF-Token` header
- Login is rate-limited to prevent brute force attacks
- Rspamd API is proxied through the backend — **never expose Rspamd directly to the public internet**
- FastAPI auto-generates OpenAPI docs at `/docs` (disabled in production)
