---
project: liquid-glass
stars: 8167
description: |-
    Open-source glass controls for React: every button, switch and slider is a refracting WebGL lens with spring physics.
url: https://github.com/bilalgursen/liquid-glass
---

# Liquid Glass UI

**Docs:** https://liquidglass.onemorethink.dev · [Türkçe](https://liquidglass.onemorethink.dev/tr) · **For AI:** [llms.txt](https://liquidglass.onemorethink.dev/llms.txt)

Glass components for React, drawn in WebGL2, with behaviour from UI SDK. Each is named for the one thing it does: **press**, **merge**, **travel**, **flow**, **drag**, **hold**. Copy a file, get exactly what the demo shows. MIT.

## Install

```sh
npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/liquid-glass.json
```

or copy `src/components/liquid-glass/` into your project as `components/liquid-glass/`. Requirements: React 19, Tailwind CSS v4, an `@/` alias. Vue, Svelte, Solid and Angular are coming soon.

```tsx
import { GlassButton } from '@/components/liquid-glass'

<GlassButton>Get started</GlassButton>
<GlassButton material="tinted" className="bg-sky-500 text-white">Save</GlassButton>
<GlassButton asChild><Link href="/docs">Read the docs</Link></GlassButton>
```

## The set

One verb each. Nothing overlaps, so picking one takes a second.

| Verb | Component | What it does |
| --- | --- | --- |
| Press | `GlassButton` | Clear or tinted glass button that swells under the pointer. `asChild` puts it on your own `<Link>`. Needs `@ui-sdk/core` and `@ui-sdk/react`. |
| Merge | `GlassActionButton` | Async action button: its arrow is a separate droplet that melts into the body when pressed and stays merged through Deploying… → Deployed ✓. The kit's only gooey effect. |
| Travel | `GlassTabs` | Segmented control whose selection travels as a lens. Ships `GlassLens` for your own Radix Tabs. Needs `@ui-sdk/core` and `@ui-sdk/react`. |
| Navigate | `GlassTabBar` | Floating tab bar for the main sections of an app. The selection lifts into a lens, and dragging past an end stretches the whole bar. Needs `@ui-sdk/core` and `@ui-sdk/react`. |
| Flow | `GlassBadge` | One-word badge with its text flowing through the glass. |
| Drag | `GlassSlideToConfirm` | Slide-to-confirm track: drag the glass thumb to the end to run one deliberate action (Sending… → Sent ✓); let go early and it springs back. |
| Hold | `GlassCard` | A glass card, frosted or clear, that holds your content and adapts to what is behind it. `live` for moving backdrops. |
| Share | `GlassButtonGroup` | Related actions in one body of glass, side by side or stacked, with separators and text. The whole body swells under the pointer. A toolbar: one tab stop, arrow keys between its items. Needs `@ui-sdk/core` and `@ui-sdk/react`. |
| Open | `GlassDropdownMenu` | Menu of actions that swells out of its button, or out of a whole `GlassButtonGroup`, as one body of glass. Needs `@ui-sdk/core` and `@ui-sdk/react`. |
| Unfold | `GlassPopover` | Small surface its button unfolds into, right where the button is. Needs `@ui-sdk/core` and `@ui-sdk/react`. |
| Grow | `GlassMenu` | Menu its button grows into, on any side, with submenus, checkbox and radio items, groups and shortcuts. Needs `@ui-sdk/core` and `@ui-sdk/react`. |
| Rise | `GlassDialog` | Pane of frosted glass that rises over the whole page while the page dims and waits. Forms, `inline` for a frame, a controller to open it from anywhere, `alert` for a question that must be answered. Needs `@ui-sdk/core` and `@ui-sdk/react`. |
| Part | `GlassAccordion` | Block of glass tiles that part to let one open: the tile steps away, its corners round, and its height springs open a little past its size while the answer clears from a blur. One or several open. Needs `@ui-sdk/core` and `@ui-sdk/react`. |
| Arrive | `GlassToaster` | Toasts of frosted glass. The page leans in towards the place where one is about to stand, it comes up out of it, and a ripple runs out as the page lets go. They pile up behind the newest; a press opens the pile into a list under a header of glass buttons that shows less or clears it, and each is swiped away. `toast()` from anywhere, types, promises, actions. Needs `@ui-sdk/core` and `@ui-sdk/react`. |
| Spin | `GlassDateReel` | Date and time picker of wheels that turn like a drum: flick one and it glides on and lands on an entry; drag one past its end and it stretches and comes back. Every wheel is a segment of UI SDK's Date Input, so the keyboard, typing and the form work as in any date field. Needs `@ui-sdk/core` and `@ui-sdk/react`. |
| Turn | `sweepPage` | A whole page that turns behind a wave of colour: when the work is done the page is drawn a little towards where the wave will leave from, the wave crosses the screen, and the next page is there behind it. You choose where the band comes from and its four colours. A function, not a component; no packages. |
| Slide | `RangeSlider` | Range slider whose glass pill opens into a wide lens that bends the track while it is held. Needs `@ui-sdk/core` and `@ui-sdk/react`. |
| Flip | `Switch` | On/off switch whose knob swells into clear glass as it crosses the track. Needs `@ui-sdk/core` and `@ui-sdk/react`. |
| Tick | `Checkbox` | Checkbox under a cap of clear glass, at rest too. Needs `@ui-sdk/core` and `@ui-sdk/react`. |
| Find | `GlassSearch` | Search field that looks in several layers at once: left empty, its layers bud off its end as droplets; typed in, it grows down into its results. Needs `@ui-sdk/core` and `@ui-sdk/react`. |
| Type | `GlassInput` | Text field of frosted glass whose clear button pinches off its end as a droplet while there is text and melts back in when there is none. A value that fails its check shakes the field, and its message rises in under it. Needs `@ui-sdk/core` and `@ui-sdk/react`. |
| Stretch | `GlassSelect` | Select whose list swells out of its button as one body of glass, on a neck that stretches and snaps. Ships `GlassPopup` for your own menu or popover. Needs `@ui-sdk/core` and `@ui-sdk/react`. |

