---
project: arene
stars: 844
description: |-
    opinionated design system built on base-ui & stylex
url: https://github.com/arc1hq/arene
---

# arene

<a href="https://www.arene.style">
  <img src=".github/banner.svg" width="1000" alt="The arene mascot, a hexagon with two eyes, rolls over plain browser controls and turns them into arene components, then rolls back and turns everything dark, while three cursors comment" />
</a>

An opinionated React design system built on [Base UI](https://base-ui.com) and [StyleX](https://stylexjs.com).

Every component is documented at [arene.style](https://www.arene.style) with its dependencies and full source. After the one-time [setup](https://www.arene.style/docs/installation), add one with `npx shadcn@latest add @arene/<name>` or copy it by hand. Either way the source lives in your project and you own it from there.

## Structure

```
apps/
  web         TanStack Start docs site consuming the design system

packages/
  ui          Design system — base components, layout primitives, theme tokens
  icons       The arene logo and brand marks the docs site uses
  typescript-config   Shared tsconfig presets
```

## Getting Started

```bash
pnpm install
pnpm dev
```

## Commands

| Command            | Description                                  |
| ------------------ | -------------------------------------------- |
| `pnpm dev`         | Run all apps in parallel                     |
| `pnpm dev:web`     | Run only `apps/web`                          |
| `pnpm build`       | Production build                             |
| `pnpm lint`        | Lint all workspaces                          |
| `pnpm fmt`         | Format all files                             |
| `pnpm check-types` | Typecheck all workspaces                     |
| `pnpm knip`        | Find unused files, exports, and dependencies |
| `pnpm clean`       | Clear build caches                           |

## Usage

Inside the repo, apps import components and tokens through the `@ui/` tsconfig path alias:

```ts
import { Button } from "@ui/base/button"
import { color, space } from "@ui/theme/tokens.stylex"
```

And the token layer through CSS:

```css
@import "@arene/ui/theme.css";
```

## Tech Stack

- **Monorepo** — [Turborepo](https://turbo.build) + [pnpm](https://pnpm.io) workspaces
- **Framework** — [TanStack Start](https://tanstack.com/start)
- **Styling** — [StyleX](https://stylexjs.com), compiled to atomic CSS
- **Components** — [Base UI](https://base-ui.com)
- **Linting** — [oxlint](https://oxc.rs)
- **Formatting** — [oxfmt](https://oxc.rs)
- **Language** — [TypeScript](https://www.typescriptlang.org)

## License

[MIT](LICENSE)

