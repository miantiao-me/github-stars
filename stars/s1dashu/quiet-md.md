---
project: quiet-md
stars: 4709
description: |-
    Quiet — beautiful, lightweight, high-performance local notes, built in Rust. Made for people and agents to work together. Native Rust + GPUI for macOS, Windows and Linux; your notes are plain files you own, with optional self-hostable sync.
url: https://github.com/s1dashu/quiet-md
---

<h1 align="center">Quiet</h1>

<p align="center">
  <b>Quiet — beautiful, lightweight, high-performance local notes, built in Rust.</b><br>
  <b>Made for people and agents to work together.</b><br>
  Your notes are plain files on your own computer. Built natively with Rust + GPUI, sync through Quiet or a server of your own, and AI agents read and write your notes with the <code>quiet</code> command. Free and open source.
</p>

<p align="center">
  <b>Sync free through your own Cloudflare account</b>: no credit card, and the web connects too. <a href="cloud/selfhost/README.md">Self-hosting in one click →</a>
</p>

<p align="center">
  English · <a href="README.zh-CN.md">简体中文</a> · <a href="docs/readme/README.zh-TW.md">繁體中文</a> · <a href="docs/readme/README.ja.md">日本語</a> · <a href="docs/readme/README.ko.md">한국어</a> · <a href="docs/readme/README.es.md">Español</a> · <a href="docs/readme/README.fr.md">Français</a>
</p>

<p align="center">
  <a href="https://github.com/s1dashu/quiet-md/releases/latest"><img src="https://img.shields.io/github/v/release/s1dashu/quiet-md?label=release&color=2f6feb" alt="Latest release"></a>
  <a href="https://github.com/s1dashu/quiet-md/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/s1dashu/quiet-md/ci.yml?branch=main&event=schedule&label=CI" alt="CI status"></a>
  <img src="https://img.shields.io/badge/platform-macOS%20%7C%20Windows%20%7C%20Linux-lightgrey" alt="macOS, Windows and Linux">
  <img src="https://img.shields.io/badge/built%20with-Rust%20%2B%20GPUI-dea584?logo=rust" alt="Built with Rust and GPUI">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/s1dashu/quiet-md?color=green" alt="MIT license"></a>
  <img src="https://img.shields.io/badge/status-beta-orange" alt="Beta">
</p>

<p align="center">
  <a href="https://download.quiet.md/latest/quiet-md-macos-arm64.dmg"><img src="docs/images/download-macos.svg" height="56" alt="Download for macOS"></a>
  &nbsp;
  <a href="https://download.quiet.md/latest/quiet-md-windows-x64-setup.exe"><img src="docs/images/download-windows.svg" height="56" alt="Download for Windows"></a>
  &nbsp;
  <a href="https://download.quiet.md/latest/quiet-md-x86_64.AppImage"><img src="docs/images/download-linux.svg" height="56" alt="Download for Linux"></a>
</p>

<p align="center">
  <a href="https://quiet.md/?lang=en"><b>Website</b></a> ·
  <a href="#download"><b>Download</b></a> ·
  <a href="#features">Features</a> ·
  <a href="#performance">Performance</a> ·
  <a href="CONTRIBUTING.md">Contributing</a>
</p>

<p align="center">
  <img src="docs/images/readme-home.webp" width="100%" alt="Quiet on a pixel-art meadow: the sidebar lists folders, and the top-level folder's page shows each folder as a stack of note cards with pictures.">
</p>

