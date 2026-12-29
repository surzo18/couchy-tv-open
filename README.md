# Couchy TV Open

<p><img src="./docs/stack/kotlin.svg" alt="Kotlin" height="32"> <img src="./docs/stack/android.svg" alt="Android TV" height="32"> <img src="./docs/stack/jetpackcompose.svg" alt="Jetpack Compose" height="32"> <img src="./docs/stack/jellyfin.svg" alt="Jellyfin" height="32"> <img src="./docs/stack/gradle.svg" alt="Gradle" height="32"></p>

Turn an Android TV or Google TV into a home screen you can navigate with a remote. Launch a favorite app, pick up a Jellyfin episode or change the background without opening a settings panel.

**[Download the APK](https://github.com/surzo18/couchy-tv-open/releases/latest)** · [Install](#install) · [Gallery](docs/GALLERY.md) · [User guide](docs/USER-GUIDE.md) · [Build and tests](docs/TESTING.md)

![Couchy TV Open home with an original abstract background](docs/screenshots/home-aurora.png)

*Example setup: seven installed apps, optional news and weather, a memory card, and Now playing. [Screenshot details](docs/GALLERY.md).*

## About this edition

I maintain Couchy TV Open as an independent edition of [Couchy Launcher](https://github.com/conreo/couchy-launcher). It has a separate application ID, three original 4K video loops and procedural sound effects. Personal photos, commercial soundtrack packs and publisher feed presets are excluded.

Two decisions shape the experience on a TV:

- **Wallpaper playback.** Rotation uses a single video decoder during transitions and bounded buffering. The timer follows the launcher lifecycle. [Release notes](CHANGELOG.md)
- **Local configuration.** Settings and imported media stay on the device. Jellyfin connects to the server you choose. Its TV client handles video playback. [Architecture](docs/ARCHITECTURE.md)

```mermaid
flowchart LR
    Remote[TV remote] --> Home[Compose home screen]
    Home --> Apps[Installed apps]
    Home --> Media[Local media]
    Home --> Link[Jellyfin integration]
    Link --> Server[Jellyfin server]
    Link --> Player[Jellyfin TV client]
```

[Feature reference](docs/FEATURES.md) · [Edition profiles](docs/DISTRIBUTIONS.md) · [Licenses](LICENSING.md)

## What you can do

| Area | Features |
|---|---|
| Home | Reorder favorites, open installed apps and available HDMI inputs, return to the previous app, use an uncluttered idle view. |
| Wallpapers | Import video, edit names and categories, shuffle eligible backgrounds or keep the last one on wake, match accent colors, or enable gentle two-minute automatic changes. |
| Music | Import your audio, edit metadata, assign shuffled tracks to backgrounds, fade track edges, control compatible external players. |
| Jellyfin | Quick Connect, reconnect in the UI, continue watching, next episodes, random picks and favorites, season/episode navigation. Playback opens the Jellyfin TV client. |
| News | Add your own HTTPS RSS/Atom feeds; source colors, filtering, summaries, pictures when provided and a shuffled ticker. No feeds enabled initially. |
| Weather | Choose a city, see daily and hourly conditions, switch units or hide the widget. Open-Meteo service conditions apply. |
| New releases | Choose optional series and cinema sources, then browse dates, artwork, descriptions, available ratings and trailer links. All sources start disabled; coverage and provider terms vary. |
| Memories | Import photos/video, organize albums, edit captions, select screensaver albums and enable occasional memory cards. No personal albums included. |
| Games | Road crossing and side-view scooter games with local progress, unlocks, challenges, increasing difficulty and original synthesized sound effects. |
| Setup and help | Eight-step onboarding, Slovak and English, topic-based help, settings, bounded diagnostics and offline license notices. |

## Gallery

These are actual emulator captures of this public edition, using only its original demo media. There are no personal account credentials or downloaded movie/anime artworks in the gallery. Installed-app icons identify actual apps on the test device; those apps are not included in this project.

| Wallpaper library | System settings |
|---|---|
| ![Three original demo video backgrounds](docs/screenshots/wallpapers.png) | ![System settings and language selection](docs/screenshots/system.png) |

| Music settings | First-run setup |
|---|---|
| ![Import and configure your own music](docs/screenshots/music.png) | ![Optional first-run setup](docs/screenshots/setup.png) |

| Help | Diagnostics |
|---|---|
| ![Topic-based help](docs/screenshots/help.png) | ![Local diagnostic overview](docs/screenshots/diagnostics.png) |

See [the gallery and screenshot provenance](docs/GALLERY.md) for more backgrounds and game views.

## Requirements and compatibility

| Requirement | Details |
|---|---|
| OS | Android TV / Google TV **Android 10+ (API 29)** with Leanback support. Not an APK for other TV operating systems. |
| Input | Remote with directional pad, OK and Back. |
| Display | Layout smoke-tested at 720p, 1080p, UHD and a compact/high-density setting. Overscan and manufacturer layouts may vary. |
| Storage | Reserve about **250 MB** for the app, updates and initial data; this is a planning allowance, not a measured installation minimum. Imported media needs extra space. |
| Live video | A decoder supporting the selected file's codec, resolution and bitrate. Included loops are 3840×2160 H.264 at 24 fps. Use a static background if playback is not smooth. |
| RAM/CPU | No reliable cross-device minimum has been established. Emulator results are not a performance guarantee for a TV. |
| Network | Optional for local games/media; required for configured news, forecasts, TVmaze and reachable Jellyfin servers. |

HDMI names and input switching, Home remapping, picture/sound shortcuts and external playback controls depend on the TV and other apps. A streaming box may not expose the television's HDMI ports. **Keep the original system launcher enabled.**

The UI supports Slovak and English, including game menus and dynamic counts. User titles and provider content retain their original language. Service content is not automatically translated. Weather has an integrated provider, not a general provider plug-in editor. There is no remote administration website.

## Install

1. Download the signed APK and checksums from [Releases](https://github.com/surzo18/couchy-tv-open/releases). See [release verification](RELEASE.md).
2. Sideload through your preferred installer, or run `adb -s YOUR_DEVICE install -r PATH_TO_DOWNLOADED_APK`. Replace both placeholders with the device serial and the path to the APK you just downloaded.
3. Open **Couchy TV Open** and finish the wizard. Optional steps can be skipped. Choose a city and your own feeds/media only if wanted.
4. Enable the optional Home accessibility service or select the default Home app where the TV supports it. Notification access is optional for external-player controls.

Package ID: `io.github.surzo18.couchytv`. This public edition has its own app identity and does not migrate accounts or personal libraries from other builds. Settings survive updates with the same signing key; uninstalling/clearing data removes them.

## Build

```sh
git clone https://github.com/surzo18/couchy-tv-open.git
cd couchy-tv-open/android
# JDK 17+, Android SDK platform 34 and build tools 34.0.0
bash gradlew :app:assembleDebug :app:testDebugUnitTest :app:lintDebug
```

On Windows use `gradlew.bat`. Set `ANDROID_HOME` and `JAVA_HOME`. Git LFS is not required. [Testing instructions](docs/TESTING.md) cover emulator-only UI checks, instrumentation and public-content auditing; [architecture](docs/ARCHITECTURE.md) explains the source layout.

## Privacy, content and licensing

No analytics service, account backend or personal album is included. Online features contact the providers you use; optional permissions are explained in [PRIVACY.md](PRIVACY.md).

Source code is **GPL-3.0-only**. Original generated demo media are **CC0-1.0**; the couch icon, font and libraries have their own documented licenses. See [attribution](THIRD-PARTY-NOTICES.md), [media provenance](MEDIA-LICENSE.md) and [service conditions](SERVICES.md). The free hosted weather API is for non-commercial use; commercial distributions must arrange a suitable service or disable that integration. Code licensing does not grant rights to imported movies, music or publisher content.

This is a community project, not affiliated with device manufacturers or the services it integrates. Report bugs through [Issues](https://github.com/surzo18/couchy-tv-open/issues), security concerns through [SECURITY.md](SECURITY.md), and changes through [CONTRIBUTING.md](CONTRIBUTING.md).
