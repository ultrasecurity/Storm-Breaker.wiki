# Device Fingerprinting

Storm Breaker's **device fingerprinting** module collects detailed browser and hardware information from every visitor — providing reconnaissance data for social engineering assessments without requiring any browser permission prompts.

## How Device Fingerprinting Works

The device-info payload is **always active** (enabled by default) and collects information passively:

1. When a visitor opens a cloned page, JavaScript collects browser and device metadata
2. No permission prompt is shown — all data is available through standard browser APIs
3. Device fingerprints are relayed to the operator's dashboard
4. Each visitor's device profile appears as a card in the Devices panel

### No Permission Required

Unlike camera, microphone, and location modules, device fingerprinting requires **no user consent**. All collected data is freely available to any JavaScript running in the browser.

## Collected Information

| Data Point | Example | API Used |
|-----------|---------|----------|
| **Browser** | Chrome 156 | `navigator.userAgent` |
| **OS / Platform** | macOS | `navigator.platform` |
| **Screen Resolution** | 1920×1080, 24bit, 2× | `screen.width/height` |
| **Viewport** | 1024×768 | `window.innerWidth/Height` |
| **Timezone** | Europe/Prague (UTC+1) | `Intl.DateTimeFormat` |
| **Language** | en-US, en-IR, fa-IR | `navigator.languages` |
| **Hardware** | 8 cores, 8 GB RAM | `navigator.hardwareConcurrency` |
| **Connection** | 4g, 10 Mbps, 250ms RTT | `navigator.connection` |
| **DNT / Cookies** | DNT: on, Cookies: enabled | `navigator.doNotTrack` |

## Viewing Device Fingerprints

All device fingerprints appear in **Devices**:

- Cards grouped by target
- Full device profile per card
- Copy and delete actions
- Filter badges show total devices and unique sources

## Why Device Fingerprinting Matters

Device fingerprints are valuable for social engineering assessments:

- **Target profiling** — know which OS, browser, and device the target uses
- **Payload selection** — choose exploits or social engineering techniques suited to the target's browser
- **Language detection** — identify the target's preferred language for tailored pretexts
- **Network analysis** — connection type and RTT reveal network conditions
- **Timezone intelligence** — confirm the target's physical region

## Passive vs. Active Fingerprinting

Storm Breaker uses **passive fingerprinting** — it reads data that the browser already exposes. This differs from more aggressive techniques:

| Technique | Storm Breaker | Active Fingerprinting |
|-----------|:------------:|:--------------------:|
| User agent parsing | ✅ | ✅ |
| Screen/viewport | ✅ | ✅ |
| Timezone/language | ✅ | ✅ |
| Canvas fingerprint | ❌ | ✅ |
| WebGL fingerprint | ❌ | ✅ |
| Audio fingerprint | ❌ | ✅ |
| Font enumeration | ❌ | ✅ |

## Technical Details

Device information is collected using standard Web APIs that do not trigger browser permission prompts:

```javascript
{
  browser: navigator.userAgent,
  platform: navigator.platform,
  screen: `${screen.width}x${screen.height}`,
  cores: navigator.hardwareConcurrency,
  memory: navigator.deviceMemory,
  timezone: Intl.DateTimeFormat().resolvedOptions().timeZone,
  languages: navigator.languages
}
```

---

← [[Credential Harvesting]] · [[MITM Proxy Mode]] →
