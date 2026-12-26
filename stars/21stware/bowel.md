---
project: bowel
stars: 1648
description: |-
    Native mihomo (Clash Meta) client for macOS, Windows, Linux & Android: GPU-rendered Go UI, no Electron or WebView. Rules, TUN, gateway mode, CLI/TUI and a built-in MCP server.
url: https://github.com/21stware/bowel
---

<p align="center">
  <img src="site/icon.png" width="112" alt="Bowel">
</p>

<h1 align="center">Bowel</h1>

<p align="center">
Bowel is a <a href="https://github.com/MetaCubeX/mihomo">mihomo</a> (Clash Meta) client for macOS, Windows, Linux and Android: a native app, not Electron or a WebView.
</p>

<p align="center">
  <a href="https://github.com/21stware/bowel/releases/latest"><b>Download</b></a> ·
  <a href="https://bowel.dev/">Website</a> ·
  <a href="https://bowel.dev/en/docs/">Docs</a> ·
  <a href="https://t.me/+BI3KVgBn7SE3YjVh">Telegram</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.tr.md">Türkçe</a>
</p>

<p align="center">
  <a href="https://github.com/21stware/bowel/releases/latest"><img src="https://img.shields.io/github/v/release/21stware/bowel?label=release" alt="Latest release"></a>
  <a href="https://github.com/21stware/bowel/releases"><img src="https://img.shields.io/github/downloads/21stware/bowel/total?label=downloads" alt="Downloads"></a>
</p>

