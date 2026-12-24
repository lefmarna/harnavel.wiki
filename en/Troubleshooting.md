[[日本語|トラブルシューティング]] | **English**

This page lists common errors and how to fix them. Search the page for part of the message you see. The local development scripts print messages in Japanese, so those messages are quoted as they appear.

Before you use a command from the [[Verification Checklist|Verification-Checklist]], set the variables under "Before you start" on that page.

## Development environment

### Port 20000 is in use

Message: 「ポート 20000 が使用中です。主 Worktree の DEV_PORT_BASE を変更してください。」

Another program is using the port.

1. In both `.env` and `.env.example` in the primary checkout, change `DEV_PORT_BASE` to a free multiple of 100, such as `20100`. `.env` already exists by the time this error appears.
2. Run `mise run setup` again. It works out the other ports.

If `mise run setup` has ever succeeded for this app, in any checkout, follow the next section instead.

### The port range or folder of a registered environment can't change

Message: 「登録済み環境の DEV_PORT_BASE・パスは変更できません。停止・削除後に設定してください。」

Setup records the port range and the location of the primary checkout.

- If you didn't mean to change them, set `DEV_PORT_BASE` in `.env` and `.env.example` back to the old value, or move the primary checkout back. That fixes it.
- If you do want to change them, **first put them back as they were**, then rebuild in this order. The primary checkout's database data stays.

1. Run `mise run worktree:remove` in every additional worktree. **This deletes that worktree's databases.**
2. In the primary checkout, run `mise run down` and `mise run infra:stop`.
3. Delete `.git/dev-worktrees.json` in the primary checkout.
4. Make the change you want.
   - Ports: change `DEV_PORT_BASE` in both `.env` and `.env.example` in the primary checkout
   - Location: move the primary checkout's folder. If you have additional worktrees, run `git worktree repair` in the new location
5. In the primary checkout, run `mise trust` and `mise run setup`.
6. If you want to keep using the additional worktrees, run `mise run setup` in each of them.

### All nine worktree slots are in use

Message: 「追加 Worktree のポート枠が9個すべて使用中です。」

Run `mise run worktree:remove` in a worktree you don't use, to free its slot. **This deletes that worktree's databases.**

If you deleted a worktree's folder before doing this, it still holds its slot. Its path is recorded in `.git/dev-worktrees.json` in the primary checkout. From the primary checkout, recreate the worktree in the same place and then remove it.

```bash
git worktree prune
git worktree add --detach <same-path>
cd <same-path>
mise trust
mise run setup:env
mise run worktree:remove
```

Then go back to the primary checkout and delete the folder with `git worktree remove <same-path>`.

### A worktree is still running

Message: 「実行中の Worktree があります。先に各 Worktree で mise run down を実行してください。」

Stop every worktree before you run `mise run infra:stop`. Find them with `git worktree list` and run `mise run down` in each.

### A path must be a real file or folder

Message: 「○○ は Worktree 固有の実ファイル・ディレクトリにしてください。」

The path in the message is a symbolic link. Remove it from Shared Paths in Orca, delete the link, and run `mise run setup`.

### `DB_URL` must be empty

Message: 「.env の DB_URL を空にしてください。」

Clear the value of `DB_URL` in `.env`. If it has a value, it overrides each worktree's database settings.

### The worktree isn't set up, or its `.env` belongs to another worktree

Message: 「この Worktree の開発環境設定が未作成、または別の Worktree の設定です。」

`.env` is missing or was copied from another worktree. Run `mise run setup`. Do the same if `docker compose` stops with 「mise run setup を実行してください」.

### Sign-in breaks when you open another worktree

Browsers don't separate cookies by port. Use a separate browser profile for each worktree.

## Frontend

### The page is blank or has no styles

Run `mise run assets` or start `pnpm dev`. Either there is no build, or Vite stopped and left `public/hot` behind.

### Vite doesn't start and reports `Found another Vite dev process`

Vite is already running in the same worktree. Use that one, or stop it first.

### TypeScript types are out of date after you change a route or ViewModel

- After you change a route: `mise run wayfinder`
- After you change a ViewModel or a shared value: `mise run page-props`

While `pnpm dev` is running, the route functions update on their own.

### `pnpm unused:check` fails

Delete the unused files and dependencies. Add any dependency that's missing from `package.json`.

If you need to keep something, add it to `knip.jsonc`. Files go in `entry` and dependencies go in `ignoreDependencies`.

