# SwiftTube

**The native iOS client for [Tube Archivist](https://www.tubearchivist.com/)** — browse, watch, and manage your self-hosted video library from your iPhone.

> [!NOTE]
> This repository is for bug reports and feature requests. Source code is not public.

## About SwiftTube

SwiftTube connects to your Tube Archivist instance and gives you a native iOS experience — browse channels, playlists, and videos, stream with full playback controls, and track your watch progress, all from your phone.

Own your content. Escape the algorithm.

## Screenshots

<!-- TODO: Add screenshots -->

## Features

- Native AVKit player with lock screen controls, Picture in Picture, background audio, and AirPlay
- Auto-resume — picks up exactly where you left off
- Persistent mini player — keeps playing while you browse
- Home feed, channels, playlists, and full-text search
- Watch state tracking synced to Tube Archivist
- System, light, or dark mode

## Report a Bug

[Open an issue](https://github.com/guillevc/swifttube/issues/new) and describe what happened, what you expected, and steps to reproduce.

## Request a Feature

[Open an issue](https://github.com/guillevc/swifttube/issues/new) with a description of the feature and why it would be useful.

## Getting Started

1. **Set up your Tube Archivist server** — SwiftTube requires an existing [Tube Archivist](https://www.tubearchivist.com/) instance
2. **Configure video format** — Tube Archivist must download videos in H.264/AAC format, since the native iOS player cannot decode VP9 or Opus (the default formats yt-dlp downloads from YouTube). In Tube Archivist, go to **Settings > Downloads > Format** and set:
   ```
   bestvideo[height<=1080][vcodec*=avc1]+bestaudio[acodec*=mp4a]/mp4
   ```
3. **Connect the app** — enter your server URL and API token in SwiftTube's onboarding screen

> **Note:** YouTube caps H.264 at 1080p. Tube Archivist does not support on-the-fly transcoding, so videos already downloaded in VP9 need to be re-downloaded after changing the format setting.

## Video Format Compatibility

SwiftTube uses iOS's native AVPlayer for playback. AVPlayer does not support every format that YouTube offers, so Tube Archivist's download format matters.

| Codec | Type | iOS Support |
|-------|------|-------------|
| **H.264 (avc1)** | Video | All iPhones |
| **AV1** | Video | iPhone 15 Pro and later (A17 Pro+, iOS 17+) |
| **VP9** | Video | Not supported |
| **AAC (mp4a)** | Audio | All iPhones |
| **Opus** | Audio | Not supported in video containers |

The container must be **mp4**. AVPlayer cannot open webm or mkv files.

yt-dlp (which Tube Archivist uses) defaults to AV1/VP9 video + Opus audio in webm containers — none of these play on most iPhones. You need to configure the download format in Tube Archivist.

**Recommended format string (all devices)**

```
bestvideo[height<=1080][vcodec*=avc1]+bestaudio[acodec*=mp4a]/mp4
```

H.264 + AAC in mp4 — works on every iPhone.

**AV1 format string (iPhone 15 Pro+ only)**

If every device accessing your library has an A17 Pro chip or later:

```
bestvideo[height<=1080][vcodec*=av01]+bestaudio[acodec*=mp4a]/bestvideo[height<=1080][vcodec*=avc1]+bestaudio[acodec*=mp4a]/mp4
```

Prefers AV1 when available (~30-40% smaller files), falls back to H.264 for videos that don't offer AV1.

**Tradeoffs:**
- Older iPhones (iPhone 15 non-Pro and earlier) cannot play AV1 — playback will fail
- Tube Archivist downloads one format for all clients — you can't serve different codecs to different devices
- Not all YouTube videos offer AV1 streams, so the H.264 fallback is essential

## Links

| | |
|---|---|
| Landing page | [swifttube.guillevc.dev](https://swifttube.guillevc.dev) |
| TestFlight | Coming soon |
| Tube Archivist | [tubearchivist.com](https://www.tubearchivist.com/) |

## Requirements

- iOS 26.2+
- A self-hosted Tube Archivist instance

---

**SwiftTube** is an independent project, not affiliated with the official [Tube Archivist](https://www.tubearchivist.com/) project. Thanks to the Tube Archivist team for their work.
