[[日本語|トラブルシューティング]] | **English**

This page lists common errors and fixes across the local development environment, frontend, tests, AI harness, deployments, Cloudflare / Access, and SSL.

> Local development scripts emit messages in Japanese; each heading quotes the exact message with its English meaning.

## Setup and development environment

### 「ポート 20000 が使用中です。主 Worktree の DEV_PORT_BASE を変更してください。」 — port in use

Another process occupies part of the app's port block. Change `DEV_PORT_BASE` in the primary checkout's `.env.example` (and `.env`, if present) to an unused 100-port block and rerun `mise run setup`. Give each app on the same machine its own block.

### 「登録済み環境の DEV_PORT_BASE・パスは変更できません。」 — registered environment cannot change

An initialized environment records its port block and primary checkout path. To change them, remove every extra worktree with `mise run worktree:remove`, run `mise run down` and `mise run infra:stop` in the primary checkout, delete `.git/dev-worktrees.json`, and rerun `mise run setup` (database data in `storage/mariadb` stays intact).

### 「追加 Worktree のポート枠が9個すべて使用中です。」 — all nine slots taken

Run `mise run worktree:remove` in an unused worktree to free a slot.

### 「○○ は Worktree 固有の実ファイル・ディレクトリにしてください。」 — path must not be shared

One of `.env`, `node_modules`, `vendor`, `storage`, `bootstrap/cache`, or `public/build` is a symlink. Remove it from sharing settings such as Orca's Shared Paths and keep real per-worktree files.

### 「.env の DB_URL を空にしてください。」 — empty `DB_URL`

`DB_URL` overrides per-worktree database configuration, so setup stops. Clear its value.

### 「この Worktree の開発環境設定が未作成、または別の Worktree の設定です。」 — not configured for this worktree

`.env` was not initialized for this worktree (for example copied from another worktree). Run `mise run setup`.

### `docker compose` stops with 「mise run setup を実行してください」

Compose variables have not been written to `.env` yet. Run `mise run setup`.

### Sign-in state mixes across worktrees

Browsers do not isolate cookies by port. Use a separate browser profile per worktree.

## Frontend

### Blank page or missing styles

A stopped Vite server left `public/hot` behind, or no build exists. Run `mise run assets`, or start `pnpm dev`.

### Vite fails to start (port in use)

Vite is already running in this worktree (E2E tests also start it). Never run two instances concurrently.

### Route changes do not appear in TypeScript types

Regenerate with `mise run wayfinder` (`pnpm dev` regenerates automatically while running).

### TypeScript types do not match updated ViewModels or shared props

Regenerate `resources/js/types/page-props.ts` with `mise run page-props`. If two ViewModels in different directories produce the same type name, rename one of the classes.

### `pnpm unused:check` (Knip) fails

Remove the unused file or dependency, or add it to `entry` in `knip.jsonc` if it is a shared UI component or a directly invoked script.

### An added `<script>` does not execute

The CSP blocks scripts without a nonce. Add `nonce="{{ Vite::cspNonce() }}"` ([[Features and Customization|Features-and-Customization]]).

## Tests, harness, and commits

### Commit fails on PHP checks

Pre-commit hooks run inside the `app` container. Start containers with `mise run up` before committing.

### Commit runs no hooks

Hooks are not configured in this checkout. Run `mise run setup` (or `pnpm install`).

### Custom PHPStan rule failures (`app.logContext` / `app.queuedMail` / `app.repositoryOwnedModel`)

Larastan enforces Harnavel's logging, shared-hosting, and module-boundary rules statically ([[Testing and Quality|Testing-and-Quality]]):

