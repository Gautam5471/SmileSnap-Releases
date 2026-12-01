# SmileSnap Release Process

1. Update and verify the SmileSnap Android application (unit tests, Compose UI tests, lint, and connected device QA).
2. Increment `versionCode` and update `versionName` in the Android build configuration.
3. Build the R8-minified production APK signed with SmileSnap's permanent production signing certificate (`SHA-256: 54548b84b9eb243739f3e048e347bca6d1ab9eb61beb98988dcf65f584169896`).
4. Validate signature, pinned certificate fingerprint, 16 KB ELF/APK alignment, `versionCode`, and SHA-256 checksum via `publish_release.sh --dry-run`.
5. Publish the GitHub Release with `SmileSnap-v<version>-release.apk` and `SHA256SUMS.txt`.
6. Verify the public APK download URL and SHA-256 checksum before committing and pushing `update.json`.
7. Never publish an `update.json` pointing to an unverified or nonexistent release asset.
