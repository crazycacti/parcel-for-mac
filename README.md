<p align="center">
  <img src="docs/icon.png" alt="" width="128" height="128">
</p>

<h1 align="center">Parcel for Mac</h1>

<p align="center">
  Every pending update on your Mac in one menu bar panel, installed in the background.
</p>

<p align="center">
  <a href="https://github.com/crazycacti/parcel-for-mac/releases/latest">Download</a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/updates-dark.png">
    <img src="docs/updates-light.png" alt="Parcel's menu bar panel listing macOS, app, App Store and Homebrew updates" width="380">
  </picture>
</p>

## Install

```bash
brew install crazycacti/tap/parcel
```

Or download the disk image from the [latest release](https://github.com/crazycacti/parcel-for-mac/releases/latest), open it and drag Parcel to Applications.

Parcel lives in the menu bar. To start it at login, open Settings from the panel's menu and turn on Start at login.

## What it does

- Checks four sources:
  - Homebrew formulae and casks
  - App Store apps, through [mas](https://github.com/mas-cli/mas)
  - macOS updates
  - apps that update themselves with Sparkle
- Installs Homebrew and App Store updates from the panel: everything at once, one source, or one row.
- Shows the current package, how many are done and about how much time is left, based on your earlier runs.
- Asks for your password or an answer in the panel when a tool needs one, and never writes the password to the output log.
- Warns before updating apps that are open and may quit.
- Click an update to see its description and what's new.
- Skip This Version hides one update until a newer version comes out.
- Checks on a schedule, after wake and when the network comes back. On Low Data Mode, scheduled checks use cached data.
- Settings lets you turn each source off, keep open apps running during Homebrew updates, keep old versions, and hide the menu bar count.
- Updates itself from this repository's releases. Turn that off in Settings.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/installing-dark.png">
    <img src="docs/installing-light.png" alt="Homebrew updates installing in the panel, with a progress bar and the time remaining" width="380">
  </picture>
</p>

## Requirements

- macOS 15 or later
- [Homebrew](https://brew.sh) for Homebrew updates
- mas for App Store updates; Parcel offers to install it

## Privacy

Parcel sends no telemetry and has no account. It turns off Homebrew analytics for the commands it runs, and connects only to Homebrew, the App Store, Apple Software Update, the update feeds of apps you have installed, and this repository for its own updates.

## Feedback

Found a bug or want something added? [Open an issue](https://github.com/crazycacti/parcel-for-mac/issues).

## License

MIT. See [LICENSE](LICENSE).