- **`app.logContext` (logging guidelines)**: Pass a fixed English string as the message to `Log::*()`, `LoggerInterface`, or `logger()` / `info()`, and put dynamic values into a constant-keyed context array. Never pass sensitive keys/properties (`password`, `token`, `secret`, `email`, `phone`, etc.), objects, or `$e->getMessage()`; log caught exceptions as `['exception_class' => $e::class]` ([docs/logging-guidelines.md](https://github.com/lefmarna/harnavel/blob/main/docs/logging-guidelines.md)).
- **`app.queuedMail` (no queued mail)**: Shared hosting has no queue worker, so `Mail::queue()`, `later()`, etc. are prohibited. Send post-response mail via `send()` inside `defer()` ([docs/infrastructure.md](https://github.com/lefmarna/harnavel/blob/main/docs/infrastructure.md)).
- **`app.repositoryOwnedModel` (repository boundary)**: Any model with a `<Model>RepositoryContract` (such as `User`) must be read and written through that Contract—neither via direct Eloquent calls nor via `DB::table()` queries—outside `App\Models`, `App\Repositories`, `Database`, `Tests`, and migrations ([TADR-0005](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0005-backend-module-seams.md)).

### The AI agent's end-of-turn hook stops with unresolved failures

To avoid infinite loops, `scripts/hooks/stop-verify.mjs` blocks at most 3 consecutive failures and lets the agent stop on the 4th (details in [[Working with AI Agents|Working-with-AI-Agents]]). Inspect the failures from the preceding block or notice and resolve them. If PHP files changed while the `app` container is stopped, start it with `mise run up`.

### `Another DB-backed Pest process is already running.`

Another Pest process inside the same worktree holds the database lock (`scripts/run-pest-locked.sh`). Wait for it to finish and retry. If `stop-verify.mjs` hits this lock (exit code 75), it skips only the affected-test step; run `mise run test` afterward to confirm.

### E2E fails intermittently

Check that no two Playwright runs overlap inside the same worktree (they share the E2E database). Install browsers once via `pnpm playwright:install`.

### E2E fails reporting unvisited Inertia pages

Full-run screen coverage (`e2e/page-coverage-reporter.ts`) detected one or more files under `resources/js/pages/**/*.tsx` that were never rendered in E2E ([[Testing and Quality|Testing-and-Quality]]):

- For a new Inertia page, add an E2E test that navigates to it.
- For a helper component placed under `resources/js/pages`, prefix the filename or subdirectory with `_`.
- For a page that cannot reasonably be reached in E2E, register it with a rationale in `EXCLUDED_PAGES` in `e2e/page-coverage.ts`.

### E2E fails on CSP violations (`securitypolicyviolation`) or `pageerror`

`e2e/support/fixtures.ts` automatically fails every E2E test on uncaught JavaScript errors or CSP violations (including under local debug mode's `Report-Only`). Verify custom `<script>` tags include `nonce="{{ Vite::cspNonce() }}"` and check external resource policies ([[Features and Customization|Features-and-Customization]]).

### Mutation testing passes with zero mutants

Tests in the file declaring `mutates()` never execute the target class. Recheck mutant counts after replacing a page or flow a declaration relied on.

## Deployment

### `delivery` fails at "Check release-critical files"

`public/opengraph-image.jpg` is missing. Create and commit it.

### Failure at "Validate deployment configuration"

Validates GitHub Environment secrets format:

| Message | Fix |
| --- | --- |
| `HEALTHCHECK_URL must be exactly https://<host>/up, with the host in canonical form.` | Use lowercase `https://<host>/up` with no trailing slash, port, query, or credentials |
| `CLOUDFLARE_PROXY_SECRET must be at least 32 letters, digits, '-' or '_'.` | Store an `openssl rand -hex 32` value without surrounding whitespace/newlines and match the Transform Rule |
| `CLOUDFLARE_ACCESS_CLIENT_ID and CLOUDFLARE_ACCESS_CLIENT_SECRET must both be set.` | Develop requires both; Production requires both while Access is active and neither when public |

### "Create deployment package" reports `… is missing {CLOUDFLARE_PROXY_SECRET_SHA1}.`

The hash placeholder was removed from `.htaccess`, `.htaccess.develop`, or `public/index.php`. Restore it from the template ([[Syncing with the Template|Syncing-with-the-Template]]).

### Failure at "Verify XServer toolchain"

The server lacks `/usr/bin/php8.5` or the Composer PHAR version specified in `delivery.yml` (`~/opt/bin/composer-<version>`). Verify placement and version via "Prepare XServer" in [[Deployment and Operations|Deployment-and-Operations]].

### The Cloudflare pre-check in GitHub Actions fails

"Verify Cloudflare before the release" stops before replacing files, leaving the live site unchanged. Fix what the message names and redeploy. Reproduce manually using the [[Verification Checklist|Verification-Checklist]].

| Message (prefix) | Main causes and fixes |
| --- | --- |
| `XSERVER_HOST does not serve <host>'s app from DEPLOY_DIRECTORY …` | Check `HEALTHCHECK_URL`, `DEPLOY_DIRECTORY`, `XSERVER_HOST`, and origin certificate validity for the host (checklist 1-4) |
| `https://<host><path> answered an anonymous request without redirecting to Cloudflare Access.` | See "Anonymous requests are not redirected to Access's sign-in" below |
| `Cloudflare sent the secret to the origin over plain HTTP; set the SSL/TLS mode to Full (strict) and rotate the secret.` | Encryption mode is Flexible or lowered by a rule. Restore Full (strict) and close/rotate the exposed secret per "Managing Access service tokens, proxy secrets, and emergency closure" in [Deployment and Operations](https://github.com/lefmarna/harnavel/wiki/Deployment-and-Operations) |
| `Cloudflare did not serve the check file at https://<host>/…/gated.jpg (status N) …` | `403`: Transform Rule (expression, secret mismatch, disabled) or Access token. `302` / `401`: Service Token ("The service token is not accepted"). `525` / `526`: origin certificate. No response / `5xx`: verify DNS is Proxied to XServer's IP |
| `Cloudflare may answer https://<host>/up itself …` | Cloudflare answered before the origin. Fix missing Service Auth policy, disable Bot Fight Mode / WAF challenges, or remove Cache Rules / Workers matching `/up` |
| `The origin answered N to a direct request without the secret instead of 403 …` | `200` indicates X Accelerator or server cache is ON (disable server cache first), or a top-level `Require` in `.htaccess` joined the secret check with OR (move conditions inside `RequireAll`) |
| `Cloudflare sent the secret to the origin over plain HTTP; turn on Always Use HTTPS, keep ssl in the Transform Rule, and rotate the secret.` | Transform Rule lost `and ssl` and Always Use HTTPS is off. Fix both and rotate the secret |
| `Cloudflare does not redirect http://<host> to HTTPS; turn on Always Use HTTPS.` | Enable Always Use HTTPS in **SSL/TLS > Edge Certificates** |

### Failure at "Verify release health"

`Release health check failed: <URL> returned <status> (<cf-cache-status>).` occurs after release files are replaced:

- `500` with `cf-cache-status: DYNAMIC`: app failed to boot ("500 after deploying, with nothing in the Laravel log" below).
- `no response`: DNS, TLS, or timeout issue; check checklist 1-2 and 1-3.
- Missing `cf-cache-status`: a Worker or Cloudflare rule may be answering `/up`.
- Cache status such as `HIT`: see "`/up` is cached" below.
- `302`, `401`, or `403`: see "The service token is not accepted" and (for `403`) "Requests through Cloudflare get 403".

### 500 after deploying, with nothing in the Laravel log

Likely a boot guard or server `.env` / PHP mismatch. Verify on the server:

- `APP_DEBUG` is not `true` (refused in `production` and `develop`)
- `PASSKEYS_USER_HANDLE_SECRET` is set (required in `production`)
- `APP_URL` matches the actual host
- The domain's Web PHP version in XServer is set to PHP 8.5

After fixing `.env`, run `/usr/bin/php8.5 artisan config:cache` on the server or redeploy.

### Site stays on the maintenance page

A server-side deployment command failed midway. See "When a deployment fails" in [[Deployment and Operations|Deployment-and-Operations]].

## Cloudflare and Access

All fixes below **keep web records Proxied and Full (strict) enabled**. Never switch Proxy to DNS only or lower the encryption mode to troubleshoot.

### Requests through Cloudflare get 403

- **Blocked by Cloudflare**: Check the Events tab in **Security > Analytics** for WAF or Bot Fight Mode blocks ("The WAF blocks legitimate traffic").
- **Origin secret mismatch**: Verify the Transform Rule includes the host, is enabled, matches GitHub's `CLOUDFLARE_PROXY_SECRET`, and has been deployed. If unsure, realign both via "Managing Access service tokens, proxy secrets, and emergency closure" in [[Deployment and Operations|Deployment-and-Operations]].
- **Unlisted host**: Check that `.htaccess` and `.htaccess.develop` use your actual domain.
- **XServer controls**: Check XServer's 「WAF設定」 and 「アクセス制限」.
- `403` for dotfiles like `.env` is expected.

### Access sign-in fails

- The user is an active **member** of the Cloudflare account (not Pending on **Members**).
- Their email is in **Include: Emails** of the Allow policy and matches the Cloudflare account they signed in with.
- The policy combines "Include: Emails" with "Require: Cloudflare Account Member" (putting emails in Require blocks everyone).
- The Cloudflare Identity Provider is selected and has "Restrict to account members" enabled.
- Check Zero Trust Access authentication logs for the exact rejection reason.

### Access sign-in loops

- Clear cookies for both the app host and `<team-name>.cloudflareaccess.com`.
- Check that no application besides the ACME exception overlaps the same host (put `example.com` and `www.example.com` in one app for pre-launch Production).
- Confirm encryption mode is Full (strict) (Flexible loops origin HTTPS redirects).

### Anonymous requests are not redirected to Access's sign-in

- Confirm the whole-host Access app has an empty Path (and covers `www.example.com` for pre-launch Production).
- Confirm no non-ACME application, Bypass policy, or public exception matches paths under the host (especially `/up`).
- On 401 responses: confirm all three settings are Off ("401 Response for Service Auth policies", "Managed OAuth", and "Return 401 response for non-browser traffic").
- On a public Production without Access, delete leftover `CLOUDFLARE_ACCESS_CLIENT_ID` and `CLOUDFLARE_ACCESS_CLIENT_SECRET` from GitHub's `Production` environment.

### The service token is not accepted

- Confirm the token is neither expired nor disabled (see "Managing Access service tokens, proxy secrets, and emergency closure" in [[Deployment and Operations|Deployment-and-Operations]]).
- Confirm GitHub's `CLOUDFLARE_ACCESS_CLIENT_ID` and `CLOUDFLARE_ACCESS_CLIENT_SECRET` match the environment's token.
- Confirm the Access application attaches a Service Auth policy including that token.

### Direct requests reach the origin

- First deployment has not completed yet (origin protection takes effect when the new `.htaccess` is deployed).
- XServer's 「サーバーキャッシュ設定」 or 「Xアクセラレータ」 is ON (turn server cache OFF first, then redeploy).
- A top-level `Require` was added to `.htaccess`, combining with the secret check via OR (place conditions inside `RequireAll`).
- `/.well-known/acme-challenge/` is directly reachable by design.

### Visitor IP addresses are not restored

- Pseudo IPv4 under **Network** is not set to "Overwrite Headers".
- "Remove visitor IP headers" under **Rules > Settings > Managed Transforms** is Off.
- No app config trusts `X-Forwarded-For` or rewrites client IPs (`public/index.php` accepts `CF-Connecting-IP` only when the secret matches).
- Cloudflare edge IPs in XServer's access log are expected.

### `/up` is cached

A Cache Rule is making `/up` (or all URLs) cacheable. Exclude `/up` from that rule and purge `/up` via **Caching > Configuration > Purge Cache > Custom Purge**.

### Static files do not update

- Vite assets (`/build/assets/`) have content-hashed filenames and never stay stale.
- Unhashed static files (`favicon.ico`, Open Graph image, `robots.txt`, etc.) cache for Cloudflare's default 2 hours; use Custom Purge for immediate refresh.
- Turn XServer's 「ブラウザキャッシュ設定」 OFF if enabled.
- During debugging, **Caching > Configuration > Development Mode** temporarily pauses caching (auto-expires after 3 hours).

### The WAF blocks legitimate traffic

- Inspect the rule in **Security > Analytics** (Events tab) and exempt only the specific condition (such as a path) via a WAF custom rule; do not disable the WAF globally.
- Blocks by XServer's 「WAF設定」 show an XServer error page and do not appear in Cloudflare logs.
- If `delivery` checks are blocked, confirm Bot Fight Mode is Off.

## SSL

All SSL fixes keep Proxied records and Full (strict) in place.

### 525, 526, and other SSL errors

Cloudflare returns `526` (invalid certificate) or `525` (TLS handshake failure) when it cannot validate XServer's origin certificate:

- Check expiry and covered hosts via [[Verification Checklist|Verification-Checklist]] 1-4.
- **Expired**: follow "SSL certificate monitoring and DNS-validation recovery" in [[Deployment and Operations|Deployment-and-Operations]].
- **Missing or uncovered host**: turn the domain or subdomain ON in XServer's 「SSL設定」 (step 6 of [[Cloudflare Setup|Cloudflare-Setup]]), and verify it was added to XServer.
- Second-level subdomains like `a.dev.example.com` are outside Universal SSL; use first-level subdomains.

### SSL cannot be issued with DNS validation

When XServer reports 「トークンのDNSレコードが見つかりませんでした。」 or similar:

- **All** validation records shown by XServer are added.
- Names do not duplicate `example.com`, and types/values match exactly (no trailing spaces or extra quotes).
- Proxy status is DNS only (including CNAMEs).
- Zone status is Active and nameservers switched cleanly (checklist 1-1).
- Wait until both `dig` checks from step 6 of [[Cloudflare Setup|Cloudflare-Setup]] return the value before clicking 「ONにする」 again (retrying may generate new token values; update records accordingly).
- If using DNSSEC, confirm registrar DS records match Cloudflare.
- If using CAA records, confirm they authorize XServer's certificate issuer.

### The ACME challenge path does not work

When [[Verification Checklist|Verification-Checklist]] 3-2 prints `NG:`, diagnose from the status, URL, and cache header:

- **URL is `cloudflareaccess.com`**: missing ACME Bypass app, wrong Path (must be `.well-known/acme-challenge/*`), wrong host, or wrong policy (must be `acme-challenge-bypass`: Bypass, Include Everyone).
- **`403`**: probe placed inside `public/` instead of directly under the deploy directory, outdated `.htaccess` without the ACME exemption, or blocked by a Cloudflare WAF custom rule / XServer 「WAF設定」 / 「アクセス制限」.
- **`404`**: file missing; confirm `delivery.yml` keeps `--exclude='/.well-known/acme-challenge/'`.
- **Redirected to another host or URL**: verify `.htaccess` rule ordering and ensure XServer's 「サイト転送設定」 is unused.
- **`526`**: origin certificate already expired; HTTP-01 cannot renew it, so reissue via DNS validation.
- **`cf-cache-status` is `HIT` etc.**: remove the rule caching this path.
- **Status 200 and matching URL, yet `NG`**: response body did not match `$probe` byte for byte (an error page or extra output was returned).

### SSL auto-renewal fails

When XServer emails a renewal failure or expiry has not updated after the renewal window:

1. Check the ACME path on every host covered by the certificate with section 3 of the [[Verification Checklist|Verification-Checklist]], fixing any `NG` via "The ACME challenge path does not work" above.
2. Confirm XServer's 「アクセス制限」 and 「サイト転送設定」 are unused.
3. Try manual renewal via 「更新」 in XServer's 「SSL設定」 (no 「更新」 button means renewal already succeeded).
4. If manual renewal fails or the certificate expired, follow "SSL certificate monitoring and DNS-validation recovery" in [[Deployment and Operations|Deployment-and-Operations]] without waiting for expiry.

XServer does not guarantee auto-renewal behind Cloudflare's proxy; resolve or reissue via DNS validation without disabling Proxy or Full (strict).

## Still stuck

- Ask an agent to run `runtime-investigate` against a deployed environment.
- Report suspected template bugs via an [issue](https://github.com/lefmarna/harnavel/issues). Report security vulnerabilities privately through "Report a vulnerability" on the repository's Security tab.

---

← [[Syncing with the Template|Syncing-with-the-Template]] · [[Harnavel Guide|Harnavel-Guide]]
