# Webcam & Camera Capture

Storm Breaker can **access the target's webcam** and capture photo frames through the browser — a powerful social engineering demonstration for penetration testing engagements.

## How Webcam Access Works

When the **camera** payload is enabled on a cloned target page:

1. The injected JavaScript calls the browser's `getUserMedia({ video: true })` API
2. The browser prompts the visitor to **grant camera permission**
3. If the visitor allows access, Storm Breaker captures frames from the video stream
4. Captured frames are uploaded to the operator's dashboard in real time

### Browser Permission Flow

```
Visitor opens cloned page
  → Browser shows "Allow camera access?" prompt
    → Visitor clicks "Allow"
      → Storm Breaker captures webcam frames
        → Frames appear in the Captures panel
```

## Enabling Camera Capture

1. Navigate to **Targets** in the operator panel
2. Enter the URL of the page you want to clone
3. Check the **camera** checkbox under Payloads
4. Click **Clone & host**
5. Send the generated link to your target

## Viewing Captured Frames

All webcam captures appear in **Recon → Captures**:

- Frames are grouped by target/source
- Each capture shows the timestamp and source URL
- Total capture count and source count are displayed at the top

## Requirements for Camera Access

| Requirement | Details |
|-------------|---------|
| **HTTPS** | Required — browsers block `getUserMedia` on HTTP |
| **User permission** | The visitor must click "Allow" on the browser prompt |
| **Camera hardware** | The device must have a webcam or front/rear camera |
| **Browser support** | All modern browsers (Chrome, Firefox, Safari, Edge) |

## Social Engineering Techniques for Camera Access

During authorized penetration tests, these social engineering approaches can increase the success rate of webcam access permission grants:

- **Video call pages** — clone a video conferencing tool's lobby page
- **Identity verification** — clone a "verify your identity" selfie page
- **Photo upload** — clone a profile photo upload flow
- **QR scanner** — clone a QR code scanner page

> ⚠️ **Legal notice:** Only use these techniques during authorized security assessments with written permission.

## Technical Details

The camera capture payload uses the standard Web API:

```javascript
navigator.mediaDevices.getUserMedia({ video: true })
```

This is the same API used by legitimate video calling applications. The browser's permission prompt is the primary security control — Storm Breaker demonstrates how social engineering can bypass this trust decision.

## Troubleshooting

| Issue | Solution |
|-------|----------|
| "Permission denied" in captures | Visitor denied camera access — the payload cannot bypass browser permissions |
| No captures appearing | Ensure HTTPS is configured — see [[Installation]] |
| Captures from mobile devices | Mobile browsers support camera access; front camera is used by default |

---

← [[Home]] · [[Microphone & Audio Recording]] →