### A `<script>` you added doesn't run

Add `nonce="{{ Vite::cspNonce() }}"`. In live environments, the CSP blocks scripts without a nonce. They still run locally, so this is easy to miss.

## Commits and tests

### A commit fails on the PHP checks

If you see `service "app" is not running`, the containers are stopped. Start them with `mise run up` and commit again.

### A commit doesn't run any checks

This checkout isn't set up. Run `mise run setup`.

### "Another DB-backed Pest process is already running."

Another Pest run is using the same worktree. Wait for it to finish and run yours again.

### PHPStan reports an error whose identifier starts with `app.`

The code breaks one of Harnavel's own rules.

| Identifier | Fix |
| --- | --- |
| `app.logContext` | Use a fixed English message and pass values in the context array. Don't pass secrets, personal data, objects, or `$e->getMessage()` ([logging rules](https://github.com/lefmarna/harnavel/blob/main/docs/logging-guidelines.md)) |
| `app.pageProps` | Put the values for the page in a class that extends `PageViewModel`, and write the array shape in the `@return` of `toInertiaProperties()`. Don't use `mixed` ([TADR-0005](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0005-backend-module-seams.md)) |
| `app.queuedMail` | Instead of `Mail::queue()` and similar methods, call `send()` inside `defer()` |
| `app.repositoryOwnedModel` | Don't use the model directly. Go through `<Model>RepositoryContract` (TADR-0005) |

Check the fix with `mise run analyse`. If you fixed `app.pageProps`, regenerate the types too with `mise run page-props`.

### A class has no mutations

Message: 「変異が1件も作られず、mutates() の宣言が何も守っていないクラスがあります。」

The test that declares `mutates()` doesn't run any code in that class. Fix each class listed in one of these ways.

- Make the test run the code in that class.
- If the class is an enum or has no code that can be mutated, remove it from `mutates()`. Don't remove it for any other reason.

Check the fix with `mise run mutate:changed`.

### E2E tests fail intermittently

- Check whether another Playwright run is using the same worktree.
- If the message says a browser is missing, run `pnpm playwright:install`.

### An Inertia page never appeared in the E2E tests

Message: 「E2E で一度も表示されなかった Inertia 画面があります」

| Situation | Fix |
| --- | --- |
| You added a page | Add an E2E test that opens it to `e2e/tests` |
| It's a helper component, not a page | Start the file or folder name with `_` |
| The page can't be shown in E2E tests | Add it to `EXCLUDED_PAGES` in `e2e/page-coverage.ts` with the reason |

To confirm the fix, run all the tests with `pnpm test:e2e`. Partial runs skip this check.

### E2E tests fail with `securitypolicyviolation` or `pageerror`

The page broke the CSP or threw a JavaScript exception. Check that any `<script>` you added has a nonce and that the page doesn't load outside files.

### The agent stopped while checks were still failing

Message: 「検証に失敗したまま停止しました。」

The stop hook reports a failure three times and then lets the agent stop. Read the failures and ask the agent to fix them. If the `app` container was stopped, start it with `mise run up` first.

## Deployment

In `delivery` under **Actions**, find the name of the failed step and its message. If you fixed a file, commit and push it. If you fixed only a secret or a server setting, run it again from **Actions > delivery > Run workflow**.

