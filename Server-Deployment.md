# Server Deployment

Production deployment guide for Storm Breaker with HTTPS — required for webcam access, microphone access, and geolocation tracking to work in modern browsers.

## Why HTTPS Is Mandatory

Browsers enforce a **secure context** policy for sensitive APIs. Without HTTPS:

| Feature | HTTP | HTTPS |
|---------|:----:|:-----:|
| Credential harvesting | ✅ (with warning) | ✅ |
| Device fingerprinting | ✅ | ✅ |
| Webcam / camera access | ❌ Blocked | ✅ |
| Microphone access | ❌ Blocked | ✅ |
| Geolocation tracking | ❌ Blocked | ✅ |
| MITM proxy mode | ✅ | ✅ |

## Quick Server Setup

```bash
sudo bash deploy.sh
```

The interactive wizard walks through:
1. Server IP address (auto-detected)
2. Admin username and password
3. Domain name for Let's Encrypt TLS
4. Email address for Let's Encrypt

## Non-Interactive Deployment

```bash
sudo bash deploy.sh \
  --ip 1.2.3.4 \
  --domain panel.example.com \
  --email you@example.com
```

## What the Deploy Script Sets Up

| Component | Configuration |
|-----------|--------------|
| **nginx** | Reverse proxy with TLS termination |
| **PHP-FPM** | Application server on internal port |
| **Let's Encrypt** | Auto-renewed TLS certificate |
| **systemd** | Service management with security hardening |
| **SQLite** | Data storage in `data/store.sqlite` |

## systemd Security Hardening

The deployed service runs with restricted permissions:

- `NoNewPrivileges=true`
- `PrivateTmp=true`
- `ProtectSystem=full`
- `UMask=0077`

## Domain Configuration

Before running the deploy script, configure your domain:

1. Register a domain or use a subdomain
2. Create an **A record** pointing to your server's IP
3. Wait for DNS propagation (usually 5–30 minutes)
4. Run `deploy.sh` with `--domain your.domain.com`

## Firewall Rules

Open these ports on your server:

```bash
# Required
ufw allow 80/tcp    # HTTP (Let's Encrypt + redirect)
ufw allow 443/tcp   # HTTPS (main traffic)

# Optional
ufw allow 22/tcp    # SSH management
```

## Post-Deployment Checklist

- [ ] Change default admin credentials
- [ ] Verify HTTPS works (`https://your.domain.com`)
- [ ] Test camera capture on a mobile device
- [ ] Test microphone recording
- [ ] Test geolocation tracking
- [ ] Verify credential harvesting with a test form
- [ ] Check the dashboard loads correctly

## Uninstalling

```bash
sudo bash deploy.sh --uninstall
```

This removes the systemd service and nginx configuration. Data files are preserved.

---

← [[MITM Proxy Mode]] · [[FAQ]] →
