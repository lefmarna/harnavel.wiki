[[日本語|デプロイと運用]] | **English**

This page covers the delivery and observability half of Harnavel's **Outer Loop**: XServer initial preparation, GitHub Secrets setup, the standard first-push and deployment flow, and day-to-day operations (error investigation, SSL monitoring and recovery, secret rotation, and automated dependency and vulnerability maintenance).

Prerequisite: steps 1–10 of [[Cloudflare Setup|Cloudflare-Setup]] are complete. The `delivery` GitHub Actions workflow validates Cloudflare routing and origin protection before replacing live files, so it stops without Cloudflare configured (it does not run in the template repository itself).

## Environments and branches

| Branch | Environment | Intended use |
| --- | --- | --- |
| `main` | Production | Live site (for example `example.com`); may sit behind Cloudflare Access pre-launch |
| `develop` | Develop | Staging for the next release (for example `dev.example.com`, Cloudflare Access required, search engines disallowed) |

An app may run on `main` alone (worktrees then branch from `main`).

## Preparing the first deployment

In the standard flow, **prepare and deploy Develop first and complete the [[Verification Checklist|Verification-Checklist]] before preparing Production** (apps running on `main` alone skip Develop and start with Production).

### 1. Replace the placeholder domain

Replace the template's `example.com` placeholder with your own domain:

| File | Contents |
| --- | --- |
| `.htaccess` | Production (allowed hosts, `www` to apex redirect, HTTPS redirect, routing into `public/`) |
| `.htaccess.develop` | Develop (deployed as `.htaccess`; allowed host, HTTPS redirect) |
| `.github/workflows/delivery.yml` | rsync `--exclude='dev.example.com'` so Production deploys do not delete Develop's directory inside `public_html` |

- Replace hostnames only; keep `{CLOUDFLARE_PROXY_SECRET_SHA1}` intact so `delivery` injects the secret hash.
- If Production's `public_html` contains other subdomain directories, add `--exclude` entries for them too, or Production deploys will delete them.

`DEPLOY_DIRECTORY` is the domain's public directory itself; the root `.htaccess` routes into `public/`.

### 2. Commit required files and Renovate config locally

1. Create `public/opengraph-image.jpg` (1200×630 px recommended; `delivery` stops without it).
2. If you use a `develop` branch, add `"baseBranchPatterns": ["develop"]` to `renovate.json`.
3. Commit these changes locally on `main` (**do not push yet**).

### 3. Prepare XServer

Because `delivery` excludes `.env` and `.user.ini` and never creates them, complete the following on XServer before the first deployment. Refer to the linked XServer manuals for basic server panel navigation.

#### PHP version setup and check