> [!NOTE]
> Quiet is in **beta** and changing quickly. If you hit a bug or have an idea, please [open an issue](https://github.com/s1dashu/quiet-md/issues). For now we prefer issues over pull requests: our bandwidth for reviewing PRs is limited.

## Why Quiet

**📁 Your notes are just files.** No account needed: unless you turn on sync, nothing goes over the network by default, apart from the optional update check, anonymous daily usage counts from the app and the `quiet` command line tool (only counts such as how often the app was opened, sent with the version, operating system, CPU architecture and a random id; turn them off in Settings › Network & Privacy › Anonymous usage statistics), a crash report the next time Quiet opens after it quit on an error (only where it went wrong, the version and the system, never your documents; turn it off in Settings › Network & Privacy › Send crash reports), and font downloads you cause: the handwriting font for Chinese, Japanese and Korean the first time a whiteboard needs it, and a downloadable document font when you pick one. Every folder in the sidebar is a real folder on your disk, and every note is a file named after its title: `.md` for Markdown, `.xml` for rich documents. Sync them with iCloud, Git or anything you like. If you ever stop using Quiet, your files stay right where they are.

**⚡ Native, and fast.** The whole interface is drawn on the GPU by Rust and [GPUI](https://www.gpui.rs/). No Electron, no WebView. In a one-million-character note, typing takes about 5 ms a frame, and a 120 Hz display allows 8.3.

**✍️ Write and draw in one place.** Type `#`, `-`, `[]` or `>` and Markdown formats itself. When words are not enough, put a whiteboard right in the note. Rich notes are stored in the Feishu (Lark) DocxXML format, so pasting from Feishu or a web page keeps its structure.

## Features

### Write

<p align="center">
  <img src="docs/images/readme-write.webp" width="100%" alt="A long note open in Quiet, with headings, inline math and a table of ion concentrations.">
</p>

Headings, lists, to-dos, quotes, callouts, columns, tables with merged cells, code with syntax highlighting, LaTeX math, images, files and covers. Markdown shortcuts work as you type, and the `/` menu has everything else. Mention another note to link it; the other note lists its backlinks. Databases keep records with select, date, number, formula, lookup and link fields, in views you filter, sort and group; each cell of a Notes column is a real note. The … menu has Focus Mode and Typewriter Mode, ⌘⇧F turns on Paragraph Focus, and View › Zoom In enlarges the text alone.

To paste just the text of a code snippet, use `⌘⇧V` on macOS or `Ctrl+Shift+V` on Windows and Linux. To type a single bracket, turn off **Settings › Editing › Auto-pair brackets and quotes**. **Settings › Appearance › First-line indent** changes how paragraphs look on screen and in print without adding spaces to your text.

### Draw

<p align="center">
  <img src="docs/images/readme-board.webp" width="100%" alt="A board in Quiet: pictures and maps laid out with handwritten labels, boxes and connecting arrows.">
</p>

Boards are a whiteboard ported from Excalidraw: shapes, arrows that stay attached, freehand, text, sticky notes, frames and pictures. Put one inside a note, or keep it as an `.excalidraw` file that excalidraw.com opens. Zoom with a trackpad pinch; a board with 10,000 shapes stays smooth.

### Organize in real folders

The sidebar groups your top-level folders, and the sort button at its top orders every folder's pages by manual order, title, date created, last modified, last visited or kind, while a folder can keep an order of its own. Open one and its page shows subfolders as stacks of their pages, and the list view sorts by any column. Add any folder on your computer with **Add Folder** and it is used where it is. Hold a note over a folder and it opens for you; folders go inside folders, pages and folders move between top-level folders, and every move can be undone. Pin notes to the top of the sidebar, search every title and line from the search icon or `⌘ J`, and find and replace within a note, with regular expressions if you like. Deleted notes wait in the Trash for as many days as you choose. A Markdown file opened on its own is edited in its own window, right where it is.

### Bring your notes

To edit a single Markdown file in place on macOS, select it in Finder and choose **Open With › Quiet**. To make Quiet the default for that file type, choose **Get Info › Open with › Quiet › Change All**.

Import from Another App… (in the File menu) finds your Obsidian, Logseq, iA Writer and Typora libraries and SiYuan workspaces on this computer and copies them in, leaving the originals alone. Obsidian `[[wikilinks]]` keep working: click one to open the note it points to. Later, drag Markdown files and folders onto a folder's page or straight into a sidebar folder. Notes go out again as Markdown or PDF, or straight to the printer.

### Work with agents

The `quiet` command line tool lets an AI agent (Claude Code, Codex and others) read, search and edit the same library you write in. It finds blocks by outline, edits through the same engine as the app, rewrites links when notes move, adds rows to databases and draws on boards, and refuses to overwrite what you changed since it read. A note you have open takes in the agent's edit as it lands, every save keeps the previous text as a version, and `quiet run` takes a whole JavaScript script as one change that is written in full or not at all. Settings › Agent gives your agent one line to paste and, on macOS, installs the command. The [Quiet agent skill](#use-with-ai-agents) teaches Claude Code, Codex and other agents to reach for `quiet` whenever you ask about your notes. `quiet` counts which of its commands run each day, under a random id and never with your notes, and sends the counts once a day; `quiet telemetry off`, `DO_NOT_TRACK=1` or turning off Settings › Network & Privacy › Anonymous usage statistics stops it.

`quiet` ships inside the app. On macOS, put it on your PATH with `ln -s /Applications/Quiet.app/Contents/MacOS/quiet /usr/local/bin/quiet`; on Windows it sits beside `quiet_md.exe` in the install folder. See [docs/design/CLI.md](docs/design/CLI.md).

### And more

- **Version history**: every note keeps snapshots as it saves (20 by default, up to 30). Open one to see what changed in place, restore it in one click, or give it a name.
- **Quick notes**: on macOS, a global shortcut (`⌥ Space` by default) opens a small note window over any app.
- **Your look**: four built-in styles — Craft, Feishu, Notion and Obsidian — each with a dark look worked out from its colours, or your own CSS ([docs/THEMES.md](docs/THEMES.md)). Choose the interface and document fonts.
- **Your keys**: press `⌘ /` to see every shortcut, and rebind or clear any of them. On Windows and Linux, Ctrl stands in for ⌘ and Alt for ⌥.
- **Your language**: English, Simplified Chinese, Traditional Chinese, Japanese, Korean, Spanish, French, Arabic and Turkish. Arabic text joins its letters and runs right to left.
- **Housekeeping**: Each folder’s ⋯ in Settings › Sync finds images and files no note uses any more and moves them out once you confirm.
- **Updates**: new versions install from inside the app after their signature is verified. Automatic checks can be turned off.

## Roadmap

- [x] Rich documents: headings, lists, callouts, tables, columns, code, math, images and files
- [x] Markdown files, opened and edited in place
- [x] Boards: hand-drawn diagrams and sketches, inside notes or on their own
- [x] Open any folder in place, side by side in the sidebar
- [x] Import from Obsidian, Logseq, SiYuan (its databases as data tables), Typora, iA Writer and any Markdown folder
- [x] Writing modes: focus, typewriter and paragraph focus
- [x] Themes, dark mode and nine languages
- [x] A `quiet` CLI and skill for AI agents
- [ ] Databases (in progress)
- [ ] Mermaid diagrams (in progress)
- [ ] Mobile support: iPhone, iPad and Android (in progress)
- [ ] Sync across devices (in progress)
- [x] Document properties
- [ ] Web clipper

## Download

<p align="center">
  <a href="https://download.quiet.md/latest/quiet-md-macos-arm64.dmg"><img src="docs/images/download-macos.svg" height="56" alt="Download for macOS"></a>
  &nbsp;
  <a href="https://download.quiet.md/latest/quiet-md-windows-x64-setup.exe"><img src="docs/images/download-windows.svg" height="56" alt="Download for Windows"></a>
  &nbsp;
  <a href="https://download.quiet.md/latest/quiet-md-x86_64.AppImage"><img src="docs/images/download-linux.svg" height="56" alt="Download for Linux"></a>
</p>

| Platform | Package | Requirements |
|---|---|---|
| **macOS** (Apple Silicon) | [quiet-md-macos-arm64.dmg](https://download.quiet.md/latest/quiet-md-macos-arm64.dmg) | macOS 13 or later |
| **Windows** (x64) | [quiet-md-windows-x64-setup.exe](https://download.quiet.md/latest/quiet-md-windows-x64-setup.exe) | Windows 10 version 1809 or later |
| **Windows** (x64, portable) | [quiet-md-windows-x64-portable.zip](https://download.quiet.md/latest/quiet-md-windows-x64-portable.zip) | Windows 10 version 1809 or later |
| **Linux** (x86_64, experimental) | [quiet-md-x86_64.AppImage](https://download.quiet.md/latest/quiet-md-x86_64.AppImage) | glibc 2.35 or later (Ubuntu 22.04 and newer) |
| **Linux** (x86_64, experimental) | [quiet-md_amd64.deb](https://download.quiet.md/latest/quiet-md_amd64.deb) | Debian/Ubuntu x86_64 |
| **macOS** (Intel) | [quiet-md-macos-x86_64.dmg](https://download.quiet.md/latest/quiet-md-macos-x86_64.dmg) | macOS 13 or later |

- **macOS**: open the `.dmg` and drag Quiet onto the Applications shortcut beside it, then open it from Applications. The app and the disk image are signed and notarized by Apple. The `.zip` on the Releases page holds the same app; it is what in-app updates download. Or install it with Homebrew: `brew install --cask quiet-md` (this also puts `quiet` on your PATH).
- **Windows**: run the installer. By default it installs for the current user only, and uninstalling never deletes your notes. If SmartScreen appears on first launch, click **More info → Run anyway**.
- **Windows portable**: unpack the ZIP and run it, no install needed. Settings, logs, caches and your sync sign-in stay in a `data` folder beside the program, so the whole folder can go on a USB drive or to another computer (your sign-in goes with it, so sign out before handing it to someone else); your library stays in the folder you chose. It doesn't update itself: unpack a newer ZIP over it.
- **Linux** (experimental): `chmod +x quiet-md-*.AppImage` and run it; without FUSE, add `--appimage-extract-and-run`. AppImage 0.1.10 and later support in-app updates; older Linux versions need a one-time manual install. Interactive testing so far covers Omarchy on Wayland; see the [Linux notes](CONTRIBUTING.md#linux-experimental).
- **Linux .deb** (Debian, Ubuntu): `sudo apt install ./quiet-md_*_amd64.deb`; it includes the `quiet` command line tool. The .deb doesn't update itself in the app: install a newer .deb over it, or use the AppImage for in-app updates.
- **Arch Linux**: download `quiet-md-bin-*-x86_64.pkg.tar.zst` from the [latest release](https://github.com/s1dashu/quiet-md/releases/latest) and run `sudo pacman -U ./quiet-md-bin-*-x86_64.pkg.tar.zst`; it includes the `quiet` command line tool. It doesn't update itself in the app: install the next release's package the same way. The AUR's `quiet-md-bin` is out of date until we can take it over (AUR registration is paused).

You can also download from [quiet.md](https://quiet.md/?lang=en). Every release and its SHA-256 checksums are on [GitHub Releases](https://github.com/s1dashu/quiet-md/releases).

On first launch, Quiet opens straight into a **Quiet Notes** folder in your Documents (or the `Quiet.md` folder an earlier version made there) with a **Getting started** guide — a ten-minute tour of the main features. Existing notes are never overwritten. Add other folders or bring notes from other apps whenever you like, from the File menu.

## Use with AI agents

> **Requires Quiet 0.2.0 or later.** The Agent settings page and the `quiet` commands the skill relies on arrive in 0.2.0; earlier versions may not have `quiet` at all. If `quiet` isn't found, a command is unknown, or Settings has no Agent, update to the latest Quiet from [quiet.md](https://quiet.md).

Two pieces: the `quiet` command line tool, which ships inside the Quiet app, and the agent skill in [`skills/quiet-md`](skills/quiet-md/SKILL.md), which teaches the agent to use it.

1. **Install the skill** with the [skills](https://github.com/vercel-labs/skills) CLI (needs Node.js):

   ```sh
   npx skills add s1dashu/quiet-md -g -y -a claude-code   # or -a codex, …; leave out -a to choose
   ```

2. **Put `quiet` on your PATH.** macOS: Settings › Agent › Install Command (设置 › Agent › 安装命令行工具; called Agent Connector in 0.2.0) in Quiet (it links `quiet` into `~/.local/bin`), or `ln -sf /Applications/Quiet.app/Contents/MacOS/quiet ~/.local/bin/quiet`; `brew install --cask quiet-md` links it for you. Windows: the installer adds it to your PATH (open a new terminal). Linux: `bin/quiet` in the `.tar.gz`, or a link named `quiet` to the AppImage.

3. **Check:** `quiet ls` lists the folders Quiet has open.

An agent can do all of this for you. Tell it: *Install the Quiet skill and CLI by following https://github.com/s1dashu/quiet-md/blob/main/docs/AGENT_INSTALL.md*. That page gives each agent (Claude Code, Codex, others) the exact commands.

### Quiet in Codex's side panel

The Quiet plugin opens Quiet itself in a Codex thread's side panel (the ChatGPT app), editing the same files as the desktop app: documents, data tables and boards. Select a passage, table rows or shapes on a board and press **Ask Codex** to quote them in the composer with where they are. Needs `quiet` on your PATH (step 2 above):

```sh
codex plugin marketplace add s1dashu/quiet-md
codex plugin add quiet@quiet
```

Claude Code: `claude plugin marketplace add s1dashu/quiet-md`, then `claude plugin install quiet@quiet` (the tools; the panel shows where a host renders MCP Apps). The first panel downloads a signed web build of Quiet (about 30 MB) once per version. Details: [integrations/codex](integrations/codex/README.md), [integrations/claude](integrations/claude/README.md).

## Sync through your own server

Prefer not to use a Quiet account? Put Quiet's sync service on your own Cloudflare account. The free plan is enough, there's no Quiet account or Google sign-in, and your files only pass through your account.

1. In Quiet on a computer, open Settings › Sync › **Your own server** › Deploy to Cloudflare. **Open Cloudflare** makes an API token with the right permissions filled in. Paste it and choose **Deploy**. It takes about 20 seconds, and this computer is then connected.
2. On another computer, choose **Add Device** on this one and paste the link it gives into the same page.

In mainland China, enter a hostname on a domain you have on Cloudflare when deploying, because `workers.dev` can't be reached there. From the command line: `quiet sync deploy --token-stdin < token.txt`, then `quiet sync pair`. There's also a [Deploy to Cloudflare](https://deploy.workers.cloudflare.com/?url=https://github.com/s1dashu/quiet-md/tree/main/cloud/selfhost) button, and the details are in [cloud/selfhost](cloud/selfhost/README.md).

## Performance

Frame processing time over 100 consecutive operations in a mixed document of **1 million characters** and 549 chapters:

| Operation | P50 | P95 |
|---|---:|---:|
| ⌨️ Typing | **5.06 ms** | 5.78 ms |
| ⌫ Backspace | **4.99 ms** | 5.55 ms |
| 🖱️ Scrolling | **2.08 ms** | 4.14 ms |

A 120 Hz display gives each frame 8.3 ms. Even at P95 on a million-character document, there is headroom left.

| | |
|---|---|
| macOS download | ~18 MB |
| Windows installer | ~14 MB |
| Runtime | No WebView, no Electron, no background services |

<sub>Apple M5 Pro / 48 GiB, macOS 26.5, release build. Methodology and scripts to reproduce: [docs/PERFORMANCE.md](docs/PERFORMANCE.md).</sub>

## Contributors

Thanks to everyone who has helped build Quiet. Issues are welcome; for now we prefer them over pull requests. Building, testing and code conventions are in [CONTRIBUTING.md](CONTRIBUTING.md).

[![Contributors](https://raw.githubusercontent.com/s1dashu/quiet-md/contributors-assets/docs/images/contributors.svg?v=1)](https://github.com/s1dashu/quiet-md/graphs/contributors)

## Recent updates

- **0.2.17** (Dec 25) The optional three-column desktop layout keeps folders, note previews and the editor in view. Choose Three columns under Settings → Appearance → Window layout. This release also improves web image pasting, animated GIFs, Markdown tables, SiYuan links and child order on import, board image refresh and PDF links on Linux.
- **0.2.16** (Dec 22) Faster opening of large files, smoother typing and a new tab by default when opening notes.
- **0.2.15** (Dec 21): a picture copied alone pastes as a picture in other apps, big photos and web pictures too; countdowns set to notify post a system notification when they end; a line break in a table cell no longer overlaps; Chinese in board text on Windows; folder cards animate on hover again.
- **0.2.14** (Dec 20): preview .html files; embed another page and edit it in place; a format painter; pictures beside their page in a <page>.assets folder; multiple cursors; PicGo uploads; typing stays fast in million-character pages; PDF and printing on Linux; sync by account instead of end-to-end encryption, older versions unaffected.
- **0.2.13** (Dec 18): lock documents and folders; typing about twice as fast and packages a third smaller; folders export as a zip; sync no longer silently loses an edit; with update checks off, Quiet stays offline (#771); `quiet window` and `quiet render`.
- **0.2.12** (Dec 14): a [TOC] line shows the contents; mark your reading place and reopen where you left off; right-to-left text laid out properly; opt-in sums, smooth caret and page numbers.
- **0.2.11** (Dec 13): no more whiteboard crashes on macOS 26 and 27; reminders on Windows and Linux; spell check off by default; updates restart at once; folders can be pinned.
- **0.2.10** (Dec 11): encrypting a big library no longer starts over; a sort button with Folders first; no extra blank lines when pasting from AI chats.
- **0.2.9** (Dec 11): a hotfix for 0.2.8: folders whose move to encryption was interrupted sync again; whiteboard charts at a frame's edge are no longer cut off.
- **0.2.8** (Dec 11): free sync through your own Cloudflare account; Codex and Claude plugins; whiteboards that match Excalidraw; templates; a .deb for Linux and a portable Windows build.
- **0.2.7** (Dec 11): a system tray on Windows and Linux; Fluent 3D emoji everywhere; a name and picture of your own; the changelog in Settings.
- **0.2.6** (Dec 10): a table view for folders; tags, aliases and dates in properties; HTML blocks and .mdx kept as written; drag table rows and columns.
- **0.2.5** (Dec 9): a simpler Settings › Sync; conflicts settled in one place; version history with who made each change; faster sync.
- **0.2.4** (Dec 9): tabs and split panes; comments; spell checking; a masonry view for pictures; a much faster first sync; an Android beta.
- **0.2.3** (Dec 5): fixes signing in to sync with Google on the desktop, which failed in 0.2.2.
- **0.2.2** (Dec 5): sync across devices (beta); Vim mode; pinyin search; almost no CPU at rest; Markdown kept far more faithfully.
- **0.2.1** (Dec 1): the app is now called Quiet; large libraries use far less memory; fixes for what people reported after 0.2.0.
- **0.2.0** (Nov 28): folders became the top level; databases for everyone; Focus, Typewriter and Paragraph Focus modes; the `quiet` command line; a new interface after shadcn/ui.
- **0.1.14** (Nov 22): regular-expression find and replace; Obsidian `[[wikilinks]]` open their note; Turkish and right-to-left Arabic interfaces; choose interface and document fonts; clean up unused images and files; faster search and bulk delete in large libraries.
- **0.1.13** (Nov 17): boards, a whiteboard ported from Excalidraw, inside a note or as a `.excalidraw` file; version history for every note; French and Arabic interfaces; Copy as Markdown; pasted web images are saved into the library.
- **0.1.12** (Nov 14): drag files from Finder straight into sidebar folders; squircle Home cards; Open in Finder; a minimum window width that keeps room for the note.
- **0.1.11** (Nov 13): the library became real folders with files named by title, migrated automatically with a backup; a new first launch with Obsidian import; Japanese, Spanish and Korean interfaces; display math in Markdown; faster launch and less memory.
- **0.1.10** (Nov 10): pick a document type from the New menu; wide tables scroll sideways; Markdown keeps column alignment.
- **0.1.9** (Nov 8): fixes for Cmd+Q on macOS, window buttons on Windows and selections hidden by highlights.
- **0.1.8** (Nov 9): edit local Markdown files in place; nested folders with drag and undo; lower image memory; an experimental Linux AppImage.
- **0.1.7** (Nov 6): safer multi-window saving and conflict recovery; Markdown exports keep inline attachments.
- **0.1.6** (Nov 6): smoother typing and window switching, wider tables, ⌥ Space for quick notes on macOS; image paste, PDF export and printing on Windows.
- **0.1.5** (Nov 5): renamed to Quiet.md; manage several documents at once; empty the Trash in one step.
- **0.1.4** (Nov 5): in-app updates, verified by signature; dark mode for every theme.
- **0.1.3** (Nov 4): readable sidebar text when macOS is in dark mode.
- **0.1.2** (Nov 4): the standard macOS menus and shortcuts; the Dock icon reopens a window.
- **0.1.1** (Nov 3): first Windows x64 release.

Full notes for each version are on [Releases](https://github.com/s1dashu/quiet-md/releases).

## License

The code is licensed under [MIT](LICENSE). Third-party code, fonts and assets are listed in [THIRD_PARTY.md](THIRD_PARTY.md).

The following are not covered by the MIT license and should be replaced in forks:

- The Nucleo icons in `assets/icons/` (82) and `assets/editor-icons/` (24) are under a commercial Nucleo license. Do not extract or redistribute them on their own.
- The name "Quiet" and the app icon.

## Star History

<a href="https://www.star-history.com/#s1dashu/quiet-md&type=date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=s1dashu/quiet-md&type=date&theme=dark" />
    <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=s1dashu/quiet-md&type=date" />
  </picture>
</a>

