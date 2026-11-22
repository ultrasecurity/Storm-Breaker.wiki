# FAQ — Frequently Asked Questions

Common questions and troubleshooting for Storm Breaker.

## General

### What is Storm Breaker?

Storm Breaker is an open-source **social engineering framework** for authorized penetration testing. It clones target web pages, injects browser-based capture payloads (webcam, microphone, geolocation, credentials, device fingerprinting), and streams captured data to a real-time operator dashboard.

### Is Storm Breaker legal to use?

Storm Breaker is a **security testing tool**. Using it is legal only when you have **explicit written authorization** from the target or system owner. Unauthorized use is illegal in most jurisdictions. Always obtain proper authorization before conducting any social engineering assessment.

### What makes Storm Breaker different from other phishing tools?

Storm Breaker combines multiple social engineering attack vectors in one framework:
- **Page cloning** with automatic payload injection
- **Webcam and camera access** through browser APIs
- **Microphone and audio recording** through browser APIs
- **GPS geolocation tracking** through browser APIs
- **Browser and device fingerprinting**
- **MITM proxy mode** for session hijacking
- Real-time operator dashboard

## Setup & Installation

### Why don't camera/mic/geo features work locally?

Modern browsers require **HTTPS** (a secure context) to access the camera, microphone, and geolocation APIs. Local HTTP mode only supports credential harvesting and device fingerprinting. See [[Server Deployment]] for the HTTPS setup guide.

### Which PHP version do I need?

PHP 7.4 or newer with these extensions: `sqlite3`, `curl`, `json`, `session`, `mbstring`, `dom`, `xml`.

### Do I need Headless Chrome?

It's optional. Headless Chrome enables cloning of **single-page applications** (SPAs built with React, Vue, Angular, etc.) that require JavaScript to render. Without it, only server-rendered pages can be cloned.

### Can I run Storm Breaker on shared hosting?

No. Storm Breaker requires root access for server deployment (nginx, systemd, Let's Encrypt) or local PHP execution. Use a VPS or dedicated server.

## Features

### How does webcam capture work?

Storm Breaker injects JavaScript that calls `getUserMedia({ video: true })` — the same API used by video calling apps. The browser prompts the visitor for permission. If granted, frames are captured and uploaded. See [[Webcam & Camera Capture]].

### How does microphone recording work?

Similar to webcam capture, it calls `getUserMedia({ audio: true })`. The browser prompts for microphone permission. If granted, audio clips are recorded and uploaded. See [[Microphone & Audio Recording]].

### How accurate is geolocation tracking?

Accuracy depends on the device:
- **Mobile with GPS**: within a few meters
- **Wi-Fi enabled devices**: tens of meters
- **Desktop (IP-based)**: city/neighborhood level

See [[Geolocation Tracking]] for details.

### What's the difference between Clone and Proxy mode?

**Clone** creates a static snapshot of the page. **Proxy** creates a live relay that forwards traffic to the real site, enabling session hijacking and 2FA bypass. See [[MITM Proxy Mode]].

### Can I bypass browser permission prompts?

No. Browser permission prompts for camera, microphone, and location cannot be bypassed by JavaScript. The effectiveness depends on **social engineering** — making the visitor believe they should click "Allow." This is precisely what Storm Breaker demonstrates in security assessments.

## Troubleshooting

### "Permission denied" for camera/mic/geo

The visitor denied the browser permission prompt. Storm Breaker cannot override browser-level security controls. The capture will show "Permission denied."

### Cloned page looks broken

Some sites use Content Security Policy (CSP) or complex JavaScript frameworks that resist cloning. Try:
1. Install Headless Chrome for SPA support
2. Use **Proxy mode** instead — it serves the real site through the relay
3. Try a different target page

### Dashboard shows no data

1. Verify someone has visited the cloned/proxied page
2. Check that the target is listed under **Active Targets**
3. For camera/mic/geo: ensure HTTPS is configured
4. Check PHP error logs: `tail -f /var/log/stormbreaker/error.log`

### Let's Encrypt certificate fails

1. Ensure your domain's A record points to the server IP
2. Ensure ports 80 and 443 are open
3. Ensure no other web server is running on port 80
4. Try again: `sudo certbot renew --force-renewal`

---

← [[Server Deployment]] · [[Home]]
