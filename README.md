# RadioFlow

![RadioFlow](docs/RadioFlow%20-%20Full%20App%20Logo%20%28Dark%20Background%29.png)

**Internet radio from your Mac keyboard.** RadioFlow is an Alfred workflow for finding, saving, and playing internet radio stations without opening a separate radio app.

It runs in [Alfred](https://www.alfredapp.com/) and uses [mpv](https://mpv.io/) to play live streams.

![RadioFlow in Alfred on a MacBook, showing favourite stations after typing rd](docs/RadioFlow%20-%20Promo%20Image%201.png)

## On this page

- [What it does](#what-it-does)
- [Requirements](#requirements)
- [Install RadioFlow](#install-radioflow)
- [Use RadioFlow](#use-radioflow)
- [Station discovery and favourites](#station-discovery-and-favourites)
- [Track information](#track-information)
- [Recording](#recording)
- [Menu bar shortcut](#menu-bar-shortcut)
- [Back up or restore your data](#back-up-or-restore-your-data)
- [Version history](#version-history)
- [Website and help](#website-and-help)

## What it does

- Find stations by name and browse stations near you.
- Save stations to favourites, group saved stations into folders, and choose how favourites appear.
- Play and stop live radio from Alfred.
- See track details when a station provides them, then search music services for the track.
- Rename stations and use custom station logos.
- Record a live station as an MP3. Recording is off until enabled in Settings.
- Set a sleep timer to stop the radio after a chosen duration.
- Back up and restore your stations, logos, favourites, and settings.
- Optionally add a menu bar shortcut for opening or hiding Alfred.

## Requirements

- A Mac running macOS.
- [Alfred](https://www.alfredapp.com/) with a [Powerpack licence](https://www.alfredapp.com/powerpack/) to use workflows.
- [mpv](https://mpv.io/) to play live radio streams.
- [FFmpeg](https://ffmpeg.org/) if you want to record stations.

Install mpv with [Homebrew](https://brew.sh/). Add FFmpeg if you plan to record:

```sh
brew install mpv ffmpeg
```

## Install RadioFlow

1. Download [RadioFlow 0.3.0](https://github.com/otglotv22/radioflow/releases/download/v0.3.0/RadioFlow.alfredworkflow).
2. Open the downloaded file and confirm the import in Alfred.
3. Open Alfred, type `rd`, and choose a station.

If Alfred doesn’t recognize the `rd` keyword, check that RadioFlow appears in Alfred Preferences and that your Powerpack licence is active.

## Use RadioFlow

| Type in Alfred | What it does |
| --- | --- |
| `rd` | Open RadioFlow and browse or search your favourite stations. |
| `rd all` | Browse stations near your location. Location is inferred from your internet connection. |
| `rd saved` | Browse all stations saved in RadioFlow. |
| `rd track` | View the current track and search for it on your chosen music services. |
| `rd sleep` | Open the sleep timer. Enter a duration such as `70`, `1hr`, or `1hr 30 min`. |

Choose a station to open its options. Select the play action to start it; the main `rd` view then shows the station currently playing. Select **Stop radio** to stop the live stream.

### Station discovery and favourites

Browse nearby stations with `rd all`, or type a station name after `rd` to search. Add a station to favourites from its options. Use `rd saved` to browse your complete saved-station list, create folders, and move stations into folders. In Settings → Favourite list, choose the order used by the main `rd` list and open **Reorder favourites** to arrange them manually. Folder browsing follows the selected favourite order; use that folder’s settings to set a custom order for its stations.

### Track information

RadioFlow displays track information when a station includes it in its stream metadata. Some stations don’t send track details, so information may be unavailable. In Settings, choose which music-search services appear and change their order.

### Recording

Enable recording in Settings. When a station is playing, choose **Record Radio** to start recording. RadioFlow saves the recording as an MP3 in your chosen folder. Install FFmpeg for recording support.

### Menu bar shortcut

Enable **Add RadioFlow to menu bar** in Settings. On first use, macOS asks for permission to send the Escape key to Alfred so the menu bar item can hide it. Allow **RadioFlow Menu Bar** under **System Settings → Privacy & Security → Device Control and Data Access**. The helper app is saved at `~/Applications/RadioFlow Menu Bar.app`.

### Back up or restore your data

Open **Settings** from the main `rd` menu. Choose **Back up RadioFlow** to export your stations, station logos, favourites, folders, custom station ordering, and preferences. Choose **Import a backup** to restore an exported `.radioflowbackup` file. This is a RadioFlow backup file, not a ZIP archive.

## Version history

### 0.3.0

- Record a live station as an MP3, with recording controls and a selectable save folder.
- Add an optional RadioFlow menu bar shortcut for Alfred.
- Use a dedicated helper and native keyboard events for more reliable menu bar show and hide.
- Set a sleep timer that continues after Alfred closes.
- Group saved stations into folders and reorder stations within each folder.
- Choose and manually reorder the favourites shown in the main `rd` list.
- Back up and restore folders and custom station ordering.

### 0.2.0

- Discover stations near you and search for stations online.
- Rename stations, set custom logos, and manage favourites.
- View track information and search music services.
- Configure favourite-list and track-search preferences.
- Back up and restore RadioFlow data.

## Website and help

- [RadioFlow website](https://radioflow-website.radioflow.workers.dev/)
- [Download RadioFlow](https://radioflow-website.radioflow.workers.dev/download)
- [Help and guides](https://radioflow-website.radioflow.workers.dev/help)