<p align="center">
  <a href="https://willingforce.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/willingforce/banner-dark.png">
      <img src="assets/willingforce/banner.png" width="440" alt="Operated by willingforce">
    </picture>
  </a>
  <br>
  <sub>Operated by Willingforce LLC (<a href="https://willingforce.com">https://willingforce.com</a>)</sub>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="site/shots/home-en-dark.webp">
    <img src="site/shots/home-en.webp" width="880" alt="Bowel main window">
  </picture>
</p>

The interface is built in Go and rendered directly via the GPU, with no WebView, on the desktop and on Android alike. Phones, tablets and TVs get layouts of their own, with the same cards and skins.

## What's different

- **A node for each purpose.** AI services, streaming, development and the rest are separate routes, each with its own node, chosen by hand or by speed.
- **Clash configs as they are.** Subscription links, node links, QR codes and complete Clash or mihomo configs, which can keep their own groups and rules.
- **Built for developers' machines.** On macOS and Linux, Docker, the terminal and Git are set up in one click; npm, pip, Go and Cargo mirrors are measured and switched; the LAN, Tailscale and company VPNs go direct.
- **A command line, a TUI and a daemon.** `bowel` drives the running app, with `--json` for scripts; `bowel tui` works over SSH; `bowel daemon` runs with no window.
- **An MCP server for agents.** Claude Code and other agents read the state and troubleshoot connections, and ask you before they change anything.
- **Gateway mode.** One computer carries the TVs and consoles on the LAN.

## Features

The screenshots are from macOS.

### Routes
Route traffic by purpose, and select exit nodes manually or automatically by speed. How groups, test sites and the download test work: [Route groups and nodes](https://bowel.dev/en/docs/routes/).

<img src="site/shots/routes-en.webp" width="880" alt="Routes">

### Connections
Inspect the app, destination, rule, exit, and speed for each connection, or reroute domains on the fly.

<img src="site/shots/activity-en.webp" width="880" alt="Connections log">

### Providers
Import subscription links, node URLs, Clash or mihomo YAML configs, or QR codes, with data usage and expiry shown for each source.

<img src="site/shots/providers-en.webp" width="880" alt="Providers">

### Menu bar
Toggle system proxy takeover, switch proxy modes, and pick the node for traffic no rule matches from the menu bar, or from the system tray on Windows and Linux. On Omarchy, pin Bowel's icon in the bar's tray, or it stays folded in the tray's drawer.

<img src="site/shots/panel-en.webp" width="300" alt="Menu bar panel">

### Skins
Skins change the look of the whole interface. In Settings > Appearance, press one in the [skin gallery](https://bowel.dev/skins/) to download it, and press it again to put it on; more than twenty are there, some made by the community. Or describe one to Claude Code or another agent: it writes the skin, shows it to you and puts it on, with nothing but the installed app ([how](skins/README.md)).

<table>
  <tr>
    <td><img src="site/shots/skin-broadsheet-en.webp" alt="Broadsheet"><br><sub>Broadsheet</sub></td>
    <td><img src="site/shots/skin-phosphor-en.webp" alt="Phosphor"><br><sub>Phosphor</sub></td>
    <td><img src="site/shots/skin-neon-en.webp" alt="Neon"><br><sub>Neon</sub></td>
  </tr>
  <tr>
    <td><img src="site/shots/skin-blueprint-en.webp" alt="Blueprint"><br><sub>Blueprint</sub></td>
    <td><img src="site/shots/skin-sakura-en.webp" alt="Sakura"><br><sub>Sakura</sub></td>
    <td><img src="site/shots/skin-paper-en.webp" alt="Paper"><br><sub>Paper (default)</sub></td>
  </tr>
  <tr>
    <td><img src="site/shots/skin-shanshui-en.webp" alt="Shanshui"><br><sub>Shanshui</sub></td>
    <td><img src="site/shots/skin-celadon-en.webp" alt="Celadon"><br><sub>Celadon</sub></td>
    <td><img src="site/shots/skin-dunhuang-en.webp" alt="Dunhuang"><br><sub>Dunhuang</sub></td>
  </tr>
  <tr>
    <td><img src="site/shots/skin-dusk-en.webp" alt="Dusk"><br><sub>Dusk</sub></td>
    <td><img src="site/shots/skin-aurora-en.webp" alt="Aurora"><br><sub>Aurora</sub></td>
    <td><img src="site/shots/skin-obsidian-en.webp" alt="Obsidian"><br><sub>Obsidian</sub></td>
  </tr>
  <tr>
    <td><img src="site/shots/skin-riso-en.webp" alt="Riso"><br><sub>Riso</sub></td>
    <td><img src="site/shots/skin-mrrobot-en.webp" alt="Mr. Robot"><br><sub>Mr. Robot</sub></td>
    <td><img src="site/shots/skin-machine-en.webp" alt="The Machine"><br><sub>The Machine</sub></td>
  </tr>
  <tr>
    <td><img src="site/shots/skin-samaritan-en.webp" alt="Samaritan"><br><sub>Samaritan</sub></td>
    <td><img src="site/shots/skin-christmas-en.webp" alt="Christmas"><br><sub>Christmas</sub></td>
  </tr>
</table>

### Other
- **Custom rules**: Route specific domains, keywords, IP ranges, or GeoSite and GeoIP lists, and test where addresses go; a rule pasted in mihomo's syntax works too; on macOS, Windows, Linux and Android 10 or later, route by application too: add an App rule to a route group and all of that app's connections go through it.
- **Service packs**: Import everything one service needs at once: its sites, rule sets, apps and the exit it asks for. Add one from the reviewed [pack gallery](packs/) (Notion, Figma, Slack and Linear so far), a link or a file; nothing is added before you confirm, and rules update daily. A group pack brings a route group with several services in it. See [Service packs](https://bowel.dev/en/docs/routes/#service-packs).
- **Block QUIC**: Refuse one route group's QUIC (UDP 443), so its sites and apps fall back to TCP through the same node, which is often steadier when a node throttles or drops UDP. `bowel route quic ai on` does the same.
- **Measured exit locations**: Verify true exit locations through Cloudflare trace.
- **Gateway mode** (macOS, Linux; Windows without automatic addresses): Turn this computer into a LAN gateway for devices like TVs and consoles. The full guide, for people and agents, is [docs/gateway.md](docs/gateway.md).
- **TUN** (macOS, Windows, Linux): Intercept traffic from applications that ignore system proxy settings.
- **Developer tools** (macOS, Linux): Docker, the terminal and Git ignore the system proxy. Bowel lists which ones aren't connected, writes their own config in one click, and removes it cleanly when you undo.
- **Download sources**: Measures the official source and each mirror for npm, pip, Go and Cargo, and switches in one click. When the current source stops answering, one click moves you to the fastest one that does, or sends it through a node again.
- **Private networks**: Addresses on your LAN, Tailscale and company VPN go direct automatically, in global mode too.
- **Exit lock**: Lock a route group, such as AI, from its page on the board: its traffic then only goes through a node, and is cut rather than sent direct when no node can carry it, in global and direct mode and with takeover off too. Once Bowel quits, nothing is refused. `bowel route lock ai` does the same. What it holds with and without TUN, and on Android: [Takeover, TUN and the exit lock](https://bowel.dev/en/docs/takeover/#exit-lock).
- **MCP**: Built-in MCP server for Claude Code and other agents to read status and troubleshoot connections. It asks you before changing settings by default, and only you can let agents change them without asking: in Settings > MCP, or with `bowel settings set mcpPolicy allow` at your own terminal, where you type `allow` to confirm. The command below is for macOS; on Windows and Linux, use the path of the Bowel program.
  ```bash
  claude mcp add --scope user bowel -- /Applications/bowel.app/Contents/MacOS/bowel mcp
  ```
- **Settings and languages**: Searchable settings (⌘F); English, Simplified Chinese, Traditional Chinese and Japanese; light and dark.

## Install

macOS, with [Homebrew](https://brew.sh):

```bash
brew install --cask 21stware/tap/bowel
```

Windows, in PowerShell:

```powershell
irm https://github.com/21stware/bowel/releases/latest/download/install.ps1 | iex
```

Debian, Ubuntu and Fedora. This adds a signed package repository, so `apt` or `dnf` updates Bowel from then on:

```bash
curl -fsSL https://21stware.github.io/packages/install.sh | sh
```

A server, NAS or router with no screen, in Docker (amd64, arm64, armv7): the image is `ghcr.io/21stware/bowel`, and `oboochin/bowel` on Docker Hub, where NAS interfaces search. Then `docker exec -it bowel bowel tui`; TUN, gateway mode, compose files, Synology and Unraid, and MCP for agents are in [docs/docker.md](docs/docker.md):

```bash
docker run -d --name bowel --restart unless-stopped -p 7899:7899 -v bowel:/data \
  -e BOWEL_SUBSCRIPTION='<subscription URL>' ghcr.io/21stware/bowel
```

Or download the file for your platform from [Releases](https://github.com/21stware/bowel/releases/latest):

| Platform | File | Needs |
| --- | --- | --- |
| macOS | `bowel-<version>-arm64.dmg`, or `-amd64.dmg` for Intel | macOS 13 or later, Apple silicon or Intel |
| Windows | `bowel-setup-<version>-amd64.exe` or `-arm64.exe` | x64 or Arm64 |
| Linux | `bowel_<version>_<arch>.deb`, `bowel-<version>-1.<rpm arch>.rpm` or `bowel-<version>-linux-<arch>.tar.gz` | amd64 or arm64 |
| Android | `bowel-<version>-android-arm64.apk`, or `-armv7.apk` for 32-bit TV boxes | Android 8.0 or later, arm64 or armv7 |

- **macOS**: Drag Bowel into Applications. The app is signed with a Developer ID and notarized by Apple.
- **Windows**: Run the installer. It isn't code-signed, so Windows may warn you before it runs.
- **Linux**: Install the `.deb` or `.rpm`. For a user install in `~/.local`, download `install.sh` and the `.tar.gz` from the same release, then run `sh install.sh bowel-<version>-linux-<arch>.tar.gz` without unpacking the archive. This is separate from the package-repository script above.
- **Android**: Install the APK, allowing your browser to install apps if asked. It installs over an older Bowel and keeps its settings and Providers. Android asks for VPN permission the first time you connect.
- **iOS**: Not released yet.

Then add a provider (a subscription URL, node links or a QR code) and turn on takeover: [Install and get started](https://bowel.dev/en/docs/install/#first-steps).

Some features depend on the platform:

| | macOS | Windows | Linux | Android |
| --- | --- | --- | --- | --- |
| Takeover | System proxy or TUN | System proxy or TUN | System proxy (GNOME, KDE) or TUN | System VPN |
| Gateway mode | Yes | Manual only | Yes | No |
| Developer tools | Yes | No | Yes (zsh, bash) | No |
| Scan QR codes on the screen | Yes | Yes | Yes | No |
| Scan QR codes with the camera | Yes | No | No | Yes |
| MCP server | Yes | Yes | Yes | No |
| Command line and `bowel daemon` | Yes | Yes | Yes | No |
| Route by app (rules) | Yes | Yes, never run on a real machine by us | Yes | Android 10 or later |
| Apps that skip Bowel (exclusion list) | None | None | None | Yes |

Routing by app is a kind of rule in a route group (App), and on Android the exclusion list is something else: an app on it skips the VPN, where no rule reaches it. Both are in [Route groups and nodes](https://bowel.dev/en/docs/routes/#routing-by-app).

TUN asks for an administrator once, the first time you turn it on. What it asks on each system, and the system proxy on Linux desktops, are in [Takeover, TUN and the exit lock](https://bowel.dev/en/docs/takeover/); what each system has and lacks underneath is in [docs/platform-parity.md](docs/platform-parity.md).

## Questions

More, such as why the fastest node can't open ChatGPT, are in the [docs](https://bowel.dev/en/docs/faq/).

**Coming from Clash Verge Rev, Mihomo Party, FlClash, ClashX Meta or Clash for Windows?** Add the same subscription link under Providers, or import the config file. When a subscription or a file is a complete config with route groups and rules of its own, Bowel asks whether to route by them or only use its nodes. Only one client should take over the system proxy or TUN at a time, so quit the old one first.

**Which protocols does it support?** Those of the mihomo core: Shadowsocks, ShadowsocksR, VMess, VLESS (with Reality), Trojan, Hysteria and Hysteria2, TUIC, WireGuard, AnyTLS, Snell, Mieru, SOCKS5 and HTTP, from a subscription, a Clash config or node links such as `vless://`, `hy2://` and `trojan://`.

**Does Bowel collect any data?** No. It has no telemetry, no analytics and no account. Subscription links, nodes and settings stay in Bowel's data folder on your device, and nothing about them or your traffic is sent to the project. Updates are checked against this repository's releases.

**Is Bowel open source?** Its source is public, and you can read it and build it. Its license, the [PolyForm Noncommercial License 1.0.0](LICENSE), is not an OSI open-source license, though: Bowel is free for personal and other noncommercial use, and commercial use, such as work for a company, needs a [commercial license](#license).

## Command line

The same program is a command line for the running Bowel. On macOS, installing with Homebrew puts `bowel` in your `PATH`; otherwise it is `/Applications/bowel.app/Contents/MacOS/bowel`: link it into your `PATH` (`ln -s /Applications/bowel.app/Contents/MacOS/bowel /usr/local/bin/bowel`) or use the full path. Run without a command, it opens the app as before.

```bash
bowel status                      # the light, mode, takeover, each route's node, traffic
bowel on                          # take over (system proxy); bowel off puts it back
bowel mode global                 # rule | global | direct
bowel routes                      # routes and the node each uses
bowel route use ai auto           # choose a route's node, or auto
bowel nodes --test                # nodes with fresh delays
bowel providers add <url|file>    # also: list, update, remove, enable, disable
bowel rules add openai.com ai     # also: list, remove, test <address>
bowel conns --watch               # connections as they open and end
bowel logs -f --level warning     # follow the core's log
bowel settings set logLevel debug # also: list, get
bowel tun on                      # and: bowel gateway on
bowel tui                         # all of it on a full screen
bowel bar                         # a line a second for a status bar
```

Every command has `--help` with examples, and reading commands take `--json`. The full-screen `bowel tui`, `bowel bar` for waybar and other status bars, a proxy port per route group, exit codes, `bowel daemon` for running with no window, and what agents may do are in [docs/cli.md](docs/cli.md).

## Develop

Needs Go 1.27.3+ (`GOTOOLCHAIN=auto` fetches it). No Node or Bun.

```bash
./scripts/fetch-core.sh     # mihomo + GeoSite/GeoIP data into resources/
go tool mygo dev            # the app, rebuilt on every change
go tool mygo build          # bowel.app and a .dmg, signed but not notarized
./scripts/release.sh        # build, notarize and staple: use this for releases
CGO_ENABLED=0 go test ./... # includes tests that start the real core
./scripts/site-shots.sh     # re-render the README's and the website's screenshots (needs cwebp)
```

To build for Windows or Linux from any desktop system, fetch that platform's core first. The Windows installer also needs NSIS.

```bash
GOOS=linux GOARCH=amd64 ./scripts/fetch-core.sh
go tool mygo build -platform linux/amd64 .
```

The Android app is built with MyGo too, from the same code. It needs JDK 17 and the Android SDK, with `ANDROID_HOME` set and the NDK version that `mobile/android/build.sh` pins installed. The APK is written to `build/android/`; `-platform android/arm` builds the 32-bit one:

```bash
JNI_DIR=$PWD/internal/droidvpn/kotlin/src/main/jniLibs ./mobile/android/build.sh mihomo  # the core, for the VPN
GOOS=android ./scripts/fetch-core.sh            # the core's notices and the geo data
go tool mygo build -platform android/arm64 .
```

The iOS app, which isn't released, is built with MyGo from the same code as well, and needs Xcode. The core runs in a VPN tunnel built with gomobile, which the simulator can't run; the release workflow shows the device build:

```bash
go tool mygo build -platform ios/simulator .   # the app, for the simulator
./mobile/ios/build-tunnel.sh device            # the tunnel the core runs in, for a device
```

- How it works and where the code is: [docs/architecture.md](docs/architecture.md)
- The product's information architecture: [docs/product-ia.md](docs/product-ia.md)
- The website is static, in `site/`: pages written in English, with Traditional Chinese, Japanese and Korean in `scripts/site-i18n.json`. `python3 scripts/build-site.py --no-docs` builds the pages into `build/site/` without Node.js, and `python3 -m http.server -d build/site` serves them. Its docs are made from the Markdown in `docs/guide/` (and `docs/cli*.md`, `docs/gateway.md`) by the Fumadocs app in `docs-site/`, whose `pages.ts` lists them in order: with Node.js 22, `python3 scripts/build-site.py` writes the whole site to `build/site/`. Changes go live when they reach `main`. A change to how Bowel is used updates its page in `docs/guide/`, in both languages, in the same pull request.
- To release, set the version in `mygo.json` and push a matching tag, such as `v0.2.0`. GitHub Actions builds macOS, Windows, Linux and Android and publishes them as one release. iOS builds only when the workflow is run by hand, and isn't published.

Bowel was called Moho. The Go module is still `github.com/oboo/moho` and the bundle identifier `dev.moho.app`, which keeps macOS's camera and screen-recording permissions. On first launch the data in `~/Library/Application Support/Moho` moves to `…/bowel`.

## Credits

- [mihomo](https://github.com/MetaCubeX/mihomo): the proxy core, GPL-3.0. The released apps run it as a separate program and do not link it. On iOS, where the app isn't released yet, the VPN tunnel has to link it, so [the tunnel is under GPL-3.0 as well](TUNNEL-LICENSE.md).
- [MyGo](https://github.com/egoist/mygo): the native Go UI toolkit, on the desktop, Android and iOS.
- [Raise Sans](resources/windows/fonts/): the typeface of the Windows and Linux apps, made from [Figtree](https://github.com/erikdkennedy/figtree) and [Noto Sans SC](https://github.com/notofonts/noto-cjk), SIL OFL 1.1. The macOS and mobile apps use the system's fonts.

## Contributors

<a href="https://github.com/21stware/bowel/graphs/contributors"><img src="https://contrib.rocks/image?repo=21stware/bowel" alt="Contributors"></a>

## License

Bowel is licensed under the [PolyForm Noncommercial License 1.0.0](LICENSE), which allows noncommercial use only. Commercial licenses are issued by Willingforce LLC, which operates Bowel: write to [support@willingforce.com](mailto:support@willingforce.com) or [open an issue](https://github.com/21stware/bowel/issues).

Linux distributions, package repositories and app stores may build Bowel from source and distribute it, whether or not they are a business, under the [packaging exception](PACKAGING-EXCEPTION.md). Its users still get Bowel for noncommercial use only.

The bundled mihomo core stays under GPL-3.0. The desktop apps carry its license among their resources (`Contents/Resources/licenses/mihomo/` on macOS), the Android app names it in Settings, and each release attaches the matching source. The Android app's core also has a little of Bowel's own code built in, [`mobile/android/owner`](mobile/android/owner), which is under GPL-3.0 too. The flag images in `assets/flags/` and the fonts in `resources/fonts/` are third-party files and keep their own licenses.

The iOS app's VPN tunnel links the mihomo core, so it is under GPL-3.0 as well. [TUNNEL-LICENSE.md](TUNNEL-LICENSE.md) says which files that covers.

## Star history

<a href="https://star-history.com/#21stware/bowel&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=21stware/bowel&type=Date&theme=dark">
    <img src="https://api.star-history.com/svg?repos=21stware/bowel&type=Date" width="600" alt="Star history">
  </picture>
</a>

