---
project: tutti
stars: 124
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
  <img src="docs/screenshots/mac-sound-displays.png" width="780" alt="The light panel on the left shows speaker, Studio Display, HomePod, and AirPods Max outputs and per-app volume, with Music routed to AirPods Max. The dark panel on the right shows Work Desk, Movie Night, and Studio Mix presets and Studio Display brightness, resolution, refresh rate, and main-display controls.">
</p>

## What can I do with Tutti?

- **Play the same audio on several devices—without echo.** Select headphones, local speakers, and AirPlay & HomePod (including stereo pairs, home theater, and Apple TV) in the menu bar to hear the same track together. Multi-output playback and individual output volumes are free (macOS 13+ for local outputs; AirPlay & HomePod requires AirPlay 2 devices, macOS 14.4+, and System Audio Recording permission). With Pro, measure and align multi-speaker latency automatically using a microphone, then fine-tune in ±1 ms steps.
- **Keep calls in your headphones while music plays on speakers.** On macOS 14.4 or later, App Route lets you choose where each app plays, including local speakers, headphones, and AirPlay & HomePod devices. Adding EQ, left/right balance, or Audio Units to an app requires Pro.
- **Switch scenes in one click—or automate them.** Adjust brightness and display modes on supported displays for free on macOS 15 or later. With Pro **Presets**, recall audio devices, microphones, per-app settings, and each display's brightness, resolution, refresh rate, and **Disconnect Display** state together—or save partial presets for just displays, a microphone, or a single app without binding speakers. Edit **Preset Contents** anytime without interrupting playback, start a **Temporary Preset** that reverts on its own, or let **Scene Automations** switch and restore automatically.
- **Keep your Mac awake and schedule wind-down timers—free.** Right-click the menu bar icon to start **Keep Awake** (keep display on or keep only the system running, with built-in 20% MacBook battery protection) or schedule **Timed Actions** to pause and mute, mute all outputs, or sleep your display.

## Install

