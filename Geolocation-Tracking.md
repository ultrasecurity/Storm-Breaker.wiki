# Geolocation Tracking

Storm Breaker can **track a target's precise GPS location** through the browser — demonstrating how social engineering can be used to obtain real-time location data during authorized penetration tests.

## How Geolocation Tracking Works

When the **geolocation** payload is enabled on a cloned target page:

1. The injected JavaScript calls the browser's `Geolocation API`
2. The browser prompts the visitor to **share their location**
3. If the visitor allows access, Storm Breaker captures GPS coordinates
4. Location pings are sent to the operator's dashboard with accuracy, altitude, and speed data

### Browser Permission Flow

```
Visitor opens cloned page
  → Browser shows "wants to know your location" prompt
    → Visitor clicks "Allow"
      → Storm Breaker captures GPS coordinates
        → Location pings appear in Geo Data panel
```

## Enabling Geolocation Tracking

1. Navigate to **Targets** in the operator panel
2. Enter the URL of the page you want to clone
3. Check the **geolocation** checkbox under Payloads
4. Click **Clone & host**
5. Send the generated link to your target

## Viewing Location Data

All location pings appear in **Recon → Geo Data**:

- Each ping shows latitude, longitude, accuracy, altitude, and speed
- Timestamps in UTC
- **Open in Maps** button links directly to the coordinates
- **Copy** button for quick coordinate export
- **Export GPX** button exports all pings in GPS Exchange Format

## Captured Data Fields

| Field | Description |
|-------|-------------|
| **Latitude / Longitude** | GPS coordinates |
| **Accuracy** | Location accuracy in meters |
| **Altitude** | Height above sea level (if available) |
| **Speed** | Movement speed (if available) |
| **Timestamp** | Capture time in UTC |
| **Target ID** | Which cloned page the visitor accessed |

## Requirements for Location Tracking

| Requirement | Details |
|-------------|---------|
| **HTTPS** | Required — browsers block Geolocation on HTTP |
| **User permission** | The visitor must click "Allow" on the location prompt |
| **Location services** | The device must have GPS or network-based location enabled |
| **Browser support** | All modern browsers support the Geolocation API |

## Social Engineering Techniques for Location Access

During authorized penetration tests, these social engineering approaches can demonstrate geolocation tracking risks:

- **Delivery tracking** — clone a "track your package" page
- **Weather apps** — clone a "weather for your location" page
- **Store locator** — clone a "find nearest store" page
- **Maps/navigation** — clone a directions or map search page
- **Check-in pages** — clone a venue check-in flow

> ⚠️ **Legal notice:** Location tracking is particularly sensitive. Only use during authorized assessments with explicit written permission.

## Accuracy Notes

Location accuracy depends on the device:

- **Desktop computers**: typically accurate to city/neighborhood level (IP-based)
- **Mobile devices with GPS**: accurate to within a few meters
- **Wi-Fi enabled devices**: accurate to tens of meters

If the target denies location permission, the ping shows "Permission denied" with no coordinates.

## Technical Details

The geolocation payload uses the standard Web API:

```javascript
navigator.geolocation.getCurrentPosition(callback, errorCallback, {
    enableHighAccuracy: true
});
```

This is the same API used by map applications and ride-hailing services.

---

← [[Microphone & Audio Recording]] · [[Credential Harvesting]] →
