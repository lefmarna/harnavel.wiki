[[日本語|デプロイと運用]] | **English**

How to deploy a derived app to XServer shared hosting and operate it afterwards. The `delivery` GitHub Actions workflow performs deployments; it does not run in the template repository itself.

## Environments and branches

| Branch | Environment | Intended use |
| --- | --- | --- |
| `main` | Production | The live site (for example `example.com`) |
| `develop` | Develop | Staging for the next release (for example `dev.example.com`, behind Basic authentication, hidden from search engines) |

An app can run on `main` alone. Worktrees then branch from `main`.

## Preparing the first deployment

### 1. Replace the domain

The template uses `example.com` as a placeholder. Replace it with your domain.

| File | Contents |
| --- | --- |
| `.htaccess` | Production: allowed hosts, redirect from `www` to the apex, redirect to HTTPS, routing into `public/` |
| `.htaccess.develop` | Develop (deployed as `.htaccess`): allowed host, location of the Basic authentication password file |
| `.github/workflows/delivery.yml` | The rsync option `--exclude='dev.example.com'`. On XServer a subdomain's directory sits inside the production deploy directory, so the production deployment must not delete it |

The deploy directory (`DEPLOY_DIRECTORY`) is the domain's public directory itself; the root `.htaccess` routes requests into `public/`.

### 2. Add the Open Graph image

Create and commit `public/opengraph-image.jpg` (1200×630 px recommended). Delivery stops without it.

### 3. Prepare the server

Do the following on XServer. Delivery never writes `.env` or `.user.ini`, so put them in place **before the first deployment**.

- Register an **SSH key** (connections use port 10022).
- Create the **database** and its user.
- Place the **Composer** PHAR at `~/opt/bin/composer-2.10.3` (match the version `delivery.yml` names; delivery verifies the file and its version but does not install it).
- Set PHP **`display_errors` to Off** (a per-domain setting).
- For Basic authentication on Develop, put **`.htpasswd`** where `.htaccess.develop` points.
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

Set the values for Google sign-in, Discord notifications, and Google Analytics / AdSense if you use them ([[Features and Customization|Features-and-Customization]]). The reason for each setting is in [docs/infrastructure.md](https://github.com/lefmarna/harnavel/blob/main/docs/infrastructure.md).

### 4. Configure GitHub

Under **Settings → Environments**, create `Production` (and `Develop`) and add these secrets to each.

| Secret | Contents |
| --- | --- |
| `XSERVER_USER` | Server ID |
| `XSERVER_HOST` | SSH host name |
| `XSERVER_PRIVATE_KEY` | SSH private key |
| `XSERVER_KNOWN_HOSTS` | The server's host key (output of `ssh-keyscan -p 10022 <host>`) |
| `DEPLOY_DIRECTORY` | Absolute path of the deploy directory |
| `HEALTHCHECK_URL` | `https://<domain>/up`; delivery stops on any other form |
| `HEALTHCHECK_BASIC_AUTH` | Only for an environment behind Basic authentication: `user:password` |

Also:

- **Enable** the dependency graph and Dependabot alerts, and leave Dependabot security updates **disabled**.
- Install [Mend Renovate](https://github.com/apps/renovate).
- **Do not enable** "Automatically delete head branches"; a release merge would delete `develop`.
- An app with `develop` adds `"baseBranchPatterns": ["develop"]` to `renovate.json`.

### 5. Deploy

Pushing to `develop` or `main` starts `delivery`.

### 6. Register cron

After the first deployment, add this entry to XServer's cron for each environment.

```cron
0 * * * * cd "<deploy-directory>" && /usr/bin/php8.5 artisan schedule:run >> /dev/null 2>&1
```

## What a deployment does

1. **Looks for a verified build.** When the same content (the Git tree) already passed a pull request's checks, delivery reuses that build and skips retesting. Otherwise it runs lint, tests, and E2E itself.
2. **Audits dependencies.** It stops when the release has advisories that the environment's last deployed release did not.
3. **Builds the package.** `.deployignore` leaves out tests, development files, docs, and the like.
4. **Enables maintenance mode.** Visitors see a 503 page; only `/up` keeps answering.
5. **Replaces files with rsync.** `.env`, `.user.ini`, data under `storage`, and `vendor` stay.
6. **Finishes on the server.** `composer install --no-dev`, config / route / view caches, `migrate --force`.
7. **Disables maintenance mode and checks `/up`.**

Releases replace files in place; there are no release directories to switch between ([TADR-0006](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0006-in-place-deployment.md)).

### When a deployment fails

- When a command on the server fails (a migration, for example), the site **stays in maintenance mode**. Delivery neither retries nor lifts it. Read the Actions log, repair any partially applied database change, then push a fix and deploy again.
- To lift it by hand, run `php8.5 artisan up` on the server.
- A failed deployment started by a bot's push (Renovate or a `security` fix) opens an issue automatically.

## Releasing (apps with `develop`)

1. Merging a task branch into `develop` through a pull request deploys Develop.
2. Open a release pull request from `develop` into `main` and **keep it a draft until you release**; a ready one reruns mutation testing on every push to `develop`.
3. Merging it deploys Production. When the merge result has the same content as `develop`, the verified build is reused.

## Day-to-day operation

### Noticing and investigating errors

- With `ERROR_NOTIFIER_DISCORD_WEBHOOK_URL` set, 500 errors and rate-limit rejections reach Discord. A notification carries the request ID, the exception class, and the location, never the message.
- Application logs are `storage/logs/laravel-<date>.log` on the server. `grep` them by request ID.
- Ask an agent to run the `runtime-investigate` skill to inspect, read-only, the live release, `/up`, XServer's access and error logs, and cron. It needs XServer's read-only API key and the `xserver` CLI ([TADR-0010](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0010-runtime-investigation.md)).

### Dependencies and vulnerabilities

- **Renovate** opens update pull requests on a schedule and merges minor and patch updates itself once checks pass. Major updates and some others wait for approval on the Dependency Dashboard.
- The **`security` workflow** fixes vulnerable dependencies on `main` and `develop` every day and keeps one issue per branch for what needs a person. On a protected branch the fix waits on `security-fix/<branch>` for you to merge through a pull request.
- Details: [docs/branches-and-ci.md](https://github.com/lefmarna/harnavel/blob/main/docs/branches-and-ci.md).

### Upgrading PHP or Composer

The Docker image, PHP and the Composer PHAR on XServer, and the versions the workflows name must change together. Take the template's update through [[Syncing with the Template|Syncing-with-the-Template]], and place the new PHAR on the server before deploying.
