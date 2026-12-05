---
project: appfiles
stars: 6
description: |-
    appfiles.json is an open spec that lets an app declare the files it leaves on your machine, so backup, cleanup and uninstall tools stop guessing
url: https://github.com/tw93/appfiles
---

<p align="right"><b>English</b> · <a href="README_CN.md">中文</a> · <a href="README_TW.md">繁體</a> · <a href="README_JA.md">日本語</a> · <a href="README_KR.md">한국어</a> · <a href="README_DE.md">Deutsch</a> · <a href="README_FR.md">Français</a></p>

<div align="center">
  <h1>
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="assets/logo.svg">
      <img src="assets/logo.svg" alt="appfiles.json" width="84">
    </picture>
    <br/>
    appfiles.json
  </h1>
  <p><b>An open spec for the files an app leaves on your machine, and what each one is.</b></p>
  <p>
    <a href="SPEC.md">Specification</a> ·
    <a href="appfiles.md">Agent steps</a> ·
    <a href="appfiles.schema.json">Schema</a> ·
    <a href="reserved.json">Reserved names</a> ·
    <a href="examples">Examples</a> ·
    <a href="tests/vectors.json">Conformance tests</a> ·
    <a href="CHANGELOG.md">Changelog</a>
  </p>
  <a href="SPEC.md"><img src="https://img.shields.io/badge/spec-0%20draft-555?style=flat-square" alt="Spec 0, draft"></a>
  <a href="https://github.com/tw93/appfiles/actions/workflows/test.yml"><img src="https://img.shields.io/github/actions/workflow/status/tw93/appfiles/test.yml?branch=main&style=flat-square&label=tests" alt="Tests"></a>
  <a href="https://github.com/tw93/appfiles/stargazers"><img src="https://img.shields.io/github/stars/tw93/appfiles?style=flat-square" alt="Stars"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square" alt="License"></a>
  <a href="https://x.com/HiTw93"><img src="https://img.shields.io/badge/follow-Tw93-red?style=flat-square&logo=x" alt="Twitter"></a>
</div>

<br/>

```jsonc
// Notes.app/Contents/Resources/appfiles.json
{
  "spec": 0,
  "name": "Notes",
  "macos": {
    "id": "com.notes.app",
    "paths": [
      { "kind": "user",      "path": "~/Documents/Notes" },
      { "kind": "component", "path": "~/Library/LaunchAgents/com.notes.app.plist" },
      { "kind": "data",      "path": "~/Library/Application Support/Notes" },
      { "kind": "config",    "path": "~/Library/Preferences/com.notes.app.plist" },
      { "kind": "state",     "path": "~/Library/Saved Application State/com.notes.app.savedState" },
      { "kind": "log",       "path": "~/Library/Logs/Notes" },
      { "kind": "cache",     "path": "~/Library/Caches/com.notes.app" }
    ]
  }
}
```

## Why

Every backup, migration, cleanup and uninstall tool guesses which files belong to an app, and whether losing them matters. The closest thing to an answer today is Homebrew's `zap` lists, written by hand one app at a time for the Mac only, where a cache and a chat history look the same.

The people who know the answer are the ones who made the app. `appfiles.json` lets them write it down once, inside the package, for macOS, Windows and Linux, and any tool can read it.

## Get Started

**If you make an app**, tell your coding agent:

```text
Read https://raw.githubusercontent.com/tw93/appfiles/main/appfiles.md and add appfiles.json to this app.
```

It reads your source, adds the files your framework writes on its own, runs the app to check, and puts the file in your package. Electron, Tauri, Swift, Go, .NET, WinUI, Qt, Flutter and C++ are covered.

