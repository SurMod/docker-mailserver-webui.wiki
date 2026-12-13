# DMS WebUI — Docker Mailserver Admin Panel

**DMS WebUI** is a modern, full-featured admin panel for [docker-mailserver](https://github.com/docker-mailserver/docker-mailserver). It provides a clean web interface to manage every aspect of your mail server — accounts, aliases, DKIM, Fail2Ban, Rspamd, logs, backups, and more.

- **23 pages** covering all DMS administration needs
- **14 languages** with auto-detection
- **Multi-arch** — amd64 + arm64 (Raspberry Pi, Apple Silicon, AWS Graviton)
- **DMS v16 + v17** fully supported (v14/v15 partial)
- **Secure by design** — JWT auth, 2FA/TOTP, CSRF protection, rate limiting
- **MIT License**

## Quick Links

| Page | Description |
|------|-------------|
| [Installation](Installation) | Get up and running in minutes |
| [Pages & Features](Pages-and-Features) | All 23 pages documented |
| [API Reference](API-Reference) | Complete REST API documentation |
| [Production Deployment](Production-Deployment) | Security hardening & reverse proxy setup |
| [Troubleshooting](Troubleshooting) | Common issues and solutions |
| [DMS Version Compatibility](DMS-Version-Compatibility) | v14 through v17 support details |
| [Languages](Languages) | 14 supported languages & how to add more |

## Architecture

```
┌──────────────┐     ┌──────────────┐     ┌──────────────────┐
│   Browser    │────▶│  Frontend    │────▶│   Backend API    │
│              │     │  React + TS  │     │   FastAPI + Py   │
└──────────────┘     └──────────────┘     └────────┬─────────┘
                                                   │
                                          docker exec
                                                   │
                                          ┌────────▼─────────┐
                                          │ docker-mailserver │
                                          │  (+ Rspamd, etc) │
                                          └──────────────────┘
```

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Frontend | React 18 + TypeScript + Vite (Node 24) |
| Backend | Python + FastAPI + SQLAlchemy |
| Database | SQLite (default) or PostgreSQL |
| Auth | JWT + HttpOnly cookies + TOTP 2FA |
| Container | Docker multi-stage build · amd64 + arm64 |
| i18n | 14 languages with type-safe translations |

## Credits

Based on the original work by [TimUx](https://github.com/TimUx04/docker-mailserver-webui).
