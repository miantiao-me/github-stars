---
project: reylo
stars: 1941
description: |-
    Import .sql files into TypeScript with full type inference and zero codegen.
url: https://github.com/reylosql/reylo
---

<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="site/public/readme-logo-dark.svg" />
    <img src="site/public/readme-logo-light.svg" width="160" alt="Reylo" />
  </picture>
</h1>

<p align="center">Import <code>.sql</code> files into your TypeScript code with full type inference</p>

<p align="center">
  <a href="https://github.com/reylosql/reylo/actions/workflows/test.yml"><img src="https://github.com/reylosql/reylo/actions/workflows/test.yml/badge.svg?branch=main" alt="test status" /></a>
  <a href="https://opensource.org/licenses/MIT"><img src="https://img.shields.io/github/license/reylosql/reylo?style=flat" alt="License: MIT" /></a>
  <a href="https://www.npmjs.com/package/reylo"><img src="https://img.shields.io/github/v/release/reylosql/reylo?label=npm" alt="npm version" /></a>
  <a href="https://github.com/reylosql/reylo"><img src="https://img.shields.io/github/stars/reylosql/reylo" alt="GitHub stars" /></a>
</p>

<div align="center">
  <a href="https://reylo.dev/docs">Read the docs →</a> · <a href="https://reylo.dev/play">Try it in your browser →</a>
</div>

<br/>

<p align="center">
  <img src="site/public/readme-demo.gif" alt="An editor: hovering a query's result shows its type, which follows the SQL as the SQL changes" />
</p>

<br/>

If you have a file like this:

```sql
-- get_author.sql
select u.id, u.name, count(p.id)::int as post_count
from users u
left join posts p on p.user_id = u.id
where u.id = :id::int
group by u.id
```

You can import it directly from a TypeScript file like this:

```ts
// main.ts
import postgres from "postgres";
import getAuthor from "./get_author.sql";

const db = postgres(process.env.DATABASE_URL!);

const author = await getAuthor.run(db, { id: 1 });
// { id: number; name: string; post_count: number } | null
```

