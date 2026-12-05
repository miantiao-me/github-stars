---
project: Rayon
stars: 2426
description: |-
    Native macOS SSH terminal, SFTP, and live server monitor built on Ghostty.
url: https://github.com/mizorewww/Rayon
---

<p align="center">
  <img src="./Resources/Icon.png" width="128" height="128" alt="Rayon's app icon">
</p>

# Rayon

**English** · [简体中文](./README.zh-Hans.md) · [繁體中文](./README.zh-Hant.md)

A native macOS app for the Linux and macOS servers you look after: an SSH terminal
built on [Ghostty](https://ghostty.org), SFTP file transfer, code editor, live resource
monitor and remote desktop, side by side for every server.

[![License](https://img.shields.io/badge/license-MIT-blue)](./LICENSE)
![Platform](https://img.shields.io/badge/platform-macOS%2015%2B-lightgrey)
![Swift](https://img.shields.io/badge/Swift-6.2-orange)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./Resources/Screenshots/home-dark.jpg">
  <img alt="Rayon on macOS showing Quick Connect and the sidebar over a translucent desktop backdrop." src="./Resources/Screenshots/home-light.jpg">
</picture>

## Install

```sh
brew install --cask mizorewww/tap/rayon          # Stable
brew install --cask mizorewww/tap/rayon@nightly  # Nightly
```

Requires macOS 15 or later. Universal, signed and notarized, or download the disk image
from [Releases](https://github.com/mizorewww/Rayon/releases).

## Features

- **Terminal, Files, Editor, Monitor and Desktop** for every server, with a toolbar switcher between them.
- **Native Ghostty terminal**: GPU rendering, 600+ themes, translucent background and visual settings ([Ghostty config coverage](Foundation/RayonTerminal/CONFIGURATION.md)).
- **Quick Connect, ProxyJump & Cloudflare Access**: connect via `user@host:port`, a saved server name or full `ssh` command, and reach Cloudflare Tunnel hosts without installing `cloudflared`.
- **Agentless server monitor** for Linux and macOS: CPU, memory, disks, network and NVIDIA GPUs, plus a menu bar monitor.
- **Remote desktop** over VNC and UU Remote.
- **Shared identities, batch snippets, port forwarding, folders** and optional **iCloud Sync**.
- **iPhone and iPad app** sharing the same terminal, store and settings, built from source.

## Build from source

Requires Xcode 26 or later (Swift 6.2).

```sh
git clone https://github.com/mizorewww/Rayon.git
cd Rayon
bash Workflow/Scripts/install-macos.sh   # Release build, installed to /Applications
```

Or open `App.xcworkspace` and run the **Rayon** scheme on a Mac or an iOS 18+ destination.
Signing for iCloud sync is covered in [docs/icloud-sync.md](docs/icloud-sync.md).

## Contributing

Issues and pull requests are welcome at [mizorewww/Rayon](https://github.com/mizorewww/Rayon/issues). Run the test suite before submitting:

```sh
make test
```

## License

[MIT](./LICENSE). Third-party licenses are listed in [Resources/LICENSE](./Resources/LICENSE).

