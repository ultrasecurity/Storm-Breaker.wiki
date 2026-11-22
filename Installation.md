# Installation Guide

Complete setup instructions for Storm Breaker — the social engineering framework for authorized penetration testing.

## Requirements

- **PHP 7.4+** with extensions: `sqlite3`, `curl`, `json`, `session`, `mbstring`, `dom`, `xml`
- **Headless Chrome** (optional) — enables full SPA cloning for single-page applications
- macOS, Debian/Ubuntu, or RHEL/Fedora

## Local Setup (Testing)

The quickest way to get Storm Breaker running for local social engineering testing:

```bash
git clone https://github.com/ultrasecurity/Storm-Breaker.git
cd Storm-Breaker
bash deploy.sh --local    # installs PHP + required extensions
php run-local.php          # starts at http://localhost:2525
```

Default credentials: `admin` / `admin`

### Platform Support

| Platform | Package Manager | Root Required |
|----------|-----------------|---------------|
| macOS | Homebrew | No |
| Debian / Ubuntu | apt | Yes |
| RHEL / Fedora | dnf | Yes |

> **Note:** Local mode is for testing only. Camera access, microphone access, and geolocation tracking require HTTPS — use [[Server Deployment]] for live engagements.

## Server Deployment (Production)

For live social engineering assessments, deploy with HTTPS so all browser-based capture modules work:

```bash
sudo bash deploy.sh
```

The interactive wizard configures:
- Server IP address
- Admin credentials
- Free Let's Encrypt TLS certificate

### Non-Interactive Deployment

```bash
sudo bash deploy.sh \
  --ip 1.2.3.4 \
  --domain panel.example.com \
  --email you@example.com
```

### Deploy Script Flags

| Flag | Description |
|------|-------------|
| `--ip` | Server IP (auto-detected if omitted) |
| `--domain` | Domain for Let's Encrypt TLS |
| `--email` | Email for Let's Encrypt |
| `--php-port` | Internal PHP-FPM port (default: 9874) |
| `--user` | Service user (default: stormbreaker) |
| `--local` | Local-only mode, no nginx or TLS |
| `--uninstall` | Remove service and nginx config |

## Why HTTPS Is Required

Modern browsers restrict access to sensitive APIs behind a **secure context** (HTTPS):

- **Webcam / camera access** (`getUserMedia`) — requires HTTPS
- **Microphone access** (`getUserMedia`) — requires HTTPS
- **Geolocation** (`getCurrentPosition`) — requires HTTPS
- **Credential forms** — browsers warn on HTTP login pages

Without HTTPS, only device fingerprinting and basic credential harvesting work. See [[Server Deployment]] for the full HTTPS setup guide.

## Migrating from v2

If upgrading from Storm Breaker v2:

```bash
php storm-web/tools/migrate-to-sqlite.php
```

This imports `result.txt`, `meta.json`, captures, and audio files into the new SQLite storage. Safe to re-run.

---

← [[Home]] · [[Server Deployment]] →
