[[日本語|トラブルシューティング]] | **English**

The development scripts print their messages in Japanese. Each heading below quotes the message and gives its meaning.

## Setup and development environment

### 「ポート 20000 が使用中です。主 Worktree の DEV_PORT_BASE を変更してください。」 — port in use

Another process uses a port in the application's range. Change `DEV_PORT_BASE` in the primary checkout's `.env.example` (and `.env`, if it exists) to a free block of 100 ports and rerun `mise run setup`. Give each derived app on the same machine its own block.

### 「登録済み環境の DEV_PORT_BASE・パスは変更できません。」 — registered environment cannot change

A set-up environment records its port block and the primary checkout's path. To change them, remove every extra worktree with `mise run worktree:remove`, stop the primary checkout with `mise run down` and `mise run infra:stop`, delete `.git/dev-worktrees.json` in the primary checkout, then set up again. Database data (`storage/mariadb` in the primary checkout) stays.

### 「追加 Worktree のポート枠が9個すべて使用中です。」 — all nine slots taken

Run `mise run worktree:remove` in a worktree you no longer use.

### 「○○ は Worktree 固有の実ファイル・ディレクトリにしてください。」 — path must not be shared

One of `.env`, `node_modules`, `vendor`, `storage`, `bootstrap/cache`, or `public/build` is a symlink. Remove it from sharing settings such as Orca's Shared Paths and keep a real file or directory.

### 「.env の DB_URL を空にしてください。」 — empty `DB_URL`

`DB_URL` would override the worktree's database settings, so setup stops. Remove its value.

### 「この Worktree の開発環境設定が未作成、または別の Worktree の設定です。」 — not configured for this worktree

`.env` was not created for this worktree, for example because it was copied from another one. Run `mise run setup`.

### `docker compose` stops with 「mise run setup を実行してください」

`.env` has no Compose values yet. Run `mise run setup`.

### Sign-in state goes wrong in another worktree

Ports do not isolate cookies. Use a separate browser profile per worktree.

## Frontend

### Blank page or missing styles

A stopped Vite left `public/hot` behind, or there is no build. Run `mise run assets`, or start `pnpm dev`.

### Vite does not start (port in use)

Vite is already running in this worktree; an E2E run starts it too. Never start it twice.

### Route changes do not reach the TypeScript types

Regenerate with `mise run wayfinder`. `pnpm dev` regenerates automatically while it runs.

### An added `<script>` does not run

The CSP blocks scripts without the nonce. Add `nonce="{{ Vite::cspNonce() }}"` ([[Features and Customization|Features-and-Customization]]).

## Tests and commits

### A commit fails on the PHP check

The hook uses the running `app` container. Start it with `mise run up`, then commit.

### A commit runs no hooks

Hooks are not configured in this checkout. Run `mise run setup` (or `pnpm install`).

### E2E fails intermittently

Make sure only one Playwright run is active in the worktree; runs share the E2E database. Install browsers once with `pnpm playwright:install`.

### Mutation testing passes with zero mutants

The tests in the file declaring `mutates()` never reach the class. Recheck the mutant count after replacing a page or flow a declaration depends on.

## Deployment

### `delivery` fails at "Check release-critical files"

`public/opengraph-image.jpg` is missing. Create and commit it.

### "HEALTHCHECK_URL must be a canonical HTTPS URL ending in /up."

Set the `HEALTHCHECK_URL` secret to `https://<domain>/up`, with no trailing slash, query, or credentials.

### Failure at "Verify XServer toolchain"

The server lacks `/usr/bin/php8.5` or the Composer PHAR of the version `delivery.yml` names (`~/opt/bin/composer-<version>`).

### 500 after deploying, with nothing in the Laravel log

A boot check may have refused to start. Check the server's `.env`:

- `APP_DEBUG` is not `true` (refused in `production` and `develop`)
- `PASSKEYS_USER_HANDLE_SECRET` is set (required in `production`)
- `APP_URL` matches the real host (requests for any other host are rejected)

After fixing `.env`, rebuild the config cache: run `php8.5 artisan config:cache` on the server, or deploy again.

### The site stays on the maintenance page

A deployment failed midway. See "When a deployment fails" in [[Deployment and Operations|Deployment-and-Operations]].

## Still stuck

- Ask an agent to run the `runtime-investigate` skill for a deployed environment.
- For a suspected template bug, open an [issue](https://github.com/lefmarna/harnavel/issues). Report vulnerabilities privately through "Report a vulnerability" on the repository's Security tab, not in a public issue.
