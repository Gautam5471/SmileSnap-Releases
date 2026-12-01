# SmileSnap Privacy Policy

**Effective Date:** December 2, 2026  
**Application:** SmileSnap (`com.smilesnap.app`)  
**Distribution Repository:** `https://github.com/Gautam5471/SmileSnap-Releases`

## 1. Overview
SmileSnap is an offline-first smart camera application designed to capture natural-smile portraits locally on your Android device. **All camera preview, smile expression detection, photography, and image enhancement run 100% offline on your device.** Network access is used **solely** for optional software update checks and APK downloads from SmileSnap's official GitHub Releases repository.

## 2. Camera Access & On-Device Smile Detection
- SmileSnap requests Android `CAMERA` permission solely to display the live camera preview, evaluate smile expressions, and capture still photographs.
- SmileSnap uses Google ML Kit's bundled offline Face Detection model locally on your device.
- **Expression Classification Only (Not Facial Recognition):** SmileSnap does **not** perform identity recognition, does **not** create or store biometric identity templates, and does **not** upload camera frames, photographs, or face data.

## 3. Local Storage
- Captured photographs are saved locally in `Pictures/SmileSnap/` via Android `MediaStore`.
- App preferences (smile sensitivity, countdown, zoom, theme, update check preference) are stored locally via Jetpack DataStore.
- Gallery metadata (favorites, capture mode, history counts) is stored locally in an on-device Room SQLite database.

## 4. Software Update Network Access
- SmileSnap declares `INTERNET` and `ACCESS_NETWORK_STATE` permissions exclusively to check `update.json` and download signed APK updates over HTTPS from `raw.githubusercontent.com` and `github.com` (`Gautam5471/SmileSnap-Releases`).
- When your device connects to GitHub to check for or download an update, GitHub may observe standard HTTP connection metadata (such as your IP address and User-Agent). No personal identifiers, photos, or face data are sent by SmileSnap.
- Automatic update checks can be disabled anytime in **Settings → Software Update**.

## 5. Photo Sharing, Deletion & Uninstallation
- Photographs are shared **only** when you explicitly tap Share and choose a destination app.
- Deleting a photo in SmileSnap removes it from `MediaStore`. Uninstalling SmileSnap removes local app settings and metadata, while photos already saved in `Pictures/SmileSnap/` remain in your device gallery unless deleted by you.
