---
project: codex-resets-bar
stars: 2
description: |-
    Single-file Metrix.Bar dashboard that tracks OpenAI Codex quota reset announcements
url: https://github.com/0tt0/codex-resets-bar
---

# Codex Resets Bar

Never miss a Codex quota reset again.

A menu bar dashboard for [Metrix.Bar](https://metrix.bar) that watches OpenAI Codex reset announcements and tells you when one lands. [中文说明](README.zh-CN.md)

## Install

Open the link, then open the downloaded file — Metrix.Bar imports `.bar` files directly.

- [`codex-resets.bar`](https://cdn.jsdelivr.net/gh/0tt0/codex-resets-bar@v0.4.1/codex-resets.bar)

Or paste this into your browser's address bar to import straight from the CDN:

```text
metrixbar://install?url=https%3A%2F%2Fcdn.jsdelivr.net%2Fgh%2F0tt0%2Fcodex-resets-bar%40v0.4.1%2Fcodex-resets.bar&sha256=37037299d08f08104c5f52649f70f1ab07a7970213edde3088c5e711e38c703d
```

GitHub strips custom schemes from rendered Markdown, so that link is copyable text rather than a clickable anchor.

The dashboard language follows your Metrix.Bar display language — Chinese for `zh*` locales, English otherwise. The language is captured when the dashboard's Worker is created, so reload the dashboard after switching your system or host language.

## What you get

- **How long since the last reset**, in local time or UTC.
- **Regular vs. banked** resets, labelled differently.
- **A four-month calendar** — the rhythm, not just the latest entry.
- **Pace**: resets in 30 days, average interval, days since the last.
- **A notification when a new announcement drops**, and never a stale one on install. Click it to jump straight to the announcement.
- **Cached data after a restart or offline**: the last good data is shown, marked as last failed.
- **One-click screenshot sharing.**

![The Codex Resets panel: latest reset, stats, a four-month calendar and recent announcements](screenshot-en.webp)

## Good to know

It refreshes every 2 minutes; a failed request keeps the last good data and offers Retry. Requests go straight to `codex-resets.com`, so that host must be reachable. Alerts are on by default and can be turned off in dashboard settings.

## Development

The `.bar` file is a build artifact — the source lives in `src/` and is bundled with esbuild (zero runtime dependencies; the script never loads anything besides the codex-resets.com API).

```sh
npm install        # esbuild (dev dependency)
node build.mjs     # bundle src/ into codex-resets.bar
node build.mjs --check   # validate the committed .bar: XML, script syntax, build freshness
```

For smoke testing, a rendering harness (real API fixtures, mocked `$metrix`/`fetch`, both languages, error/retry, refresh dedup, timezone persistence, notification arming) lives outside the repo in `/tmp` and is run against the built `.bar`'s CDATA script.

## Credits & license

Data comes from the public [codex-resets.com](https://codex-resets.com) API. Not affiliated with codex-resets.com or OpenAI.

[Apache-2.0](LICENSE). "OpenAI" and "Codex" are trademarks of OpenAI, used only to identify the monitored service.