**If you make a tool that reads apps**, [Section 9 of the spec](SPEC.md#9-readers) has the rules, starting with this one: the file comes from the app it describes, so it can add candidates and labels but never widen what your tool may touch.

[`reserved.json`](reserved.json), [`tests/vectors.json`](tests/vectors.json) (291 conformance cases) and [`tests/selection.json`](tests/selection.json) (72 default-selection cases) are plain data, so a reader in Swift, C# or anything else uses the same list and passes the same cases.

**If you just want to check a file or look at an app**, there is nothing to clone or install beyond Node 18 or later:

```bash
npx github:tw93/appfiles appfiles.json
npx github:tw93/appfiles /Applications/Example.app
```

Pass it a file and it validates it. Pass it an app and it runs as the reference reader: it checks the file against the package's identity, rejects bad entries and lists the rest, marking whether each exists on this machine. Checking that identity needs macOS, because it uses the system's `plutil`. Pass it a folder holding the file and it does the same without the identity check. It is read-only, so it does not follow links or expand wildcards. A tool that deletes things has to do both first.

## The Format

```json
{
  "spec": 0,
  "name": "Example Notes",
  "macos": {
    "id": "com.example.notes",
    "paths": [
      { "path": "~/Library/Application Support/Example Notes", "kind": "data" },
      { "path": "~/Library/Caches/com.example.notes", "kind": "cache" },
      { "path": "~/Library/Preferences/com.example.notes.plist", "kind": "config" },
      { "path": "~/Documents/Example Notes", "kind": "user" }
    ]
  },
  "windows": {
    "id": "ExampleNotes",
    "paths": [
      { "path": "%APPDATA%\\Example Notes", "kind": "data" }
    ],
    "registrations": [
      { "type": "registry", "id": "HKCU\\Software\\Example\\Notes" }
    ]
  }
}
```

Seven kinds, ordered from what must never be lost to what rebuilds itself. When two could apply, the higher one wins.

| Kind | Meaning |
|---|---|
| `user` | Files the user put there on purpose |
| `component` | Code installed outside the package, such as helpers and plug-ins |
| `data` | Lost or hard to get back if deleted |
| `config` | Settings |
| `state` | Window and session state |
| `log` | Logs and crash reports |
| `cache` | Rebuilt automatically |

## Design

- **It only describes**: no scripts and no commands, so reading a file can never run anything
- **Not trusted by default**: a bad file could name another app's folder or call a database a cache, so readers check its identity against the package, select by default only what they can tie to the app, and keep their own protections. [A shared list](reserved.json) also refuses the obvious keys, mail and system files
- **One fixed location**: `Contents/Resources/appfiles.json` on the Mac, beside the exe on Windows, so a tool checks one path and needs no index
- **One file, every platform**: an app that ships on three systems keeps one source
- **Written by agents, checked by running**: frameworks write files the source never mentions, so the steps end with running the app and comparing what it wrote

## How It Differs

| Existing | What it does | What it leaves open |
|---|---|---|
| [Homebrew `zap`](https://docs.brew.sh/Cask-Cookbook#stanza-zap) | Per-cask lists of paths to remove, written by others | Homebrew only, and it doesn't say what each path is |
| [Mackup](https://github.com/lra/mackup) | Community list of settings files per app, for backup | Settings only, and each tool keeps its own list |
| [BleachBit CleanerML](https://github.com/bleachbit/bleachbit), [Winapp2](https://github.com/MoscaDotTo/Winapp2) | Community cleaning rules per app | Written for cleaning tools, as what to delete rather than what the app keeps |
| [Android backup rules](https://developer.android.com/identity/data/autobackup) | The app says what to back up | Android only, and only for backup |
| [AppStream](https://www.freedesktop.org/software/appstream/docs/) | The app describes itself to software centers | Names and releases, not the files it leaves |
| [XDG Base Directory](https://specifications.freedesktop.org/basedir-spec/latest/) | Where each type of file should go | A convention, so nothing says which folders one app uses |
| Sandboxes (Mac containers, MSIX, Flatpak) | The system knows the app's private folder | Nothing for apps outside them, or for what they write elsewhere |

`appfiles.json` is written by the app's own maker, ships inside the package, covers three platforms, and says what each path is rather than what to do with it, so a backup tool and an uninstaller can read the same file.

## Who Ships It

Kaku, MiaoYan, Mole, Pake and Yado already ship the file in their released packages, and the Mole CLI carries it in source for its next build:

| App | Platforms | File |
|---|---|---|
| [Kaku](https://github.com/tw93/Kaku) | macOS | [`appfiles.json`](https://github.com/tw93/Kaku/blob/main/assets/macos/Kaku.app/Contents/Resources/appfiles.json) |
| [MiaoYan](https://github.com/tw93/MiaoYan) | macOS | [`appfiles.json`](https://github.com/tw93/MiaoYan/blob/main/Resources/appfiles.json) |
| [Mole](https://mole.fit) | macOS, Windows | In the app package |
| [Mole CLI](https://github.com/tw93/Mole) | macOS, Windows, Linux | [`appfiles.json`](https://github.com/tw93/Mole/blob/main/appfiles.json) |
| [Pake](https://pake.run) | macOS, Windows, Linux | In the app package |
| [Yado](https://yado.house) | macOS | In the app package |

If you already have one of these Mac apps installed, you can inspect it directly with `npx github:tw93/appfiles /Applications/Mole.app`.

Added it to yours? Open an issue or PR and I'll add it to the table. Nothing reads the format in production yet; Mole is planned to be the first reader once `spec: 0` settles, so this is the best time to report anything the format cannot express.

## Status

`spec: 0` is a draft and the format can still change. How it has been checked so far:

- **Blind tests**: coding agents given only the steps found 61 of 73 known paths in the first round and 52 of 61 on ten new apps in the second, and the steps were fixed after each. The nine misses in the second round look like leftovers from older versions
- **Real runs on macOS**: Kaku, MiaoYan, Mole and Pake were opened on a test Mac and quit without signing in, and all 46 paths they wrote under their own names were covered. That Mac had run these apps before, so it was not a clean profile
- **Fresh home folder on macOS**: Yado and one unreleased Mac app were opened with `HOME` pointing at an empty folder and quit normally, without signing in, and every folder they wrote there was covered. Preferences and window state were not written to that folder, so this run does not verify those entries
- **Windows**: the tests and the reference reader ran on Windows 11. All six of Mole's paths were present on a long-used install, but it has not had a clean run
- **Linux**: Pake's Linux build ran under Xvfb on Debian with an empty home folder, without signing in, and the one file it wrote was covered. It has not been checked on a real desktop, and that section of the format remains a draft

The path rules were also run against all 21,544 unique paths (21,688 entries) in Homebrew's `zap` lists, which caught them refusing third-party files inside Apple's recent-documents folder. Of the paths the previous rules accepted, 19 are now refused on purpose: 15 in Apple's own folders and 4 that name a whole shared folder. The gaps these runs found are in the [changelog](CHANGELOG.md). Hit something the format cannot express? Please [open an issue](https://github.com/tw93/appfiles/issues).

## Background

I make [Mole](https://github.com/tw93/Mole), a cleaner for Mac and Windows, and to get its uninstaller right I tested more than 1,400 apps across macOS and Windows (900 on Mac, 508 on Windows). Every one of them kept its files differently, so I wanted a format that lets an app say where its files are and what they are.

Formats like this usually stall because nobody wants to learn another manifest or maintain it by hand, and nobody wants the word uninstall sitting inside their app. So the format only describes what each path is, and the steps are written for coding agents: your agent reads the source, runs the app to compare, and checks the file with one command.

I don't expect this to spread overnight, so I started with my own apps and opened the draft before wiring up the first reader.

## License

MIT License. Please feel free to use and [contribute](CONTRIBUTING.md) to the development.

