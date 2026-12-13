[[日本語|はじめに]] | **English**

This page walks through running the Harnavel template locally, then initializing a derived app's **Inner Loop** (local dev and verification environment) and **Harness** up to its initial local commit.

## Prerequisites

| Tool | Purpose |
| --- | --- |
| Git | Source control and worktrees |
| Docker (Compose v2) | Runs Nginx, PHP, MariaDB, and Mailpit |
| [mise](https://mise.jdx.dev/) | Pins Node and pnpm versions and runs unified tasks (`mise run …`) |
| Orca (optional) | Automates worktree setup and launches AI agents (`git worktree` works without it) |

You do not need PHP or Composer on the host; they run inside the `app` container. `mise` installs the pinned Node and pnpm versions from `mise.toml`. The included shell scripts assume macOS or Linux.

If you develop with AI agents and grow `GLOSSARY.md` and `docs/adr/` through design interviews, Harnavel also assumes [mattpocock/skills](https://github.com/mattpocock/skills) (such as `grill-with-docs`) is installed in your local agent environment. See [[Working with AI Agents|Working-with-AI-Agents]] for per-agent installation steps.

## 1. Run the template locally

Start by running the template itself to inspect the development environment and bundled features.

```bash
git clone https://github.com/lefmarna/harnavel.git
cd harnavel
mise trust        # if mise asks to trust the config file
mise run setup
```

`mise run setup` takes a few minutes on the first run (including image build) and automates the Inner Loop foundation through pre-commit hooks:

1. Installing Node, pnpm, and frontend dependencies, plus wiring Vite+ pre-commit hooks
2. Generating `.env` with this checkout's ports, database name, and database user
3. Building the `app` container and starting shared infrastructure (MariaDB / Mailpit) plus this checkout's Nginx and PHP
4. Running `composer install` and generating `APP_KEY`
5. Running migrations and seeding on the first run only
6. Building frontend assets (`pnpm build`)

Check the generated URLs and database names:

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

### Verify locally

Open `http://localhost:20000` and sign in with the seeded user (created only in the local and testing environments):

- Email: `test@example.com`
- Password: `Test1234`

Registration and password-reset mail arrives in Mailpit (`http://localhost:20004`). See [[Features and Customization|Features-and-Customization]] for what ships out of the box.

### Editing the frontend and stopping containers

- Start Vite with `pnpm dev` while editing React or CSS (right after setup, the app serves built assets).
- Stop containers when done:
  ```bash
  mise run down         # removes this checkout's containers; database data stays
  mise run infra:stop   # also stops the shared MariaDB and Mailpit
  ```

## 2. Create a derived app

Initialize a derived app while keeping shared Git history with the template. At this stage you stop at a local commit; the first push to GitHub happens only after infrastructure preparation is complete.

### 2-1. Prepare the repository

First create an empty GitHub repository (for example `my-app`). Then clone Harnavel, rename its remote to `template`, and add your repository as `origin`:

```bash
git clone https://github.com/lefmarna/harnavel.git my-app
cd my-app
git remote rename origin template
git remote add origin git@github.com:<you>/my-app.git
```

- Keeping shared history with the `template` remote makes future [[Syncing with the Template|Syncing-with-the-Template]] merges clean. GitHub's "Use this template" button creates an unrelated history, so prefer the commands above if you plan to pull template updates.
- This clone is your **primary checkout**. It owns the shared database directory (`storage/mariadb`) and its path is registered with the local environment, so do not move or delete it later.

### 2-2. Initialize app-specific files (`project-docs-init`)

**Before** running `mise run setup` for the first time, ask an AI agent in the primary checkout to run the [`project-docs-init`](https://github.com/lefmarna/harnavel/blob/main/.agents/skills/project-docs-init/SKILL.md) skill. This gives agents accurate app-specific context, glossary terms, and port settings from the very first task.

| Input | Example | Notes |
| --- | --- | --- |
| App notes | `old_docs/` | Notes on purpose, users, and domain terms (defaults to `old_docs/`) |
| `APP_NAME` | `my-app` | kebab-case |
| `DB_DATABASE` | `my_app` | snake_case |
| `DEV_PORT_BASE` | `20100` | A 100-port block. The template uses `20000`, so assign `20100`, `20200`, … per app |

The skill initializes these files for your derived app (you can also edit the same files manually following the same rules):

- `README.md` (rebuilt from the derived-app scaffold)
- `AGENTS.md`, `GLOSSARY.md`, `docs/infrastructure.md`, and App ADRs where needed
- `.env.example` (app name, database name, port block) and `public/manifest.webmanifest`

Also clean up template-only files ([TADR-0003](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0003-template-ownership.md)):

- Delete `README.en.md` (the template's English introduction).
- Delete `LICENSE` and `.github/SECURITY.md` and set `license` in `composer.json` to `proprietary` so the derived app does not accidentally inherit Harnavel's MIT license or security reporting channel (if publishing the app as open source, add your own license explicitly). Keep `THIRD_PARTY_NOTICES.md`.

### 2-3. Set up the environment and commit locally

```bash
mise run setup
pnpm lint:docs
git add -A && git commit -m "Initialize the app"
```

The pre-commit hook runs PHP static analysis (Larastan) and formatting inside the `app` container, so keep containers running when committing. Once this initial commit is in place, every subsequent worktree only needs `mise run setup` to inherit the same Inner Loop and harness.

> **Do not run `git push` yet.**
> In a derived app, pushing to `main` or `develop` automatically triggers `.github/workflows/delivery.yml`. Pushing before Cloudflare, XServer, GitHub Secrets, domain replacement, and `public/opengraph-image.jpg` are ready causes the first deployment to fail. Perform the first push only after completing [[Cloudflare Setup|Cloudflare-Setup]] and the preparation steps in [[Deployment and Operations|Deployment-and-Operations]].

---

← [[Harnavel Guide|Harnavel-Guide]] · [[Development Environment|Development-Environment]] →
