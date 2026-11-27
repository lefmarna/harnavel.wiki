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

### Failure at "Validate deployment configuration"

This step checks the shape of the GitHub environment secrets.

| Message | Fix |
| --- | --- |
| `HEALTHCHECK_URL must be exactly https://<host>/up, with the host in canonical form.` | Use the form `https://<host>/up`, with a lowercase host and no trailing slash, port, query, or credentials |
| `CLOUDFLARE_PROXY_SECRET must be at least 32 letters, digits, '-' or '_'.` | Store a value generated with `openssl rand -hex 32`, with no surrounding spaces or newlines. Use the same value in the Transform Rule |
| `CLOUDFLARE_ACCESS_CLIENT_ID and CLOUDFLARE_ACCESS_CLIENT_SECRET must both be set.` | Develop requires both. Production needs both while it uses Access, and neither once it does not |

### "Create deployment package" reports `… is missing {CLOUDFLARE_PROXY_SECRET_SHA1}.`

The string that receives the secret's hash is gone from `.htaccess`, `.htaccess.develop`, or `public/index.php`. If an app change or a template merge removed it, restore that part from the template ([[Syncing with the Template|Syncing-with-the-Template]]).

### Failure at "Verify XServer toolchain"

The server lacks `/usr/bin/php8.5` or the Composer PHAR of the version `delivery.yml` names (`~/opt/bin/composer-<version>`).

### The Cloudflare pre-check in GitHub Actions fails

"Verify Cloudflare before the release" stops before replacing the release, so the site is unchanged. Fix what the message points to and deploy again. The [[Verification Checklist|Verification-Checklist]] repeats the same checks by hand.

