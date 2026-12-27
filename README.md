# MX Pro Player

Professional Android video player built with **Flutter**, **AndroidX Media3 ExoPlayer 1.9.0**, **Jellyfin FFmpeg Audio Decoder**, and **FFmpeg / libmpv (`media_kit`)** fallback.

## Direct APK Downloads (v1.1.2)

- **[Download ARM64 APK v1.1.2 (`41.1 MB`) — Recommended for modern Android phones](https://github.com/lkpadoti500-sys/mx-pro-player/raw/main/apk/MX-Pro-Player-v1.1.2-arm64-v8a.apk)**
- **[Download ARMv7 APK v1.1.2 (`38.2 MB`) — For older 32-bit Android phones](https://github.com/lkpadoti500-sys/mx-pro-player/raw/main/apk/MX-Pro-Player-v1.1.2-armeabi-v7a.apk)**

### What's New in v1.1.2
- **Always resume on auto-next:** Even when a video finishes naturally and automatically advances to the next video, the next video now **always resumes from its saved runtime** (same as manual Previous/Next buttons).

### Included from v1.1.1 / v1.1.0
- Compact modern Home folder cards (`56×44` thumbnail + side folder name), folders-only Home screen (no bottom nav), floating **RESUME** pill button, direct Aspect Ratio cycle (no popup), per-video isolated settings (`video_settings` SQLite), 17 subtitle colors + custom Outline Thickness (`0–8dp`) with live preview, fast startup & 15s RAM back-buffer seeking, rich 3-dot player menu, MX Pro player controls layout, and MX-style circular blue launcher icon.

> **Note:** Both APKs are signed with the debug keystore for sideloading/testing. Configure your own release signing key and review GPL v3.0 licensing obligations (see `CODEC_AND_LICENSE_NOTES.md`) before publishing to an app store.
