<h1 align="center">Apple TV Media</h1>

<p align="center">
  An Apple TV-inspired Android TV & Google TV WebDAV media player built on AndroidX Media3 / ExoPlayer.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Android%20TV-API%2029%2B-black?logo=android" alt="Android TV API 29+" />
  <img src="https://img.shields.io/badge/Media3-ExoPlayer%201.11.2-007AFF" alt="Media3 ExoPlayer 1.11.2" />
</p>

---

## What it does

- **WebDAV library & TMDB metadata:** Streams movies and series directly from WebDAV with automatic TMDB artwork, descriptions, episode grouping, and local progress persistence.
- **Preloaded scrubbing previews:** Samples up to 180 low-resolution (`200×112`) keyframes in parallel outward from the current playback position as soon as playback starts, then refines exact 5-second buckets on demand while scrubbing.
- **Automatic Skip Intro:** Detects episode intro windows via MKV chapter parsing and IntroDB/TVmaze lookup, surfacing a floating **Skip Intro** pill during playback.
- **Near-end Next Episode:** Surfaces a floating **Next Episode** pill in the last 45 seconds of an episode (plus a 5-second auto-next countdown at playback end).
- **Paused screenshot + 10-minute QR share:** Captures the paused video frame including rendered subtitles, serves it over a temporary local LAN HTTP server (`10` min TTL), and displays a QR code for instant phone download.
- **Subtitles & audio:** Switches embedded subtitle and audio tracks, downloads subtitles from OpenSubtitles, and adjusts subtitle timing sync (`±0.5s` / `±2.0s`).
- **Trakt & launcher sync:** Supports QR-based Trakt device authentication and scrobbling, plus Continue Watching broadcasts and `appletvmedia://continue` deep-link resume with [AppleTVLauncher](https://github.com/passs0/apple-tv-launcher).

## Remote controls

| Key | Behavior |
| :--- | :--- |
| **OK / Enter** | Play / Pause, commit scrub, or activate focused control |
| **◀ / ▶** | Scrub timeline (`±10s`, accelerating when held) with thumbnail preview, or move between controls when the dock is open |
| **▲ (Up)** | 1st press: show timeline & control dock (scrubbing stays active). 2nd press: focus controls (`Subtitles`, `Audio`, `Screenshot · QR`, `Next Episode`) |
| **▼ (Down)** | Unfocus controls back to timeline, or hide timeline & control dock |
| **Back** | Close QR overlay, cancel scrub, close control dock, dismiss Skip Intro or Next Episode prompt, cancel auto-next countdown, or exit player |

## Install

Add your Android SDK path and optional default WebDAV credentials to `local.properties` (gitignored):

```properties
sdk.dir=/opt/homebrew/share/android-commandlinetools
dav.default.host=https://your-webdav-server
dav.default.user=your-username
dav.default.pass=your-password
```

Build and install over ADB:

```zsh
git clone https://github.com/passs0/apple-tv-media.git && cd apple-tv-media
gradle assembleRelease -x lintVitalRelease
adb install -r app/build/outputs/apk/release/app-release.apk
```

## Credits

- Built on [androidx/media](https://github.com/androidx/media) (Media3 / ExoPlayer) with [OkHttp](https://square.github.io/okhttp/) and [ZXing](https://github.com/zxing/zxing).
- Companion player for [passs0/apple-tv-launcher](https://github.com/passs0/apple-tv-launcher).
- Built with [Google Antigravity](https://antigravity.google) — 100% AI-written code and UI, steered and tested by hand.
