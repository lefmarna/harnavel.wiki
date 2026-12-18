[[日本語|デプロイと運用]] | **English**

This page covers XServer initial preparation, GitHub Secrets setup, the first-push and deployment flow, how `delivery` works, and day-to-day operations (error investigation, SSL expiry monitoring and DNS recovery, secret management, and automated dependency and vulnerability maintenance).

Prerequisite: steps 1–10 of [[Cloudflare Setup|Cloudflare-Setup]] are complete. The `delivery` workflow validates Cloudflare routing and origin protection before touching live files and halts without Cloudflare configured (it does not run in the template repository itself).

## Environments and branches

| Branch | Environment | Intended use |
| --- | --- | --- |
| `main` | Production | Live site (e.g. `example.com`); may sit behind Cloudflare Access pre-launch |
| `develop` | Develop | Staging for the next release (e.g. `dev.example.com`, Cloudflare Access required, search engines disallowed) |

An app may run on `main` alone (worktrees then branch from `main`).

## Preparing the first deployment

In the standard flow, **prepare and deploy Develop first and complete the [[Verification Checklist|Verification-Checklist]] before preparing Production** (apps running on `main` alone skip Develop).

### 1. Replace the placeholder domain

Replace `example.com` with your own domain:

| File | Contents |
| --- | --- |
| `.htaccess` | Production (allowed hosts, `www` to apex redirect, HTTPS redirect, routing into `public/`) |
| `.htaccess.develop` | Develop (deployed as `.htaccess`; allowed host, HTTPS redirect) |
| `.github/workflows/delivery.yml` | rsync `--exclude='dev.example.com'` so Production deploys do not delete Develop's directory inside `public_html` |

- Replace hostnames only; keep `{CLOUDFLARE_PROXY_SECRET_SHA1}` intact so `delivery` injects the secret hash.
- Add `--exclude` entries for any other subdomain directories inside Production's `public_html`, or Production deploys will delete them.
- `DEPLOY_DIRECTORY` is the domain's public directory itself; root `.htaccess` routes into `public/`.

### 2. Commit required files and Renovate config locally

1. Create `public/opengraph-image.jpg` (1200×630 px recommended; `delivery` stops without it).
2. If you use a `develop` branch, add `"baseBranchPatterns": ["develop"]` to `renovate.json`.
3. Commit these changes locally on `main` (**do not push yet**).

### 3. Prepare XServer

Because `delivery` excludes `.env` and `.user.ini` and never creates them, complete the following on XServer before the first deployment.

#### PHP version, deployment SSH key, and connection check

