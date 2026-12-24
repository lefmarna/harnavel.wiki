[[日本語|はじめに]] | **English**

This page takes you from running the template locally to creating your own derived app and making its first commit.

- If you only want to try it out, stop after "1. Run it locally".
- If you want to build an app, go on to "2. Create a derived app". You can skip step 1.

## What you need

On macOS or Linux, have these ready. Recent versions of macOS come with `rsync` and `jq`.

| Tool | Use |
| --- | --- |
| Git | Source control |
| Docker (Compose v2, such as Docker Desktop on macOS) | Runs Nginx, PHP, MariaDB, and Mailpit |
| [mise](https://mise.jdx.dev/) | Installs Node and pnpm, and runs tasks |
| rsync, jq | Used by the unit tests that run before each commit. You can't commit without them |

You don't need to install PHP, Composer, Node, or pnpm yourself. PHP and Composer run inside a container, and mise installs fixed versions of Node and pnpm.

After you install mise, [turn it on in your shell](https://mise.jdx.dev/getting-started.html) (`mise activate`). Otherwise your shell can't find the `pnpm` and `node` commands in this guide.

Install these only when you need them.

- [Orca](https://github.com/stablyai/orca): prepares worktrees automatically
- [`gh`](https://cli.github.com/): used for checks before and after you deploy ([[Verification Checklist|Verification-Checklist]])
- [`cf`](https://developers.cloudflare.com/cf/get-started/): checks Cloudflare settings from the command line ([[Verification Checklist|Verification-Checklist]])

## 1. Run it locally

Start Docker, then run these commands.

```bash
git clone https://github.com/lefmarna/harnavel.git
cd harnavel
mise trust
mise run setup
```

`mise run setup` installs dependencies, creates `.env`, starts the containers, prepares the database, and builds the frontend. The first run downloads and builds images, so it can take several minutes. If it fails partway, fix the cause and run it again.

When it finishes, show the addresses.

```bash
mise run dev:info
```

```text
Web: http://localhost:20000
Vite: http://localhost:20001（pnpm dev 実行時）
E2E: http://localhost:20005（Playwright 実行時）
Mailpit: http://localhost:20004
DB: app
Compose: dev-xxxxxxxxxxxx
共有環境: dev-xxxxxxxxxxxx-infra
```

「実行時」 means "while it's running", and 「共有環境」 is the environment shared by all worktrees. Open `http://localhost:20000` and sign in as the test user.

- Email: `test@example.com`
- Password: `Test1234`

If you see the dashboard, it works. Email sent by the app arrives in Mailpit (`http://localhost:20004`).

While you edit pages, keep `pnpm dev` running. Keep using `http://localhost:20000` in the browser. Your changes appear there right away.

To stop, run these commands. Database data stays. If you added environments with `git worktree`, run `mise run down` in each of them first. The second line stops the shared MariaDB and Mailpit.

```bash
mise run down
mise run infra:stop
```

To start again, start Docker and run this command. It also starts the shared MariaDB and Mailpit.

```bash
mise run up
```

Without `pnpm dev`, you see the pages as they were last built. If you changed any page code, rebuild with `mise run assets`.

If something goes wrong, see [[Troubleshooting]].

## 2. Create a derived app

This section ends with a local commit. **Don't push to GitHub until "2-4. Where to go next".** Pushing to `main` or `develop` starts a deployment.

### 2-1. Prepare the repository

Create an empty repository on GitHub, such as `my-app`, and run these commands. If you make it private, you need a [paid GitHub plan](https://github.com/lefmarna/harnavel/wiki/Architecture-and-Design#ci) to deploy.

```bash
git clone https://github.com/lefmarna/harnavel.git my-app
cd my-app
git remote rename origin template
git remote add origin git@github.com:<your-account>/my-app.git
git branch --unset-upstream
```

The last line detaches `main` from the template. If you skip it, `git push` tries to push to the template.

- Don't use GitHub's "Use this template" button. It cuts the history, which makes template updates harder to pull in.
- This checkout is your **primary checkout** (error messages call it 「主 Worktree」). It holds the shared database files, so don't move or delete it later.

### 2-2. Make it your app

**Do this before `mise run setup`.** Choose these values.

| Item | Example | How to choose |
| --- | --- | --- |
| `APP_NAME` | `my-app` | Lowercase with hyphens |
| `VITE_APP_NAME` | `My App` | The name shown on screen. Japanese is fine |
| `DB_DATABASE` | `my_app` | Lowercase with underscores |
| `DEV_PORT_BASE` | `20100` | A multiple of 100 that no other app uses. The template uses `20000` |
| Context folder | `old_docs/` | A folder where you put notes on the app's purpose, users, and terms beforehand |

Start an AI agent in the primary checkout (you don't need containers for this step) and ask for the [`project-docs-init`](https://github.com/lefmarna/harnavel/blob/main/.agents/skills/project-docs-init/SKILL.md) skill. The skill does the following and asks you to approve the diff. Because setup hasn't run yet, you may see failed checks when the agent finishes a turn. You can ignore them at this point.

- Rewrites `README.md`, `AGENTS.md`, `GLOSSARY.md`, and `docs/adr/` for your app
- Puts the names and ports in `.env.example` and `public/manifest.webmanifest`
- Deletes the template's `README.en.md`, `LICENSE`, and `.github/SECURITY.md`
- Sets `license` in `composer.json` to `proprietary`

Keep `THIRD_PARTY_NOTICES.md`. If you publish the app as open source, add your own license.

If you don't use an agent, open Step 2 of the [skill's instructions](https://github.com/lefmarna/harnavel/blob/main/.agents/skills/project-docs-init/SKILL.md) and edit the listed files by hand.

### 2-3. Run it and commit

If the skill already ran `mise run setup`, skip the first two lines. If you don't want `old_docs/` in the repository, move it elsewhere first.

```bash
mise trust
mise run setup
pnpm lint:docs
node .agents/skills/project-docs-init/scripts/check-readme.mjs
git add -A
git commit -m "Set up the app"
```

Keep the containers running when you commit. The pre-commit checks inspect PHP inside the container.

If the URLs from `mise run dev:info` use the ports you chose, you're done. You sign in, stop, and start the app the same way as in "1. Run it locally".

### 2-4. Where to go next

- **Deploy**: Start with [[Cloudflare Setup|Cloudflare-Setup]] and continue in order. You make the first push in [[Deployment and Operations|Deployment-and-Operations]].
- **Start developing first**: Push `main` with this command and follow [[Development Environment|Development-Environment]].
  ```bash
  git push -u origin main
  ```

If you start developing first, `delivery` fails every time `main` changes. Until you add the secrets, it stops at "Validate deployment configuration" and never connects to a server. You can ignore that failure until you prepare the deployment. If any other step fails, fix the cause.

---

← [[Harnavel Guide|Harnavel-Guide]] · [[Architecture and Design|Architecture-and-Design]] →
