# MX Pro Player

Professional Android video player built with **Flutter**, **AndroidX Media3 ExoPlayer 1.9.0**, **Jellyfin FFmpeg Audio Decoder**, and **FFmpeg / libmpv (`media_kit`)** fallback.

## Direct APK Downloads (v1.0.1 — Crash Fix & Player Upgrade)

- **[Download ARM64 APK v1.0.1 (`41.1 MB`) — Recommended for modern Android phones](https://github.com/lkpadoti500-sys/mx-pro-player/raw/main/apk/MX-Pro-Player-v1.0.1-arm64-v8a.apk)**
- **[Download ARMv7 APK v1.0.1 (`38.1 MB`) — For older 32-bit Android phones](https://github.com/lkpadoti500-sys/mx-pro-player/raw/main/apk/MX-Pro-Player-v1.0.1-armeabi-v7a.apk)**

### What's New in v1.0.1
- Fixed video playback crashes (replaced XML `PlayerView` + `SurfaceView` with crash-proof programmatic `AspectRatioFrameLayout` + `TextureView` + `SubtitleView`, added safe foreground notification channel + `startForeground`, detached `TextureView` before `ExoPlayer.release()`, added global native & Dart `try/catch` guards)
- Upgraded video progress bar height to **15dp** with rounded pill track & buffered fill
- Added **Custom Speed** button (`0.10x–4.00x` slider, `-0.05x`/`+0.05x` steppers, direct numeric input & Apply)
- Added dedicated **Decoder Change** selector (`AUTO` / `HW` / `HW+` / `SW` / `FF` / `HW!`) in top toolbar and bottom tools bar
- Videos now open in **Landscape** by default (with one-time migration for existing installs)
- Added 2-finger **Pinch-to-Zoom** (`50%–400%`) with live zoom HUD, one-tap `Reset` pill, and Settings toggle

> **Note:** Both APKs are signed with the debug keystore for sideloading/testing. Configure your own release signing key and review GPL v3.0 licensing obligations (see `CODEC_AND_LICENSE_NOTES.md`) before publishing to an app store.
