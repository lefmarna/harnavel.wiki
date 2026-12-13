[[日本語|開発環境とコマンド]] | **English**

This page explains the execution foundation of Harnavel's **Inner Loop**: isolated worktrees, parallel development with Orca, the unified Docker + `mise` command interface, and pre-commit hooks.

## Environment design

When AI agents and humans work on multiple tasks concurrently, colliding containers, databases, and ports break the fast feedback loop. Each Harnavel application runs one shared MariaDB and one shared Mailpit across all of its worktrees, while completely isolating Nginx, PHP, and databases per worktree.

![Local Development Environment Architecture](images/local-dev-environment-en.png)

This layout keeps memory overhead low while letting multiple tasks and AI agents run in parallel without colliding.

- **Isolated databases, accounts, and test locking**: Development, Pest, and E2E each get separate databases and restricted accounts, so test runs never overwrite development data. Inside a worktree, `scripts/run-pest-locked.sh` serializes DB-backed Pest processes so manual runs and agent verification hooks never race.
- **Consistent host toolchain and low-noise output**: PHP, Composer, and Artisan run inside the `app` container, while `mise` pins Node and pnpm on the host from `mise.toml`. `mise.toml` also forwards agent environment variables (`AI_AGENT`, `CLAUDECODE`, `CODEX_THREAD_ID`, `ANTIGRAVITY_AGENT`, `GEMINI_CLI`) into the container so `laravel/pao` automatically compacts Pest and Larastan output for AI agents.
- **Accepted trade-offs**: Mail from all worktrees lands in the shared Mailpit, and browsers do not isolate cookies by port, so each worktree needs its own browser profile. See [TADR-0014](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0014-shared-worktree-infrastructure.md) for the full rationale.

## Port allocation

Each application reserves a 100-port block starting at `DEV_PORT_BASE` in `.env.example` (`20000` for the template). `mise run setup` writes the computed ports into `.env` automatically; do not edit them by hand.

| Port | Purpose |
| --- | --- |
| base + 0 | Primary checkout Web (Nginx) |
| base + 1 | Primary checkout Vite |
| base + 2 | MariaDB (shared) |
| base + 3 / + 4 | Mailpit SMTP / Web UI (shared) |
| base + 5 | Primary checkout E2E server |
| base + 10n + 0 / 1 / 5 | Web / Vite / E2E for the nth extra worktree (n = 1–9) |

Up to nine extra worktrees can exist concurrently. Run `mise run dev:info` to inspect the current worktree's URLs and database names.

## Developing in parallel with worktrees

Create one branch and one worktree per task and merge via pull request. Branch from `develop` (or from `main` in apps without `develop`).

### With Orca

1. Register the primary checkout in Orca.
2. Create a worktree per task. The bundled `orca.yaml` runs `mise run setup` automatically and waits for completion before starting the AI agent.
3. Archiving a worktree automatically runs `mise run worktree:remove`, deleting its containers, databases, database accounts, and port slot. Save any data you need first.

Orca reads `orca.yaml` from the new checkout, so commit changes to it before creating a worktree.

### With `git worktree`

```bash
git worktree add ../my-app-feature -b feature/xxx develop
cd ../my-app-feature
mise run setup
mise run dev:info

# Clean up in this exact order
mise run worktree:remove
cd ../my-app && git worktree remove ../my-app-feature
```

### Operational constraints

- **Never move or delete the primary checkout**: It holds the shared database data directory and registered environment path.
- **Do not share generated or per-worktree paths**: `.env`, `storage`, `vendor`, `node_modules`, `bootstrap/cache`, and `public/build` must be real per-worktree files/directories. Setup refuses symlinks, so keep them out of Orca's Shared Paths too.
- **Keep `DB_URL` empty**: Setting it overrides the worktree's database configuration.
- **Use one browser profile per worktree**: Prevents sign-in cookies from colliding across ports.

An extra worktree's `.env` starts as a copy of the primary checkout's `.env`, so local settings such as Google sign-in keys carry over automatically when placed in the primary checkout.

## Everyday commands

Routine tasks live under `mise run <task>` (`mise tasks` lists all tasks). See [[Testing and Quality|Testing-and-Quality]] for test and verification commands.

### Environment

| Command | Purpose |
| --- | --- |
| `mise run setup` | Sets up or repairs the environment from scratch (safe to rerun) |
| `mise run up` / `stop` / `down` | Starts / stops / removes containers (database data stays intact) |
| `mise run dev:info` | Prints this worktree's URLs, database name, and Compose project |
| `mise run infra:stop` | Stops shared MariaDB and Mailpit after all worktrees are down |
| `mise run worktree:remove` | Deletes an extra worktree's containers, databases, accounts, and port slot |
| `mise run app` | Opens a shell inside the `app` container |
| `mise run logs` / `ps` | Tails container logs / lists containers |

### Database and Laravel

| Command | Purpose |
| --- | --- |
| `mise run migrate` / `rollback` / `status` | Runs migrations, rolls back, or checks status |
| `mise run seed` / `fresh` | Seeds the database / rebuilds and seeds |
| `mise run route` | Lists routes |
| `mise run clear` | Clears application caches |
| `mise run wayfinder` | Regenerates typed TypeScript route and action helpers |
| `mise run composer:install` / `composer:update` | Runs Composer inside the container |

Run other Artisan commands via `docker compose exec app php artisan …`.

### Frontend

| Command | Purpose |
| --- | --- |
| `pnpm dev` | Starts the Vite dev server (HMR) |
| `mise run assets` | Builds production assets and removes a stale `public/hot` left by a stopped Vite |
| `pnpm fix` | Runs Oxlint auto-fixes and Oxfmt formatting |
| `pnpm lint:check` / `types:check` / `format:check` | Checks lint, TypeScript types, and formatting |

Never run two Vite servers in the same worktree (stopping one deletes `public/hot` and breaks the other). If pages look broken after stopping Vite, run `mise run assets`.

## Pre-commit hooks (Inner Loop gate)

`pnpm install` (included in `mise run setup`) configures Vite+ Git hooks (`.vite-hooks/pre-commit`) that run on every commit:

1. **Staged-file fixes and formatting**: Wayfinder regeneration and Pint (`--format=agent`) for PHP; Oxlint and Oxfmt for JS / TS / CSS / Markdown and config files.
2. **Whole-project checks (`pnpm check:hooks`)**: Runs type-aware lint (`lint:check`), type checks (`types:check`), frontend and script unit tests (`test:unit`), doc link checks (`lint:docs`), and Larastan (`analyse`) in parallel. Whole-project checks remain read-only so unstaged edits are never accidentally restaged ([TADR-0009](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0009-frontend-quality-harness.md)).

PHP checks execute inside the `app` container, so keep containers running when committing. Although `core.hooksPath` is shared across worktrees, hook dispatchers are per checkout, so every new worktree needs `mise run setup` (or `pnpm install`).

## Further reading

- [docs/worktree-development.md](https://github.com/lefmarna/harnavel/blob/main/docs/worktree-development.md): worktree rules and caveats
- [docs/branches-and-ci.md](https://github.com/lefmarna/harnavel/blob/main/docs/branches-and-ci.md): branching strategy and CI

---

← [[Getting Started|Getting-Started]] · [[Features and Customization|Features-and-Customization]] →
