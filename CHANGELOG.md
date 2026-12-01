# Changelog — SmileSnap

## [1.0.1] — 2026-12-02
### Added
- Secure self-hosted in-app update system backed by GitHub Releases (`Gautam5471/SmileSnap-Releases`), with strict `update.json` schema validation, HTTPS-only allowlisted GitHub hosts, SHA-256 verification, pinned signing certificate verification (`54548b84...`), `WorkManager` 24-hour periodic checks, and Settings → Software Update UI.

### Fixed
- Fixed landscape camera control rail clipping, `Auto`/`Manual` text wrapping, and `WindowInsets.safeDrawing` spacing across both landscape orientations.

## [1.0.0-rc.1] — 2026-12-01
### Added
- Hardware-aware `CameraQualityConfig` (`RATIO_4_3_FALLBACK_AUTO_STRATEGY`, `HIGHEST_AVAILABLE_STRATEGY`, `Camera2Interop` ISP quality/NR/edge/AF/antibanding controls, and stream fallback).
- On-device `NaturalPhotoEnhancer` with single-pass integer fixed-point YCbCr chroma denoise, edge-aware luma denoise, adaptive shadow lift, skin-safe vibrance, noise-gated sharpening, full EXIF preservation, and bounded queue (`MAX_QUEUED_ENHANCEMENTS = 3`).
- `SaveQualityOption.MAXIMUM` (JPEG 100), `HIGH` (98, Recommended Default), and persisted **Natural Enhancement** toggle in Settings.
- Adaptive 3-pane landscape camera layout (`LandscapeNavRail`, full-height center preview, `LandscapeTelemetryPill`, `LandscapeCameraControlsRail`), `OrientationEventListener` `targetRotation` sync, and `4:3` landscape `FaceGuideOverlay` mapping.
- Dark-first launcher & splash branding (`#09090B` / `#8B5CF6` / `#34D399`), TalkBack semantics, `1.5x` font-scale bottom bar safety, and offline Privacy Policy dialog in Settings.
- Local `releaseQa` R8-minified QA build variant (`com.smilesnap.app.qa`) and `keystore.properties.example`.

### Fixed
- Fixed Home bottom navigation tab returning reliably from Gallery and Settings.
- Fixed portrait-only camera layout collapsing preview height in landscape.
- Improved natural smile responsiveness (50% Normal / 40% High / 65% Strict), 2–3m back-camera capture, and 5x back-camera zoom.

## [1.0.0-stable] — 2026-12-01
- Initial user-approved stable baseline with automatic smile capture, manual shutter, direct `Pictures/SmileSnap` MediaStore saving, continuous camera operation, burst mode, group smile mode, gallery, favorites, and sharing.
