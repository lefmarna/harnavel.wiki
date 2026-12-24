[[日本語|開発環境とコマンド]] | **English**

This page covers parallel development with worktrees and the commands you use every day. If you haven't set up an environment yet, start with [[Getting Started|Getting-Started]].

A worktree is a Git feature that gives one repository several working folders. This guide calls the folder you cloned first the **primary checkout**, and the ones you add later **additional worktrees**.

## How the environment is laid out

Nginx, PHP, MariaDB, and Mailpit run in Docker. Vite and Playwright run on the host. Each app has a single MariaDB and a single Mailpit. The web server, PHP, and databases are separate for each worktree, so parallel tasks don't affect each other.

```mermaid
flowchart TB
  subgraph primary["Primary checkout"]
    direction LR
    nginx0["Nginx"] --> app0["PHP (app)"]
  end
  subgraph extra["Additional worktrees (up to 9)"]
    direction LR
    nginx1["Nginx"] --> app1["PHP (app)"]
  end
  subgraph shared["Shared by the app"]
    direction LR
    db[("MariaDB<br/>databases per worktree")]
    mail["Mailpit"]
  end
  primary --> shared
  extra --> shared
```

- Development, Pest, and E2E use different databases. Running tests never deletes your development data.
- All worktrees send mail to the same Mailpit, so their messages are mixed together.
- Browsers don't separate cookies by port. Use a different browser profile for each worktree.

[TADR-0014](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0014-shared-worktree-infrastructure.md) explains what is shared and why. TADRs record the template's design decisions.

## Ports

Each app uses a block of 100 ports starting at `DEV_PORT_BASE` in the primary checkout's `.env`. The first value is copied from `.env.example`, which is `20000` in the template. `mise run setup` works out each port and writes it to `.env`.

| Port | Use |
| --- | --- |
| base + 0 / 1 / 5 | Web / Vite / E2E for the primary checkout |
| base + 2 | MariaDB |
| base + 3 / 4 | Mailpit SMTP / web interface |
| base + 10n + 0 / 1 / 5 | Web / Vite / E2E for the nth additional worktree (n is 1 to 9) |

Run `mise run dev:info` to see the URLs and database name of the current worktree.

## Work in parallel with worktrees

Create a branch and a worktree for each task, and merge through a pull request. What you branch from depends on the state of your app.

| State of the app | Branch from |
| --- | --- |
| It has a `develop` branch | `origin/develop` |
| You have pushed only `main` | `origin/main` |
| You haven't pushed anything | `main`. Push `main` before you open a pull request |

You create `develop` when you deploy for the first time ([[Deployment and Operations|Deployment-and-Operations]]).

### With `git worktree`

Run these in the primary checkout. Replace `my-app` with the name of your primary checkout's folder, and `origin/develop` with the branch from the table above.

```bash
git fetch origin
git worktree add ../my-app-feature -b feature/xxx origin/develop
cd ../my-app-feature
mise trust
mise run setup
mise run dev:info
```

When the work is done, push it with `git push -u origin feature/xxx` and open a pull request.

**Set the pull request's base to the branch you started from.** Even if the app has `develop`, GitHub preselects the default branch, `main`. Merging into it deploys to Production.

Always clean up in this order. `mise run worktree:remove` deletes that worktree's development, test, and E2E databases. `git worktree remove` deletes the folder, including `.env` and `storage`. Save any data you want to keep first.

```bash
mise run worktree:remove
cd ../my-app
git worktree remove ../my-app-feature
```

To use the merged changes in the primary checkout, switch it to the branch you merged into, then run `git pull` and `mise run setup`.

### With Orca

1. Register the primary checkout in Orca.
2. Create a worktree for each task. `mise run setup` runs automatically.
3. Archive the worktree when you finish. `mise run worktree:remove` also runs automatically, which deletes the databases.

If you change `orca.yaml`, commit it before creating a worktree.

### Rules to follow

- **Don't move or delete the primary checkout**: It holds the shared database files.
- **Don't share these between worktrees**: `.env`, `storage`, `vendor`, `node_modules`, `bootstrap/cache`, and `public/build`. Setup stops if any of them is a symbolic link.
- **Leave `DB_URL` empty in `.env`**: A value there overrides the worktree's own database settings.

An additional worktree's `.env` is copied from the primary checkout's `.env`. Put common values, such as Google sign-in keys, in the primary checkout so that new worktrees pick them up.

## Commands

Run `mise tasks` for the full list. Test and check commands are in [[Testing and Quality|Testing-and-Quality]].

### Environment

| Command | What it does |
| --- | --- |
| `mise run setup` | Creates or repairs the environment. Safe to run again |
| `mise run up` / `stop` / `down` | Starts / stops / removes the containers. Database data stays. `up` also starts the shared MariaDB and Mailpit |
| `mise run dev:info` | Shows this worktree's URLs and database name |
| `mise run infra:stop` | Stops the shared MariaDB and Mailpit. Run `mise run down` in every worktree first |
| `mise run worktree:remove` | Removes an additional worktree's containers, databases, and port slot |
| `mise run app` | Opens a shell in the `app` container |
| `mise run logs` / `ps` | Shows logs / lists containers |

### Database and Laravel

| Command | What it does |
| --- | --- |
| `mise run migrate` / `rollback` / `status` | Runs / rolls back / shows migrations |
| `mise run seed` | Adds the seed data. Fails if the data is already there |
| `mise run fresh` | **Empties the database**, rebuilds it, and adds the seed data |
| `mise run route` | Lists the routes |
| `mise run clear` | Clears the caches |
| `mise run wayfinder` | Regenerates the TypeScript route functions |
| `mise run page-props` | Regenerates the TypeScript types for page props |
| `mise run composer:install` / `composer:update` | Runs Composer |

Run any other Artisan command with `docker compose exec app php artisan …`.

### Frontend

| Command | What it does |
| --- | --- |
| `pnpm dev` | Starts the development server (Vite) |
| `mise run assets` | Builds the assets. Also removes a `public/hot` file left by a stopped Vite |
| `pnpm fix` | Applies lint fixes and formats the code |

Don't start two Vite servers in the same worktree. The second one exits with an error.

## Pre-commit hook

`mise run setup` turns on the checks that run before each commit.

1. It fixes and formats the staged files.
2. It runs lint, type checks, unused code checks, unit tests, documentation link checks, and Larastan on the whole project.

The PHP checks run inside the container, so keep the containers running when you commit. Each checkout needs its own setup. Run `mise run setup` in every new worktree. Without it, commits go through unchecked.

## Related documents

- [docs/worktree-development.md](https://github.com/lefmarna/harnavel/blob/main/docs/worktree-development.md): rules for running worktrees
- [docs/branches-and-ci.md](https://github.com/lefmarna/harnavel/blob/main/docs/branches-and-ci.md): branches and CI

---

← [[Architecture and Design|Architecture-and-Design]] · [[Features and Customization|Features-and-Customization]] →
