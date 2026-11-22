# Credential Harvesting

Storm Breaker's **credential harvesting** module captures usernames, passwords, and form submissions from cloned phishing pages — the core social engineering capability for penetration testing engagements.

## How Credential Harvesting Works

The credentials payload is **always active** on every cloned target page:

1. Storm Breaker clones the target page and injects a form interception script
2. When a visitor fills in login fields and submits, the data is captured
3. Captured credentials are relayed to the operator's dashboard in real time
4. The visitor is transparently redirected to the original site

### Capture Flow

```
Visitor opens cloned login page
  → Enters username and password
    → Clicks "Sign in" / "Log in"
      → Credentials captured by Storm Breaker
        → Visitor redirected to real site (seamless experience)
          → Credentials appear in the operator panel
```

## Captured Data

Each credential capture includes:

| Field | Description |
|-------|-------------|
| **Username** | The entered username, email, or ID |
| **Password** | The entered password (shown masked, with reveal toggle) |
| **Source** | Which form fields were captured |
| **Search** | Search queries or other text inputs |
| **Control-Track-Progress** | Form submission tracking data |
| **User Email** | If an email field is present |
| **Target ID** | Which cloned page captured the data |
| **Timestamp** | When the capture occurred |

## Viewing Captured Credentials

All captured logins appear in **Harvest → Credentials**:

- Credential cards grouped by target
- Password visibility toggle (masked by default)
- Copy and delete actions per card
- Filter badges show total captures and unique sources

## Credential Harvesting vs. MITM Proxy

Storm Breaker offers two approaches to capturing credentials:

| Feature | Clone (Static Copy) | Proxy (Live MITM Relay) |
|---------|-------------------|----------------------|
| **How it works** | One-time page clone | Live transparent relay |
| **Credentials** | ✅ Captured from cloned form | ✅ Intercepted in transit |
| **Session tokens** | ❌ Not available | ✅ Captured from responses |
| **Dynamic content** | ❌ Static snapshot | ✅ Live, real-time |
| **Detection risk** | Lower (static files) | Higher (proxy signatures) |

See [[MITM Proxy Mode]] for details on the live relay approach.

## Social Engineering Techniques for Credential Harvesting

During authorized penetration tests, these social engineering approaches maximize credential capture:

- **Login page clones** — clone the target organization's SSO, email, or VPN login
- **Password reset pages** — clone a "reset your password" flow
- **Account verification** — clone a "verify your account" page
- **Service notifications** — combine with email/SMS pretexts directing to the cloned page
- **Wi-Fi captive portals** — present a login page on a rogue access point

> ⚠️ **Legal notice:** Only use during authorized security assessments with written permission.

## Best Practices for Testing

1. **Clone high-value targets** — SSO portals, VPN login pages, and email login pages yield the most impactful test results
2. **Use realistic slugs** — the generated URL slug should look plausible
3. **Monitor in real time** — the dashboard shows captures as they happen
4. **Document findings** — use the copy/export features for your penetration test report

---

← [[Geolocation Tracking]] · [[Device Fingerprinting]] →
