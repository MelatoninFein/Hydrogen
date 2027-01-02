<h1 align="center">
  <br>
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="docs/pictures/logo-light.png">
    <img src="docs/pictures/logo-dark.png" alt="Hydrogen" width="460">
  </picture>
  <br>
</h1>

<h4 align="center">All your music services in one player, for Windows and Linux.</h4>

<p align="center">
  <a href="#key-features">Key features</a> •
  <a href="#install">Install</a> •
  <a href="#log-in">Log in</a> •
  <a href="#privacy">Privacy</a> •
  <a href="#build-it-yourself">Build it</a> •
  <a href="docs/guide.md">Guide</a> •
  <a href="#credits">Credits</a>
</p>

Works with **TIDAL, Spotify, Qobuz, YouTube, YouTube Music, SoundCloud, Apple
Music, Deezer** and the music on your own PC.

> [!IMPORTANT]
> Hydrogen plays through your own account with each service. What you can hear
> depends on that account, and nothing here gets around a login or a subscription.

## Key features

- **One search** over every service, and playlists that mix songs from all of them
- **Playlist folders and source imports**: the add-playlist menu imports from the sources you are signed in to, into a folder named for that source; folders use the same collapsible heading bar as Playlists, hold playlists, songs and nested folders in any mix, and playlists drag to a new order or between folders
- **Queues that show and keep the loop**: Shuffle mixes the full loop, Repeat All loops the same order after skips and across the wrap, and the queue panels (full window, compact player, phone) list the songs that come back around
- **The pill** shows what plays in any app, always on top, in many looks and sizes
- **Listening party**: friends hear what you play, each on their own service
- **Videos** in the window or in full screen
- **Lyrics** that follow the song
- **Your own sources**: radio, podcasts, a music server or any website, and downloads of what is yours or free
- **Download sources**: add any public downloader website by address in their own Downloads category, with internal browser automation, proven icons and sample checks; downloads share the long bar above the footer, convert captured WebM/AIFF/raw AAC and similar formats to WAV, and can run up to eight at once across sources
- **What's this song?** finds what plays around you
- **Wrapped** for any month or year
- **Sound quality** shown and chosen, a curve equalizer, volume up to 200%
- **Themes** laid out like the player you are used to, for every service

<p align="center">
  <img src="docs/pictures/home.png" alt="Playlists and what played recently" width="49%">
  <img src="docs/pictures/glass.png" alt="A song with its lyrics, in liquid glass" width="49%">
</p>
<p align="center">
  <img src="docs/pictures/pills.png" alt="Some of the looks of the pill" width="80%">
</p>

Everything else is in the [guide](docs/guide.md).

## Install

1. Get the installer from [Releases](https://github.com/MelatoninFein/Hydrogen/releases/latest).
2. Run `hydrogen-setup.exe`. It needs no administrator.
3. If Windows warns about an unknown publisher, choose *More info*, then *Run
   anyway*. The file is not signed.

On **Linux Mint** or **Ubuntu**, open `hydrogen-player.deb` instead. The services need
Chrome, Brave or Edge there; [more in the guide](docs/guide.md#linux).

## Log in

Choose a service and click *Log in*. Its own page opens, and closes once you are
in. No keys or developer accounts are needed.

## Privacy

- Logins stay in a browser profile on your PC. Hydrogen never sees your password.
- Your playlists and history stay on your PC.
- Friends hear nothing of what you play until you say OK.

The guide lists [everything that is ever sent](docs/guide.md#what-is-sent-and-where).

## Build it yourself

You need Windows 10 or 11 and [Rust](https://rustup.rs) with the Visual Studio
C++ build tools.

```powershell
.\build.ps1
```

This makes the installer and the app in `dist`. On Linux, `./build.sh` makes the
package. How it works inside is in the
[design](docs/music-player-design.md).

## Credits

[egui](https://github.com/emilk/egui) ·
[wry](https://github.com/tauri-apps/wry) ·
[iroh](https://github.com/n0-computer/iroh) ·
[LRCLIB](https://lrclib.net) ·
[MusicBrainz](https://musicbrainz.org)

Hydrogen is not connected to any of the services it plays.
