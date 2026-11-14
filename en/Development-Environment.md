[[日本語|開発環境とコマンド]] | **English**

## How the environment is laid out

Each application runs one MariaDB and one Mailpit, shared by all of its worktrees. Each worktree has its own Nginx and PHP containers and its own databases.

```text
Application (owned by the primary checkout)
├─ Shared: MariaDB 10.11 / Mailpit / Composer cache
├─ Primary checkout   … Nginx + PHP, DBs: app / app_testing / app_e2e
├─ Extra worktree A   … Nginx + PHP, DBs: app_w<hash> / …_testing / …_e2e
└─ Extra worktree B   … same
```

- Development, Pest, and E2E use separate databases with separate accounts, so tests cannot wipe development data.
- All mail lands in the shared Mailpit, mixed across worktrees.
- The reasoning and trade-offs are in [TADR-0014](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0014-shared-worktree-infrastructure.md).

## Port allocation

An application owns 100 ports starting at `DEV_PORT_BASE` in `.env.example` (20000 for the template). `mise run setup` writes the values to `.env`; you do not edit them by hand.

| Port | Use |
| --- | --- |
| base + 0 | Web (Nginx) for the primary checkout |
| base + 1 | Vite for the primary checkout |
| base + 2 | MariaDB (shared) |
| base + 3 / + 4 | Mailpit SMTP / UI (shared) |
| base + 5 | E2E server for the primary checkout |
| base + 10n + 0 / 1 / 5 | Web / Vite / E2E for the nth extra worktree (n is 1–9) |

Up to nine extra worktrees can exist at once. `mise run dev:info` prints the actual URLs.

## Developing in worktrees

Use one branch and one worktree per task and merge through a pull request. Branch from `develop`, or from `main` when the app has no `develop`.

### With Orca

1. Register the primary checkout in Orca.
2. Create a worktree per task. `orca.yaml` runs `mise run setup` automatically, and the agent starts once it finishes.
3. Archiving a worktree runs `mise run worktree:remove`, which deletes its containers, databases, database accounts, and port slot. Save any data you need first.

Orca reads `orca.yaml` from the new checkout, so commit changes to it before creating a worktree.

### Without Orca

```bash
git worktree add ../my-app-feature -b feature/xxx develop
cd ../my-app-feature
mise run setup
mise run dev:info

# Clean up, in this order
mise run worktree:remove
cd ../my-app && git worktree remove ../my-app-feature
```

### Rules

- **Do not move or delete the primary checkout.** It holds the shared database's data and its path is registered.
- **Do not share `.env`, `storage`, `vendor`, `node_modules`, `bootstrap/cache`, or `public/build` between worktrees.** Setup stops when one is a symlink; remove them from Orca's Shared Paths too.
- **Leave `DB_URL` empty.** It would override the worktree's database settings.
- **Use a separate browser profile per worktree.** Ports do not isolate cookies, so sign-in state would mix.

An extra worktree's `.env` starts as a copy of the primary checkout's `.env`, so local settings such as Google sign-in keys carry over when you put them there.

## Commands

PHP, Composer, and Artisan run inside the `app` container; Node and pnpm run on the host. Most operations are `mise run <task>` (`mise tasks` lists them).

### Environment

| Command | What it does |
| --- | --- |
| `mise run setup` | Prepares the environment from scratch; safe to rerun |
| `mise run up` / `stop` / `down` | Starts / stops / removes the containers; database data stays |
| `mise run dev:info` | This worktree's URLs, database name, and Compose project |
| `mise run infra:stop` | Stops the shared MariaDB and Mailpit after every worktree is down |
| `mise run worktree:remove` | Deletes an extra worktree's containers, databases, accounts, and port slot |
| `mise run app` | Opens a shell in the `app` container |
| `mise run logs` / `ps` | Container logs / list |

### Database and Laravel

| Command | What it does |
| --- | --- |
| `mise run migrate` / `rollback` / `status` | Migrations |
| `mise run seed` / `fresh` | Seed / rebuild and seed |
| `mise run route` | Route list |
| `mise run clear` | Clears caches |
| `mise run wayfinder` | Generates TypeScript helpers for routes and controllers |
| `mise run composer:install` / `composer:update` | Composer |

Run any other Artisan command with `docker compose exec app php artisan …`.

### Frontend

| Command | What it does |
| --- | --- |
| `pnpm dev` | Vite dev server with HMR |
| `mise run assets` | Production build; also removes a `public/hot` left by a stopped Vite |
| `pnpm fix` | Oxlint safe fixes and Oxfmt formatting |
| `pnpm lint:check` / `types:check` / `format:check` | Lint / type check / format check |

Never start Vite twice: stopping one removes `public/hot`, and the app stops using the other. If pages break after Vite stops, run `mise run assets`.

Test and check commands are in [[Testing and Quality|Testing-and-Quality]].

## Commit hooks

`pnpm install` configures the hooks. A commit runs:

1. Formatting and safe fixes on staged files (Pint and Wayfinder regeneration for PHP; Oxlint and Oxfmt for JS / TS)
2. Whole-project checks (`pnpm check:hooks`: lint, type check, frontend unit tests, doc links, PHPStan)

PHP checks run in the `app` container, so keep it running when you commit. Hooks are configured per checkout, so a new worktree needs `mise run setup` (or `pnpm install`) too.

## Further reading

- [docs/worktree-development.md](https://github.com/lefmarna/harnavel/blob/main/docs/worktree-development.md): worktree caveats
- [docs/branches-and-ci.md](https://github.com/lefmarna/harnavel/blob/main/docs/branches-and-ci.md): branches and CI
