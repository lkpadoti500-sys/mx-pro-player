# MX Pro Player

Professional Android video player built with **Flutter**, **AndroidX Media3 ExoPlayer 1.9.0**, **Jellyfin FFmpeg Audio Decoder**, and **FFmpeg / libmpv (`media_kit`)** fallback.

## Direct APK Downloads (v1.1.0 — Instant Playback, Folders-Only Home & Per-Video Settings)

- **[Download ARM64 APK v1.1.0 (`41.1 MB`) — Recommended for modern Android phones](https://github.com/lkpadoti500-sys/mx-pro-player/raw/main/apk/MX-Pro-Player-v1.1.0-arm64-v8a.apk)**
- **[Download ARMv7 APK v1.1.0 (`38.2 MB`) — For older 32-bit Android phones](https://github.com/lkpadoti500-sys/mx-pro-player/raw/main/apk/MX-Pro-Player-v1.1.0-armeabi-v7a.apk)**

### What's New in v1.1.0
- **Clean Folders-Only Home Screen:** Bottom navigation bar completely removed — shows only modern rounded **Folder Cards** (16:9 thumbnail, count, size, duration, watched count) + top overflow menu for Playlists, History, Favorites, Private Folder, Codec Report & Settings
- **Floating Resume Pill Button:** Bottom-right one-tap **RESUME** button immediately plays the most recently watched video from its exact saved runtime
- **Per-Video Watch Runtime & Auto-Resume:** Runtime saved every 2 seconds (plus on pause, seek, background, and exit); folder lists show progress bar & `Watched MM:SS (%)` badge
- **Isolated Per-Video Settings (`video_settings` SQLite table):** Speed, decoder, aspect ratio, zoom, mirror flip, orientation, brightness, night mode, frame-exact seek, audio delay, and subtitle style/color/outline/delay are remembered **per video only** and never bleed into other videos
- **Custom Subtitle Styling:** **17 rich text colors**, **Outline Thickness slider (`0.0–8.0dp`)** powered by custom Kotlin `MxOutlinedSubtitleView` canvas rendering, plus live preview box inside the Subtitle sheet
- **Instant Startup & Smooth Fast-Forward:** Removed blocking `inspectMedia()` pre-load delay; tuned Media3 `LoadControl` (`150ms` start / `30s` forward / `15s` back-buffer) & `libmpv` cache (`64MiB` / `32MiB` back-buffer) with default keyframe-fast seek + optional **Frame-Exact Seeking** toggle
- **Expanded 3-Dot Player Settings:** Mirror/Flip horizontally, Brightness slider, Night Mode, Frame-Exact Seeking, Skip Intro (`+85s`), Skip Duration picker, Restart from Beginning, Reset This Video's Settings, Equalizer, Decoder, Subtitles, Audio, Speed, Orientation, Sleep Timer, PiP, Screenshot, Background Play, and Video & Codec Info
- **Modern AMOLED Obsidian Theme:** Refined `#000000` / `#14141A` cards, hairline borders, rounded buttons & chips

> **Note:** Both APKs are signed with the debug keystore for sideloading/testing. Configure your own release signing key and review GPL v3.0 licensing obligations (see `CODEC_AND_LICENSE_NOTES.md`) before publishing to an app store.
