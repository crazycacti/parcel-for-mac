# Parcel for Mac

A menu bar app that lists pending updates on macOS and installs the ones it can, in the background.

This repository holds signed and notarized builds of Parcel. The source code is not public.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/updates-dark.png">
  <img src="docs/updates-light.png" alt="Parcel's menu bar panel listing macOS, app, App Store and Homebrew updates" width="380">
</picture>

## Features

- Checks four sources:
  - Homebrew formulae and casks
  - App Store apps, through `mas`
  - macOS updates, from `softwareupdate`
  - apps that update themselves with Sparkle
- Installs Homebrew and App Store updates from the menu bar: everything at once, one source, or one row.
- Asks for a password or an answer in the panel when a tool needs one, and never writes the password to the output log.
- Warns before updating apps that are open and may quit.
- Skip This Version hides one update until a newer version comes out.
- Click an update to see its description and links to what's new.
- Checks on a schedule (every 1 to 24 hours), after wake and when the network comes back. On Low Data Mode or an expensive network, scheduled checks skip the Homebrew index update and use cached appcasts.
- Sends no telemetry and turns off Homebrew analytics for the commands it runs.

## Requirements

- macOS 15 or later
- [Homebrew](https://brew.sh) for Homebrew updates
- [mas](https://github.com/mas-cli/mas) for App Store updates; Parcel offers to install it with Homebrew

## Install

With Homebrew:

```bash
brew install crazycacti/tap/parcel
```

Or download `Parcel-<version>.dmg` from the [latest release](https://github.com/crazycacti/parcel-releases/releases/latest), open it and drag Parcel to Applications.

Parcel runs in the menu bar. To start it at login, open Settings from the panel's menu and turn on Start at login.

## License

MIT. See [LICENSE](LICENSE).
