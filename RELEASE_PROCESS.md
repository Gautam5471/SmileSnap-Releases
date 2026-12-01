# SmileSnap Release Process

1. Update and test the SmileSnap Android source repository (`./gradlew testDebugUnitTest lintDebug lintRelease`).
2. Increment `versionCode` and update `versionName` in `app/build.gradle.kts`.
3. Build the signed production APK (`./gradlew assembleRelease`) using `~/.android-keystores/smilesnap-release.jks`.
4. Run `./scripts/publish_release.sh --dry-run` to validate signature, certificate fingerprint (`54548b84...`), `versionCode`, alignment, and SHA-256.
5. Run `./scripts/publish_release.sh` and confirm publication to create the GitHub Release, upload the APK + `SHA256SUMS.txt`, verify the download URL, and update `update.json`.
6. Never publish an `update.json` pointing to a nonexistent or unverified release asset.