- In 「PHP Ver.切替」 (PHP version switcher), set the domain to **PHP 8.5** (covers subdomains too; [XServer PHP manual](https://www.xserver.ne.jp/manual/man_program_php_ver.php)).
- Enable SSH in 「SSH設定」 (port `10022`, public-key auth only; [XServer SSH manual](https://www.xserver.ne.jp/manual/man_server_ssh.php)), generate a dedicated passphrase-free key pair for GitHub Actions, register the `.pub` key, and verify `/usr/bin/php8.5 -v` (`PHP 8.5.x`) and the absolute path of `DEPLOY_DIRECTORY`:
  ```bash
  ssh-keygen -t ed25519 -f ~/.ssh/my-app-xserver-deploy -N ""
  ssh -i ~/.ssh/my-app-xserver-deploy -p 10022 <server-id>@<ssh-host> \
    '/usr/bin/php8.5 -v && cd "<deploy-directory>" && pwd'
  ```

#### Safe Composer PHAR placement (SHA-384 verified)

`delivery` verifies the presence and exact version of `~/opt/bin/composer-2.11.4` (matching `.github/workflows/delivery.yml`) without installing it. Verify the official installer's SHA-384 signature before placing it ([Composer Download](https://getcomposer.org/download/)):

```bash
mkdir -p ~/opt/bin
/usr/bin/php8.5 -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
expected=$(curl -fsSL https://composer.github.io/installer.sig)
actual=$(/usr/bin/php8.5 -r "echo hash_file('sha384', 'composer-setup.php');")
[ "$expected" = "$actual" ] || { echo "Installer checksum mismatch" >&2; rm -f composer-setup.php; exit 1; }
/usr/bin/php8.5 composer-setup.php --install-dir="$HOME/opt/bin" --filename=composer-2.11.4 --version=2.11.4
rm -f composer-setup.php
/usr/bin/php8.5 ~/opt/bin/composer-2.11.4 --version --no-ansi
```

Expected: `Composer version 2.11.4 …`.

#### MariaDB and PHP `display_errors`

- In 「MySQL設定」 (MariaDB; [XServer MySQL manual](https://www.xserver.ne.jp/manual/man_db_setting.php)), create a separate `UTF-8` database and user per environment, **grant the user access privileges**, and record host (`mysql***.xserver.jp`), DB name, user, and password.
- In 「php.ini設定」, set **`display_errors` to Off** per domain so pre-boot PHP errors never leak ([XServer php.ini manual](https://www.xserver.ne.jp/manual/man_server_phpini_edit.php)). No `.user.ini` is needed by default (if you add one, keep `display_errors = Off` and review OPcache settings in [docs/infrastructure.md](https://github.com/lefmarna/harnavel/blob/main/docs/infrastructure.md)).

#### Close the deploy directory (before creating `.env`)

**Before** placing `.env`, replace `.htaccess` in the deploy directory with a full deny rule so `.env` cannot be served before the first deployment:

```bash
ssh -p 10022 <server-id>@<ssh-host> \
  'cd "<deploy-directory>" && printf "%s\n" "Require all denied" "SetEnvIf Request_URI \".*\" Ngx_Cache_NoCacheMode" > .htaccess'
```

The second line preserves disabled XServer caches. `delivery` can deploy while closed and lifts the closure automatically when placing the release `.htaccess`.

#### Create server `.env`

Create `.env` in the deploy directory (`chmod 600` recommended), based on the latest `.env.example` **omitting local Docker variables (`DEV_PORT_BASE`–`DEV_GIT_COMMON_DIR`)**:

| Variable | Server value | Notes |
| --- | --- | --- |
| `APP_NAME` / `VITE_APP_NAME` | App name (kebab-case) / display name | `VITE_APP_NAME` is also used for display name and mail sender |
| `APP_ENV` | `develop` or `production` | Controls environment behavior and debug boot guard |
| `APP_KEY` | Output of `docker compose exec app php artisan key:generate --show` (run locally) | Separate key per environment |
| `PASSKEYS_USER_HANDLE_SECRET` | Random secret distinct from `APP_KEY` (e.g. `openssl rand -hex 32`) | Required to boot `production`. **Changing it later invalidates registered passkeys** |
| `APP_DEBUG` | `false` | Both `develop` and `production` refuse to boot if `true` |
| `APP_URL` | Canonical HTTPS origin (e.g. `https://dev.example.com`) | Drives trusted hosts and generated URLs |
| `SESSION_SECURE_COOKIE` | `true` | Defaults to `null` in `.env.example`; must be `true` on HTTPS |
| `LOG_STACK` / `LOG_LEVEL` | `daily` / `info` | Omitting `LOG_STACK` falls back to `single`; `debug` is local-only |
| `DB_HOST` / `DB_PORT` | `mysql***.xserver.jp` / `3306` | Uses `config/database.php` defaults (`mariadb` / `utf8mb4_general_ci`) |
| `DB_DATABASE` / `DB_USERNAME` / `DB_PASSWORD` | XServer DB credentials | Separate DB per environment |
| `MAIL_MAILER` / `MAIL_HOST` | `smtp` / XServer server hostname (`sv***.xserver.jp`) | Never use a Proxied custom domain |
| `MAIL_SCHEME` / `MAIL_PORT` | `smtps` & `465` for SSL/TLS (`null` & `587` for STARTTLS) | Match XServer mail settings |
| `MAIL_USERNAME` / `MAIL_PASSWORD` / `MAIL_FROM_ADDRESS` / `MAIL_FROM_NAME` | XServer mailbox credentials and sender | `MAIL_FROM_NAME="${VITE_APP_NAME}"` |

- Sessions/cache (`database`), queue (`sync`), and locale (`ja`) default in `config/` and need no `.env` entry. Add optional variables for Google sign-in, Discord alerts, or GA/AdSense as needed ([[Features and Customization|Features-and-Customization]]).
- **Never store Cloudflare secrets (`CLOUDFLARE_PROXY_SECRET`, etc.) in `.env`.**

### 4. Configure GitHub

Under **Settings > Environments**, add Environment secrets for `Develop` first, then `Production` (separate values per environment):

| Secret | Develop | Production | Value and source |
| --- | --- | --- | --- |
| `XSERVER_USER` | Required | Required | Server ID |
| `XSERVER_HOST` | Required | Required | SSH hostname (`<server-id>.xsrv.jp`, etc.); also used for direct HTTPS verification |
| `XSERVER_PRIVATE_KEY` | Required | Required | Deployment SSH private key from step 3 |
| `XSERVER_KNOWN_HOSTS` | Required | Required | Fingerprint-verified host key lines only (below) |
| `DEPLOY_DIRECTORY` | Required | Required | Absolute deploy path (e.g. `/home/<server-id>/example.com/public_html`, plus `/dev.example.com` for Develop) |
| `HEALTHCHECK_URL` | `https://dev.example.com/up` | `https://example.com/up` | Canonical `https://<host>/up` (no trailing slash, port, or query) |
| `CLOUDFLARE_PROXY_SECRET` | Required | Required | Same secret as the environment's Transform Rule (step 7 of [Cloudflare Setup](https://github.com/lefmarna/harnavel/wiki/Cloudflare-Setup)) |
| `CLOUDFLARE_ACCESS_CLIENT_ID` | Required | Only while Access is enabled | Service Token Client ID (step 8 of the same page) |
| `CLOUDFLARE_ACCESS_CLIENT_SECRET` | Required | Only while Access is enabled | Service Token Client Secret |

Verify host key fingerprints against 「ホスト鍵フィンガープリント」 on the 「SSHソフト設定」 tab of XServer's 「SSH設定」 before saving `XSERVER_KNOWN_HOSTS`:

```bash
kh=$(mktemp)
ssh-keyscan -p 10022 <ssh-host> > "$kh"
ssh-keygen -lf "$kh"
# Delete any non-matching lines, save what remains, then delete the temp file
rm -f "$kh"
```

Also configure these repository settings:

- Enable **Dependency graph** and **Dependabot alerts**, and leave **Dependabot security updates** disabled (`security` handles fixes).
- Install [Mend Renovate](https://github.com/apps/renovate).
- **Do not enable** "Automatically delete head branches" (merging a release PR would delete `develop`; `branch-cleanup` safely removes merged feature branches).

### 5. First push and deployment

For Access-protected environments, finish the pre-deploy check from step 9 of [[Cloudflare Setup|Cloudflare-Setup]] ([[Verification Checklist|Verification-Checklist]] 2-1 and 2-9) before pushing.

1. **Push `develop` first to deploy Develop**:
   ```bash
   git checkout -b develop
   git push -u origin develop
   ```
   Pushing `develop` first prevents triggering Production `delivery` prematurely. Confirm `delivery` passes under **Actions** and complete the [[Verification Checklist|Verification-Checklist]] for Develop.
2. **Prepare Production and push `main`**:
   - Complete Production's [[Cloudflare Setup|Cloudflare-Setup]] (steps 2, 6, 7, and 8–9 if pre-launch Access is enabled) plus steps 3–4 above, then run `git push -u origin main`.
   - Because `develop` was pushed first, switch **Settings > General > Default branch** back to **`main`** so `security` and Renovate treat `main` as default.
   - Confirm `delivery` passes and run the [[Verification Checklist|Verification-Checklist]] for Production.

Apps running on `main` alone prepare Production and push `main` directly (no default-branch switch needed).

### 6. Register cron

After the first deployment, add one cron job per environment in XServer's server panel:

```cron
0 * * * * cd "<deploy-directory>" && /usr/bin/php8.5 artisan schedule:run >> /dev/null 2>&1
```

XServer shares cron memos across the account; prefix each memo with app and environment and point to `routes/console.php` (e.g. `my-app 開発: Laravel スケジューラ（毎時0分）。実行内容は routes/console.php`).

## What a deployment does

`delivery` validates safety before replacing files in place (no release-directory switching; [TADR-0006](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0006-in-place-deployment.md)):

1. **Checks for a verified build**: Reuses PR-verified build artifacts if the pushed Git tree passed already (also checking OIDC-authenticated GCS E2E proofs when CircleCI offload is enabled); otherwise runs `reusable-quality` (lint, Pest, E2E).
2. **Audits dependencies**: Halts if vulnerabilities increased relative to the environment's last successful release.
3. **Validates deployment configuration**: Checks `HEALTHCHECK_URL` format, `CLOUDFLARE_PROXY_SECRET` strength (≥ 32 alphanumeric/`-`/`_` chars), and Service Token completeness.
4. **Builds the deployment package**: Excludes dev/test files via `.deployignore`; for Develop, applies `.htaccess.develop`, writes a full-disallow `robots.txt`, and deletes `sitemap.xml`. Injects the secret's SHA-1 into `.htaccess` and `public/index.php`.
5. **Validates Cloudflare and origin protection**: Uploads a temporary probe directory with the release `.htaccess` and halts before touching live files if any check fails (for `/up` only, no-response and `5xx` pass through so broken releases can still be repaired, leaving final confirmation to step 9):
   - Direct HTTPS to XServer serves the host from `DEPLOY_DIRECTORY` with a valid origin certificate
   - On Access-protected environments, anonymous `/`, `/up`, and static-file requests redirect to Access sign-in
   - Proxied requests deliver the right secret over HTTPS to the origin (using the Service Token if configured)
   - Cloudflare itself is not answering `/up` (cache, challenges, token-refusing policies, etc.)
   - Direct origin requests without the secret return 403
   - Plain HTTP redirects to HTTPS (or Access sign-in)
6. **Enables maintenance mode**: Serves 503 everywhere except `/up` (verifying the prerendered template and `except: ["/up"]`).
7. **Syncs via rsync**: Preserves `.env`, `.user.ini`, `public/storage`, `storage` data, `vendor`, `dev.example.com`, and `/.well-known/acme-challenge/`. Placing `.htaccess` activates origin protection.
8. **Runs server-side tasks**: `composer install --no-dev`, re-applies maintenance mode, caches config/routes/views, and runs `migrate --force`.
9. **Disables maintenance mode and verifies health**: Waits 2 seconds for OPcache revalidation, runs `artisan up`, and confirms `/up` via Cloudflare returns HTTP `200` with `cf-cache-status: DYNAMIC` or `BYPASS`.

### What `delivery` does not verify automatically

`delivery` checks only what is observable on `HEALTHCHECK_URL`'s host. Verify these via the [[Verification Checklist|Verification-Checklist]]:

- `Full (strict)` vs. `Full` mode and absence of mode-lowering rules
- Always Use HTTPS on Access-protected hosts
- Visitor IP settings (Pseudo IPv4, Remove visitor IP headers)
- Bot Fight Mode
- Alternate hosts such as `www`
- The ACME challenge Bypass exception and path

### When a deployment fails

- Failures up through step 5 leave live files untouched; fix the setting and rerun ([[Troubleshooting]]).
- Failures in step 8 (such as migrations) leave the site **in maintenance mode** with no automatic rollback or retry. Inspect the Actions log, repair partial DB changes, and deploy a fix (manual lift: `/usr/bin/php8.5 artisan up` on the server).
- Failed bot-triggered deployments (Renovate or `security`) are tracked in one issue per branch; rerun or fix the deployment rather than closing it manually, and the next successful deployment closes it automatically.
- To redeploy the same commit, run **Actions > delivery > Run workflow** for that branch.

## Releasing (apps with `develop`)

1. Merging a task PR into `develop` deploys Develop automatically.
2. Open a `develop` → `main` release PR and **keep it a draft until releasing** (a ready PR reruns mutation testing on every push to `develop`).
3. Mark ready and merge to deploy Production (reusing the verified build when trees match).

## Day-to-day operations

### Error detection and investigation

- With `ERROR_NOTIFIER_DISCORD_WEBHOOK_URL` set, 500 errors and rate-limit bursts alert Discord (`request_id`, exception class, and location only; never exception messages).
- Application logs live in `storage/logs/laravel-<date>.log` and correlate via `request_id` (unhandled exception messages stay in server logs, so review excerpts before sharing externally). App logs record real visitor IPs; XServer's access log records Cloudflare edge IPs (expected).
- Ask an agent to run `runtime-investigate` for read-only inspection of the live release, `/up`, XServer logs, and cron using an XServer read-only API key and the XServer CLI (`xserver` command). To issue the key and install the CLI, see "Working with the deployment target XServer" in [[Working with AI Agents|Working-with-AI-Agents]].

### SSL certificate monitoring and DNS-validation recovery

| Certificate | Renewed by | Operational responsibility |
| --- | --- | --- |
| Cloudflare edge certificate (Universal SSL) | Cloudflare (automatic) | None |
| XServer origin certificate (free SSL) | XServer (ACME HTTP-01 auto-renewal) | **Monitor expiry and renewal results** |

XServer does not officially guarantee auto-renewal behind Cloudflare's proxy, and an expired origin certificate breaks `Full (strict)`. **Monitoring origin certificate expiry is a routine operational responsibility.** Under XServer's current manual, certificates last 90 days, auto-renewal runs 30, 25, and 20 days before expiry, and failures trigger an email (keep XServer notifications deliverable).

Check expiry monthly and after each renewal window across all hosts (section 3 of the [[Verification Checklist|Verification-Checklist]] checks ACME reachability only; judge actual renewals here):

```bash
ORIGIN_IP=203.0.113.10
for host in example.com www.example.com dev.example.com; do
  printf '%s: ' "$host"
  openssl s_client -connect "$ORIGIN_IP:443" -servername "$host" </dev/null 2>/dev/null \
    | openssl x509 -noout -enddate
done
```

If expiry does not advance or a failure email arrives, follow "SSL auto-renewal fails" in [[Troubleshooting]]. If expired or manual 「更新」 fails, reissue via DNS validation **without switching Proxy to DNS only or lowering SSL/TLS mode**:

1. Turn free SSL OFF for the host in XServer's 「SSL設定」 (do this during low traffic if still valid, as serving stops for up to an hour).
2. Reissue via 「他社ネームサーバーでのDNS認証」 per step 6 of [[Cloudflare Setup|Cloudflare-Setup]], replacing DNS validation records with newly shown values.
3. Verify the certificate (step 6) and confirm `/up` returns `200` via checklist 2-4 (Access-protected) or 2-5 (public Production).

### Managing Access service tokens, proxy secrets, and emergency closure

- **Extending a Service Token**: When the "Expiring Access Service Token" alert arrives, refresh or edit its duration under **Zero Trust > Access controls > Service credentials > Service Tokens** (Client ID and Secret stay unchanged). On a leaked Client Secret, use "Rotate secret" → "Revoke immediately", update `CLOUDFLARE_ACCESS_CLIENT_SECRET` in GitHub, and run `delivery`.
- **Rotating the proxy secret** (per environment during low traffic):
  1. Generate a new value with `openssl rand -hex 32`.
  2. Update `CLOUDFLARE_PROXY_SECRET` for that environment on GitHub.
  3. Update the Value in the environment's Transform Rule (`add-origin-secret-…`) and save (Cloudflare traffic gets 403 until step 4 completes).
  4. Immediately run **Actions > delivery > Run workflow** for that branch.
- **When a secret leaks (emergency origin closure)**: Because a leaked Develop secret bypasses Access, treat Develop and Production leaks identically. Run the SSH command from "Close the deploy directory" above to deny all origin requests, then run rotation steps 1–4 above (`delivery`'s probe directory overrides root `.htaccess`, so deployment succeeds and lifts the closure automatically; use the same procedure if `.htaccess` is corrupted).

### Making a pre-launch Production public

1. Delete `CLOUDFLARE_ACCESS_CLIENT_ID` and `CLOUDFLARE_ACCESS_CLIENT_SECRET` from GitHub's `Production` environment.
2. In Zero Trust, delete Production's Access applications (`my-app-production`, `my-app-production-acme-challenge`), Production-only policies (`my-app-production-allow`, `my-app-production-delivery`), and Service Token (`my-app-production-delivery`). Keep the shared `acme-challenge-bypass` policy and the origin-protection Transform Rule.
3. Run **Actions > delivery > Run workflow** on `main` and complete Production checks in the [[Verification Checklist|Verification-Checklist]].

### After Cloudflare changes, dependencies, and toolchain upgrades

- **After Cloudflare changes**: Re-verify relevant [[Verification Checklist|Verification-Checklist]] items and rerun `delivery` via "Run workflow" after Access, Transform Rule, SSL/TLS, WAF, or caching changes.
- **Renovate and `security` workflows**: Renovate waits 14 days (`minimumReleaseAge`) before opening scheduled PRs and auto-merges passing minor/patch updates (major updates await Dependency Dashboard approval). `security` / `security-fix` automatically patches resolvable lockfile advisories daily and tracks manual cases in one issue per branch ([docs/branches-and-ci.md](https://github.com/lefmarna/harnavel/blob/main/docs/branches-and-ci.md)).
- **PHP and Composer upgrades**: Pull template changes via [[Syncing with the Template|Syncing-with-the-Template]] and install the new Composer PHAR on XServer before deploying.

---

← [[Cloudflare Setup|Cloudflare-Setup]] · [[Verification Checklist|Verification-Checklist]] →
