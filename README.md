# MX Pro Player

Professional Android video player built with **Flutter**, **AndroidX Media3 ExoPlayer 1.9.0**, **Jellyfin FFmpeg Audio Decoder**, and **FFmpeg / libmpv (`media_kit`)** fallback.

## Direct APK Downloads (v1.1.1)

- **[Download ARM64 APK v1.1.1 (`41.1 MB`) — Recommended for modern Android phones](https://github.com/lkpadoti500-sys/mx-pro-player/raw/main/apk/MX-Pro-Player-v1.1.1-arm64-v8a.apk)**
- **[Download ARMv7 APK v1.1.1 (`38.2 MB`) — For older 32-bit Android phones](https://github.com/lkpadoti500-sys/mx-pro-player/raw/main/apk/MX-Pro-Player-v1.1.1-armeabi-v7a.apk)**

### What's New in v1.1.1
- **Fixed Previous / Next button resume:** Clicking Previous or Next now **resumes each video from its exact saved runtime** (auto-advance when a video finishes naturally still starts the next video from `00:00`)
- **Compact modern Home folders:** Sleek horizontal rows with smaller `56×44` rounded thumbnail preview and folder name + compact info beside it
- **Direct Aspect Ratio switching (no popup):** Tapping the Aspect Ratio button cycles straight through `Fit Screen` → `Crop` → `Stretch` → `Fill Screen` → `16:9` → `4:3` → `Original` with instant center HUD badge (saved per video; zoom slider remains accessible via the 3-dot menu)

### Included from v1.1.0
- Folders-only Home screen (no bottom nav), floating **RESUME** pill button, per-video isolated settings (`video_settings` SQLite), 17 subtitle colors + custom Outline Thickness (`0–8dp`) with live preview, fast startup & 15s RAM back-buffer seeking, rich 3-dot player menu, MX Pro player controls layout, and MX-style circular blue launcher icon.

> **Note:** Both APKs are signed with the debug keystore for sideloading/testing. Configure your own release signing key and review GPL v3.0 licensing obligations (see `CODEC_AND_LICENSE_NOTES.md`) before publishing to an app store.
