[[日本語|はじめに]] | **English**

First run the template as it is to see what it contains, then create a derived app.

## Requirements

| Tool | Purpose |
| --- | --- |
| Git | Source control and worktrees |
| Docker (Compose v2) | Runs Nginx, PHP, MariaDB, and Mailpit |
| [mise](https://mise.jdx.dev/) | Pins Node and pnpm, and runs tasks (`mise run …`) |
| Orca (optional) | Creates worktrees and starts AI agents. Plain `git worktree` works without it |

You do not need PHP or Composer on the host; they run inside the `app` container. `mise` installs the Node and pnpm versions from `mise.toml`. The shell scripts assume macOS or Linux.

## 1. Run the template

```bash
git clone https://github.com/lefmarna/harnavel.git
cd harnavel
mise trust        # if mise asks you to trust the config file
mise run setup
```

`mise run setup` does the following in order. The first run builds an image and takes a few minutes.

1. Installs Node, pnpm, and the frontend dependencies
2. Creates `.env` and writes this checkout's ports, database name, and database account
3. Builds the `app` container, then starts the shared MariaDB and Mailpit and this checkout's Nginx and PHP
4. Runs `composer install` and generates `APP_KEY`
5. Runs migrations, and seeds on the first run only
6. Builds the frontend (`pnpm build`)

Then check where to connect. The command's output is in Japanese.

```bash
mise run dev:info
```

```text
Web: http://localhost:20000
Vite: http://localhost:20001（pnpm dev 実行時）      # while pnpm dev runs
E2E: http://localhost:20005（Playwright 実行時）     # while Playwright runs
Mailpit: http://localhost:20004
DB: app
...
```

### Sign in

Open `http://localhost:20000` and sign in as the seeded user, which exists only in the local and testing environments.

- Email: `test@example.com`
- Password: `Test1234`

Mail sent by registration or password reset arrives in Mailpit (`http://localhost:20004`). See [[Features and Customization|Features-and-Customization]] for what ships.

### Editing the UI

Right after setup the app serves built assets. Start Vite when you edit React or CSS.

```bash
pnpm dev
```

### Stopping

```bash
mise run down         # removes this checkout's containers; database data stays
mise run infra:stop   # also stops the shared MariaDB and Mailpit
```

## 2. Create a derived app

### 2-1. Prepare the repository

Clone with the template's history and keep the template as a remote named `template`. [[Syncing with the Template|Syncing-with-the-Template]] relies on that remote name and on the shared history.

```bash
git clone https://github.com/lefmarna/harnavel.git my-app
cd my-app
git remote rename origin template
git remote add origin git@github.com:<you>/my-app.git
```

> GitHub's "Use this template" button also works, but the new repository shares no history with the template. The first `git pull template main` then needs `--allow-unrelated-histories` and compares every file, so prefer the commands above if you plan to keep pulling updates.

This clone is the **primary checkout**. It owns the shared database's data (`storage/mariadb`) and its path is registered with the development environment, so do not move or delete it later.

### 2-2. Initialize the app (`project-docs-init`)

**Before** the first `mise run setup`, ask an AI agent in the primary checkout to run the [`project-docs-init`](https://github.com/lefmarna/harnavel/blob/main/.agents/skills/project-docs-init/SKILL.md) skill, and give it:

| Input | Example | Notes |
| --- | --- | --- |
| App notes | `old_docs/` | Notes on purpose, users, and terms. Defaults to `old_docs/` |
| `APP_NAME` | `my-app` | kebab-case |
| `DB_DATABASE` | `my_app` | snake_case |
| `DEV_PORT_BASE` | `20100` | A block of 100 ports. The template uses 20000, so give each app its own: 20100, 20200, … |

The skill updates:

- `README.md` — rebuilt from the derived-app scaffold instead of the template's introduction
- `AGENTS.md`, `GLOSSARY.md`, `docs/infrastructure.md`, and App ADRs where needed
- `.env.example` (app name, database name, ports) and `public/manifest.webmanifest`

Doing this by hand is fine as long as you change the same files the same way.

Delete `README.en.md` in the derived app; it is the template's English introduction.

For a private app, delete `LICENSE` and `.github/SECURITY.md` and set `license` in `composer.json` to `proprietary`; those files describe only the published template ([TADR-0003](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0003-template-ownership.md)). Keep `THIRD_PARTY_NOTICES.md`.

### 2-3. Set up and commit

```bash
mise run setup
pnpm lint:docs
git add -A && git commit -m "Initialize the app"
git push -u origin main
```

The commit hook analyzes PHP inside the running `app` container, so keep the containers up when you commit.

### 2-4. Next steps

- Replace pages, copy, and the logo with your own → [[Features and Customization|Features-and-Customization]]
- Develop in one worktree per task → [[Development Environment|Development-Environment]]
- Prepare for production → [[Cloudflare Setup|Cloudflare-Setup]], then [[Deployment and Operations|Deployment-and-Operations]]
