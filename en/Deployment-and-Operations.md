[[日本語|デプロイと運用]] | **English**

How to deploy a derived app to XServer shared hosting behind Cloudflare, and how to operate it afterwards. The `delivery` GitHub Actions workflow performs deployments; it does not run in the template repository itself.

Before you start, finish steps 1–10 of [[Cloudflare Setup|Cloudflare-Setup]]. Delivery checks the path through Cloudflare and origin protection before it replaces any file, so it stops without the Cloudflare settings.

## Environments and branches

| Branch | Environment | Intended use |
| --- | --- | --- |
| `main` | Production | The live site (for example `example.com`). It can stay behind Cloudflare Access before launch |
| `develop` | Develop | Staging for the next release (for example `dev.example.com`, behind Cloudflare Access, hidden from search engines) |

An app can run on `main` alone. Worktrees then branch from `main`.

## Preparing the first deployment

Start with Develop. Prepare Production after Develop's deployment and the [[Verification Checklist|Verification-Checklist]] pass. An app that runs on `main` alone skips the Develop steps and starts with Production.

### 1. Replace the domain

The template uses `example.com` as a placeholder. Replace it with your domain.

| File | Contents |
| --- | --- |
| `.htaccess` | Production: allowed hosts (including Develop's host), redirect from `www` to the apex, redirect to HTTPS, routing into `public/` |
| `.htaccess.develop` | Develop (deployed as `.htaccess`): allowed host, redirect to HTTPS |
| `.github/workflows/delivery.yml` | The rsync option `--exclude='dev.example.com'`. On XServer a subdomain's directory sits inside the production deploy directory, so the production deployment must not delete it |

- Replace only the host names. Delivery replaces `{CLOUDFLARE_PROXY_SECRET_SHA1}` with the secret's hash, so leave it as it is.
- If Production's deploy directory (`public_html`) also holds other subdomains' directories, add rsync exclusions for them like `dev.example.com`. Otherwise Production's deployment deletes them.

The deploy directory (`DEPLOY_DIRECTORY`) is the domain's public directory itself; the root `.htaccess` routes requests into `public/`.

### 2. Add the Open Graph image

Create and commit `public/opengraph-image.jpg` (1200×630 px recommended). Delivery stops without it.

### 3. Prepare the server

Do the following on XServer. Delivery never writes `.env` or `.user.ini`, so put them in place **before the first deployment**.

- **SSH**: turn SSH on in the server panel's 「SSH設定」 (SSH settings) and register a public key (connections use port 10022, public-key authentication only).
- **Close the deploy directory**: **before** you create `.env`, make the deploy directory's `.htaccess` refuse every request. Until the first deployment places Harnavel's `.htaccess`, `.env` could be served.

  ```bash
  ssh -p 10022 <server-id>@<ssh-host> \
    'cd "<deploy-directory>" && printf "%s\n" "Require all denied" "SetEnvIf Request_URI \".*\" Ngx_Cache_NoCacheMode" > .htaccess'
  ```

  The second line keeps XServer's cache off. Delivery still deploys while the directory is closed, and the first deployment lifts the closure.
- Create the **database** and its user.
- Place the **Composer** PHAR at `~/opt/bin/composer-2.10.3` (match the version `delivery.yml` names; delivery verifies the file and its version but does not install it).
- Set PHP **`display_errors` to Off**, per domain, in the server panel's 「php.ini設定」 (php.ini settings).
- Create **`.env`** in the deploy directory.

Values `.env` must set:

| Setting | Value |
| --- | --- |
| `APP_ENV` | `production` or `develop` |
| `APP_DEBUG` | `false` (the app refuses to boot with `true`) |
| `APP_URL` | The canonical HTTPS origin, such as `https://example.com`. Trusted hosts and generated links come from it |
| `APP_KEY` | The output of `docker compose exec app php artisan key:generate --show`, run locally |
| `PASSKEYS_USER_HANDLE_SECRET` | A random value independent of `APP_KEY`, such as `openssl rand -hex 32`. Production refuses to boot without it. **Changing it later breaks registered passkeys** |
| `SESSION_SECURE_COOKIE` | `true` |
| `LOG_LEVEL` | `info` |
| `DB_*`, `MAIL_*` | XServer's database and mail settings |

- Set `MAIL_HOST` to XServer's server name (in the form `sv***.xserver.jp`), not the Proxied `example.com`; Cloudflare does not relay mail traffic.
- Never put Cloudflare secrets (`CLOUDFLARE_PROXY_SECRET` and the like) in `.env`.

Set the values for Google sign-in, Discord notifications, and Google Analytics / AdSense if you use them ([[Features and Customization|Features-and-Customization]]). The reason for each setting is in [docs/infrastructure.md](https://github.com/lefmarna/harnavel/blob/main/docs/infrastructure.md).

### 4. Configure GitHub

Under the repository's **Settings > Environments**, open `Develop` and `Production` (create them with "New environment" if missing), and add these with "Add Secret" under "Environment secrets". Each environment has its own values. An app that runs on `main` alone sets up `Production` only.

| Secret | Develop | Production | Value and where it comes from |
| --- | --- | --- | --- |
| `XSERVER_USER` | Required | Required | Server ID |
| `XSERVER_HOST` | Required | Required | SSH host name (such as `<server-id>.xsrv.jp`, from XServer's SSH manual). Delivery also connects to this name directly over HTTPS to check origin protection |
| `XSERVER_PRIVATE_KEY` | Required | Required | SSH private key |
| `XSERVER_KNOWN_HOSTS` | Required | Required | The server's host keys. Store only the lines whose fingerprints you checked, as below |
| `DEPLOY_DIRECTORY` | Required | Required | Absolute path of the deploy directory. For example `/home/<server-id>/example.com/public_html` for Production and `/home/<server-id>/example.com/public_html/dev.example.com` for Develop (confirm with `pwd` over SSH) |
| `HEALTHCHECK_URL` | `https://dev.example.com/up` | `https://example.com/up` | `https://<host>/up` for the canonical host, with no trailing slash, port, or query |
| `CLOUDFLARE_PROXY_SECRET` | Required | Required | The same secret as the environment's Transform Rule (step 7 of [Cloudflare Setup](https://github.com/lefmarna/harnavel/wiki/Cloudflare-Setup)) |
| `CLOUDFLARE_ACCESS_CLIENT_ID` | Required | Only while Access is used | The Client ID of the environment's service token (step 8 of the same page) |
| `CLOUDFLARE_ACCESS_CLIENT_SECRET` | Required | Only while Access is used | The same service token's Client Secret |

For `XSERVER_KNOWN_HOSTS`, fetch the host keys once and check the fingerprints of that same content before storing it.

```bash
kh=$(mktemp)
ssh-keyscan -p 10022 <ssh-host> > "$kh"
ssh-keygen -lf "$kh"
```

Compare the printed fingerprints with 「ホスト鍵フィンガープリント」 (host key fingerprint) on the 「SSHソフト設定」 tab of the server panel's 「SSH設定」. Delete the lines of keys that do not match, store what remains, then delete the file with `rm -f "$kh"`.

Also:

- **Enable** the dependency graph and Dependabot alerts, and leave Dependabot security updates **disabled**.
- Install [Mend Renovate](https://github.com/apps/renovate).
- **Do not enable** "Automatically delete head branches"; a release merge would delete `develop`.
- An app with `develop` adds `"baseBranchPatterns": ["develop"]` to `renovate.json`.

### 5. Deploy

For an environment behind Access, finish "Check" in step 9 of [[Cloudflare Setup|Cloudflare-Setup]] before the first push.

Pushing to `develop` starts `delivery` and deploys Develop. Open the `delivery` run under the repository's **Actions** and confirm every step succeeded. Then go through the [[Verification Checklist|Verification-Checklist]].

Once Develop checks out, prepare Production (the per-environment steps of [[Cloudflare Setup|Cloudflare-Setup]] and items 3 and 4 above), then push to `main` to deploy it. An app that runs on `main` alone prepares Production, then pushes to `main`.

### 6. Register cron

After the first deployment, add this entry to XServer's cron for each environment.

```cron
0 * * * * cd "<deploy-directory>" && /usr/bin/php8.5 artisan schedule:run >> /dev/null 2>&1
```

XServer shares cron memos across the account, so start each memo with the app and environment and point to `routes/console.php` for what runs (for example `my-app 開発: Laravel スケジューラ（毎時0分）。実行内容は routes/console.php`).

## What a deployment does

1. **Looks for a verified build.** When the same content (the Git tree) already passed a pull request's checks, delivery reuses that build and skips retesting. Otherwise it runs lint, tests, and E2E itself.
2. **Audits dependencies.** It stops when the release has advisories that the environment's last deployed release did not.
3. **Validates the deployment configuration.** `HEALTHCHECK_URL` must be `https://<host>/up`, `CLOUDFLARE_PROXY_SECRET` must be at least 32 letters, digits, `-`, or `_`, and Develop needs both service token values (Production refuses only one of the two).
4. **Builds the package.** `.deployignore` leaves out tests, development files, docs, and the like. For Develop it places `.htaccess.develop` as `.htaccess` and replaces `robots.txt` with a full disallow. It embeds the secret's SHA-1 into `.htaccess` and `public/index.php`.
5. **Checks Cloudflare.** It creates a temporary directory inside the deploy directory, checks the following against the new `.htaccess`, and removes it. If anything differs from what it expects, it stops before replacing the release. The `/up` check alone lets no response and `5xx` through, so it never blocks a deployment that repairs a broken release; step 9's health check catches those instead.
   - Connecting straight to XServer, the host is served from the deploy directory and the origin certificate is valid
   - In environments with Access, anonymous requests (`/`, `/up`, a static file) are redirected to Access's sign-in
   - Requests through Cloudflare carry the right secret and reach the origin over HTTPS (authenticated with the service token, if any)
   - Cloudflare itself does not answer `/up` (cache, challenges, a policy refusing the token, and so on)
   - The origin refuses a direct request without the secret with 403
   - An HTTP request is redirected to HTTPS (or to Access's sign-in)
6. **Enables maintenance mode.** Visitors see a 503 page; only `/up` keeps answering.
7. **Replaces files with rsync.** `.env`, `.user.ini`, data under `storage`, `vendor`, Develop's directory (`dev.example.com`), and `/.well-known/acme-challenge/` (used by XServer's certificate renewal) stay. Origin protection takes effect as soon as the new `.htaccess` is in place.
8. **Finishes on the server.** `composer install --no-dev`, config / route / view caches, `migrate --force`.
9. **Disables maintenance mode and checks `/up`.** Through Cloudflare (with the service token, if any), it expects HTTP 200 and a `cf-cache-status` of `DYNAMIC` or `BYPASS`, which shows the origin answered.

Releases replace files in place; there are no release directories to switch between ([TADR-0006](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0006-in-place-deployment.md)).

### What delivery does not check

Delivery checks only what it can see on `HEALTHCHECK_URL`'s host. These are not verified automatically, so check them with the [[Verification Checklist|Verification-Checklist]].

- The encryption mode is Full (strict), not Full, and no Configuration Rule or similar lowers it
- Always Use HTTPS on environments behind Access
- Visitor IP settings (Pseudo IPv4, Remove visitor IP headers)
- Bot Fight Mode
- Alternate hosts such as `www`
- The ACME challenge exception and its path

### When a deployment fails

- A failure up to "Checks Cloudflare" leaves the site unchanged. Fix the settings the message names and deploy again ([[Troubleshooting]]).
- When a command on the server fails (a migration, for example), the site **stays in maintenance mode**. Delivery neither retries nor lifts it. Read the Actions log, repair any partially applied database change, then push a fix and deploy again.
- To lift it by hand, run `php8.5 artisan up` on the server.
- A failed deployment started by a bot's push (Renovate or a `security` fix) opens an issue automatically.
- To redeploy the same commit, choose `delivery` under **Actions**, select "Run workflow", pick the branch, and run it.

## Releasing (apps with `develop`)

1. Merging a task branch into `develop` through a pull request deploys Develop.
2. Open a release pull request from `develop` into `main` and **keep it a draft until you release**; a ready one reruns mutation testing on every push to `develop`.
3. Merging it deploys Production. When the merge result has the same content as `develop`, the verified build is reused.

## Day-to-day operation

### Noticing and investigating errors

- With `ERROR_NOTIFIER_DISCORD_WEBHOOK_URL` set, 500 errors and rate-limit rejections reach Discord. A notification carries the request ID, the exception class, and the location, never the message.
- Application logs are `storage/logs/laravel-<date>.log` on the server. `grep` them by request ID. IP addresses in the logs are the visitors'. XServer's access log records Cloudflare's edge IP addresses, which is expected.
- Ask an agent to run the `runtime-investigate` skill to inspect, read-only, the live release, `/up`, XServer's access and error logs, and cron. It needs XServer's read-only API key and the `xserver` CLI ([TADR-0010](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0010-runtime-investigation.md)).

### SSL certificate expiry and auto-renewal

There are two certificates, owned by different parties.

| Certificate | Renewal | Your work |
| --- | --- | --- |
| Cloudflare's edge certificate (Universal SSL) | Cloudflare, automatically | None |
| XServer's origin certificate (free SSL) | XServer, automatically, through the ACME HTTP-01 challenge | Watch the expiry and renewal results |

XServer does not officially guarantee auto-renewal behind Cloudflare's proxy, and an expired origin certificate stops Full (strict) from serving the site. **Watching the origin certificate is a routine operational task.**

- XServer's current manual says a certificate is valid for 90 days from issuance, renewal is attempted 30, 25, and 20 days before expiry, and a failure is reported by email. Lifetimes can change with the certificate authority's policy, so check the latest manual too. Make sure you receive XServer's emails.
- About once a month, and after each renewal window, check each host's origin certificate expiry.

  ```bash
  ORIGIN_IP=203.0.113.10
  # List only the hosts you built
  for host in example.com www.example.com dev.example.com; do
    printf '%s: ' "$host"
    openssl s_client -connect "$ORIGIN_IP:443" -servername "$host" </dev/null 2>/dev/null \
      | openssl x509 -noout -enddate
  done
  ```

  If `notAfter` moved to a new date before the renewal window ended, auto-renewal succeeded. If XServer's 「SSL設定」 (SSL settings) shows no 「更新」 (renew) button, renewal is also done.
- If the expiry has not changed after the renewal window, or a failure email arrives, follow "SSL auto-renewal fails" in [[Troubleshooting]].
- "ACME challenge path" in the [[Verification Checklist|Verification-Checklist]] only shows that a path exists for the certificate authority. Judge whether a renewal actually succeeded from the expiry check above.

### Reissuing the SSL certificate with DNS validation

Do this when the origin certificate has expired, or when neither auto-renewal nor the manual 「更新」 (renew) succeeds and expiry approaches. With an expired certificate, HTTPS from Cloudflare to XServer fails, so HTTP-01 auto-renewal cannot succeed either.

1. In XServer's 「SSL設定」 (SSL settings), turn the free SSL for the host off. Before expiry, this stops serving until it is set up again (up to about an hour), so do it when traffic is low.
2. Set it up again with 「他社ネームサーバーでのDNS認証」, as in step 6 of [[Cloudflare Setup|Cloudflare-Setup]]. Replace the validation records with the values XServer shows at that time.
3. Check the origin certificate with item 9 of the same step 6, then confirm `/up` through Cloudflare answers `200` from the origin with 2-4 (an environment behind Access) or 2-5 (a public Production) of the [[Verification Checklist|Verification-Checklist]].

Do not switch the proxy to DNS only or lower the encryption mode.

### Access service token expiry

- When the "Expiring Access Service Token" notification (step 8 of [[Cloudflare Setup|Cloudflare-Setup]]) arrives, extend the token before it expires.
- **Extend**: in **Zero Trust > Access controls > Service credentials > Service Tokens**, refresh the token, or open "Edit", choose "Service Token Duration" again, and save. The Client ID and Client Secret stay the same, so GitHub needs no update.
- **When the Client Secret leaks**: choose "Revoke immediately" in the token's "Rotate secret" to issue a new Client Secret, and update `CLOUDFLARE_ACCESS_CLIENT_SECRET` on GitHub. If a leak report disabled the token, turn it back on with "Enable token" afterwards. Finally, run `delivery` with "Run workflow" to confirm.

### Rotating the proxy secret

Do this per environment, periodically or when a member leaves.

1. Generate a new value with `openssl rand -hex 32`.
2. Update the environment's `CLOUDFLARE_PROXY_SECRET` on GitHub.
3. Set the Value of the environment's Transform Rule (`add-origin-secret-…`) on Cloudflare to the new value and save.
4. Immediately run `delivery` with "Run workflow" under **Actions** (`develop` for Develop, `main` for Production).

Between steps 3 and 4, until delivery replaces `.htaccess`, the live `.htaccess` still expects the old value, so requests through Cloudflare get 403. Do this when traffic is low.

### When a secret leaks (closing the origin)

The old value is accepted until delivery replaces `.htaccess`. After a leak, close the origin first, then rotate. A leaked Develop secret bypasses Access, so treat it the same way.

1. Over SSH, replace the environment's `.htaccess` in its deploy directory with one that refuses every request (the same content as "Close the deploy directory" in "Prepare the server").

   ```bash
   ssh -p 10022 <server-id>@<ssh-host> \
     'cd "<deploy-directory>" && printf "%s\n" "Require all denied" "SetEnvIf Request_URI \".*\" Ngx_Cache_NoCacheMode" > .htaccess'
   ```

2. Follow steps 1–4 of "Rotating the proxy secret" above. Delivery checks through the temporary directory's own `.htaccess`, so it deploys while the origin is closed. Placing the new `.htaccess` also lifts the closure.

A broken `.htaccess` can be handled the same way: close the origin, then redeploy.

### Making a pre-launch Production public

To open a Production that was behind Access, in this order:

1. Delete `CLOUDFLARE_ACCESS_CLIENT_ID` and `CLOUDFLARE_ACCESS_CLIENT_SECRET` from GitHub's `Production` environment.
2. In Zero Trust, delete Production's Access applications (`my-app-production` and `my-app-production-acme-challenge`), along with Production's policies and service token (`my-app-production-delivery`). Keep the origin-protection Transform Rule.
3. Under **Actions**, run `delivery` with "Run workflow" on `main`. Delivery then checks without Access and requests `/up` without a token.
4. Go through the Production items of the [[Verification Checklist|Verification-Checklist]] (`/up` answers 200 anonymously, direct requests to the origin get 403, the ACME challenge path, and so on).

### After changing Cloudflare settings

Run the [[Verification Checklist|Verification-Checklist]] items related to what you changed. After changing Access, Transform Rules, SSL/TLS, the WAF, or caching, running `delivery` with "Run workflow" repeats delivery's checks as well. What to check after taking a template update is in [[Syncing with the Template|Syncing-with-the-Template]].

### Dependencies and vulnerabilities

- **Renovate** opens update pull requests on a schedule and merges minor and patch updates itself once checks pass. Major updates and some others wait for approval on the Dependency Dashboard.
- The **`security` workflow** fixes vulnerable dependencies on `main` and `develop` every day and keeps one issue per branch for what needs a person. On a protected branch the fix waits on `security-fix/<branch>` for you to merge through a pull request.
- Details: [docs/branches-and-ci.md](https://github.com/lefmarna/harnavel/blob/main/docs/branches-and-ci.md).

### Upgrading PHP or Composer

The Docker image, PHP and the Composer PHAR on XServer, and the versions the workflows name must change together. Take the template's update through [[Syncing with the Template|Syncing-with-the-Template]], and place the new PHAR on the server before deploying.
