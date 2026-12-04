<p align="center">
  <img src="app-icon.png" alt="SwiftTube" width="128">
</p>

<h1 align="center">SwiftTube</h1>

<p align="center">
  <strong>The iOS YouTube app for your self-hosted library</strong>
</p>

<p align="center">Stream from your <a href="https://jellyfin.org/">Jellyfin</a> or <a href="https://www.tubearchivist.com/">Tube Archivist</a> server with Picture in Picture, lock screen controls, and background audio.</p>

<p align="center">
  <a href="https://testflight.apple.com/join/NQ9N7KbA">
    <img src="https://img.shields.io/badge/TestFlight-Download-6225D9?style=for-the-badge&logo=apple&logoColor=white" alt="Download on TestFlight">
  </a>
  &nbsp;
  <a href="https://swifttube.guillevc.dev">
    <img src="https://img.shields.io/badge/Website-swifttube.guillevc.dev-A348FF?style=for-the-badge" alt="Website">
  </a>
  &nbsp;
  <a href="https://swifttube.guillevc.dev/changelog/">
    <img src="https://img.shields.io/badge/dynamic/regex?url=https://swifttube.guillevc.dev/changelog/&amp;search=id%3D%22(v%5B0-9.%5D%2B)%22&amp;replace=%241&amp;label=Changelog&amp;style=for-the-badge&amp;color=6225D9" alt="Latest published SwiftTube version — read the changelog">
  </a>
</p>

> [!NOTE]
> This repository is for bug reports and feature requests. Source code is not public.

## Playback

SwiftTube uses its built-in VLC player by default. It can play most video formats directly from your Jellyfin or Tube Archivist server without converting the files.

If you prefer the iOS player, turn on **Settings → Playback → Use native player**. Jellyfin can transcode videos the iOS player can’t play directly. Tube Archivist streams the original file, so it must already be in a format the iOS player supports.

## Metadata

SwiftTube displays metadata for channels, videos, and playlists. The details you see depend on which server you connect to.

| Item | Metadata | Tube Archivist | Jellyfin + [ankenyr’s plugin][ankenyr] |
| :--- | :--- | :---: | :---: |
| **Channel** | Name and artwork | ✅ | ✅ |
| | Subscriber count | ✅ | ❌ |
| **Playlist** | Name and thumbnail | ✅ | ✅ |
| | Channel name | ✅ | ❌ |
| | Last refresh date | ✅ | ❌ |
| | Item count in your library | ✅ | ✅ |
| | Playlist total video count | ✅ | ❌ |
| **Video** | Title, description, and thumbnail | ✅ | ✅ |
| | Publish date and duration | ✅ | ✅ |
| | Views and likes | ✅ | ❌ |

[ankenyr]: https://github.com/ankenyr/jellyfin-youtube-metadata-plugin

## Roadmap

- **Apple TV app.**
- **iPad interface support.**
- **SwiftTube Jellyfin plugin.** A SwiftTube-specific companion plugin for richer YouTube metadata, like view counts,
  likes, subscribers, playlists, etc.

## Feedback

[Open an issue](https://github.com/guillevc/swifttube/issues/new) for bugs or feature requests. For bugs, include steps
to reproduce and what you expected. For features, include the use case.

---

**SwiftTube** is an independent project. Not affiliated with Jellyfin or Tube Archivist. Thanks to both teams for their
work.
