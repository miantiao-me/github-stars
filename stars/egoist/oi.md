---
project: oi
stars: 179
description: |-
    oi coding agent
url: https://github.com/egoist/oi
---

<img src="assets/icon.svg" width="64" height="64" alt="oi">

A coding agent in one native binary. It works with any model, reviews risky actions before they run, and can rewind any change, files included.

## Install

```sh
curl -fsSL https://oi.egoist.dev/install.sh | sh
```

On Windows:

```powershell
irm https://oi.egoist.dev/install.ps1 | iex
```

Or with [mise](https://mise.jdx.dev):

```sh
mise use -g github:egoist/oi
```

The binary is checksum-verified and updates itself daily (`oi update` to update now).

## Quick start

```sh
oi                              # terminal UI; run /provider to add an API key
oi login codex                  # or sign in with a ChatGPT (or Grok) subscription
oi -p "fix the failing test"    # one-shot; answer on stdout
oi -c                           # continue the latest session in this directory
oi -m openai/gpt-6.2-sol        # any provider/model
oi serve --web                  # web UI and HTTP API on 127.0.0.1:4096 (--host: also on your network and tailnet)
```

## Features

- **Any model.** Anthropic, OpenAI, Gemini, DeepSeek, OpenRouter, Ollama, LM Studio, and every provider on [models.dev](https://models.dev). Switch mid-session.
- **Subscriptions.** Sign in with a ChatGPT or Grok plan (`oi login codex`, `oi login grok`) instead of an API key.
- **Optional sandbox.** With `--sandbox on`, commands run under Landlock (Linux) or Seatbelt (macOS): writes stay in the workspace unless a command names another directory, which is approved like any write there.
- **Approvals.** File changes show their diff first; permission rules allow, ask or deny ahead of time.
- **Rewind.** Move back to any point in a session and the files follow. The next prompt starts a new branch.
- **Sub-agents.** Delegate tasks to agents that run in parallel, in the background, or in their own git worktree.
- **Extensible.** MCP servers, skills, custom commands, hooks and JavaScript plugins.
- **Embeddable.** ACP over stdio for editors, a local HTTP API with a web UI, and a C library.

## Documentation

- [Getting started](docs/getting-started.md): install, the terminal UI, scripting
- [Configuration](docs/configuration.md) · [Providers](docs/providers.md) · [Permissions](docs/permissions.md)
- [Prompts, commands and skills](docs/prompts.md) · [Tools](docs/tools.md) · [Rewind](docs/rewind.md)
- [Sub-agents](docs/subagents.md) · [Codemode](docs/codemode.md) · [MCP](docs/mcp.md) · [Hooks](docs/hooks.md) · [Plugins](docs/plugins.md)
- [Integrations](docs/integrations.md): ACP, HTTP, web UI, C ABI
- [Security model](docs/security.md) · [Architecture](docs/architecture.md) · [Platforms and limitations](docs/platforms.md)
- [Development](docs/development.md): building, testing, releases · [Design](DESIGN.md)

## Build

```sh
zig build -Doptimize=small      # needs only Zig 0.17.1 (mise install)
bun install && bun run build:web # optional: the web UI, embedded by the next zig build
```

## License

MIT © [egoist](https://github.com/egoist)

