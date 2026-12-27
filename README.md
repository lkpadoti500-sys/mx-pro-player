# MX Pro Player

Professional Android video player built with **Flutter**, **AndroidX Media3 ExoPlayer 1.9.0**, **Jellyfin FFmpeg Audio Decoder**, and **FFmpeg / libmpv (`media_kit`)** fallback.

## Direct APK Downloads (v1.0.3 — MX Pro Player UI Redesign)

- **[Download ARM64 APK v1.0.3 (`41.1 MB`) — Recommended for modern Android phones](https://github.com/lkpadoti500-sys/mx-pro-player/raw/main/apk/MX-Pro-Player-v1.0.3-arm64-v8a.apk)**
- **[Download ARMv7 APK v1.0.3 (`38.2 MB`) — For older 32-bit Android phones](https://github.com/lkpadoti500-sys/mx-pro-player/raw/main/apk/MX-Pro-Player-v1.0.3-armeabi-v7a.apk)**

### What's New in v1.0.3
- **Redesigned Player Screen matching MX Pro layout:**
  - **Top toolbar:** Back, filename, Audio Track (`♪`), Subtitles, Decoder badge (`HW` / `HW+` / `SW` / `FF`), More menu (`⋮`)
  - **Quick Tools Strip (12 real working tools):** Night Mode (warm dim overlay), Customise Items (persisted visibility dialog), Shuffle, Loop (Off / Loop 1 / Loop All), Mute (restores previous volume), Sleep Timer, **A - B Repeat** (real segment loop with bar markers), **Equalizer** (real Android `AudioEffect.Equalizer` bands + presets), Speed (`1X` → Custom `0.10x–4.00x`), Screenshot (with red dot indicator), Background Play, Screen Rotation
  - **Clean unobstructed video center:** Tap anywhere on screen to reliably **show or hide** player controls (`HitTestBehavior.opaque` + pass-through center area)
  - **Bottom progress bar:** Flat bordered **15dp** seek bar with buffered fill, A-B markers, drag thumbnail preview, and tap-to-toggle remaining/total time (`-1:37:52`)
  - **Bottom transport row:** Lock (left) | Prev / Play-Pause / Next (center) | Aspect Ratio / PiP (right)

### Previous Updates
- **v1.0.2:** New MX-style circular blue launcher logo, fixed background audio leak on closing player, exit/tab/intent/cache/controller bug fixes
- **v1.0.1:** Crash-proof `TextureView` rendering, safe `startForeground` handling, default Landscape playback, pinch-to-zoom (`50%–400%`)

> **Note:** Both APKs are signed with the debug keystore for sideloading/testing. Configure your own release signing key and review GPL v3.0 licensing obligations (see `CODEC_AND_LICENSE_NOTES.md`) before publishing to an app store.
