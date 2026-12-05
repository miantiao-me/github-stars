---
project: codex-resets-bar
stars: 2
description: |-
    Single-file Metrix.Bar dashboard that tracks OpenAI Codex quota reset announcements
url: https://github.com/0tt0/codex-resets-bar
---

# Codex Resets Bar

**English** · [简体中文](README.zh-CN.md)

Never miss a Codex quota reset again.

<img src="docs/screenshot-en.webp" width="520" alt="The Codex Resets panel: latest reset, stats, a four-month calendar and recent announcements">

A menu bar dashboard for [Metrix.Bar](https://metrix.bar) that watches OpenAI Codex reset announcements and tells you when one lands — in the menu bar, the panel, the notch and desktop widgets.

## Install

Open the link, then open the downloaded file — Metrix.Bar imports `.bar` dashboards directly.

- [`codex-resets.bar`](https://cdn.jsdelivr.net/gh/0tt0/codex-resets-bar@v0.5.0/codex-resets.bar)

Or paste this into your browser's address bar to import straight from the CDN:

```text
metrixbar://install?url=https%3A%2F%2Fcdn.jsdelivr.net%2Fgh%2F0tt0%2Fcodex-resets-bar%40v0.5.0%2Fcodex-resets.bar&sha256=1664566545a2fbbb9c033766932a99f14902a37054f37addf44e4904a4521df7
```

GitHub strips custom schemes from rendered Markdown, so that link is copyable text rather than a clickable anchor.

## What you get

- **How long since the last reset**, in local time or UTC.
- **Regular vs. banked resets**, labelled differently.
- **A four-month calendar** — the rhythm, not just the latest entry.
- **A menu bar dot strip** — the last 30 days at a glance, orange for regular and peach for banked resets.
- **Pace** — resets in 30 days, average interval, days since the last.
- **A notification when a new announcement drops** — and never a stale one on install. Click it to jump straight to the announcement.
- **A menu with the latest announcements** — unread count, how long ago, and one click to open any of them.
- **Notch support** (Plus) — days since the last reset in the notch, with the latest announcement on click.
- **Cached data after a restart or offline** — the last good data is shown, marked as the last failed refresh.
- **One-click screenshot sharing.**

## Good to know

- It refreshes every **2 minutes**. A failed request keeps the last good data and offers Retry.
- Requests go straight to `codex-resets.com`, so that host must be reachable.
- Alerts are on by default and can be turned off in the settings.
- The dashboard language follows your Metrix.Bar display language (Chinese for `zh*`, English otherwise).

## Credits & license

Data comes from the public [codex-resets.com](https://codex-resets.com) API. Not affiliated with codex-resets.com or OpenAI.

Building from source, the architecture and the host quirks this dashboard works around are documented in [AGENTS.md](AGENTS.md).

[Apache-2.0](LICENSE). "OpenAI" and "Codex" are trademarks of OpenAI, used only to identify the monitored service.

