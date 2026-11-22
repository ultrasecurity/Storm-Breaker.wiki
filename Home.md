# Storm Breaker — Social Engineering Framework

**Storm Breaker** is an open-source social engineering toolkit for authorized penetration testing and red-team engagements. It clones any target web page, injects browser-based capture payloads, and streams the results to a real-time operator dashboard.

## What Can Storm Breaker Do?

| Module | Description |
|--------|-------------|
| 🎯 **[[Credential Harvesting]]** | Capture usernames, passwords, and form submissions from cloned phishing pages |
| 📷 **[[Webcam & Camera Capture]]** | Access the target's webcam and capture photo frames through the browser |
| 🎙️ **[[Microphone & Audio Recording]]** | Access the target's microphone and record audio clips remotely |
| 📍 **[[Geolocation Tracking]]** | Track the target's precise GPS location via the browser Geolocation API |
| 🖥️ **[[Device Fingerprinting]]** | Collect browser fingerprints, screen resolution, OS, hardware, timezone, and language |
| 🔀 **[[MITM Proxy Mode]]** | Transparent relay (live MITM proxy) with session hijacking and credential interception |
| 🔤 **[[Homograph Domain Generator]]** | IDN homograph and typosquatting domain generator with RDAP availability checking |

## Getting Started

```bash
git clone https://github.com/ultrasecurity/Storm-Breaker.git
cd Storm-Breaker
bash deploy.sh --local
php run-local.php    # → http://localhost:2525 (admin / admin)
```

👉 **[[Installation]]** — full setup guide for local and server deployment

## Documentation

- [[Installation]] — local setup, server deployment, HTTPS with Let's Encrypt
- [[Webcam & Camera Capture]] — how the camera access payload works
- [[Microphone & Audio Recording]] — how the microphone access payload works
- [[Geolocation Tracking]] — how location tracking works
- [[Credential Harvesting]] — capturing login credentials from phishing pages
- [[Device Fingerprinting]] — browser and device information collection
- [[MITM Proxy Mode]] — live transparent proxy with session extraction
- [[Server Deployment]] — production HTTPS setup with nginx and systemd
- [[Homograph Domain Generator]] — IDN homograph and lookalike domain generator
- [[FAQ]] — common questions and troubleshooting

## How It Works

1. **Clone a target page** — enter any URL, Storm Breaker fetches and hosts a pixel-perfect copy
2. **Select capture payloads** — choose which social engineering modules to inject (camera, mic, geo, credentials, device-info)
3. **Send the link** — share the generated URL with the target during your engagement
4. **Monitor in real time** — watch captured data stream into the operator dashboard

## Use Cases for Security Professionals

- **Red team engagements** — demonstrate real-world social engineering attack vectors
- **Phishing awareness training** — show employees how credential harvesting works
- **Penetration testing** — test whether targets grant webcam access, microphone access, or location permissions
- **Security research** — study browser permission models and fingerprinting techniques

## Legal Notice

Storm Breaker is intended **exclusively for authorized security testing and educational purposes**. Unauthorized use against individuals or systems without explicit written consent is illegal. Always obtain proper authorization before conducting any social engineering assessment.

---

⭐ [Star on GitHub](https://github.com/ultrasecurity/Storm-Breaker) · 📝 [Report an Issue](https://github.com/ultrasecurity/Storm-Breaker/issues)