[Download the latest DMG](https://github.com/BarryBarrywu/tutti/releases/latest/download/Tutti.dmg), move Tutti to Applications, and open it. Or install with Homebrew:

```bash
brew install --cask brewforge/extras/tutti
```

Click the menu bar icon and select the outputs you want to use. Select more than one for multi-output playback, then adjust the group volume or each output separately. Tutti checks for updates automatically; [release notes](https://github.com/BarryBarrywu/tutti/releases) describe what's changed. Existing Pro owners can upgrade to 2.4 at no extra charge.

## One panel for everyday controls

- **Outputs & processing:** multi-output playback across local outputs and AirPlay & HomePod (including stereo pairs, home theater, and Apple TV—grouped with local speakers, solo, or via App Route), plus per-output six-band EQ, offline headphone correction, left/right balance, ordered Audio Unit effect chains, and **Latency Calibration** (Pro: under **Settings → Control → Output Processing → Latency Calibration**, run one measurement with your Mac, USB, or iPhone microphone to calculate offsets automatically and audition before/after right away, plus hold **Option** on Output Delay for ±1 ms fine adjustments). Faulty third-party Audio Unit plug-ins are automatically quarantined on next launch while keeping presets and settings intact (with a **Retry** option), and custom UI failures fall back smoothly to **Generic Controls** without stopping audio.
- **Apps:** per-app volume, Turbo boost, and App Route are free. Pro adds a per-app chain with EQ, left/right balance, and Apple and third-party Audio Units (protected by the same Audio Unit crash quarantine). The chain runs before the app’s volume and Turbo, then audio passes through the selected output’s effects. Headphone correction and sync delay stay on the output.
- **Inputs & recording:** switch your system microphone in one click. Pro's Input Mix combines microphones, eligible virtual inputs, and apps into stereo for your recorder. Split Input supplies apps on channels 1–2 and microphones and other inputs on channels 3–4.
- **Displays:** individual or grouped brightness, Follow Built-in, resolution, refresh rate, existing HiDPI modes, main-display selection, temporary secondary-display disconnection, and brightness upscaling on eligible screens. For finicky external monitors that black out or disconnect when adjusting brightness or volume, add them to **Disable Hardware Control (DDC)** under **Settings → Control → Advanced Display Settings** to switch directly to software dimming (macOS 15+, free); displays that stop responding to hardware dimming also fall back to software dimming automatically.
- **Presets, Scene Automations, Keep Awake & Timed Actions:**
  - **Presets & Temporary Presets (Pro):** remember outputs, microphones, apps, and per-display brightness, resolution, refresh rate, and **Disconnect Display**—or save partial presets for just displays, a microphone, or a single app. Edit **Preset Contents** anytime without interrupting playback, or start a **Temporary Preset** from any Presets row to revert automatically when time is up.
  - **Scene Automations (Pro):** **Settings → Automations** includes 12 ready-to-use scenario templates (battery templates are hidden automatically on desktop Macs) triggered by apps, displays, audio devices, microphone activity, schedules, or power state, with automatic restoration when conditions end. Manual adjustments always win, and the menu bar and panel header display a live ring or countdown capsule.
  - **Keep Awake (Free):** right-click the menu bar icon and open **Keep Awake** to choose **Keep Display Awake** or **Keep System Awake** (allowing the screen to sleep), for a set duration or **Indefinite**. On MacBooks, built-in protection stops automatically below 20% battery by default, and you can bind a global shortcut under **Settings → Shortcuts**.
  - **Timed Actions (Free):** right-click the menu bar icon and open **Automations → Timed Actions** to schedule **Pause Playback & Mute**, **Mute All Outputs**, or **Sleep Display**. When several timers run together, the status capsule highlights whichever finishes soonest and lets you cancel each one individually; timers that expire while asleep are skipped automatically on wake.
- **The rest of your desk:** native keyboard volume and brightness keys (permissionless by default on macOS 27.3+, with separate toggles for each), unified on-screen HUD settings under **Settings → Appearance → HUD** (master **Show HUD** toggle plus separate switches for **Volume & Brightness**, **Preset Switch**, **Automations**, and **MIDI Controller**), Now Playing for Apple Music and Spotify, custom device icons, and Audio Guard for preferred audio devices and volume.

See the [full feature list and interactive demo](https://tutti.barrybarrywu.com/).

## Tutti in your day

### Headphones for you, speakers for the lesson

During a lesson or rehearsal, play the same backing track through headphones and speakers: follow the music in your headphones while students practice along with the speakers. Adjust headphone and speaker volume separately. If one output plays ahead of the other, run **Latency Calibration** (or hold **Option** to fine-tune delay in ±1 ms steps), then save your usual setup as a preset.

### Keep one hand on a fader

Map a MIDI fader to **Focus App** to adjust the app in front without creating a separate mapping for every app. Pickup avoids sudden jumps when you move the fader. If you work from a Stream Deck+, use a key to switch between your work and movie Presets and a dial to fine-tune display brightness.

### Two speakers, a left and a right

Assign the left channel to the speaker on one side of your desk and the right channel to the other, then adjust their volumes to balance what you hear. Run **Latency Calibration** with your microphone to align them automatically—auditioning before and after—or nudge in ±1 ms steps with **Option**, then save the combination as a preset.

### Automate your desk and wind down on a timer

Pick a template under **Settings → Automations** so meetings automatically switch to your headphones and keep the screen awake, or unplugging headphones pauses and mutes instantly so sound never leaks out loud. While running long AI or download jobs, turn on **Keep Awake** right from the menu bar; before falling asleep to music, schedule a **Timed Action** to pause, mute, and sleep your display.

### Clearer by day, gentler at night

Outdoors or beside a bright window, your screen can be hard to see even at maximum brightness. Enable Brightness Upscaling on an eligible display to make it easier to read. At bedtime with the lights off, the lowest brightness may still feel too bright; Extra Dim can lower supported screens below their normal hardware minimum.

Both adjustments can affect color accuracy; turn them off for color-critical editing.

## Bluetooth synchronization limits

Tutti can compensate for a relatively stable time difference by delaying the faster output. It cannot make a slower Bluetooth speaker play sooner. Some Bluetooth devices may fall out of sync after a track change, pause/resume, reconnection or during continuous playback, even when the saved setting stays the same. If adjustment does not hold, try a wired connection or use one output. Neither restoring a saved setting nor a one-time calibration guarantees ongoing synchronization.

[Bluetooth synchronization limits](https://tutti.barrybarrywu.com/blog/fix-bluetooth-audio-delay-mac/)

## Free & Pro

**Free, without a time limit:** multi-output playback (including AirPlay & HomePod multi-output and solo playback), output volume, Audio Guard, per-app volume, Turbo boost, App Route, local display brightness and display-mode controls, temporary secondary-display disconnection on supported Apple Silicon Macs, external display **Disable Hardware Control (DDC)** & automatic software-dimming fallback (macOS 15+), **Keep Awake** (including MacBook low-battery protection and global shortcut), **Timed Actions** (Countdown Actions), and CLI & MCP read-only status, event watching, diagnostics, plus manual `keep-awake` and `countdown`.

**Pro adds:** **Presets** (including per-display resolution, refresh rate, and Disconnect Display, partial presets, live editing, and **Temporary Presets**), **Scene Automations** (12 built-in scenario templates, condition-based triggers, and automatic restoration), app effects (EQ, left/right balance, and Audio Units), output tuning and effects (six-band EQ, offline headphone correction, Audio Units, stereo pairing, balance, automatic **Latency Calibration**, and ±1 ms / ±5 ms latency tuning), Input Mix & Split Input for recording, Brightness Upscaling on eligible displays, custom global hotkeys, Shortcuts actions, desktop widgets, Raycast, iPhone remote control, MIDI controllers, Stream Deck, and CLI & MCP write/control actions (including automation rule management, Temporary Presets, and dry-run previews for Pro writes).

Tutti Remote is free to download on iPhone; controlling your Mac requires Tutti Pro on the Mac.

**US$19.99 for one Pro license or US$34.99 for two independent licenses. One-time purchase, tax included.** Includes a 7-day Pro trial, one active Mac per license, and a 14-day refund policy. When the trial ends, free features keep working. [Compare plans and get Pro](https://tutti.barrybarrywu.com/#pricing).

## Hardware controllers & automation

- **Built-in Scene Automations, Keep Awake & Timed Actions** — configure condition-based rules with 12 built-in templates in **Settings → Automations** or start **Temporary Presets** from the menu panel (Pro); start **Keep Awake** or **Automations → Timed Actions** directly from the menu bar right-click menu (Free).
- **MIDI controllers** — connect a CoreMIDI-compatible MIDI 1.0 keyboard or fader surface over USB or Bluetooth. Enable MIDI in **Settings → Controllers**, then assign the controls from a built-in template or use MIDI Learn. No pairing with Tutti is needed.
- **Stream Deck and Stream Deck+** — enable Stream Deck control in **Settings → Controllers** and enter the pairing code in the plug-in's settings. Pairing is local to the same Mac and does not require iPhone Remote. Install the plug-in directly from [Elgato Marketplace](https://marketplace.elgato.com/product/tutti-5a8e8285-f21a-40d7-b611-c15042314b84).
- **[Tutti Remote for iPhone](https://apps.apple.com/app/tutti-remote/id6788375184)** — control outputs (including AirPlay & HomePod in iOS 2.1.0+), device and app volume, music playback, and display brightness over your local network.
- **[Raycast](https://www.raycast.com/Barrybarrywu/tutti)** — set volume, mute, or apply a preset.
- **Shortcuts, Siri & Spotlight** — use Tutti actions to switch presets, mute, or set volume in your workflows. See the [setup guide](https://tutti.barrybarrywu.com/docs/).
- **[CLI & MCP](https://tutti.barrybarrywu.com/docs/#cli-mcp)** — use the bundled CLI or local stdio MCP server from scripts and agents on the same Mac. No pairing code is required. Read-only status, event watching, diagnostics, and manual Keep Awake and Countdown Actions (`keep-awake` / `countdown`) are free. Creating or editing automation rules, Temporary Presets, other write actions, and their `--dry-run` checks require Tutti Pro.

Use the [Agent Setup Instructions](https://raw.githubusercontent.com/BarryBarrywu/tutti/main/llms.txt) to let an assistant install and connect Tutti. For an assistant that's already connected, the [Agent Skill](skills/tutti/SKILL.md) explains how to use it.

## Compare Tutti, SoundSource, FineTune, and BetterDisplay

Tutti Pro can recall audio devices, per-app settings, and full display setups (brightness, resolution, refresh rate, and Disconnect Display) in one preset—and trigger them automatically with Scene Automations. SoundSource focuses on system-wide Audio Unit routing and output groups. FineTune offers open-source per-app volume and routing. For virtual displays or custom resolutions, see BetterDisplay.

| Workflow | Tutti | SoundSource 6 | FineTune | BetterDisplay 5 |
|---|---|---|---|---|
| Multi-output playback | Free playback, including AirPlay & HomePod. Pro adds stereo split, balance, automatic Latency Calibration, and ±1 ms delay tuning | Output groups, including AirPlay | Multi-device routing | Not listed |
| Per-app volume, routing & effects | Volume, Turbo and App Route (Free). App effects (Pro) with EQ, left/right balance and Audio Units | Volume + 10-band EQ + routing | Volume + 10-band EQ + routing | Not listed |
| Output processing & effects | 6-band EQ, offline headphone correction, Audio Unit chains (with crash quarantine) | Headphone EQ, Audio Unit effects | AutoEQ headphone correction | Not listed |
| Recording input mixing | Input Mix (stereo) & Split Input (4-ch) | Not listed | Not listed | Not listed |
| Display control | Brightness, existing modes, upscaling, temporary disconnect, DDC software-dimming fallback | Not listed | Not listed | Brightness, flexible HiDPI, virtual screens and more |
| Combined audio + display presets & automations | Yes — audio, mic, apps, per-display brightness/resolution/refresh rate/disconnect, partial presets, Temporary Presets, and Scene Automations (Pro); Keep Awake & Timed Actions (Free) | Not listed | Not listed | Not listed |
| Companion iPhone remote | Tutti Remote | Not listed | Not listed | Not listed |
| Other strengths | MIDI controllers, Stream Deck, and CLI & MCP for audio, display, and automation workflows | System-wide Audio Unit routing | Open-source | Custom resolutions, virtual displays, PIP and 3D LUTs |
| Installation | No virtual audio driver or system extension | ARK plugin + audio permissions | App + audio capture permission | App installation |

“Not listed” means the cited official documentation does not advertise that workflow; it is not a tested claim that the capability is impossible. This is a documentation comparison, not a performance or hardware-compatibility test. Tutti's system and display requirements still apply.

Tutti capabilities reflect version 2.4. The third-party comparisons are from September 19, 2026. [SoundSource features](https://rogueamoeba.com/soundsource/), [installation requirements](https://rogueamoeba.com/support/manuals/soundsource/?page=Permissions), [FineTune features and setup](https://github.com/ronitsingh10/FineTune#readme), and [BetterDisplay features](https://github.com/waydabber/BetterDisplay#readme).

## Compatibility & support

| Capability | Requires |
|---|---|
| Multi-output audio and device controls | macOS 13+ |
| AirPlay & HomePod (multi-output, solo, and App Route) | macOS 14.4+, AirPlay 2 devices, System Audio Recording permission (Free; output effects, delay, balance, Presets, and Tutti Remote require Pro) |
| Automatic Latency Calibration | macOS 13+ (macOS 14.4+ with AirPlay & HomePod), Mac, USB, or iPhone microphone with Microphone permission, Tutti Pro |
| Per-app volume, Turbo and App Route | macOS 14.4+ (Free) |
| App effects (EQ, left/right balance, Audio Units) | macOS 14.4+ (Pro) |
| Output processing (EQ, headphone correction, Audio Units) & Input Mix / Split Input | macOS 14.4+ (Pro) |
| Display controls & Disable Hardware Control (DDC) | macOS 15+; available controls depend on the display and connection |
| Temporary secondary-display disconnection | Apple Silicon Mac, macOS 15+ (Free) |
| Keep Awake & Timed Actions | macOS 13+ (Free; 20% low-battery cutoff applies to MacBooks) |
| Scene Automations & Temporary Presets | macOS 13+ (display actions require macOS 15+; per-app actions require macOS 14.4+; Tutti Pro) |
| Keyboard volume & brightness keys | macOS 13+ for volume keys; macOS 15+ with Display Control for brightness keys. Permissionless by default on macOS 27.3+ (no System & App Protection Override or Accessibility permission needed); earlier macOS defaults to Full Compatibility and can also switch manually |
| MIDI controllers | macOS 13+, CoreMIDI-compatible MIDI 1.0 input, Tutti Pro |
| Stream Deck plugin | macOS 13+, Stream Deck software 7.1+, Tutti Pro. Specific actions still depend on macOS and hardware support |

AirPlay & HomePod supports HomePod, stereo pairs, home theater, and Apple TV (requires AirPlay 2 devices, macOS 14.4+, and System Audio Recording permission)—grouped with local speakers, solo, or routed per app via App Route. Selecting an AirPlay device inside Tutti enables multi-output playback, App Route, and Pro output effects (EQ, Audio Units, delay, and left/right balance); switching through macOS Control Center uses the low-latency single-device native AirPlay path with no output effects, and Tutti steps aside automatically. While primary AirPlay multi-device playback is active, output EQ and Audio Units on mirrored local outputs pause. Bluetooth outputs may need latency tuning; adding delay cannot make a slow output arrive sooner, and one-time calibration cannot prevent ongoing Bluetooth drift. On macOS 27.3 and later, native keyboard volume- and brightness-key takeover works out of the box with no extra permissions—no System & App Protection Override or Accessibility permission, no permission prompts, and no persistent blue menu bar indicator. Volume keys and brightness keys can be toggled independently in Settings → Shortcuts, and takeover mode can also be switched manually between No Permission Required and Full Compatibility (which uses Accessibility / System & App Protection Override permission) on earlier macOS versions or when another key-remapping tool conflicts.

For **direct HomePod playback** in Tutti, check Home Settings → Speakers & TV in the Home app. “Only People Sharing This Home” (HTTP 403) and “Require Password” (HTTP 401) currently prevent Tutti from connecting. “Anyone on the Same Network” with “Require Password” off works, but also lets others on your network play audio on your HomePod. Restoring restrictions may let playback continue, but blocks reconnection.

Output processing is unavailable in stereo-pairing mode. If a third-party Audio Unit plug-in causes Tutti to quit unexpectedly, Tutti automatically quarantines that plug-in on next launch while keeping your presets and settings intact (with a **Retry** button), and falls back to **Generic Controls** if only its custom UI fails; a first-time crash in a shared Audio Unit host can still interrupt active playback, and third-party plug-ins may require their own licenses. Input Mix recording has been tested with OBS 33.0.1, IINA 1.5.0 and Sony ECM-S1 on an M2 Max Mac Studio running macOS 27.0.1. Audition and Tencent Meeting remain unqualified, and QuickTime may record silence when reopening the same active input. Reselect the input if needed after changing its channel layout. Continuous recording through sleep is not guaranteed.

Brightness upscaling depends on the display's EDR headroom and connection. It can affect HDR content and color accuracy; Tutti does not detect HDR content or automatically disable gain. Group controls, keys, scrolling, Remote, and automation stay within 100%. Read the [compatibility and setup guide](https://tutti.barrybarrywu.com/docs/#upscaling) before enabling it.

Need help? Read the [documentation](https://tutti.barrybarrywu.com/docs/), [report an issue](https://github.com/BarryBarrywu/tutti/issues), or email [support@barrybarrywu.com](mailto:support@barrybarrywu.com). Join [Discord](https://tutti.barrybarrywu.com/discord) or follow updates on [X](https://x.com/BarryBarrywu), [Instagram](https://www.instagram.com/iambarrywu/), [Threads](https://www.threads.com/@iambarrywu), [Reddit](https://www.reddit.com/user/Barrybarrywu/), [YouTube](https://www.youtube.com/channel/UCMQPgVXHALPedLmt_EhVygw), and [Telegram](https://t.me/tuttiapp).

Tutti is closed-source. This repository hosts downloads, releases, automatic-update metadata, and issue reports. Binaries are distributed under the [EULA](https://tutti.barrybarrywu.com/terms/).

The display brightness engine builds on [Crisp](https://github.com/didriksg/Crisp). Thanks to didriksg and its contributors.

