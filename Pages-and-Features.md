# Pages & Features

DMS WebUI provides **21 pages** covering all aspects of docker-mailserver administration.

> **Screenshots:** Add screenshots to the `images/` folder in this wiki repo and reference them as `![Page Name](images/page-name.png)`.

---

## Dashboard

The main overview page with:
- Summary cards showing total accounts, aliases, and domains
- Service health status (Postfix, Dovecot, Rspamd, ClamAV, Fail2Ban)
- Quick restart buttons for each service
- DMS version display

<!-- ![Dashboard](images/dashboard.png) -->

## Accounts

Full email account management:
- Create, edit, and delete email accounts
- Change passwords with strength indicator
- Set mailbox quota with visual color-coded progress bar
- Add notes/descriptions to accounts
- Filter accounts by domain using tabs
- Live search filter and column sorting
- Bulk operations

<!-- ![Accounts](images/accounts.png) -->

## Domains

Manage mail domains:
- **Managed domains** — explicitly added with descriptions
- **Auto-detected domains** — discovered from existing accounts
- Add and remove domains
- Domain descriptions and notes

<!-- ![Domains](images/domains.png) -->

## Aliases

Email alias management:
- Create and delete aliases (single recipient or catch-all)
- Add notes to aliases
- Filter by domain using tabs
- Support for regex aliases

<!-- ![Aliases](images/aliases.png) -->

## DKIM

DomainKeys Identified Mail management:
- Generate DKIM keys for domains (various key sizes)
- Display DNS TXT record for easy copy-paste
- View existing DKIM keys per domain
- Delete and regenerate keys
- Automatic detection of DKIM path based on DMS version

<!-- ![DKIM](images/dkim.png) -->

## DNS Wizard

Auto-generated DNS records for each domain:
- **MX** record
- **A** record (mail subdomain)
- **SPF** record
- **DMARC** record
- **DKIM** record (from generated keys)
- Copy-ready format for DNS providers

<!-- ![DNS Wizard](images/dns-wizard.png) -->

## Mail Profiles

Client configuration helper:
- IMAP and SMTP server settings display
- Thunderbird autoconfig XML URL
- Apple iOS/macOS `.mobileconfig` profile download
- Per-domain configuration

<!-- ![Mail Profiles](images/mail-profiles.png) -->

## Observability

System monitoring dashboard:
- Service status overview (running/stopped for each service)
- Mail queue summary (count, size)
- Active Dovecot sessions (`doveadm who`)
- Rspamd statistics (scanned, spam, ham, greylist)
- Supervisor process list with status

<!-- ![Observability](images/observability.png) -->

## Fail2Ban

Intrusion prevention management:
- View banned IPs per jail
- Ban and unban IP addresses manually
- Add IPs to ignore list
- Remove IPs from ignore list
- Unban all IPs at once
- Ban log viewer

<!-- ![Fail2Ban](images/fail2ban.png) -->

## Relay Hosts

Outbound relay configuration:
- Add and remove relay host entries
- Configure relay authentication
- Domain-specific relay rules

<!-- ![Relay Hosts](images/relay-hosts.png) -->

## Restrictions

Email flow restrictions:
- Configure send and receive restrictions per account
- Exclude addresses from restrictions

<!-- ![Restrictions](images/restrictions.png) -->

## Rspamd UI

Full Rspamd management with 4 tabs:
- **Overview** — Rspamd statistics, actions breakdown, scores
- **History** — Recent scan history with details
- **Train** — Train spam/ham classifier with message samples
- **Maps** — View and edit Rspamd maps (whitelists, blacklists, etc.)

All accessed via secure API proxy (never exposed directly).

<!-- ![Rspamd UI](images/rspamd-ui.png) -->

## Mail Stats

Aggregated email traffic statistics:
- Sent/received/bounced/rejected counts
- Statistics parsed from mail logs

<!-- ![Mail Stats](images/mail-stats.png) -->

## Mail Queue

Postfix mail queue management:
- View queued messages with details (sender, recipient, size, reason)
- Flush the entire queue
- Delete individual messages
- Hold and release messages
- Delete all queued messages

<!-- ![Mail Queue](images/mail-queue.png) -->

## IMAPSync

IMAP migration tool:
- Create sync jobs with source/destination credentials
- Encrypted credential storage (AES)
- Run sync jobs on demand
- View sync logs and status
- Edit and delete jobs
- Scheduler for automated syncs

<!-- ![IMAPSync](images/imapsync.png) -->

## Backup

Configuration backup and restore:
- Download DMS configuration as archive
- Restore from backup file
- Covers accounts, aliases, DKIM keys, and settings

<!-- ![Backup](images/backup.png) -->

## Logs

Advanced log viewer with 7 log sources:
- **Mailserver** — Postfix/Dovecot logs
- **Fail2Ban** — Ban/unban events
- **Rspamd** — Spam filter logs
- **ClamAV** — Antivirus scan logs
- **Freshclam** — Virus database updates
- **IMAPSync** — Sync job logs
- **WebUI** — Application logs

Features:
- Color-coded log levels: error (red), warning (yellow), info (blue), debug (grey)
- Auto-refresh intervals (5s, 10s, 30s, 60s)
- Download logs as `.txt` file
- Copy to clipboard
- Word wrap toggle
- Fullscreen mode (Escape to exit)
- Server-side search with keyword filtering
- Live client-side filter
- Configurable number of lines

<!-- ![Logs](images/logs.png) -->

## Settings

Application configuration with 3 tabs:
- **Application** — Runtime settings (container names, paths, URLs)
- **Email** — Dovecot Master Users management (add/remove)
- **Password** — Change admin password, 2FA/TOTP setup and management

<!-- ![Settings](images/settings.png) -->

## Login

Secure authentication:
- JWT-based auth with HttpOnly cookies
- Rate limiting on login attempts
- TOTP two-factor authentication support
- Language selector on login page
- CSRF token protection

<!-- ![Login](images/login.png) -->

## DNS Blacklist

Domain reputation checking:
- Check domains against DNS blacklists (DNSBLs)
- Multiple blacklist providers
- Quick status overview

<!-- ![DNS Blacklist](images/dns-blacklist.png) -->

## Auto-Reply

Vacation and auto-reply management:
- Configure auto-reply messages per account
- Set start/end dates
- Custom reply subject and body

<!-- ![Auto-Reply](images/auto-reply.png) -->

## Rate Limiting

Email rate limiting configuration:
- Configure sending rate limits per account
- Prevent abuse and spam from compromised accounts

<!-- ![Rate Limiting](images/rate-limiting.png) -->
