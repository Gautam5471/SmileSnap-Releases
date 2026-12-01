# SmileSnap — Installation Guide

## 1. Existing Debug Installation (`com.smilesnap.app.debug`)
- Installed on `RMX5003` for development testing.
- Preserves existing user data and `Pictures/SmileSnap/` photos when updated with `adb install -r`.

## 2. Isolated Release-Equivalent QA Variant (`com.smilesnap.app.qa`)
- Built with R8 minification, resource shrinking, and `isDebuggable = false` (`SmileSnap QA`), signed with the local debug key under `.qa` applicationIdSuffix.
- Installs cleanly **alongside** `com.smilesnap.app.debug` without overwriting or clearing existing data:
  ```bash
  adb install -r app/build/outputs/apk/releaseQa/app-releaseQa.apk
  ```

## 3. Production Release (`com.smilesnap.app`)
- Signed with the production upload key (configured via gitignored `keystore.properties`).
- **Signature Compatibility Note**: A production-signed APK (`com.smilesnap.app`) cannot install over a debug-signed APK if they share the same application ID (currently debug uses `com.smilesnap.app.debug`, so it installs side-by-side without overwriting debug data).
- For Google Play distribution, upload the **signed** `app-release.aab` so Google Play App Signing delivers device-optimized APKs.
