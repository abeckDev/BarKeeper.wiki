# 🚗 Commute Home — BarKeeper Feed Resource

Displays your **live driving time home** directly in the macOS menu bar, powered by Apple Maps (MapKit + CoreLocation) — no third-party dependencies required.

---

## Prerequisites

- macOS 12 (Monterey) or later
- Xcode Command Line Tools

```bash
xcode-select --install
```

---

## Setup

### 0. Get the Swift Code from the MainRepos doc section

[commute-home-feed.swift](https://github.com/abeckDev/BarKeeper/blob/main/docs/commute-home-feed.swift)

### 1. Set Your Home Address

Add the following to your `~/.zprofile`, then restart your shell:

```bash
export HOME_ADDRESS="Your Street 1, City, Country"
```

If BarKeeper is running as a GUI app, also register the variable with `launchctl` (re-run after each reboot):

```bash
launchctl setenv HOME_ADDRESS "Your Street 1, City, Country"
```

---

### 2. Create the App Bundle

macOS requires an `.app` bundle identity to grant location permissions to CLI scripts.

```bash
mkdir -p CommuteHome.app/Contents/MacOS
```

Create `CommuteHome.app/Contents/Info.plist` with the following content:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>CFBundleIdentifier</key>
    <string>com.barkeeper.commute-home</string>
    <key>CFBundleName</key>
    <string>CommuteHome</string>
    <key>CFBundleExecutable</key>
    <string>commute-home</string>
    <key>LSUIElement</key>
    <true/>
    <key>NSLocationUsageDescription</key>
    <string>Calculates driving time to home.</string>
    <key>NSLocationWhenInUseUsageDescription</key>
    <string>Calculates driving time to home.</string>
    <key>NSLocationAlwaysAndWhenInUseUsageDescription</key>
    <string>Calculates driving time to home.</string>
</dict>
</plist>
```

---

### 3. Compile the Binary

```bash
swiftc commute-home.swift -o CommuteHome.app/Contents/MacOS/commute-home
```

---

### 4. Grant Location Permission

Launch the app once so macOS can prompt you for location access:

```bash
open CommuteHome.app
```

Click **Allow** when macOS asks _"CommuteHome wants to use your location"_.

After this, CommuteHome will appear under:
> **System Settings → Privacy & Security → Location Services**

---

### 5. Register with BarKeeper

Use the following launcher command as the script for your BarKeeper Feed Resource:

```bash
OUT=$(mktemp) && open --stdout "$OUT" --wait-apps CommuteHome.app && cat "$OUT"; rm "$OUT"
```

> **Why `open` and not the binary directly?**  
> Launching via `open` ensures macOS uses the `.app` bundle's identity for location access. Running the binary directly inherits the calling app's identity (e.g. Terminal), which may not have location permission.

---

## Rebuilding After Edits

Whenever you modify `commute-home.swift`, recompile the binary:

```bash
swiftc commute-home.swift -o CommuteHome.app/Contents/MacOS/commute-home
```

---

## Output Format

The resource emits a BarKeeper-compatible JSON feed. Example output:

```json
{
  "schemaVersion": 1,
  "title": "Drive Home",
  "checkedAt": "2026-05-14T08:30:00Z",
  "items": [
    {
      "name": "🟢 22 min  (▼ 5 min faster than last check)",
      "subtitle": "via Apple Maps · to: Your Street 1, City, Country",
      "detail": "Was 27 min last time — traffic is better right now.",
      "isNew": false
    }
  ],
  "newCount": 0
}
```

### Status Indicators

| Icon | Meaning |
|------|---------|
| 🚗 | First measurement — no previous data to compare |
| 🟢 | Faster than last check |
| 🟡 | Same duration as last check |
| 🔴 | Slower than last check — more traffic |

---

## Caching

The last measured duration is persisted to:

```
~/.cache/barkeeper/commute_home_last_duration_minutes.txt
```

This allows the trend indicator (▲/▼/=) to be shown across separate BarKeeper refresh cycles.

---

## Troubleshooting

| Error | Solution |
|-------|----------|
| `HOME_ADDRESS environment variable is not set` | Add `export HOME_ADDRESS="..."` to `~/.zprofile` and run `launchctl setenv HOME_ADDRESS "..."` |
| `Location access denied` | Go to **System Settings → Privacy & Security → Location Services** and enable **CommuteHome** |
| `Could not geocode HOME_ADDRESS` | Double-check your address format — use a full address recognisable by Apple Maps |
| `Could not calculate route` | Ensure you have an active internet connection |