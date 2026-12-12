---
project: tutti
stars: 118
description: |-
    Multi-output audio and display control for Mac — one panel for every output, app, and screen.
url: https://github.com/BarryBarrywu/tutti
---

<p align="right">English · <a href="README.zh.md">中文</a></p>

<p align="center"><img src="docs/screenshots/icon.png" width="80" alt="Tutti app icon"></p>
<h1 align="center">Tutti</h1>
<p align="center"><strong>Audio and display controls in the Mac menu bar.</strong><br>Play through headphones and speakers together, choose an output for each app, and adjust display brightness from the same panel.</p>

<p align="center">
  <a href="https://github.com/BarryBarrywu/tutti/releases/latest/download/Tutti.dmg"><strong>Download for Mac</strong></a> ·
  <a href="https://tutti.barrybarrywu.com/">Website</a> ·
  <a href="https://tutti.barrybarrywu.com/docs/">Documentation</a>
</p>
<p align="center">
  <img src="https://img.shields.io/github/v/release/BarryBarrywu/tutti?style=flat-square&color=blue&label=release" alt="Release">
  <img src="https://img.shields.io/badge/macOS-13.0+-000000?style=flat-square&logo=apple&logoColor=white" alt="macOS 13+">
  <img src="https://img.shields.io/github/downloads/BarryBarrywu/tutti/total?style=flat-square&color=orange&label=downloads" alt="Downloads">
  <img src="https://img.shields.io/badge/Pro-one--time_purchase-38bdf8?style=flat-square" alt="Pro one-time purchase">
</p>
<p align="center"><sub>No virtual audio driver or system extension</sub></p>

<p align="center">
  <img src="docs/screenshots/mac-sound-displays.png" width="780" alt="The light panel on the left shows speaker and headphone outputs and per-app volume, with Zoom routed to AirPods Max. The dark panel on the right shows Work Desk and Movie Night presets and Studio Display brightness, resolution, and refresh rate.">
</p>

## What can I do with Tutti?

- **Play the same audio on several devices.** Select headphones and speakers in the menu bar to hear the same track on both. Multi-output playback and individual output volumes are free on macOS 13 or later.
- **Keep calls in your headphones while music plays on speakers.** On macOS 14.4 or later, free App Route in Tutti 2.2 lets you choose where each app plays. Adding EQ, left/right balance, or Audio Units to an app requires Pro.
- **Switch from work to movie night.** Adjust brightness on supported displays for free on macOS 15 or later. With a Pro preset, recall your speakers, their volume, and a dimmer screen together. Resolution, refresh rate, and main-display selection are manual controls.

## Install

