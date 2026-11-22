# Microphone & Audio Recording

Storm Breaker can **access the target's microphone** and record audio clips remotely — demonstrating how social engineering attacks can capture ambient audio through a web browser.

## How Microphone Access Works

When the **microphone** payload is enabled on a cloned target page:

1. The injected JavaScript calls the browser's `getUserMedia({ audio: true })` API
2. The browser prompts the visitor to **grant microphone permission**
3. If the visitor allows access, Storm Breaker records audio from the microphone
4. Audio clips are uploaded to the operator's dashboard

### Browser Permission Flow

```
Visitor opens cloned page
  → Browser shows "Allow microphone access?" prompt
    → Visitor clicks "Allow"
      → Storm Breaker records audio clips
        → Clips appear in the Audio panel
```

## Enabling Microphone Recording

1. Navigate to **Targets** in the operator panel
2. Enter the URL of the page you want to clone
3. Check the **microphone** checkbox under Payloads
4. Click **Clone & host**
5. Send the generated link to your target

## Viewing Audio Recordings

All audio recordings appear in **Recon → Audio**:

- Clips are grouped by target/source
- Each recording shows duration and timestamp
- Playback controls are built into the panel
- Total clip count and combined duration are shown at the top

## Requirements for Microphone Access

| Requirement | Details |
|-------------|---------|
| **HTTPS** | Required — browsers block `getUserMedia` on HTTP |
| **User permission** | The visitor must click "Allow" on the browser prompt |
| **Microphone hardware** | The device must have a microphone |
| **Browser support** | All modern browsers (Chrome, Firefox, Safari, Edge) |

## Social Engineering Techniques for Microphone Access

During authorized penetration tests, these social engineering approaches can help demonstrate microphone access risks:

- **Voice message pages** — clone a voice memo or voice message interface
- **Audio verification** — clone a "speak your name for verification" page
- **Podcast/recording tools** — clone an online recording tool's interface
- **Customer support** — clone a "click to talk" support page

> ⚠️ **Legal notice:** Only use these techniques during authorized security assessments with written permission.

## Technical Details

The microphone recording payload uses the standard Web API:

```javascript
navigator.mediaDevices.getUserMedia({ audio: true })
```

Audio is captured using the `MediaRecorder` API, compressed, and uploaded to the Storm Breaker server. This is the same API used by legitimate voice recording web applications.

## Troubleshooting

| Issue | Solution |
|-------|----------|
| "Permission denied" in audio | Visitor denied microphone access |
| No audio clips appearing | Ensure HTTPS is configured — see [[Installation]] |
| Poor audio quality | Quality depends on the target's microphone hardware |
| Recording cuts off | Clips are segmented to manage upload size |

---

← [[Webcam & Camera Capture]] · [[Geolocation Tracking]] →
