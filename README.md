<p align="center">
  <img src="icon/app-icon-rounded.png" alt="SwiftTube" width="128">
</p>

<h1 align="center">SwiftTube</h1>

<p align="center">
  <strong>The iOS YouTube app for your self-hosted library</strong>
</p>

<p align="center">Streams from your <a href="https://jellyfin.org/">Jellyfin</a> or <a href="https://www.tubearchivist.com/">Tube Archivist</a> server. Native iOS playback with Picture in Picture, lock screen controls, and background audio.</p>

<p align="center">
  <a href="https://swifttube.guillevc.dev">
    <img src="https://img.shields.io/badge/Website-swifttube.guillevc.dev-A348FF?style=for-the-badge" alt="Website">
  </a>
  &nbsp;
  <a href="https://testflight.apple.com/join/NQ9N7KbA">
    <img src="https://img.shields.io/badge/TestFlight-Download-6225D9?style=for-the-badge&logo=apple&logoColor=white" alt="Download on TestFlight">
  </a>
</p>

> [!NOTE]
> This repository is for bug reports and feature requests. Source code is not public.

Full features, setup, and backend details at **[swifttube.guillevc.dev](https://swifttube.guillevc.dev)**.

## Setup Guide

### Jellyfin

#### Video playback

Jellyfin transcodes VP9, AV1, and webm to HLS on the fly, so existing downloads play as-is. Setting a compatible format in your downloader switches Jellyfin to direct play (no transcode CPU), but it's optional.

#### Metadata plugin

Jellyfin doesn't understand YouTube content out of the box. Install [ankenyr's YouTube metadata plugin](https://github.com/ankenyr/jellyfin-youtube-metadata-plugin) to populate channel names, thumbnails, and upload dates. See its README for downloader-side requirements (`.info.json` sidecars, folder naming).

### Tube Archivist

#### Video format

Tube Archivist doesn't transcode, so the format on disk has to be one AVPlayer understands. yt-dlp's default output (VP9 or AV1 video with Opus audio in a webm container) is something AVPlayer can't open, so in practice **none** of yt-dlp's defaults play.

Set the download format in **Settings > Downloads > Format** to H.264 + AAC in mp4:

```
bestvideo[vcodec*=avc1]+bestaudio[acodec*=mp4a]/mp4
```

This plays on every iPhone and will play on Apple TV when that ships. If you've already downloaded videos in an incompatible format, re-download them after changing this setting.

> Limitation: YouTube caps H.264 at 1080p.

#### Connection

Enter your Tube Archivist server URL and a static API token during onboarding. Channel stats (views, likes, subscribers) come from the Tube Archivist API.

### Tube Archivist + Jellyfin

To get Tube Archivist's metadata with Jellyfin's any-format playback, install the official [Tube Archivist Jellyfin plugin](https://github.com/tubearchivist/tubearchivist-jf-plugin) to sync your library into Jellyfin, then point SwiftTube at Jellyfin.

## Roadmap

- **Apple TV app.**
- **iPad interface support.**
- **SwiftTube Jellyfin plugin.** A SwiftTube-specific companion plugin for richer YouTube metadata, like view counts, likes, subscribers, playlists, etc.

## Feedback

[Open an issue](https://github.com/guillevc/swifttube/issues/new) for bugs or feature requests. For bugs, include steps to reproduce and what you expected. For features, include the use case.

---

**SwiftTube** is an independent project. Not affiliated with Jellyfin or Tube Archivist. Thanks to both teams for their work.
