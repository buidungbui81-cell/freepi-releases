# Free Pi — Official Releases

Official public binary distribution repository for **Free Pi**.

**Update Center Website**: https://freepi-updates.pages.dev/

> **Note**: This repository stores release documentation, checksum manifests, and GitHub Release binary assets only. Application source code and secrets are never committed here.

## Supported Platforms & Current Availability

| Platform | Formats | Status |
|---|---|---|
| **Windows x64** | `.exe` (installer), `.sha256` | Verified local builds (`2.8.5` – `2.9.3`); staged as Draft Releases pending public approval |
| **Linux x64** | `.AppImage`, `.deb`, `.rpm` | Source, OS/DE detection & 20 presets ready; packaging awaits Ubuntu/CI runner |
| **Android 10+ (API 29+)** | `.apk` (direct), `.aab` (Google Play only) | Native Kotlin/Compose source ready (`minSdk 29`, `targetSdk 35`); unsigned/debug builds only until signed keystore is supplied |
| **iOS 15–27 / iPadOS** | `.ipa` (signed only) | SwiftUI source ready (`Legacy` iOS 15–18 + `Native Liquid Glass` iOS 26+); requires macOS + Xcode + Apple Developer Program |

## Release Channels
- **Stable** — recommended builds for everyday use.
- **Beta / Alpha (Prerelease)** — testing builds marked explicitly as prereleases on GitHub; never silently promoted over Stable.

## Verify SHA-256 on Windows (PowerShell)
```powershell
Get-FileHash ".\FreePi - 2.9.3 - x64-setup.exe" -Algorithm SHA256
```
Compare the printed 64-character hex digest against the published `SHA256SUMS.txt` file attached to that exact release.

## Report Download Issues
Visit https://freepi-updates.pages.dev/feedback or open an issue on this repository.