No npm dependencies, except the components marked "Needs …". Every component has its own docs page with live examples, the exact demo source, "use it for / not for", props and an install command.

## AI assistants

Point your assistant at `llms.txt`, or install the skill:

```sh
npx skills add bilalgursen/liquid-glass
```

The skill (`skills/liquid-glass/`) tells agents which component to use, how to install it, and to copy the component files verbatim instead of re-implementing the glass. The examples show how to call them; their text, data and links are samples to replace.

## Develop

```sh
pnpm install
pnpm dev     # Vite dev server
pnpm build   # prerenders every page in English and Turkish, generates llms.txt, Markdown and the registry
```

See `AGENTS.md` for the repo layout and rules. Deploys to Cloudflare Pages (`.output/public`).

## Sponsors

Liquid Glass is free and MIT licensed, built and maintained by one person. Sponsors pay for the time that goes into new components, fixes and the docs.

<!-- Sponsor logos go here, by tier (Platinum, Gold, Silver): one row per sponsor in src/site/sponsors.tsx, one cell here. -->

**Gold**

<a href="https://thriveondev.com/?utm_source=github.com/bilalgursen/liquid-glass"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/sponsors/thriveondev-dark.svg"><img src=".github/sponsors/thriveondev.svg" alt="ThriveOnDev" width="240" height="72"></picture></a>

**Individual sponsors**

<a href="https://github.com/f"><img src="https://github.com/f.png?size=96" alt="@f" width="48" height="48"></a>

[Become a sponsor](https://github.com/sponsors/bilalgursen) · [Where your logo appears](https://liquidglass.onemorethink.dev/sponsors)

## License

MIT — see `LICENSE`.