[Download the latest DMG](https://github.com/BarryBarrywu/tutti/releases/latest/download/Tutti.dmg), move Tutti to Applications, and open it. Or install with Homebrew:

```bash
brew install --cask brewforge/extras/tutti
```

Click the menu bar icon and select the outputs you want to use. Select more than one for multi-output playback, then adjust the group volume or each output separately. Tutti checks for updates automatically; [release notes](https://github.com/BarryBarrywu/tutti/releases) describe what's changed. Existing Pro owners can upgrade to 2.2 at no extra charge.

## One panel for everyday controls

- **Outputs & processing:** multi-output playback, per-output six-band EQ, offline headphone correction, and ordered Audio Unit effect chains.
- **Apps:** per-app volume, Turbo boost, and App Route are free. Pro adds a per-app chain with EQ, left/right balance, and Apple and third-party Audio Units. The chain runs before the app’s volume and Turbo, then audio passes through the selected output’s effects. Headphone correction and sync delay stay on the output.
- **Inputs & recording:** switch your system microphone in one click. Pro's Input Mix combines microphones, eligible virtual inputs, and apps into stereo for your recorder. Split Input supplies apps on channels 1–2 and microphones and other inputs on channels 3–4.
- **Displays:** individual or grouped brightness, Follow Built-in, resolution, refresh rate, existing HiDPI modes, main-display selection, temporary secondary-display disconnection, and brightness upscaling on eligible screens.
- **The rest of your desk:** Now Playing for Apple Music and Spotify, custom device icons, and Device Guard for preferred audio devices and volume.

See the [full feature list and interactive demo](https://tutti.barrybarrywu.com/).

## Tutti in your day

### Headphones for you, speakers for the lesson

During a lesson or rehearsal, play the same backing track through headphones and speakers: follow the music in your headphones while students practice along with the speakers. Adjust headphone and speaker volume separately. If one output plays ahead of the other, add delay to the faster one, then save your usual setup as a preset.

### Keep one hand on a fader

Map a MIDI fader to **Focus App** to adjust the app in front without creating a separate mapping for every app. Pickup avoids sudden jumps when you move the fader. If you work from a Stream Deck+, use a key to switch between your work and movie Presets and a dial to fine-tune display brightness.

### Two speakers, a left and a right

Assign the left channel to the speaker on one side of your desk and the right channel to the other, then adjust their volumes to balance what you hear. If one plays later, add delay to the faster output to align them by ear. Save the combination as a preset.

### Clearer by day, gentler at night

Outdoors or beside a bright window, your screen can be hard to see even at maximum brightness. Enable Brightness Upscaling on an eligible display to make it easier to read. At bedtime with the lights off, the lowest brightness may still feel too bright; Extra Dim can lower supported screens below their normal hardware minimum.

Both adjustments can affect color accuracy; turn them off for color-critical editing.

## Bluetooth synchronization limits

Tutti can compensate for a relatively stable time difference by delaying the faster output. It cannot make a slower Bluetooth speaker play sooner. Some Bluetooth devices may fall out of sync after a track change, pause/resume, reconnection or during continuous playback, even when the saved setting stays the same. If adjustment does not hold, try a wired connection or use one output. Neither restoring a saved setting nor a one-time calibration guarantees ongoing synchronization.

[Bluetooth synchronization limits](https://tutti.barrybarrywu.com/blog/fix-bluetooth-audio-delay-mac/)

## Free & Pro

**Free, without a time limit:** multi-output playback, output volume, Device Guard, per-app volume, Turbo boost, App Route, local display brightness and display-mode controls, temporary secondary-display disconnection on supported Apple Silicon Macs, and read-only CLI & MCP status, event watching, and diagnostics.

**Pro adds:** Presets, app effects (EQ, left/right balance, and Audio Units), output tuning and effects (six-band EQ, offline headphone correction, Audio Units, stereo pairing, balance, and latency tuning), Input Mix & Split Input for recording, Brightness Upscaling on eligible displays, custom global hotkeys, Shortcuts actions, desktop widgets, Raycast, iPhone remote control, MIDI controllers, Stream Deck, and CLI & MCP control actions.

Tutti Remote is free to download on iPhone; controlling your Mac requires Tutti Pro on the Mac.

**US$19.99 for one Pro license or US$34.99 for two independent licenses. One-time purchase, tax included.** Includes a 7-day Pro trial, one active Mac per license, and a 14-day refund policy. When the trial ends, free features keep working. [Compare plans and get Pro](https://tutti.barrybarrywu.com/#pricing).

## Hardware controllers & automation

- **MIDI controllers** — connect a CoreMIDI-compatible MIDI 1.0 keyboard or fader surface over USB or Bluetooth. Enable MIDI in **Settings → Controllers**, then assign the controls from a built-in template or use MIDI Learn. No pairing with Tutti is needed.
- **Stream Deck and Stream Deck+** — enable Stream Deck control in **Settings → Controllers** and enter the pairing code in the plug-in's settings. Pairing is local to the same Mac and does not require iPhone Remote. Marketplace review is still in progress.
- **[Tutti Remote for iPhone](https://apps.apple.com/app/tutti-remote/id6788375184)** — control outputs, device and app volume, music playback, and display brightness over your local network.
- **[Raycast](https://www.raycast.com/Barrybarrywu/tutti)** — set volume, mute, or apply a preset.
- **Shortcuts, Siri & Spotlight** — use Tutti actions to switch presets, mute, or set volume in your workflows. See the [setup guide](https://tutti.barrybarrywu.com/docs/).
- **[CLI & MCP](https://tutti.barrybarrywu.com/docs/#cli-mcp)** — use the bundled CLI or local stdio MCP server from scripts and agents on the same Mac. No pairing code is required. Status, event watching, and diagnostics are free. Control actions require Tutti Pro.

Use the [Agent Setup Instructions](https://raw.githubusercontent.com/BarryBarrywu/tutti/main/llms.txt) to let an assistant install and connect Tutti. For an assistant that's already connected, the [Agent Skill](skills/tutti/SKILL.md) explains how to use it.

## Compare Tutti, SoundSource, FineTune, and BetterDisplay

Tutti Pro can recall speakers and display brightness in one preset. For output groups that include AirPlay receivers, see SoundSource. FineTune offers open-source per-app volume and routing. For virtual displays or custom resolutions, see BetterDisplay.

| Workflow | Tutti | SoundSource 6 | FineTune | BetterDisplay 5 |
|---|---|---|---|---|
| Multi-output playback | Free playback. Pro adds stereo split, balance and delay tuning | Output groups, including AirPlay | Multi-device routing | Not listed |
| Per-app volume, routing & effects | Volume, Turbo and App Route (Free). App effects (Pro) with EQ, left/right balance and Audio Units | Volume + 10-band EQ + routing | Volume + 10-band EQ + routing | Not listed |
| Output processing & effects | 6-band EQ, offline headphone correction, Audio Unit chains | Headphone EQ, Audio Unit effects | AutoEQ headphone correction | Not listed |
| Recording input mixing | Input Mix (stereo) & Split Input (4-ch) | Not listed | Not listed | Not listed |
| Display control | Brightness, existing modes, upscaling, temporary disconnect | Not listed | Not listed | Brightness, flexible HiDPI, virtual screens and more |
| Combined audio + display-brightness presets | Yes | Not listed | Not listed | Not listed |
| Companion iPhone remote | Tutti Remote | Not listed | Not listed | Not listed |
| Other strengths | MIDI controllers, Stream Deck, and CLI & MCP for audio and display workflows | AirPlay groups; system-wide Audio Unit routing | Open-source | Custom resolutions, virtual displays, PIP and 3D LUTs |
| Installation | No virtual audio driver or system extension | ARK plugin + audio permissions | App + audio capture permission | App installation |

“Not listed” means the cited official documentation does not advertise that workflow; it is not a tested claim that the capability is impossible. This is a documentation comparison, not a performance or hardware-compatibility test. Tutti's system and display requirements still apply.

Tutti capabilities reflect version 2.2. The third-party comparisons are from September 19, 2026. [SoundSource features](https://rogueamoeba.com/soundsource/), [installation requirements](https://rogueamoeba.com/support/manuals/soundsource/?page=Permissions), [FineTune features and setup](https://github.com/ronitsingh10/FineTune#readme), and [BetterDisplay features](https://github.com/waydabber/BetterDisplay#readme).

## Compatibility & support

| Capability | Requires |
|---|---|
| Multi-output audio and device controls | macOS 13+ |
| Per-app volume, Turbo and App Route | macOS 14.4+ (Free) |
| App effects (EQ, left/right balance, Audio Units) | macOS 14.4+ (Pro) |
| Output processing (EQ, headphone correction, Audio Units) & Input Mix / Split Input | macOS 14.4+ (Pro) |
| Display controls | macOS 15+; available controls depend on the display and connection |
| Temporary secondary-display disconnection | Apple Silicon Mac, macOS 15+ (Free) |
| MIDI controllers | macOS 13+, CoreMIDI-compatible MIDI 1.0 input, Tutti Pro |
| Stream Deck plugin | macOS 13+, Stream Deck software 7.1+, Tutti Pro. Specific actions still depend on macOS and hardware support |

AirPlay receivers cannot join Tutti's multi-output groups. Bluetooth outputs may need latency tuning; adding delay cannot make a slow output arrive sooner. Keyboard volume- and brightness-key takeover requires Accessibility permission.

Output processing is unavailable in stereo-pairing mode. A shared Audio Unit host failure can still affect multiple plug-ins, and third-party plug-ins may require their own licenses. Input Mix recording has been tested with OBS 33.0.1, IINA 1.5.0 and Sony ECM-S1 on an M2 Max Mac Studio running macOS 27.0.1. Audition and Tencent Meeting remain unqualified, and QuickTime may record silence when reopening the same active input. Reselect the input if needed after changing its channel layout. Continuous recording through sleep is not guaranteed.

Brightness upscaling depends on the display's EDR headroom and connection. It can affect HDR content and color accuracy; Tutti does not detect HDR content or automatically disable gain. Group controls, keys, scrolling, Remote, and automation stay within 100%. Read the [compatibility and setup guide](https://tutti.barrybarrywu.com/docs/#upscaling) before enabling it.

Need help? Read the [documentation](https://tutti.barrybarrywu.com/docs/), [report an issue](https://github.com/BarryBarrywu/tutti/issues), or email [support@barrybarrywu.com](mailto:support@barrybarrywu.com). Follow updates on [Telegram](https://t.me/tuttiapp) or [X](https://x.com/BarryBarrywu).

Tutti is closed-source. This repository hosts downloads, releases, automatic-update metadata, and issue reports. Binaries are distributed under the [EULA](https://tutti.barrybarrywu.com/terms/).

The display brightness engine builds on [Crisp](https://github.com/didriksg/Crisp). Thanks to didriksg and its contributors.

