# SmileSnap Security Policy

**Application:** SmileSnap (`com.smilesnap.app`)  
**Distribution Repository:** `https://github.com/Gautam5471/SmileSnap-Releases`

## 1. Release Verification & Signing Identity

Every official SmileSnap release APK is signed with SmileSnap's permanent production signing key using Android APK Signature Scheme v2.

- **Expected Application ID:** `com.smilesnap.app`
- **Pinned Signing Certificate SHA-256 Fingerprint:**
  ```text
  54548b84b9eb243739f3e048e347bca6d1ab9eb61beb98988dcf65f584169896
  ```
- **Pinned Signing Certificate SHA-1 Fingerprint:**
  ```text
  2741bc2f413761b64ef22d7c425b6f9c8da30799
  ```

You can verify any downloaded APK locally using Android `apksigner` and `shasum`:

```bash
shasum -a 256 SmileSnap-v1.0.1-release.apk
apksigner verify --print-certs SmileSnap-v1.0.1-release.apk
```

## 2. In-App Update Security Model

- **HTTPS-Only Network Policy:** The production build enforces `cleartextTrafficPermitted="false"` in its `network_security_config.xml`. Cleartext HTTP traffic is blocked.
- **Metadata Transport:** `update.json` is fetched over HTTPS from `raw.githubusercontent.com/Gautam5471/SmileSnap-Releases/main/update.json`. (`update.json` does not use a separate detached cryptographic signature; instead, the APK binary itself is verified.)
- **Pre-Install Verification:** Before invoking the Android PackageInstaller, SmileSnap verifies:
  1. Exact **SHA-256** digest match against `update.json`.
  2. Exact **signing certificate SHA-256** match against the pinned production certificate hardcoded in the app.
  3. Exact **`com.smilesnap.app`** package name and strictly increasing **`versionCode`**.
- **No Silent Installation:** Android always requires explicit user confirmation through the system package installer UI.

## 3. Offline & Data Isolation

- Camera frames, Google ML Kit face/smile analysis, and natural photo enhancement execute 100% locally on the device.
- No analytics SDKs, advertising SDKs, crash reporters, or cloud storage endpoints are included.
- Saved photos are stored in standard Android `Pictures/SmileSnap/` via `MediaStore`.

## 4. Reporting a Security Issue

If you discover a security or integrity issue in a published SmileSnap release, please open an issue in this repository with `[Security]` in the title or provide non-sensitive reproduction details so it can be investigated promptly.
