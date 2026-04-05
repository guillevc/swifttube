# [SwiftTube](https://swifttube.guillevc.dev)

**The native iOS client for [Tube Archivist](https://www.tubearchivist.com/)** — browse, watch, and manage your self-hosted video library from your iPhone.

> [!NOTE]
> This repository is for bug reports and feature requests. Source code is not public.

## About SwiftTube

[SwiftTube](https://swifttube.guillevc.dev) connects to your Tube Archivist instance and gives you a native iOS experience — browse channels, playlists, and videos, stream with full playback controls, and track your watch progress, all from your phone.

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
2. **Configure video format** — the default download format won't play on iOS. See [Video Format Compatibility](#video-format-compatibility) below
3. **Connect the app** — enter your server URL and API token in SwiftTube's onboarding screen

## Video Format Compatibility

[SwiftTube](https://swifttube.guillevc.dev) uses iOS's native AVPlayer for playback. AVPlayer can't play every format YouTube offers, and yt-dlp (which Tube Archivist uses) defaults to formats iOS doesn't support — AV1/VP9 video + Opus audio in webm containers. You need to configure the download format in Tube Archivist for videos to play.

| | Plays on iOS | Notes |
|---|---|---|
| **H.264 + AAC + mp4** | All iPhones | Recommended — universal compatibility |
| **AV1 + AAC + mp4** | iPhone 15 Pro+ only | A17 Pro chip required (iOS 17+) |
| **VP9 + Opus + webm** | No | yt-dlp default — won't play |

> [!IMPORTANT]
> Tube Archivist does not transcode on the fly. Videos already downloaded in an incompatible format need to be re-downloaded after changing the setting.

**Recommended format (all devices)** — H.264 + AAC in mp4, works on every iPhone:

```
bestvideo[height<=1080][vcodec*=avc1]+bestaudio[acodec*=mp4a]/mp4
```

**AV1 format (iPhone 15 Pro+ only)** — ~30-40% smaller files, falls back to H.264 when AV1 isn't available:

```
bestvideo[height<=1080][vcodec*=av01]+bestaudio[acodec*=mp4a]/bestvideo[height<=1080][vcodec*=avc1]+bestaudio[acodec*=mp4a]/mp4
```

Set these in Tube Archivist under **Settings > Downloads > Format**. Note that YouTube caps H.264 at 1080p, and not all videos offer AV1 streams.

---

**[SwiftTube](https://swifttube.guillevc.dev)** is an independent project, not affiliated with the official [Tube Archivist](https://www.tubearchivist.com/) project. Thanks to the Tube Archivist team for their work.
