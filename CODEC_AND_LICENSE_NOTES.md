# MX Pro Player — Codec Matrix, Architecture & Licensing Notes

## Multi-Engine Playback Architecture

1. **Primary Engine — AndroidX Media3 ExoPlayer `1.9.0`** (`com.mxpro.player.native_player`)
   - Uses `MediaCodec` hardware-accelerated decoding by default.
   - Fast local buffering profile (`minBufferMs=2500`, `maxBufferMs=20000`, `bufferForPlaybackMs=500`, `bufferForPlaybackAfterRebufferMs=1000`, `backBufferMs=5000`).
   - Reuses a single `ExoPlayer` instance hosted by `MxPlaybackService` (`MediaSessionService`) for background audio, lock-screen controls, notifications, and audio focus.
   - Includes `org.jellyfin.media3:media3-ffmpeg-decoder:1.9.0+1` for extended audio decoding inside Media3 when platform codecs are missing.

2. **Secondary Engine — FFmpeg / `libmpv` (`media_kit` `1.2.6`)**
   - Automatically selected for legacy containers (`.avi`, `.flv`, `.f4v`, `.wmv`, `.asf`, `.vob`, `.mxf`, `.dv`, `.divx`, `.xvid`, `.mpeg`, `.mpg`, `.ogv`, `.rm`, `.rmvb`) or when `CodecCapabilitiesInspector` / `MediaExtractor` reports no compatible platform video decoder.
   - Also triggered seamlessly on Media3 playback error while preserving the exact playback position.
   - Provides live `audio-delay` / `sub-delay` sync adjustments, full software video decoding (`hwdec=no`), and ASS/SSA/SRT/VTT subtitle rendering.

## Realistic Codec & Container Support Matrix

> Exact playback support depends on the target Android device's SoC hardware decoders (`MediaCodecList`), Android API level (24+), and the compiled FFmpeg build flags inside `org.jellyfin.media3:media3-ffmpeg-decoder` and `media_kit_libs_android_video`. Check **Settings → Device Decoder & Codec Report** on the physical device for verified runtime availability.

| Category | Formats / Codecs | Primary Engine | Fallback / Notes |
|---|---|---|---|
| Containers | MP4, M4V, MOV, MKV, WEBM, TS, MTS, M2TS, 3GP | Media3 ExoPlayer | FFmpeg (`libmpv`) fallback |
| Legacy Containers | AVI, FLV, F4V, WMV, ASF, VOB, MPEG, MPG, OGV, DV, MXF, DIVX, XVID | FFmpeg (`libmpv`) | Automatic routing |
| Video (HW preferred) | H.264/AVC, H.265/HEVC (Main / Main10), VP8, VP9 (Profile 0/2), AV1, MPEG-4 Part 2, H.263, MPEG-2 | Android `MediaCodec` / Media3 | FFmpeg SW fallback |
| Video (SW / legacy) | MPEG-1, H.261, DivX, Xvid, MJPEG, Theora, VC-1, WMV1/2/3, RealVideo 1–4, Cinepak, ProRes, DNxHD, JPEG 2000 | FFmpeg (`libmpv`) | Software decoding speed depends on CPU |
| Audio | AAC, AAC-LC, HE-AAC, MP3, FLAC, PCM, WAV, Opus, Vorbis, ALAC, AMR-NB, AMR-WB, GSM, ADPCM | Android `MediaCodec` / Media3 + Jellyfin FFmpeg Audio | FFmpeg (`libmpv`) |
| Proprietary / Conditional | AC-3, E-AC-3, DTS, DTS-HD, TrueHD, Dolby Vision, HDR10+ | **Device/decoder dependent** | No unlicensed proprietary Dolby/DTS binaries bundled |
| High Res / HDR | 4K, 8K, 60/120 fps, 10-bit, HDR10, HLG, HDR10+, Dolby Vision | Hardware `MediaCodec` + `SurfaceView` | Verified per-device via `MediaCodecList` |

## Licensing Obligations

- **AndroidX Media3** — Apache License 2.0
- **`org.jellyfin.media3:media3-ffmpeg-decoder:1.9.0+1`** — **GNU General Public License v3.0 (GPL v3.0)**
- **`media_kit` / `media_kit_video` / `media_kit_libs_android_video`** — MIT wrapper + bundled `libmpv` / FFmpeg native libraries (LGPL/GPL depending on upstream build configuration)
- **Flutter & Dart packages** — BSD / MIT / Apache 2.0 (inspectable in-app via **Settings → Open-Source Licenses**)
- **Important:** Before distributing MX Pro Player commercially or on Google Play, audit GPL v3.0 source-sharing compliance for `media3-ffmpeg-decoder` (and any GPL codecs in `libmpv`) and verify patent/licensing compliance in your target jurisdictions.

## Build & APK Instructions

```bash
cd mx_pro_player
flutter pub get
flutter analyze
flutter test
flutter build apk --debug
# Release APK (configure your own keystore signing in android/app/build.gradle.kts first):
flutter build apk --release --split-per-abi
```

## Physical-Device Testing Checklist

Because this build VM has no connected Android hardware or emulator, run the following verification checklist on real Android devices (API 24+ and Android 13/14+):
1. Grant `READ_MEDIA_VIDEO` / `READ_EXTERNAL_STORAGE` and verify MediaStore scan.
2. Play MP4 (H.264), MKV (HEVC/10-bit), AVI (DivX/Xvid), WMV, FLV, WebM (VP9/AV1).
3. Test 4K/60fps hardware decoding & dropped frame count in **Video & Codec Info**.
4. Verify pause/resume, forward/rewind seeking, speed (`0.25x–4.0x`), and long-press `2x`.
5. Verify left/right brightness/volume swipes, double-tap seek, horizontal seek, and lock button.
6. Load external `.srt`, `.ass`/`.ssa`, `.vtt` subtitles and adjust size/color/position/sync.
7. Switch audio tracks, toggle **HW/SW** engine badge (verify position preservation).
8. Test screenshot capture (`Pictures/MX Pro Player`), sleep timer, PiP, and background playback notification controls.
9. Test rename/delete scoped storage confirmation prompts and share sheet.
10. Test Private Folder PIN creation, import to app-private storage, auto-lock on background, and restore.
