# SmileSnap Frequently Asked Questions (FAQ)

### Does SmileSnap require an internet connection to take photos?
**No.** Camera preview, Google ML Kit smile detection, natural photo enhancement, gallery viewing, and MediaStore saving all work **100% offline**. Internet access is only used when checking for or downloading app updates.

### Does SmileSnap upload my photos or face data?
**No.** SmileSnap processes all camera frames and smile expressions locally on your device. It performs expression classification only (not facial recognition), creates no biometric templates, and never uploads images or face data.

### Why is SmileSnap not on the Google Play Store?
SmileSnap is currently distributed directly as a signed standalone APK via GitHub Releases for simplicity and direct user control. In-app updates notify you whenever a new signed release is published here.

### Which Android versions are supported?
Android **8.0 (Oreo, API 26)** and higher.

### Why does Android ask for "Install unknown apps" permission?
Because SmileSnap is installed outside Google Play, Android's built-in security model requires you to explicitly grant permission to install or update APKs from your browser, file manager, or SmileSnap's in-app updater.

### Will updating SmileSnap erase my photos or settings?
**No.** Because every official release is signed with the same permanent production certificate (`54548b84...`), updates install in place, preserving your settings, gallery metadata, and photos in `Pictures/SmileSnap/`.

### Why can't I install an older version over a newer version?
Android enforces version monotonicity for security: you cannot downgrade a higher `versionCode` to a lower `versionCode` without uninstalling first.

### Where are my captured photos saved?
Captured photos are saved directly to your device's public `Pictures/SmileSnap/` folder via Android `MediaStore`, so they appear in both SmileSnap's built-in Gallery and your device's default gallery app.

### How can I disable automatic update checks?
Open **SmileSnap → Settings → Software Update** and turn off automatic background update checks. You can still check manually anytime.