| Message (start) | Main causes and fixes |
| --- | --- |
| `XSERVER_HOST does not serve <host>'s app from DEPLOY_DIRECTORY …` | Whether `HEALTHCHECK_URL`'s host is the environment's canonical host, `DEPLOY_DIRECTORY` is that host's public directory, `XSERVER_HOST` is that server, and the origin certificate is valid for the host (checklist 1-4; if not, "525, 526, and other SSL errors") |
| `https://<host><path> answered an anonymous request without redirecting to Cloudflare Access.` | "Anonymous requests are not redirected to Access's sign-in" below |
| `Cloudflare sent the secret to the origin over plain HTTP; set the SSL/TLS mode to Full (strict) and rotate the secret.` | The mode is Flexible, or a rule lowers it. Restore Full (strict); the secret traveled in plain text, so rotate it as in "When a secret leaks" in [Deployment and Operations](https://github.com/lefmarna/harnavel/wiki/Deployment-and-Operations) |
| `Cloudflare did not serve the check file at https://<host>/…/gated.jpg (status N) …` | Narrow it down by status. `403`: the Transform Rule (expression misses the host, value differs from GitHub's `CLOUDFLARE_PROXY_SECRET`, or the rule is off) or Access rejecting the token. `302` or `401`: the service token ("The service token is not accepted" below). `525` or `526`: the origin certificate. No response or `5xx`: whether the DNS record is Proxied and points to XServer's IP |
| `Cloudflare may answer https://<host>/up itself …` | Cloudflare answers `/up` before the origin does. Remove what causes it: a policy setup that refuses the token (no Service Auth policy on the application), challenges from Bot Fight Mode or the WAF, a Cache Rule covering `/up`, or a Worker |
| `The origin answered N to a direct request without the secret instead of 403 …` | A `200` means X Accelerator or the server cache is on (turn the server cache off first). Or an app added a top-level `Require` to `.htaccess`, which joins the secret check with OR and lets requests through; add conditions inside `RequireAll` |
| `Cloudflare sent the secret to the origin over plain HTTP; turn on Always Use HTTPS, keep ssl in the Transform Rule, and rotate the secret.` | The Transform Rule's expression lost `and ssl` and Always Use HTTPS is off. Fix both and rotate the secret |
| `Cloudflare does not redirect http://<host> to HTTPS; turn on Always Use HTTPS.` | Turn on Always Use HTTPS in **SSL/TLS > Edge Certificates** |

### Failure at "Verify release health"

`Release health check failed: <URL> returned <status> (<cf-cache-status>).` means `/up` did not answer correctly after the release was replaced. The release is already live.

- `500` or similar with `cf-cache-status` `DYNAMIC`: the app does not boot ("500 after deploying, with nothing in the Laravel log" below).
- `no response`: no response arrived (DNS, TLS, a timeout, and so on). Check with 1-2 and 1-3 of the [[Verification Checklist|Verification-Checklist]].
- No `cf-cache-status`: Cloudflare itself may have answered, such as a Worker or rule acting on `/up`.
- A cache status such as `HIT`: "`/up` is cached" below.
- `302`, `401`, or `403`: on an environment behind Access, "The service token is not accepted" below. For `403`, also check "Requests through Cloudflare get 403" below.

### 500 after deploying, with nothing in the Laravel log

A boot check may have refused to start. Check the server's `.env`:

- `APP_DEBUG` is not `true` (refused in `production` and `develop`)
- `PASSKEYS_USER_HANDLE_SECRET` is set (required in `production`)
- `APP_URL` matches the real host (requests for any other host are rejected)

After fixing `.env`, rebuild the config cache: run `php8.5 artisan config:cache` on the server, or deploy again.

### The site stays on the maintenance page

A deployment failed midway. See "When a deployment fails" in [[Deployment and Operations|Deployment-and-Operations]].

## Cloudflare and Access

Every fix here keeps web records Proxied and Full (strict) in place. Do not switch the proxy to DNS only or lower the encryption mode to narrow down a cause.

### Requests through Cloudflare get 403

- **Cloudflare blocks it**: in the "Events" tab of **Security > Analytics**, check whether the WAF or Bot Fight Mode stopped the request ("The WAF blocks legitimate traffic" below).
- **The origin rejects the secret**: check that the Transform Rule's expression includes the host, the rule is on, its value equals GitHub's `CLOUDFLARE_PROXY_SECRET`, and that value has been deployed (after changing the secret without deploying, the live `.htaccess` still expects the old one). If you cannot tell whether they match, set both to a new value as in "Rotating the proxy secret" in [[Deployment and Operations|Deployment-and-Operations]].
- **The host is not allowed**: check that the host names in `.htaccess` and `.htaccess.develop` were replaced with your domain.
- **XServer features**: check that XServer's 「WAF設定」 (WAF) or 「アクセス制限」 (access restriction) is not blocking the request.
- A 403 for dotfiles such as `.env` is expected.

### Access sign-in fails

- The person is a **member** of the Cloudflare account (their invitation is not stuck at "Pending" on **Members**).
- Their address is in the **Emails of Include** in the Allow policy, and they are not signed in to Cloudflare with a different address.
- The policy has the form "Include: Emails" with "Require: Cloudflare Account Member". Addresses listed in Require let nobody through.
- The application's identity providers include Cloudflare, and the person falls under the identity provider's "Restrict to account members" (is an account member).
- Look up the reason for the refusal in Zero Trust's Access authentication logs.

### The Access sign-in keeps looping

- Clear the cookies for the host and for `<team-name>.cloudflareaccess.com`, then try again.
- No application other than the ACME one overlaps the same host (**Zero Trust > Access controls > Applications**). For a pre-launch Production, put `example.com` and `www.example.com` in the same application.
- The encryption mode is Full (strict). Under Flexible, the origin's HTTPS redirect keeps repeating.

### Anonymous requests are not redirected to Access's sign-in

When anonymous requests for `/`, `/up`, or a static file get something other than a redirect to `https://<team-name>.cloudflareaccess.com/`:

- The Access application covers the whole host (empty Path), and for a pre-launch Production also `www.example.com`.
- No application other than the ACME one, no Bypass policy, and no public exception covers paths under the host. In particular, `/up` is not bypassed.
- For a 401: "401 Response for Service Auth policies" and "Managed OAuth" under **Advanced settings** on the application, and "Return 401 response for non-browser traffic" in **Access settings**, are off.
- If delivery reports this for a public Production without Access, `CLOUDFLARE_ACCESS_CLIENT_ID` and `CLOUDFLARE_ACCESS_CLIENT_SECRET` are still in the `Production` environment. Delete them.

### The service token is not accepted

When `/up` with the token in [[Verification Checklist|Verification-Checklist]] 2-4 does not answer 200:

- The token has not expired or been disabled (**Zero Trust > Access controls > Service credentials > Service Tokens**). The fixes are in "Access service token expiry" in [[Deployment and Operations|Deployment-and-Operations]].
- GitHub's `CLOUDFLARE_ACCESS_CLIENT_ID` and `CLOUDFLARE_ACCESS_CLIENT_SECRET` match the environment's token.
- The application has a Service Auth policy whose Include names this token.

### Direct requests reach the origin

When [[Verification Checklist|Verification-Checklist]] 2-6 prints something other than `403`:

- The new `.htaccess` is not deployed yet (origin protection takes effect on deployment). Finish a deployment.
- XServer's 「サーバーキャッシュ設定」 (server cache) or 「Xアクセラレータ」 (X Accelerator) is on, and its cache answers before `.htaccess`. Turn the server cache off first, then deploy again.
- An app added a top-level `Require` to `.htaccess`, which joins the check with OR. Add conditions inside `RequireAll`.
- Paths under `/.well-known/acme-challenge/` are readable directly by design.

### Visitor IP addresses are not restored

When logs or sessions show Cloudflare's edge addresses:

- Pseudo IPv4 under **Network** is not set to "Overwrite Headers".
- "Remove visitor IP headers" in the "Managed Transforms" tab of **Rules > Settings** is off.
- The app has not added settings that trust `X-Forwarded-For` or middleware that rewrites the IP address. Harnavel's `public/index.php` uses `CF-Connecting-IP` only from requests whose secret matches.
- Edge addresses in XServer's access log are expected.

### `/up` is cached

A `cf-cache-status` of `HIT`, `MISS`, `EXPIRED`, or similar on `/up` means a Cache Rule or similar made `/up` (or every URL) cacheable. Take `/up` out of that rule, then in **Caching > Configuration** choose "Custom Purge" under "Purge Cache" and purge the `/up` URL. Delivery's health check treats an `/up` answered from cache as a failure.

### Static files do not update

- Vite's files (`/build/assets/`) get new names with every build, so stale copies do not linger.
- Static files without a hash (`favicon.ico`, the Open Graph image, `robots.txt`, and so on) are cached for Cloudflare's default period (2 hours for successful responses). To refresh one sooner, choose "Custom Purge" under "Purge Cache" in **Caching > Configuration** and purge its URL.
- XServer's 「ブラウザキャッシュ設定」 (browser cache), when on, adds cache lifetimes of up to 7 days. Turn it off.
- While investigating, "Development Mode" in **Caching > Configuration** suspends caching (it turns itself off after 3 hours).

### The WAF blocks legitimate traffic

- In the "Events" tab of **Security > Analytics**, find the rule and the request (Free shows sampled logs).
- For a false positive in Cloudflare's WAF, exempt only that condition (a path, for example) with a WAF custom rule. Do not turn off the WAF as a whole.
- A request blocked by XServer's 「WAF設定」 shows XServer's error page and never appears in Cloudflare's logs. Review the matching item of XServer's WAF.
- If delivery's checks are blocked, confirm Bot Fight Mode is off.

## SSL

These fixes also keep Proxied records and Full (strict) in place.

### 525, 526, and other SSL errors

When Cloudflare cannot validate XServer's certificate, it returns `526` (invalid certificate) or `525` (TLS handshake failed).

- Check the origin certificate's expiry and hosts with [[Verification Checklist|Verification-Checklist]] 1-4.
- **Expired**: follow "Reissuing the SSL certificate with DNS validation" in [[Deployment and Operations|Deployment-and-Operations]].
- **Not issued yet, or the host is missing**: turn the domain or subdomain ON in XServer's 「SSL設定」 (step 6 of [[Cloudflare Setup|Cloudflare-Setup]]). This also happens when the domain or subdomain was never added to XServer.
- A deeper host such as `a.dev.example.com` is outside Universal SSL. Use a first-level host.

### SSL cannot be issued with DNS validation

When XServer shows 「トークンのDNSレコードが見つかりませんでした。」 (the token's DNS record was not found) or similar:

- **All** the records XServer showed are added.
- The name does not carry `example.com` twice, and the type and value match what was shown (no surrounding spaces or extra quotes).
- Proxy status is DNS only (a CNAME was not made Proxied).
- The zone is Active and the nameserver switch is complete (checklist 1-1).
- The `dig` commands from step 6 of [[Cloudflare Setup|Cloudflare-Setup]] return the value from both Cloudflare's nameserver and a public resolver. Wait until they do, then select 「ONにする」 again. A retry may show new values; replace the records with them.
- With DNSSEC, the registrar's DS record matches Cloudflare's. A mismatch makes the name unresolvable.
- With CAA records, they allow the issuer of XServer's certificates.

### The ACME challenge path does not work

When [[Verification Checklist|Verification-Checklist]] 3-2 prints NG, narrow it down by the status and URL in the output.

- **Redirected to Access's sign-in (`cloudflareaccess.com`)**: the ACME application is missing, its Path differs from `.well-known/acme-challenge/*`, it covers another host, or its policy is not `acme-challenge-bypass` (Bypass, Include: Everyone).
- **`403`**: the probe file is inside `public/` (it belongs under `.well-known/acme-challenge/` directly in the deploy directory); the deployed `.htaccess` is not the latest template's, which exempts the ACME path; or a Cloudflare WAF custom rule, XServer's 「WAF設定」, or 「アクセス制限」 blocks it.
- **`404`**: the file is gone. Check that the app's `delivery.yml` still has the rsync option `--exclude='/.well-known/acme-challenge/'`.
- **Redirected to another host or URL**: check that the template `.htaccess` order is intact and that XServer's 「サイト転送設定」 (site redirect) is not in use.
- **`526`**: the origin certificate has already expired. HTTP-01 cannot renew it; issue it again with DNS validation.
- **`cf-cache-status` of `HIT`**: remove the rule that made this path cacheable.

### SSL auto-renewal fails

When XServer emails a renewal failure, or the expiry has not changed after the renewal window:

1. Check the ACME path for every host the certificate covers with section 3 of the [[Verification Checklist|Verification-Checklist]], and fix any NG with "The ACME challenge path does not work" above.
2. Among the causes XServer's FAQ lists, confirm the server panel's 「アクセス制限」 (access restriction) and 「サイト転送設定」 (site redirect) are not in use.
3. After fixing, select the host in XServer's 「SSL設定」 and choose 「更新」 (renew) to renew manually. If no 「更新」 appears, auto-renewal has already finished.
4. If the manual 「更新」 does not help, or the certificate has expired, follow "Reissuing the SSL certificate with DNS validation" in [[Deployment and Operations|Deployment-and-Operations]] without waiting for expiry.

XServer does not guarantee auto-renewal behind Cloudflare's proxy. Fix the cause without changing the proxy or Full (strict).

## Still stuck

- Ask an agent to run the `runtime-investigate` skill for a deployed environment.
- For a suspected template bug, open an [issue](https://github.com/lefmarna/harnavel/issues). Report vulnerabilities privately through "Report a vulnerability" on the repository's Security tab, not in a public issue.
