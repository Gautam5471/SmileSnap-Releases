# SmileSnap Update Guide

SmileSnap includes a built-in, privacy-preserving in-app updater that checks for new releases hosted on this repository.

## How In-App Updates Work

1. **Checking for Updates:**
   - Open **SmileSnap → Settings → Software Update**.
   - Tap **Check for updates** (or enable periodic background checks).
   - SmileSnap fetches `update.json` over **HTTPS** from `https://raw.githubusercontent.com/Gautam5471/SmileSnap-Releases/main/update.json`.
   - Note: `update.json` itself is delivered over HTTPS (not separately signed with a detached signature); security is enforced by verifying both the downloaded APK's SHA-256 hash and its cryptographic Android signing certificate before installation.

2. **Integrity & Signing Verification:**
   - When an update with a higher `versionCode` is found, SmileSnap downloads the APK over HTTPS from `github.com/Gautam5471/SmileSnap-Releases`.
   - Before launching the installer, SmileSnap verifies:
     1. **SHA-256 Checksum:** The downloaded APK matches the exact `sha256` digest listed in `update.json`.
     2. **Pinned Signing Certificate:** The APK's Android signing certificate SHA-256 fingerprint matches SmileSnap's pinned production certificate (`54548b84b9eb243739f3e048e347bca6d1ab9eb61beb98988dcf65f584169896`).
     3. **Package Identity & Version:** The APK has `applicationId = com.smilesnap.app` and a strictly higher `versionCode`.

3. **User-Confirmed Installation:**
   - Android requires your explicit confirmation to install or update an APK.
   - If not already enabled, Android will prompt you to allow **"Install unknown apps"** for SmileSnap.
   - Tap **Update** on the system package installer prompt. Your settings and saved photos in `Pictures/SmileSnap/` are preserved.

## Disabling Automatic Update Checks

- Go to **Settings → Software Update** and toggle off automatic background update checks.
- All camera, smile detection, gallery, and photo enhancement features continue to work 100% offline.

## Manual Update

You can also download any newer `SmileSnap-v*-release.apk` directly from the [Releases](https://github.com/Gautam5471/SmileSnap-Releases/releases) page, verify its SHA-256 checksum against `SHA256SUMS.txt`, and open the APK on your device to update in place.