Reylo is powered by TypeScript [content mappers](https://github.com/microsoft/typescript-go/pull/4712), introduced in [TypeScript 7.1](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-rc/) (release candidate), which let you dynamically define static types for external file types and integrate them directly into TypeScript compilation.

Reylo is the perfect option for the agent era:

- 💪 **The full power of SQL** — any syntax, function or operator your database supports
- 🌵 **DRY** — no redundant hand-written types
- 🎯 **Checked against your database** — a misspelled column is a type error
- 🤖 **Agent-friendly** — DRY code is more maintainable for agents
- 🧩 **Postgres, MySQL, SQLite, ClickHouse (preview), and SQL Server (preview)** — Neon, PlanetScale, Cloudflare D1, Turso, Aurora DSQL, and more
- 🔌 **Bring your own driver** — `pg`, postgres.js, `mysql2`, `better-sqlite3`, `@clickhouse/client`, `mssql`, and [more](#supported-drivers)
- ⚡ **No codegen** — no generated files, no watcher

## Setup

To install Reylo, you'll need:

- **TypeScript 7.1.1-rc or later.** Install the release candidate with `npm install -D typescript@rc` (`7.1.0-beta` does not work).
- **Node 24 or later.**
- **A running dev database.** Postgres, MySQL 8.0.38 or later, a SQLite file, ClickHouse 25.11 or later (in preview), or SQL Server 2019 or later (in preview): Reylo reads your current schema from it.

Install Reylo, which brings its engine for your machine, and TypeScript 7.1:

```sh
npm install reylo
npm install -D typescript@rc
```

Add Reylo to `tsconfig.json`, for `.sql` files and for its project file, `.reylo.yaml` or `.reylo.yml`:

```jsonc
// tsconfig.json
{
  "compilerOptions": { /* ... */ },
  "contentMappers": [{ "package": "reylo" }]
}
```

Then type-check with `--runExternalCode`, which lets `tsc` run content mappers:

```jsonc
// package.json
{
  "scripts": {
    "typecheck": "tsc --noEmit --runExternalCode"
  }
}
```

Point Reylo at your dev database with `DATABASE_URL`, in your environment or in `.env`. Its scheme tells Reylo which database you use:

```sh
# .env
DATABASE_URL=postgres://localhost:5432/app  # or mysql://…, sqlite:./path/to/your.db, clickhouse+http://…, or sqlserver://…
```

To make `.sql` imports work at run time too, load Reylo where your code runs. On Node, set `"type": "module"` in `package.json` and load Reylo's preload with `--import`:

```sh
node --env-file=.env --import reylo/register main.ts
```

For Bun, Nub, Vite, Next.js, esbuild, Rolldown, Rollup, webpack, Rspack, Cloudflare Workers and Jest, add [the plugin for your setup](https://reylo.dev/docs/typescript#plugins), or copy its complete [example project](https://github.com/reylosql/reylo/tree/main/examples). To see the types as you type, set up [your editor](https://reylo.dev/docs/typescript#editors).

To give your coding agent Reylo's rules for writing and running queries, install its skill:

```sh
npx skills add reylosql/reylo --skill reylo
```

## Usage

Write a query in a `.sql` file, import it, and run it with your database driver:

```sql
-- get_user.sql
select id, name, email from users where id = :id::int
```

```ts
import getUser from "./get_user.sql";

const user = await getUser.run(db, { id: 1 });
// { id: number; name: string; email: string | null } | null
```

Name each parameter with a colon, and give it a type with a cast where the query doesn't pin one down. Pass `.run()` your driver's client: a pool, a client, or a connection or transaction taken from one.

It resolves to the rows, shaped by how many the query can return:

| The query | Resolves to |
| --- | --- |
| A match on a primary or unique key, or `limit 1` | `Row \| null` |
| An aggregate without `group by`, a one-row `insert … returning` | `Row` |
| An `insert`, `update` or `delete` without `returning` | `void` |
| Anything else | `Row[]` |

An imported query also has `.runSync()`, `.try()`, `.readOnly`, `.bindClient()`, `.sql`, `.raw` and `.source` ([Usage](https://reylo.dev/docs/typescript#usage)). Every query Reylo runs is published on Node's tracing channel `reylo:query`, for a tracer or a logger to subscribe to ([Observability](https://reylo.dev/docs/typescript#observability)).

## What Reylo infers

To type a query, Reylo has your dev database prepare it, without running it, and reads back the type of every column and parameter. On top of that, it infers:

- **Nulls** — a column is nullable unless its schema, a join or a `where` test rules null out.
- **Cardinality** — a match on a unique key is one row or `null`, and an aggregate is exactly one row.
- **Unions** — an enum, or a column whose check constraint lists its values, is a union of them.
- **JSON** — JSON the query builds, and a JSON column with a JSON Schema check, keep their shape.

Each has examples in [Inference](https://reylo.dev/docs/inference).

## Supported drivers

Reylo is bring-your-own-driver. Pass `.run()` a client from any of these, or a Drizzle connection or Knex instance over one:

- **Postgres** — `pg`, postgres.js, `Bun.sql`, PGlite, Neon, `pg-promise`, `slonik`, `@vercel/postgres`, Drizzle Postgres
- **MySQL** — `mysql2`, `mariadb`, PlanetScale, `Bun.sql`
- **SQLite** — `better-sqlite3`, `node:sqlite`, `bun:sqlite`, `Bun.sql`, libSQL, Turso, SQLite Wasm, sql.js, Cloudflare D1 and Durable Objects, `sqlite3`, `sqlite`
- **ClickHouse** (preview) — `@clickhouse/client`, `@clickhouse/client-web`
- **SQL Server** (preview) — `mssql`

Inside an Effect, run queries with `effect(query, params)` from `reylo/effect` over `@effect/sql-pg`, `@effect/sql-mysql2`, `@effect/sql-sqlite-*`, `@effect/sql-d1` or `@effect/sql-libsql`.

## Documentation

[reylo.dev/docs](https://reylo.dev/docs) covers the rest: every plugin and editor, configuration, errors, each database's data types and edge cases, and [Reylo Migrate](https://reylo.dev/docs/migrate) for SQL-first schema migrations. Agents can read it all as Markdown at [reylo.dev/llms.txt](https://reylo.dev/llms.txt), or fetch any page with `Accept: text/markdown`. To move a Prisma project's queries to Reylo, see [Migrating from Prisma](https://reylo.dev/docs/prisma).

## Contributing

[CONTRIBUTING.md](CONTRIBUTING.md) covers what Reylo takes and how to report a bug or open a pull request.

## License

[MIT](LICENSE)

