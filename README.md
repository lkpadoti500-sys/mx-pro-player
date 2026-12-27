# MX Pro Player

Professional Android video player built with **Flutter**, **AndroidX Media3 ExoPlayer 1.9.0**, **Jellyfin FFmpeg Audio Decoder**, and **FFmpeg / libmpv (`media_kit`)** fallback.

## Direct APK Downloads (v1.0.2 — New Logo & Full Bug-Fix Release)

- **[Download ARM64 APK v1.0.2 (`41.1 MB`) — Recommended for modern Android phones](https://github.com/lkpadoti500-sys/mx-pro-player/raw/main/apk/MX-Pro-Player-v1.0.2-arm64-v8a.apk)**
- **[Download ARMv7 APK v1.0.2 (`38.1 MB`) — For older 32-bit Android phones](https://github.com/lkpadoti500-sys/mx-pro-player/raw/main/apk/MX-Pro-Player-v1.0.2-armeabi-v7a.apk)**

### What's New in v1.0.2
- **New MX-Style Circular Blue App Logo** across all Android launcher mipmaps (`mdpi`–`xxxhdpi`), adaptive icons (`API 26+`), `roundIcon`, and the in-app App Bar badge
- **Fixed background audio leak:** Closing a video with Back now **immediately stops audio and removes the foreground notification** (use **Player Tools → Keep Playing in Background** when you intentionally want audio-only background playback)
- **Additional Bug Fixes:**
  - Fixed `confirmBeforeExit` black-screen bug (`SystemNavigator.pop()`)
  - Fixed `defaultHomeTab` async load race on startup
  - Added warm-start `externalVideoIntent` listener so opening videos from file managers works while app is open
  - Fixed `positionTicker` restart when reusing the Media3 player
  - Fixed Android 11+ scoped-storage batch `deletedCount` reporting
  - Fixed `TextEditingController` leaks in custom speed & sleep timer sheets
  - Added Flutter RAM `imageCache` eviction on **Clear Thumbnail Cache**
  - Throttled pinch-to-zoom `setState` for smoother 60fps zooming & added `mounted` guards after async calls

### Included from v1.0.1
- Crash-proof `AspectRatioFrameLayout` + `TextureView` + `SubtitleView` rendering, safe `startForeground` handling, **15dp** rounded seek bar, **Custom Speed (`0.10x–4.00x`)**, **Decoder Change (`AUTO/HW/HW+/SW/FF/HW!`)**, **default Landscape playback**, and **2-finger Pinch-to-Zoom (`50%–400%`)**.

> **Note:** Both APKs are signed with the debug keystore for sideloading/testing. Configure your own release signing key and review GPL v3.0 licensing obligations (see `CODEC_AND_LICENSE_NOTES.md`) before publishing to an app store.
