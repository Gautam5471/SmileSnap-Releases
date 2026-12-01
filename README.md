<div align="center">

<img src="assets/smilesnap-logo.png" alt="SmileSnap Logo" width="128" height="128" />

# SmileSnap

### *SmileSnap — Capture Smiles, Not Just Photos.*

An **offline-first Android smart camera** built with Jetpack Compose, CameraX, and on-device Google ML Kit that automatically detects natural smiles and captures crisp, naturally enhanced portraits—without ever sending your photos or face data off your device.

[![Latest Release](https://img.shields.io/github/v/release/Gautam5471/SmileSnap-Releases?color=8B5CF6&label=Latest%20Release&style=for-the-badge)](https://github.com/Gautam5471/SmileSnap-Releases/releases/tag/v1.0.1)
[![Android](https://img.shields.io/badge/Android-8.0%2B%20(API%2026%2B)-34D399?style=for-the-badge&logo=android&logoColor=white)](https://github.com/Gautam5471/SmileSnap-Releases/releases/latest)
[![APK Size](https://img.shields.io/badge/APK%20Size-39%20MB-6D28D9?style=for-the-badge)](https://github.com/Gautam5471/SmileSnap-Releases/releases/download/v1.0.1/SmileSnap-v1.0.1-release.apk)
[![Downloads](https://img.shields.io/github/downloads/Gautam5471/SmileSnap-Releases/total?color=A78BFA&label=Downloads&style=for-the-badge)](https://github.com/Gautam5471/SmileSnap-Releases/releases)

**[Download SmileSnap v1.0.1 APK](https://github.com/Gautam5471/SmileSnap-Releases/releases/download/v1.0.1/SmileSnap-v1.0.1-release.apk)** · **[Official v1.0.1 Release Page](https://github.com/Gautam5471/SmileSnap-Releases/releases/tag/v1.0.1)** · **[Installation Guide](INSTALLATION_GUIDE.md)** · **[Privacy Policy](PRIVACY_POLICY.md)**

</div>

---

## Overview

SmileSnap is designed for natural, effortless portrait photography on Android. Instead of rushing for a shutter button or forcing awkward poses, SmileSnap watches for genuine smiles locally on your phone using Google ML Kit and captures high-resolution photos automatically—or lets you take full manual control whenever you want.

- **Package ID:** `com.smilesnap.app`
- **Current Version:** `1.0.1` (`versionCode: 2`)
- **Minimum Android Version:** Android 8.0 Oreo (API 26)
- **APK File Size:** `40,516,819` bytes (~39 MB)
- **APK SHA-256:** `46ec396afa3b2fda1cce45c802ae252b123e3f9d66962d64de06ac7f6ecd1758`

---

## Key Features

- **Automatic Natural Smile Capture:** Real-time on-device ML Kit smile detection with adjustable sensitivity, countdown feedback, and anti-duplicate capture cooldown.
- **Manual Camera Mode:** Instant toggle between **Auto Smile** and **Manual** shutter control.
- **High-Resolution Photography & Natural Enhancement:** Captures at native sensor resolution with balanced `NaturalPhotoEnhancer` processing, proper EXIF orientation, and bounded background queuing.
- **Portrait & Dual-Landscape Adaptive UI:** Clean dark-violet interface that adapts smoothly to portrait and both left/right landscape orientations with safe-area inset handling.
- **Front & Rear Cameras + Zoom:** Seamless camera switching, quick zoom presets (`1x`, `1.5x`, `2x`), burst capture, and group smile mode.
- **Built-in Gallery & Direct MediaStore Saving:** Photos save directly to `Pictures/SmileSnap/` and remain accessible in both SmileSnap's Gallery and your system gallery app.
- **100% Offline Photography:** Camera preview, smile detection, photo enhancement, and gallery storage require zero internet connectivity.
- **Secure In-App Updates:** Optional update checks via **Settings → Software Update** with SHA-256 integrity and pinned signing-certificate verification.

---

## Screenshots

<div align="center">
  <p><em>Production screenshots captured on Android (SmileSnap v1.0.1)</em></p>
</div>

| Home | Auto Smile Camera | Manual Mode | Landscape Camera |
| :---: | :---: | :---: | :---: |
| ![Home](assets/screenshots/01-home.png) | ![Auto Smile](assets/screenshots/02-auto-smile-camera.png) | ![Manual](assets/screenshots/03-manual-camera.png) | ![Landscape](assets/screenshots/04-landscape-camera.png) |

| Gallery | Settings | Software Update | Up-to-Date Check |
| :---: | :---: | :---: | :---: |
| ![Gallery](assets/screenshots/05-gallery.png) | ![Settings](assets/screenshots/06-settings.png) | ![Software Update](assets/screenshots/07-software-update.png) | ![Up to Date](assets/screenshots/08-up-to-date.png) |

---

## Installation

1. Download **[SmileSnap-v1.0.1-release.apk](https://github.com/Gautam5471/SmileSnap-Releases/releases/download/v1.0.1/SmileSnap-v1.0.1-release.apk)** from the [v1.0.1 Release](https://github.com/Gautam5471/SmileSnap-Releases/releases/tag/v1.0.1).
2. *(Optional)* Verify the SHA-256 checksum against [`SHA256SUMS.txt`](https://github.com/Gautam5471/SmileSnap-Releases/releases/download/v1.0.1/SHA256SUMS.txt):
   ```bash
   shasum -a 256 SmileSnap-v1.0.1-release.apk
   # Expected: 46ec396afa3b2fda1cce45c802ae252b123e3f9d66962d64de06ac7f6ecd1758
   ```
3. Tap the downloaded APK on your Android device.
4. When prompted, allow **"Install unknown apps"** for your browser or file manager, then tap **Install**.
5. Launch **SmileSnap** and grant **Camera** permission when asked.

For full step-by-step instructions, see [INSTALLATION_GUIDE.md](INSTALLATION_GUIDE.md).

---

## In-App Updates

SmileSnap can check for newer releases directly from **Settings → Software Update**:

- **HTTPS Update Metadata:** Checks `update.json` over HTTPS (`https://raw.githubusercontent.com/Gautam5471/SmileSnap-Releases/main/update.json`). Note: `update.json` is served over HTTPS (not separately cryptographically signed); security is enforced on the APK binary itself.
- **SHA-256 Integrity Verification:** Every downloaded APK is verified against the expected `sha256` checksum before installation.
- **Pinned Certificate Verification:** SmileSnap verifies that the downloaded APK is signed by SmileSnap's pinned production certificate (`54548b84b9eb243739f3e048e347bca6d1ab9eb61beb98988dcf65f584169896`) and matches `com.smilesnap.app` with a higher `versionCode`.
- **User-Confirmed Installation:** Android always requires your explicit tap to install or update an APK.

See [UPDATE_GUIDE.md](UPDATE_GUIDE.md) for details.

---

## Privacy & Security

- **100% Offline Camera & ML:** Camera preview, Google ML Kit smile expression classification, and `NaturalPhotoEnhancer` run entirely on-device. No photos, camera frames, or face data are ever uploaded.
- **No Facial Recognition:** SmileSnap classifies smile expressions only; it does not identify people or store biometric templates.
- **HTTPS-Only Network Policy:** Production builds enforce `cleartextTrafficPermitted="false"`. Network access is used solely for optional update checks and APK downloads from this repository.

Read the full [PRIVACY_POLICY.md](PRIVACY_POLICY.md) and [SECURITY.md](SECURITY.md).

---

## Supported Android Versions

- **Minimum:** Android 8.0 Oreo (API 26)
- **Target:** Android 17 (API 37)
- **Page Alignment:** 16 KB ELF/APK aligned

---

## Troubleshooting & FAQ

- **Cannot install / "App not installed":** Ensure you are not trying to downgrade a newer version, and that **"Install unknown apps"** is enabled for your browser/file manager or SmileSnap.
- **Camera permission denied:** Open Android **Settings → Apps → SmileSnap → Permissions → Camera** and allow camera access.
- **More answers:** Read [FAQ.md](FAQ.md).

---

## Bug Reports & Feedback

Found a bug or have a suggestion? Please open an issue using our templates on the **[Issues](https://github.com/Gautam5471/SmileSnap-Releases/issues)** tab.

---

## Documentation Index

- [Changelog](CHANGELOG.md)
- [Installation Guide](INSTALLATION_GUIDE.md)
- [Update Guide](UPDATE_GUIDE.md)
- [Privacy Policy](PRIVACY_POLICY.md)
- [Security Policy](SECURITY.md)
- [FAQ](FAQ.md)
- [Release Process](RELEASE_PROCESS.md)

---

<div align="center">
  Built and maintained by <strong>Gautam Kumar</strong> · Official Distribution Repository for SmileSnap
</div>