- In the server panel's 「PHP Ver.切替」 (PHP version switcher), set the domain's PHP version to **PHP 8.5** (applied per domain, covering its subdomains; [XServer PHP version manual](https://www.xserver.ne.jp/manual/man_program_php_ver.php)).
- On the CLI, `delivery` and cron explicitly call `/usr/bin/php8.5`. Verify `/usr/bin/php8.5 -v` reports `PHP 8.5.x` during the SSH check below.

#### Deployment SSH key and connection check

- Enable SSH in 「SSH設定」 (SSH settings; port `10022`, public-key authentication only; [XServer SSH manual](https://www.xserver.ne.jp/manual/man_server_ssh.php)).
- Generate a dedicated passphrase-free SSH key pair locally for GitHub Actions and register the `.pub` key in 「SSH設定」:

  ```bash
  ssh-keygen -t ed25519 -f ~/.ssh/my-app-xserver-deploy -N ""
  ```

- Verify SSH login, PHP CLI version, and the exact absolute path for `DEPLOY_DIRECTORY`:

  ```bash
  ssh -i ~/.ssh/my-app-xserver-deploy -p 10022 <server-id>@<ssh-host> \
    '/usr/bin/php8.5 -v && cd "<deploy-directory>" && pwd'
  ```

#### Safe Composer PHAR download, placement, and version check

`delivery` verifies the presence and exact version of `~/opt/bin/composer-2.11.4` (matching `.github/workflows/delivery.yml`) without installing it. Over SSH, verify the official installer's SHA-384 signature before installing ([Composer Download](https://getcomposer.org/download/)):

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

#### MariaDB database, user, and privileges

- In 「MySQL設定」 (backed by MariaDB; [XServer MySQL manual](https://www.xserver.ne.jp/manual/man_db_setting.php)), create a separate database (`UTF-8`) and database user per environment, and **grant that user access privileges to the database**.
- Note the database host (`mysql***.xserver.jp`), database name, username, and password for `.env`.

#### PHP `display_errors` and `.user.ini`

- In 「php.ini設定」 (php.ini settings), set **`display_errors` to Off** for each target domain ([XServer php.ini manual](https://www.xserver.ne.jp/manual/man_server_phpini_edit.php)) so errors raised before Laravel boots never leak details to visitors.
- **No `.user.ini` is required for Harnavel's standard setup.** `delivery` excludes `.user.ini` from rsync so XServer-managed or app-specific PHP overrides (such as upload limits) are preserved. If your app adds a `.user.ini`, keep `display_errors = Off` and do not alter OPcache revalidation settings without checking [docs/infrastructure.md](https://github.com/lefmarna/harnavel/blob/main/docs/infrastructure.md).

#### Close the deploy directory (before creating `.env`)

**Before** creating `.env`, replace `.htaccess` in the deploy directory with a full deny rule so `.env` cannot be served before the first deployment places Harnavel's `.htaccess`:

```bash
ssh -p 10022 <server-id>@<ssh-host> \
  'cd "<deploy-directory>" && printf "%s\n" "Require all denied" "SetEnvIf Request_URI \".*\" Ngx_Cache_NoCacheMode" > .htaccess'
```

The second line keeps XServer caches off. `delivery` can still deploy while closed, and placing the release `.htaccess` lifts the closure automatically.

#### Create server `.env`

Create `.env` in the deploy directory (`chmod 600` recommended). Base it on the latest `.env.example`, **omitting the local Docker variables (`DEV_PORT_BASE` through `DEV_GIT_COMMON_DIR`)**, and set the server values:

| Variable | Server value | Notes |
| --- | --- | --- |
| `APP_NAME` / `VITE_APP_NAME` | App name (kebab-case) / display name | `VITE_APP_NAME` is also used for `config/app.php`'s `display_name` and mail sender name |
| `APP_ENV` | `develop` or `production` | Controls environment behavior and debug boot guard |
| `APP_KEY` | Output of `docker compose exec app php artisan key:generate --show` (run locally) | Use a separate key per environment |
| `PASSKEYS_USER_HANDLE_SECRET` | Random secret distinct from `APP_KEY` (e.g. `openssl rand -hex 32`) | Required to boot `production`. **Changing it later breaks existing passkeys** |
| `APP_DEBUG` | `false` | Both `develop` and `production` refuse to boot if `true` |
| `APP_URL` | Canonical HTTPS origin (e.g. `https://dev.example.com`) | Drives trusted hosts and generated URLs |
| `SESSION_SECURE_COOKIE` | `true` | Defaults to `null` in `.env.example`; must be `true` on HTTPS hosts |
| `LOG_STACK` / `LOG_LEVEL` | `daily` / `info` | Omitting `LOG_STACK` falls back to `single`; `debug` is local-only |
| `DB_HOST` / `DB_PORT` | `mysql***.xserver.jp` / `3306` | Driver and collation use `config/database.php` defaults (`mariadb` / `utf8mb4_general_ci`) |
| `DB_DATABASE` / `DB_USERNAME` / `DB_PASSWORD` | XServer DB credentials | Separate DB per environment |
| `MAIL_MAILER` / `MAIL_HOST` | `smtp` / XServer server hostname (`sv***.xserver.jp`) | Never use a Proxied custom domain; Cloudflare does not relay mail |
| `MAIL_SCHEME` / `MAIL_PORT` | `smtps` and `465` for SSL/TLS (`null` and `587` for STARTTLS) | Match XServer's mail server settings |
| `MAIL_USERNAME` / `MAIL_PASSWORD` / `MAIL_FROM_ADDRESS` / `MAIL_FROM_NAME` | XServer mailbox credentials and sender | `MAIL_FROM_NAME="${VITE_APP_NAME}"` |

- Sessions (`database`), cache (`database`), queue (`sync`), and locale (`ja`) already default in `config/` and do not need entries in `.env`.
- Add optional variables for Google sign-in (`GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` / `GOOGLE_REDIRECT_URI`), Discord error alerts (`ERROR_NOTIFIER_DISCORD_WEBHOOK_URL`), and Google Analytics / AdSense (`GA_TRACKING_ID` / `ADSENSE_PUBLISHER_ID`) if used ([[Features and Customization|Features-and-Customization]]).
- **Never store Cloudflare secrets (`CLOUDFLARE_PROXY_SECRET`, etc.) in `.env`.**

### 4. Configure GitHub

Under **Settings > Environments**, open the target environment (`Develop` first, then `Production`) and add these Environment secrets (separate values per environment):

| Secret | Develop | Production | Value and source |
| --- | --- | --- | --- |
| `XSERVER_USER` | Required | Required | Server ID |
| `XSERVER_HOST` | Required | Required | SSH hostname (`<server-id>.xsrv.jp`, etc.); `delivery` also connects here over direct HTTPS to verify origin protection |
| `XSERVER_PRIVATE_KEY` | Required | Required | Deployment SSH private key created in step 3 |
| `XSERVER_KNOWN_HOSTS` | Required | Required | Host key lines whose fingerprints you verified below |
| `DEPLOY_DIRECTORY` | Required | Required | Absolute deploy path (e.g. `/home/<server-id>/example.com/public_html`, plus `/dev.example.com` for Develop) |
| `HEALTHCHECK_URL` | `https://dev.example.com/up` | `https://example.com/up` | Canonical `https://<host>/up` (no trailing slash, port, or query) |
| `CLOUDFLARE_PROXY_SECRET` | Required | Required | Same secret as the environment's Transform Rule (step 7 of [Cloudflare Setup](https://github.com/lefmarna/harnavel/wiki/Cloudflare-Setup)) |
| `CLOUDFLARE_ACCESS_CLIENT_ID` | Required | Only while Access is enabled | Client ID of the environment's Service Token (step 8 of the same page) |
| `CLOUDFLARE_ACCESS_CLIENT_SECRET` | Required | Only while Access is enabled | Same Service Token's Client Secret |

Fetch host keys once and compare fingerprints against 「ホスト鍵フィンガープリント」 on the 「SSHソフト設定」 tab of XServer's 「SSH設定」 before saving `XSERVER_KNOWN_HOSTS`:

```bash
kh=$(mktemp)
ssh-keyscan -p 10022 <ssh-host> > "$kh"
ssh-keygen -lf "$kh"
# Remove any line whose fingerprint does not match, save what remains, then clean up
rm -f "$kh"
```

Also configure these repository settings:

- Enable **Dependency graph** and **Dependabot alerts**, and leave **Dependabot security updates** disabled (vulnerability fixes are handled by the `security` workflow).
- Install [Mend Renovate](https://github.com/apps/renovate).
- **Do not enable** "Automatically delete head branches" (merging a release PR would delete `develop`; the bundled `branch-cleanup` workflow safely removes merged feature branches instead).

### 5. First push and deployment

For Access-protected environments, finish the pre-deploy check in step 9 of [[Cloudflare Setup|Cloudflare-Setup]] ([[Verification Checklist|Verification-Checklist]] 2-1 and 2-9) before pushing.

1. **Push `develop` first to deploy Develop**:

   ```bash
   git checkout -b develop
   git push -u origin develop
   ```

   Pushing `develop` first avoids triggering a Production `delivery` run before Production is ready. Confirm every step of `delivery` passes under **Actions**, then complete the [[Verification Checklist|Verification-Checklist]] for Develop.
2. **Prepare Production and push `main`**:
   - Finish Production's per-environment setup in [[Cloudflare Setup|Cloudflare-Setup]] (steps 2, 6, 7, and 8–9 if pre-launch Access is enabled) plus items 3 and 4 above.
   - Push `main`:

     ```bash
     git push -u origin main
     ```

   - Because `develop` was pushed first, GitHub sets `develop` as the default branch. Switch **Settings > General > Default branch** to **`main`** so `security` and Renovate treat `main` as the default branch.
   - Confirm `delivery` succeeds under **Actions** and run the [[Verification Checklist|Verification-Checklist]] for Production.

For apps running on `main` alone, prepare Production and run `git push -u origin main` (no default-branch switch needed).

### 6. Register cron

After the first deployment, add one cron job per environment in XServer's server panel:

```cron
0 * * * * cd "<deploy-directory>" && /usr/bin/php8.5 artisan schedule:run >> /dev/null 2>&1
```

XServer shares cron memos across the account, so prefix each memo with app and environment and point to `routes/console.php` (for example `my-app 開発: Laravel スケジューラ（毎時0分）。実行内容は routes/console.php`).

## What a deployment does

`delivery` validates safety before replacing files in place (no release-directory switching; [TADR-0006](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0006-in-place-deployment.md)). See the diagrams in [[Testing and Quality|Testing-and-Quality]] for the CI/CD flow and [[Cloudflare Setup|Cloudflare-Setup]] for Cloudflare-to-XServer traffic and protection paths:

1. **Checks for a verified build**: Reuses PR-verified build artifacts if the exact Git tree passed already (also checking the OIDC-authenticated GCS E2E proof when CircleCI offload is enabled); otherwise runs lint, Pest, and E2E.
2. **Audits dependencies**: Stops if vulnerabilities increased compared to the environment's last successful release.
3. **Validates deployment configuration**: Checks `HEALTHCHECK_URL` format, `CLOUDFLARE_PROXY_SECRET` strength (≥ 32 alphanumeric/`-`/`_` chars), and Service Token completeness.
4. **Builds the deployment package**: Excludes dev/test files via `.deployignore`; for Develop, applies `.htaccess.develop` and sets a full-disallow `robots.txt`. Embeds the secret's SHA-1 into `.htaccess` and `public/index.php`.
5. **Validates Cloudflare and origin protection**: Uploads a temporary probe directory with the new `.htaccess` and stops before touching the live release if any check fails (for `/up` only, no-response and `5xx` pass through so broken releases can still be repaired, leaving final confirmation to step 9):
   - Direct HTTPS to XServer serves the host from `DEPLOY_DIRECTORY` with a valid origin certificate
   - On Access-protected environments, anonymous `/`, `/up`, and static-file requests redirect to Access sign-in
   - Proxied requests carry the right secret over HTTPS to the origin (using the Service Token if set)
   - Cloudflare itself is not answering `/up` (cache, challenges, token-refusing policies, etc.)
   - Direct origin requests without the secret return 403
   - Plain HTTP redirects to HTTPS (or Access sign-in)
6. **Enables maintenance mode**: Serves 503 everywhere except `/up`.
7. **Syncs files via rsync**: Preserves `.env`, `.user.ini`, `storage` data, `vendor`, `dev.example.com`, and `/.well-known/acme-challenge/`. Placing the new `.htaccess` activates origin protection.
8. **Runs server-side tasks**: `composer install --no-dev`, config/route/view caches, and `migrate --force`.
9. **Disables maintenance mode and verifies health**: Waits 2 seconds for OPcache revalidation, runs `artisan up`, and confirms `/up` via Cloudflare returns HTTP `200` with `cf-cache-status: DYNAMIC` or `BYPASS`.

### What `delivery` does not verify automatically

`delivery` checks only what is observable on `HEALTHCHECK_URL`'s host. Confirm these via the [[Verification Checklist|Verification-Checklist]]:

- Full (strict) vs. Full encryption mode, and absence of mode-lowering Configuration Rules
- Always Use HTTPS on Access-protected hosts
- Visitor IP settings (Pseudo IPv4, Remove visitor IP headers)
- Bot Fight Mode
- Alternate hosts such as `www`
- The ACME challenge Bypass exception and path

### When a deployment fails

- Failures up through Cloudflare pre-verification leave the live site untouched. Fix the reported setting and rerun ([[Troubleshooting]]).
- Failures during server-side commands (such as migrations) leave the site **in maintenance mode** with no automatic rollback or retry. Inspect the Actions log, repair any partial DB changes, and deploy a fix.
- To lift maintenance mode manually, run `/usr/bin/php8.5 artisan up` on the server.
- Failed bot-triggered deployments (Renovate or `security`) open an issue automatically.
- To redeploy the same commit, trigger `delivery` via **Actions > delivery > Run workflow**.

## Releasing (apps with `develop`)

1. Merging a task PR into `develop` deploys Develop automatically.
2. Open a `develop` → `main` release PR and **keep it a draft until releasing** (a ready PR reruns mutation testing on every push to `develop`).
3. Mark ready and merge to deploy Production (reusing the verified build when the tree matches `develop`).

## Day-to-day operations

### Error detection and investigation

- With `ERROR_NOTIFIER_DISCORD_WEBHOOK_URL` set, 500 errors and rate-limit bursts alert Discord (request ID, exception class, and location only—never exception messages).
- Application logs live in `storage/logs/laravel-<date>.log` and can be correlated with `grep` using the request ID (the custom Inner Loop PHPStan rule `LogContextRule` helps catch common sensitive key/property names and `$e->getMessage()` in explicit `Log::*()` calls, though it does not trace variable origins and unhandled exceptions still retain their messages in server logs—check against the logging guidelines and review excerpts before sharing externally). App logs record real visitor IPs; XServer's access log records Cloudflare edge IPs (expected).
- Ask an agent to run `runtime-investigate` for read-only inspection of the live release, `/up`, XServer logs, and cron (requires an XServer read-only API key and `xserver` CLI; safely identifies the live commit and correlates logs without SSH access. [TADR-0010](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0010-runtime-investigation.md)).

### SSL certificate expiry and auto-renewal

| Certificate | Renewed by | Operational responsibility |
| --- | --- | --- |
| Cloudflare edge certificate (Universal SSL) | Cloudflare (automatic) | None |
| XServer origin certificate (free SSL) | XServer (ACME HTTP-01 auto-renewal) | **Monitor expiry and renewal results** |

XServer does not officially guarantee auto-renewal behind Cloudflare's proxy, and an expired origin certificate breaks Full (strict). **Monitoring origin certificate expiry is a routine operational responsibility.**

- Under XServer's current manual, certificates last 90 days, auto-renewal runs 30, 25, and 20 days before expiry, and failures trigger an email (check the latest manual for policy changes and ensure XServer emails reach you).
- Check expiry monthly and after each renewal window across all deployed hosts:

  ```bash
  ORIGIN_IP=203.0.113.10
  for host in example.com www.example.com dev.example.com; do
    printf '%s: ' "$host"
    openssl s_client -connect "$ORIGIN_IP:443" -servername "$host" </dev/null 2>/dev/null \
      | openssl x509 -noout -enddate
  done
  ```

  An updated `notAfter` date confirms renewal (absence of the 「更新」 button in XServer's 「SSL設定」 also confirms renewal).
- If expiry has not moved or a failure email arrives, follow "SSL auto-renewal fails" in [[Troubleshooting]].
- Section 3 of the [[Verification Checklist|Verification-Checklist]] only checks ACME reachability; judge actual renewals from the expiry dates above.

### Reissuing the SSL certificate with DNS validation

Use this when the origin certificate has expired, or when neither auto-renewal nor manual 「更新」 succeeds before expiry (an expired certificate breaks Cloudflare-to-XServer HTTPS and blocks HTTP-01 renewal).

1. Turn free SSL OFF for the host in XServer's 「SSL設定」 (if still valid, do this during low traffic since serving stops for up to an hour).
2. Reissue via 「他社ネームサーバーでのDNS認証」 as in step 6 of [[Cloudflare Setup|Cloudflare-Setup]], replacing the DNS validation records with XServer's newly displayed values.
3. Verify the certificate (step 6) and confirm `/up` returns `200` through Cloudflare using checklist 2-4 (Access-protected) or 2-5 (public Production).

Never switch Proxy to DNS only or relax SSL/TLS encryption mode during recovery.

### Access service token expiry

- Extend the token before expiry when the "Expiring Access Service Token" alert arrives.
- **Extend**: Refresh or edit "Service Token Duration" under **Zero Trust > Access controls > Service credentials > Service Tokens**. Client ID and Client Secret remain unchanged, so GitHub needs no update.
- **Leaked Client Secret**: Click "Rotate secret" → "Revoke immediately", update `CLOUDFLARE_ACCESS_CLIENT_SECRET` in GitHub (re-enable the token with "Enable token" if disabled), and run `delivery` via "Run workflow" to confirm.

### Rotating the proxy secret

Rotate per environment periodically or when team members leave:

1. Generate a new value with `openssl rand -hex 32`.
2. Update `CLOUDFLARE_PROXY_SECRET` for that environment on GitHub.
3. Update the Value in the environment's Cloudflare Transform Rule (`add-origin-secret-…`) and save.
4. Immediately run `delivery` via **Actions > delivery > Run workflow** for that branch.

Requests through Cloudflare get 403 between steps 3 and 4 until `.htaccess` is updated; perform during low traffic.

### When a secret leaks (emergency origin closure)

A leaked secret remains valid until `.htaccess` is replaced. Because a leaked Develop secret bypasses Access, treat Develop and Production leaks identically:

1. Run the SSH command from "Close the deploy directory" above to deny all requests at the origin.
2. Run steps 1–4 of "Rotating the proxy secret". Because `delivery`'s pre-check uses its temporary directory's `.htaccess`, deployment still succeeds and lifts the closure automatically.

Use the same closure-and-redeploy procedure if `.htaccess` is corrupted.

### Making a pre-launch Production public

1. Remove `CLOUDFLARE_ACCESS_CLIENT_ID` and `CLOUDFLARE_ACCESS_CLIENT_SECRET` from GitHub's `Production` environment.
2. In Zero Trust, delete Production's Access applications (`my-app-production`, `my-app-production-acme-challenge`), Production-only policies (`my-app-production-allow`, `my-app-production-delivery`), and Service Token (`my-app-production-delivery`). Keep the shared `acme-challenge-bypass` policy used by Develop and the origin-protection Transform Rule.
3. Run `delivery` via **Actions > delivery > Run workflow** on `main` to verify public operation and anonymous `/up`.
4. Complete the Production checks in the [[Verification Checklist|Verification-Checklist]].

### After changing Cloudflare settings

Run the relevant [[Verification Checklist|Verification-Checklist]] items. After changes to Access, Transform Rules, SSL/TLS, WAF, or caching, run `delivery` via "Run workflow" to repeat pre-flight verification as well. See [[Syncing with the Template|Syncing-with-the-Template]] for post-merge checks.

### Dependencies, vulnerabilities, and toolchain upgrades

- **Renovate**: Opens scheduled update PRs and auto-merges passing minor/patch updates (major updates await approval on the Dependency Dashboard).
- **`security` workflow**: Daily fixes resolvable lockfile advisories on `main` and `develop` and tracks manual cases in one issue per branch. Protected branches merge via `security-fix/<branch>` PRs ([docs/branches-and-ci.md](https://github.com/lefmarna/harnavel/blob/main/docs/branches-and-ci.md)).
- **PHP and Composer upgrades**: Keep the Docker image, XServer PHP/Composer PHAR, and workflow definitions aligned. Pull the template upgrade via [[Syncing with the Template|Syncing-with-the-Template]] and install the new Composer PHAR on XServer before deploying.

---

← [[Cloudflare Setup|Cloudflare-Setup]] · [[Verification Checklist|Verification-Checklist]] →
