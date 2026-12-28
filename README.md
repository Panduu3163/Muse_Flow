<div align="center">
<img src="docs/museflow-icon.png" alt="MuseFlow app icon" width="112">
<h1>MuseFlow</h1>
<p><strong>Your year in music. A new home. A new player.</strong></p>
<p>An ad-free Android music player for streaming, downloads and the songs on your phone.</p>

[![Latest release](https://img.shields.io/github/v/release/Panduu3163/Muse_Flow?label=latest&color=F59E0B)](https://github.com/Panduu3163/Muse_Flow/releases/latest)
![Android 7+](https://img.shields.io/badge/Android-7.0%2B-3DDC84)
[![GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-64748B)](LICENSE)
[![Android checks](https://github.com/Panduu3163/Muse_Flow/actions/workflows/android.yml/badge.svg)](https://github.com/Panduu3163/Muse_Flow/actions/workflows/android.yml)
[![Secret scan](https://github.com/Panduu3163/Muse_Flow/actions/workflows/secrets.yml/badge.svg)](https://github.com/Panduu3163/Muse_Flow/actions/workflows/secrets.yml)

### [⬇️ Download MuseFlow 2.0 Beta](https://github.com/Panduu3163/Muse_Flow/releases/latest)

**Website:** [museflow-music.pages.dev](https://museflow-music.pages.dev/)

[Screenshots](#-screenshots) · [What's new](#-whats-new-in-20) · [Features](#-features) · [Install](#-installation) · [Build](#-building-from-source) · [Credits](#-credits-and-license)

</div>

> [!IMPORTANT]
> **Wrapped 2026 is open until 31 December.** If you already use MuseFlow, install the update over your current app. Don't uninstall first, or you lose your library and your Wrapped.

---

## 📱 Screenshots

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/home.webp" alt="Home" width="200"><br><sub><b>Home</b></sub></td>
    <td align="center"><img src="docs/screenshots/player-apple.webp" alt="Apple Music style player" width="200"><br><sub><b>Player</b></sub></td>
    <td align="center"><img src="docs/screenshots/lyrics.webp" alt="Lyrics with translation" width="200"><br><sub><b>Lyrics</b></sub></td>
    <td align="center"><img src="docs/screenshots/search.webp" alt="Search with MuseCharts and Fresh Drops" width="200"><br><sub><b>Search</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/library.webp" alt="Library" width="200"><br><sub><b>Library</b></sub></td>
    <td align="center"><img src="docs/screenshots/artist.webp" alt="Artist page" width="200"><br><sub><b>Artist</b></sub></td>
    <td align="center"><img src="docs/screenshots/wrapped-song.webp" alt="Wrapped number one song" width="200"><br><sub><b>Wrapped</b></sub></td>
    <td align="center"><img src="docs/screenshots/wrapped-artist.webp" alt="Wrapped top artist" width="200"><br><sub><b>Your top artist</b></sub></td>
  </tr>
</table>

## ✨ What's new in 2.0

- **Wrapped 2026:** your year as an animated story you can save as a video, GIF or poster.
- **Sign in to Spotify and YouTube Music:** bring your likes and playlists with you.
- **A redesigned Home** with Infinity mix and full-screen Reels.
- **An Apple Music style player**, new backgrounds and swipe to change songs.
- **Lyrics translated on your phone**, and Urdu and Hindi in English letters.
- **MuseCharts, Fresh Drops and every category page, rebuilt.**
- **Stronger sound tools:** parametric equalizer, per-headphone profiles and a rebuilt crossfade.

See the [release notes](https://github.com/Panduu3163/Muse_Flow/releases/latest) for everything.

## 🎧 Features

| Area | What you get |
| :--- | :--- |
| **Listening** | Background play, queue with Play next, shuffle and repeat, playback speed, sleep timer, widget, Quick Settings tile, resume where you paused |
| **Home** | Speed dial, Daylist and Daily Mixes, On repeat, Radar for followed artists, Rediscover, mood chips, Infinity mix and Reels |
| **Player** | Apple Music style or classic player, five backgrounds, moving artwork, seek bar styles, swipe to change songs, ambient mode |
| **Lyrics** | Several sources, word-by-word timing, soft wipe and other animations, offline translation or your own Groq, Gemini or OpenRouter key, lyric cards |
| **Sound** | Graphic and parametric equalizer, AutoEQ import, profiles per speaker or headphones, bass boost, crossfeed, stereo widener, loudness levelling, crossfade |
| **Discover** | Search by text or voice, MuseCharts for 69 countries, Fresh Drops, moods, genres and languages, artist and album pages |
| **Library** | Likes, playlists and folders, saved albums, followed artists, on-device files, history, stats and Wrapped |
| **Offline** | Downloads with retry, one progress notification, cover art, separate cache cleanup |
| **Bring your music** | YouTube Music and Spotify sign-in; Spotify export, Google Takeout, CSV, M3U and public links |
| **Privacy** | Private session, snooze a song, block an artist, no ads and no MuseFlow account |
| **Backup** | Preview before restoring, restore during setup, automatic copies, folders and downloads list included |
| **Look** | Light, Dark, AMOLED and black-and-white themes, several fonts or your own, large text, reduced motion |

Lyrics, charts and online playback depend on outside services. Listen together is coming soon.

## 📦 Installation

1. Download **`MuseFlow-2.0-Beta.apk`** from [Releases](https://github.com/Panduu3163/Muse_Flow/releases/latest).
2. Open it on your phone and allow the install when Android asks. Android 7.0 or newer is required.
3. Updating? Install over your current **MuseFlow Beta** to keep your data.

> [!TIP]
> Before a big update, export a backup with **Include listening history** and **Include app settings** switched on. Backups don't contain the downloaded audio itself, but MuseFlow can download those songs again.

## 🔒 Accounts and privacy

- Signing in is optional. You sign in on Google's or Spotify's own page.
- Spotify and YouTube Music sign-ins are **unofficial**. MuseFlow isn't made or endorsed by either, and they can stop working if those services change.
- Sign-ins are stored encrypted on your phone and left out of backups.
- MuseFlow does not host music and is not an official YouTube service.

## 🛠️ Building from source

> [!NOTE]
> The source in this repository is version **1.8**. The 2.0 source is not published here yet, so building it gives you the 1.8 app. For 2.0, use the APK from [Releases](https://github.com/Panduu3163/Muse_Flow/releases/latest).

You need JDK 21 and compile SDK 37.1. The steps for signing and build variants are in [BUILDING.md](docs/BUILDING.md).

```sh
./gradlew testDebugUnitTest lintDebug assembleDebug --no-daemon --max-workers=1
```

MuseFlow is written in **Kotlin** with **Jetpack Compose** for the interface, **Media3** for playback, and **Room** and **DataStore** for data kept on your phone. The included InnerTube module and NewPipeExtractor resolve online music.

## ✅ Testing

The 2.0 Beta (build 81) passed **863 automated tests** with **zero lint errors**, and was checked on an Android 16 emulator and a real phone. Other Android versions, accessibility and battery use still need wider testing.

## 🤝 Contributing and support

- Found a bug? [Open an issue](https://github.com/Panduu3163/Muse_Flow/issues/new/choose) with your Android version, MuseFlow build and the steps to reproduce it. Remove private details from screenshots and logs.
- Want to help? Read [CONTRIBUTING.md](CONTRIBUTING.md).
- Security problem? Report it privately as described in [SECURITY.md](SECURITY.md).

## 🙏 Credits and license

- **[Echo Music](https://github.com/EchoMusicApp/Echo-Music)** (GPL-3.0): the Spotify sign-in and library are adapted from it, and MuseFlow's glass design follows its work. Echo Music in turn credits **[Vivi Music](https://github.com/vivizzz007/vivi-music)** for the sign-in method.
- **[Metrolist](https://github.com/MetrolistGroup/Metrolist)**, **[SimpMusic](https://github.com/maxrave-dev/SimpMusic)**, **[NewPipeExtractor](https://github.com/TeamNewPipe/NewPipeExtractor)** and **[zemer-cipher](https://github.com/ZemerTeam/zemer-cipher)** for open-source work and research.
- **[Better Lyrics](https://github.com/better-lyrics/better-lyrics)** and **[LRCLIB](https://lrclib.net)** for lyrics.
- **[Phosphor Icons](https://phosphoricons.com)** (MIT).

MuseFlow is licensed under [GPL-3.0](LICENSE). Adapted parts and libraries keep their own licenses; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

---

<div align="center">

Made by **Mynul Kabir Nayem** · [@Panduu3163](https://github.com/Panduu3163)

If you enjoy MuseFlow, a ⭐ helps a lot.

</div>
