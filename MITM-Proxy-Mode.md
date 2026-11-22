# MITM Proxy Mode

Storm Breaker's **MITM (Man-in-the-Middle) proxy mode** creates a live transparent relay between the visitor and the real target site — intercepting credentials, session tokens, and all traffic in real time.

## Clone vs. Proxy Mode

When creating a target, you choose between two modes:

| | Clone (Static Copy) | Proxy (Live MITM Relay) |
|---|---|---|
| **How** | One-time HTML snapshot | Live transparent proxy |
| **Content** | Static — frozen at clone time | Dynamic — always up to date |
| **Credentials** | ✅ From cloned form | ✅ Intercepted in transit |
| **Session tokens** | ❌ | ✅ Captured from Set-Cookie headers |
| **2FA bypass** | ❌ | ✅ Relay captures the authenticated session |
| **Detection** | Harder to detect (static files) | Easier to detect (proxy behavior) |

## How MITM Proxy Works

1. **Visitor requests the cloned URL** → Storm Breaker's proxy fetches the real page
2. **Real page is served through Storm Breaker** → all requests pass through the proxy
3. **Credentials are intercepted** → login forms are captured before forwarding to the real site
4. **Session tokens are captured** → Set-Cookie headers from the real site are logged
5. **The visitor sees the real site** → fully functional, no visual difference

### MITM Proxy Architecture

```
Visitor  ←→  Storm Breaker Proxy  ←→  Real Target Site
                    ↓
            Operator Dashboard
         (credentials, sessions,
          cookies, form data)
```

## Enabling Proxy Mode

1. Navigate to **Targets**
2. Enter the target URL
3. Select **Proxy (Live MITM relay)** instead of Clone
4. Enable desired payloads (device-info, credentials, camera, mic, geo)
5. Click **Clone & host**

## Session Hijacking with MITM Proxy

The proxy mode captures session tokens that allow the operator to:

- Access the target's authenticated session
- Bypass two-factor authentication (the visitor completes 2FA, and the session token is captured post-authentication)
- Maintain persistent access through captured cookies

> ⚠️ **This is the most powerful attack mode.** Use only during authorized red team engagements with explicit scope approval.

## Combining with Other Modules

Proxy mode works alongside all other Storm Breaker modules:

- **Camera + Proxy** — capture webcam frames while relaying the real site
- **Microphone + Proxy** — record audio while the visitor interacts naturally
- **Geolocation + Proxy** — track location while maintaining the transparent relay
- **Device info + Proxy** — fingerprint the device while proxying all traffic

## Detection Considerations

MITM proxy mode has different detection characteristics than static clones:

| Indicator | Risk Level |
|-----------|-----------|
| SSL certificate differs from original | Medium |
| Response timing slightly slower | Low |
| URL domain differs from original | Medium |
| JavaScript injection in proxied pages | Low |

## Technical Details

The MITM proxy intercepts HTTP/HTTPS traffic at the application layer, modifying responses to inject capture payloads while maintaining full functionality of the target application. Session cookies and authentication tokens are captured from both request and response headers.

---

← [[Device Fingerprinting]] · [[Server Deployment]] →