[The failed step](https://github.com/lefmarna/harnavel/wiki/Deployment-and-Operations#if-a-deployment-fails) tells you whether the site is down.

### "Audit against the deployed release" fails

There are more vulnerable dependencies than in the last deployment. In an environment that has never deployed successfully, a single one makes this step fail.

1. Find the packages in the log.
2. Update PHP packages with `mise run composer:update <package>` and JavaScript packages with `pnpm update <package>`. If no fixed version exists yet, stop using the package or wait for one.
3. Commit the change and deploy again.

### "Validate deployment configuration" fails

Fix the environment secrets in GitHub.

| Message | Fix |
| --- | --- |
| `HEALTHCHECK_URL must be exactly https://<host>/up` | Use the form `https://dev.example.com/up`, without a trailing `/`, a port, or capital letters |
| `CLOUDFLARE_PROXY_SECRET must be at least 32 letters` | Use a value from `openssl rand -hex 32` without spaces or line breaks. Put the same value in the Transform Rule |
| `CLOUDFLARE_ACCESS_CLIENT_ID and CLOUDFLARE_ACCESS_CLIENT_SECRET must both be set.` | For Develop, add both. For a Production environment that doesn't use Access, delete both |

### "Check release-critical files" fails

The OGP image is missing. Add `public/opengraph-image.jpg` and commit it.

### "Create deployment package" reports `is missing {CLOUDFLARE_PROXY_SECRET_SHA1}`

The file in the message has lost the placeholder for the secret header. Look at the same file in the template and put `{CLOUDFLARE_PROXY_SECRET_SHA1}` back. If Develop reports `.deploy/.htaccess`, the file to fix is `.htaccess.develop`.

### "Verify XServer toolchain" fails

This is the first step that connects to the server over SSH. Use the log to find the cause.

- **There is an SSH error**: Check the `XSERVER_*` values in GitHub and the [SSH settings](https://github.com/lefmarna/harnavel/wiki/Deployment-and-Operations#3-1-connect-over-ssh). It also fails if the overseas access restriction is still ON.
- **There is no SSH error**: The server lacks PHP 8.5 or the required version of Composer. Repeat [Install Composer](https://github.com/lefmarna/harnavel/wiki/Deployment-and-Operations#3-3-install-composer).

### "Verify Cloudflare before the release" fails

Find the row whose text appears in your message.

| Message | Fix |
| --- | --- |
| `XSERVER_HOST does not serve` | Go through the list below |
| `answered an anonymous request without redirecting to Cloudflare Access` | [Unauthenticated requests aren't sent to the Access sign-in page](https://github.com/lefmarna/harnavel/wiki/Troubleshooting#unauthenticated-requests-arent-sent-to-the-access-sign-in-page) |
| `Cloudflare did not serve the check file` | Use the `status` in the message (table below) |
| `Cloudflare may answer https://<host>/up itself` | Check the Service Auth policy, Bot Fight Mode, and any cache rule or Worker that applies to `/up` |
| `The origin answered N to a direct request without the secret instead of 403` | [XServer can be reached directly](https://github.com/lefmarna/harnavel/wiki/Troubleshooting#xserver-can-be-reached-directly) |
| `Cloudflare does not redirect http://<host> to HTTPS` | Turn on Always Use HTTPS |
| `Cloudflare sent the secret to the origin over plain HTTP` | **The secret is being sent in plain text.** Follow the steps below |

For `XSERVER_HOST does not serve`, check the following.

- Do the host in `HEALTHCHECK_URL`, `DEPLOY_DIRECTORY`, and `XSERVER_HOST` belong to the same environment?
- Does `.htaccess` (`.htaccess.develop` for Develop) contain your own domain? If not, you get `status 403`.
- Is the XServer certificate valid ([checklist 1-3](https://github.com/lefmarna/harnavel/wiki/Verification-Checklist#1-3-the-certificates-are-valid))?

For `Cloudflare did not serve the check file`, the `status` points to the cause.

| status | What to check |
| --- | --- |
| 302, 401 | [The service token](https://github.com/lefmarna/harnavel/wiki/Troubleshooting#the-service-token-doesnt-work). For a live Production site, [remove the leftover Access settings](https://github.com/lefmarna/harnavel/wiki/Deployment-and-Operations#launch-a-production-site-that-was-hidden) |
| 403 | [The Transform Rule's expression and value, and `CLOUDFLARE_PROXY_SECRET`](https://github.com/lefmarna/harnavel/wiki/Troubleshooting#you-get-403-even-through-cloudflare) |
| 525, 526 | [The XServer certificate](https://github.com/lefmarna/harnavel/wiki/Troubleshooting#525-526-and-other-ssl-errors) |
| Anything else | Whether the DNS record is Proxied and points to the XServer IP address |

If you see `Cloudflare sent the secret to the origin over plain HTTP`, fix it in this order.

1. [Close the deployment target](https://github.com/lefmarna/harnavel/wiki/Deployment-and-Operations#3-5-close-the-deployment-target). The encryption mode applies to the whole domain, so close **both** Develop and Production if they share it. Each is down until its next deployment finishes.
2. Fix these settings.
   - Set the encryption mode to Full (strict). If a rule under **Rules** changes the encryption mode, delete it
   - Turn on Always Use HTTPS
   - Add `and ssl` to the Transform Rule expression if it's missing
3. [Change the secret header value](https://github.com/lefmarna/harnavel/wiki/Deployment-and-Operations#change-the-secret-header-value) in both environments.

### "Post-deploy commands failed"

A command failed on the server. The site is stuck on the maintenance page. On a first deployment, it may show an error page instead.

1. In the "Run post-deploy commands" log in GitHub Actions, find the command that failed.
2. If the error says it can't connect to the database, fix `DB_*` in [`.env` on the server](https://github.com/lefmarna/harnavel/wiki/Deployment-and-Operations#3-6-upload-env) or the [database user's access](https://github.com/lefmarna/harnavel/wiki/Deployment-and-Operations#3-4-create-the-database-and-email-account). On a first deployment, check this first.
3. If `migrate` failed for another reason, [check and fix the database](https://github.com/lefmarna/harnavel/wiki/Deployment-and-Operations#if-a-deployment-fails).
4. For any other failure, compare the message in the log with the list under "The site returns 500 after a deployment" below.
5. Fix the cause and deploy again.
6. On a first deployment, if it keeps failing at "Enable maintenance mode" after your fix, check whether `vendor/autoload.php` is still in the deployment directory on the server. Only if it is, delete the file and run it again. While the file is there, the step tries to run the broken code from last time before your fix arrives. The file is deleted automatically when the deployment fails because the app can't start, but it may stay if the SSH connection drops partway.

### "Verify release health" fails

The new files are in place, but `/up` isn't responding properly. In the message that starts with `Release health check failed`, look at what follows `returned`.

| Value | What to check |
| --- | --- |
| `400` | Whether `APP_URL` in `.env` matches the real host. If not, [change it](https://github.com/lefmarna/harnavel/wiki/Deployment-and-Operations#change-a-value-in-env) |
| `500` | "The site returns 500 after a deployment" below |
| `no response` | [Checklist 1-2 and 1-3](https://github.com/lefmarna/harnavel/wiki/Verification-Checklist#1-2-web-records-are-proxied) |
| `302`, `401`, `403` | [The service token](https://github.com/lefmarna/harnavel/wiki/Troubleshooting#the-service-token-doesnt-work) and [403 errors](https://github.com/lefmarna/harnavel/wiki/Troubleshooting#you-get-403-even-through-cloudflare) |
| `HIT` | [`/up` is cached](https://github.com/lefmarna/harnavel/wiki/Troubleshooting#up-is-cached) |
| `no cf-cache-status` | Any Worker or rule that applies to `/up` |

### The site returns 500 after a deployment

Find the exception message in `storage/logs/laravel-<date>.log` on the server.

- `APP_DEBUG must be disabled in production and develop.`: Set `APP_DEBUG` in `.env` to `false`.
- `PASSKEYS_USER_HANDLE_SECRET must be set in production.`: Give `PASSKEYS_USER_HANDLE_SECRET` in `.env` a value.
- No message: Check that 「PHP Ver.切替」 (PHP version) in XServer is set to PHP 8.5.

If `.env` is wrong, [change it](https://github.com/lefmarna/harnavel/wiki/Deployment-and-Operations#change-a-value-in-env). You don't need to deploy again. However, if a deployment is still stuck at "Post-deploy commands failed", [upload `.env` again](https://github.com/lefmarna/harnavel/wiki/Deployment-and-Operations#3-6-upload-env) and then redeploy. The remaining commands haven't run, so fixing `.env` alone doesn't bring the site online.

If you still can't tell, look for the cause in the server panel's 「[エラーログ](https://www.xserver.ne.jp/manual/man_server_logerror.php)」 (error log).

Use [checklist 2-3](https://github.com/lefmarna/harnavel/wiki/Verification-Checklist#2-3-up-returns-200) to confirm that it's fixed.

### The site stays on the maintenance page

A deployment stopped partway. Follow [If a deployment fails](https://github.com/lefmarna/harnavel/wiki/Deployment-and-Operations#if-a-deployment-fails).

## Cloudflare and Access

**Even while you investigate, keep the DNS records Proxied and the encryption mode on Full (strict).** Relaxing them can leak the secret header.

### You get 403 even through Cloudflare

Check these from top to bottom. If you just changed the secret header value, start at 6. A 403 for dotfiles such as `.env` is normal.

1. Are the web DNS records Proxied? With DNS only, the secret header isn't added.
2. Is the deployment target still [closed](https://github.com/lefmarna/harnavel/wiki/Deployment-and-Operations#3-5-close-the-deployment-target)? Once closed, it returns 403 until `delivery` succeeds.
3. Does Events under **Security > Analytics** show a blocked request? If so, go to [The WAF blocks legitimate requests](https://github.com/lefmarna/harnavel/wiki/Troubleshooting#the-waf-blocks-legitimate-requests).
4. Do `.htaccess` and `.htaccess.develop` contain your own domain?
5. Is the Transform Rule active, and does its expression include the host?
6. Do the Transform Rule and `CLOUDFLARE_PROXY_SECRET` in GitHub have the same value? Has `delivery` succeeded since you changed it?
7. Is 「WAF設定」 (WAF) or 「アクセス制限」 (access restrictions) in XServer blocking the request?

If you can't tell whether the values in 6 match, [set both to a new value](https://github.com/lefmarna/harnavel/wiki/Deployment-and-Operations#change-the-secret-header-value).

### You can't sign in through Access

- Is the person active under **Members** in Cloudflare, not Pending?
- Does Include in the Allow policy contain their email address?
- Is `Cloudflare Account Member` the only entry under Require?
- Are they signing in with the Cloudflare account for that email address?

The Access logs in Zero Trust show why a sign-in was refused.

### The Access sign-in repeats

- Delete the cookies for your host and for `<team-name>.cloudflareaccess.com`, and try again.
- Check that no other application covers the same host, apart from the one for certificate renewal.
- Check that the encryption mode is Full (strict).

### Unauthenticated requests aren't sent to the Access sign-in page

- Are the web DNS records Proxied? With DNS only, Access doesn't apply.
- Does the Access application include the host, with Path empty? A Production site before launch needs `www.example.com` too.
- Is there a Bypass anywhere other than certificate renewal? `/up` must not have one either.
- If you get 401, are all three of these off?
  - **401 Response for Service Auth policies** in the application
  - **Managed OAuth** in the application
  - **Return 401 response for non-browser traffic** in Access settings
- If `delivery` reports this error for a live Production site, delete the leftover `CLOUDFLARE_ACCESS_CLIENT_ID` and `CLOUDFLARE_ACCESS_CLIENT_SECRET` from the `Production` environment.

### The service token doesn't work

- Has it expired? If so, [replace it with a new one](https://github.com/lefmarna/harnavel/wiki/Deployment-and-Operations#update-a-service-token).
- Do the two secrets in GitHub match the service token for this environment? GitHub doesn't show secret values, so save the values you stored again.
- Does the application have the [Service Auth policy](https://github.com/lefmarna/harnavel/wiki/Cloudflare-Setup#8-3-create-the-policies), and does its Include contain that service token?

### XServer can be reached directly

- Have you deployed yet? The check takes effect after the first deployment.
- Are 「サーバーキャッシュ設定」 (server cache) and 「Xアクセラレータ」 (X Accelerator) off in XServer? Turn off the server cache first, then deploy again.
- Did you add a `Require` at the outermost level of `.htaccess`? Add conditions inside `RequireAll`.

Only paths under `/.well-known/acme-challenge/` can be reached directly, for certificate renewal.

### The visitor's IP address is wrong

- Is Pseudo IPv4 under **Network** set to Overwrite Headers? It shouldn't be.
- Is Remove visitor IP headers under **Rules > Settings** off?
- Did you add a setting to the app that trusts `X-Forwarded-For`? Remove it.

It's normal for XServer's access log to show Cloudflare's IP addresses.

### `/up` is cached

1. Under **Rules**, remove any rule that caches `/up` or every URL.
2. Under **Caching > Configuration > Purge Cache > Custom Purge**, purge the URL of `/up`.

### Static files don't update

Files whose names don't change, such as `favicon.ico` and the OGP image, stay in Cloudflare for about two hours.

- To see a change right away, purge the URL with Custom Purge.
- Check that 「ブラウザキャッシュ設定」 (browser cache) in XServer is off.

This doesn't affect files in `/build/assets/`, because their names change with their contents.

### The WAF blocks legitimate requests

- Find the rule in Events under **Security > Analytics**. Add an exception only for the condition that matched by mistake. Don't turn off the whole WAF.
- Blocks by XServer's 「WAF設定」 (WAF) don't appear in Cloudflare. Check them in XServer.
- If the `delivery` checks are blocked, confirm that Bot Fight Mode is off.

## Certificates

**Keep Proxied and Full (strict) even when you have certificate problems.**

### 525, 526, and other SSL errors

Cloudflare can't verify the XServer certificate. Use [checklist 1-3](https://github.com/lefmarna/harnavel/wiki/Verification-Checklist#1-3-the-certificates-are-valid) to see when the XServer certificate expires and which hosts it covers.

| Situation | Fix |
| --- | --- |
| It has expired | [Reissue the certificate](https://github.com/lefmarna/harnavel/wiki/Deployment-and-Operations#reissue-a-certificate) |
| It hasn't been issued, or a host is missing | [Issue the XServer certificate](https://github.com/lefmarna/harnavel/wiki/Cloudflare-Setup#6-issue-the-xserver-certificate) |
| The host is a deeper subdomain such as `a.dev.example.com` | Change to a single-level subdomain such as `dev.example.com` |
| The certificate is fine | Check that Cloudflare's A record matches the IP address under 「DNSレコード設定」 (DNS records) in XServer |

### DNS validation doesn't issue a certificate

This is for messages such as 「トークンのDNSレコードが見つかりませんでした。」 (the DNS record for the token was not found) in XServer. Check the following, then click 「ONにする」 (turn on) again.

- Did you add **all** the validation records shown?
- Does a name contain `example.com` twice? Do the type and value match what XServer shows?
- Is Proxy status set to DNS only?
- Has the nameserver switch finished ([checklist 1-1](https://github.com/lefmarna/harnavel/wiki/Verification-Checklist#1-1-nameservers))?
- Does `dig +short <type> <name> @1.1.1.1` return the value?
- If you use DNSSEC, does the DS record at your registrar match Cloudflare's value?
- If you have CAA records, do they allow the issuer of the XServer certificate?

XServer may show new values when you try again. If so, update the records to match.

### The certificate renewal path doesn't work

Use the result of [checklist 3](https://github.com/lefmarna/harnavel/wiki/Verification-Checklist#3-certificate-renewal-path).

| Result | Fix |
| --- | --- |
| You're sent to the Access sign-in page | Check the host, path, and policy of the [renewal application](https://github.com/lefmarna/harnavel/wiki/Cloudflare-Setup#9-add-an-exception-for-certificate-renewal) |
| `403` | Check that `.htaccess` has your own domain and that the deployment target isn't still [closed](https://github.com/lefmarna/harnavel/wiki/Deployment-and-Operations#3-5-close-the-deployment-target). Also check Cloudflare's WAF and 「WAF設定」 (WAF) and 「アクセス制限」 (access restrictions) in XServer |
| `404` | Check that you put the file directly under the deployment directory, not in `public/`. If a deployment deleted it, check that `delivery.yml` contains `--exclude='/.well-known/acme-challenge/'` |
| You're sent to another URL | Check 「サイト転送設定」 (site redirects) in XServer and the order of the rules in `.htaccess` |
| `526` | The certificate has expired. [Reissue it](https://github.com/lefmarna/harnavel/wiki/Deployment-and-Operations#reissue-a-certificate) |
| `cf-cache-status` is `HIT` | Remove the rule that caches this path |
| `200`, but the text is different | Another page is responding. Check where you put the file, and check `DIR` |

### A certificate doesn't renew automatically

Follow these steps when XServer emails you about a failure, or when a certificate hasn't renewed and fewer than 20 days remain.

1. Use [checklist 3](https://github.com/lefmarna/harnavel/wiki/Verification-Checklist#3-certificate-renewal-path) to check the renewal path, and fix it.
2. Confirm that you don't use 「アクセス制限」 (access restrictions) or 「サイト転送設定」 (site redirects) in XServer.
3. In XServer's 「SSL設定」 (SSL), select the domain and click 「更新」 (renew). It can take about an hour. Confirm the new date with [checklist 1-3](https://github.com/lefmarna/harnavel/wiki/Verification-Checklist#1-3-the-certificates-are-valid).
4. If that doesn't work, [reissue the certificate](https://github.com/lefmarna/harnavel/wiki/Deployment-and-Operations#reissue-a-certificate) without waiting for it to expire.

## If you're still stuck

- For problems in a live environment, you can have an AI agent investigate with the `runtime-investigate` skill ([[Working with AI Agents|Working-with-AI-Agents]]).
- Report bugs in Harnavel as an [issue](https://github.com/lefmarna/harnavel/issues).
- Don't describe vulnerabilities in a public issue. Use "Report a vulnerability" on the [Security tab](https://github.com/lefmarna/harnavel/security).

---

← [[Syncing with the Template|Syncing-with-the-Template]] · [[Harnavel Guide|Harnavel-Guide]]
