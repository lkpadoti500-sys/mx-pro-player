# MX Pro Player

Professional Android video player built with **Flutter**, **AndroidX Media3 ExoPlayer 1.9.0**, **Jellyfin FFmpeg Audio Decoder**, and **FFmpeg / libmpv (`media_kit`)** fallback.

## Direct APK Downloads (v1.0.0)

- **[Download ARM64 APK (`41.0 MB`) — Recommended for modern Android phones](https://github.com/lkpadoti500-sys/mx-pro-player/raw/main/apk/MX-Pro-Player-v1.0.0-arm64-v8a.apk)**
- **[Download ARMv7 APK (`38.0 MB`) — For older 32-bit Android phones](https://github.com/lkpadoti500-sys/mx-pro-player/raw/main/apk/MX-Pro-Player-v1.0.0-armeabi-v7a.apk)**

> **Note:** Both APKs are signed with the debug keystore for sideloading/testing. Configure your own release signing key and review GPL v3.0 licensing obligations (see `CODEC_AND_LICENSE_NOTES.md`) before publishing to an app store.

## Key Features
- Dual-engine playback: Media3 ExoPlayer (HW preferred) + FFmpeg/libmpv automatic & manual fallback with position preservation
- Runtime `MediaCodecList` & `MediaExtractor` Device Decoder & Codec Report
- Fullscreen gestures: brightness (left swipe), volume (right swipe), horizontal seek, double-tap seek/play, long-press speed boost (`0.25x–4.0x`)
- Subtitles (`.srt`, `.ass`, `.ssa`, `.vtt`), audio track switcher, aspect ratio & zoom, Picture-in-Picture, sleep timer, screenshots, background playback notification controls
- AMOLED Black Material 3 UI, MediaStore library, folders, playlists, watch history, favorites, and PIN-protected Private Folder
