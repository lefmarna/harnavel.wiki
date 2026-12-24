[[日本語|デプロイと運用]] | **English**

This page covers the first deployment, how deployment works, and day-to-day operations.

- If this is your first deployment, follow "Prepare the first deployment" from top to bottom.
- For work on a running environment, look under "Day-to-day operations".

## Environments and branches

| Branch | Environment | Use |
| --- | --- | --- |
| `main` | Production | The live site |
| `develop` | Develop | Checking the next release. Only people who sign in through Access can see it |

When you push, the `delivery` workflow deploys to the matching environment. You can also skip `develop` and use only `main`.

## Prepare the first deployment

Complete [[Cloudflare Setup|Cloudflare-Setup]] first. `delivery` checks the Cloudflare settings before it replaces any files.

**Prepare Develop first. After you deploy and verify it, repeat step 3 onward for Production.**

### 1. Replace the domain

Replace `example.com` with your domain in these four files.

| File | Contents |
| --- | --- |
| `.htaccess` | Production host names |
| `.htaccess.develop` | Develop host name |
| `.github/workflows/delivery.yml` | `--exclude='dev.example.com'` |
| `scripts/deploy-rsync-excludes.test.ts` | `dev.example.com/index.html`. This test checks the `--exclude` above |

In `.htaccess`, some lines write the host name as `example\.com`. Leave `{CLOUDFLARE_PROXY_SECRET_SHA1}` alone. It's filled in during deployment.

Then run this. If it prints nothing, you replaced every one.

```bash
grep -nE 'example\\?\.com' .htaccess .htaccess.develop .github/workflows/delivery.yml scripts/deploy-rsync-excludes.test.ts
```

If you change only one of `delivery.yml` and the test, the test fails and blocks both commits and deployments.

`--exclude` keeps a Production deployment from deleting the Develop directory. If `public_html` holds directories for other subdomains, add them to `delivery.yml` the same way. You don't need to add them to the test. **If you don't, the deployment deletes them.**

The sites in those directories also inherit Production's access restrictions. Unless a site's `.htaccess` already has these two lines, add them before you close Production's deployment target (3-5). Without them, the site returns 403 from that moment. Apps built with Harnavel have their own settings and don't need this.

```apache
RewriteEngine On
Require all granted
```

### 2. Add the required files and commit

1. Put the OGP image at `public/opengraph-image.jpg` (1200×630 px). Deployment stops without it.
2. If you use `develop`, add `"baseBranchPatterns": ["develop"]` to `renovate.json`. Dependency updates then reach Develop first.
3. In the table under [What to replace in a derived app](https://github.com/lefmarna/harnavel/wiki/Features-and-Customization#what-to-replace-in-a-derived-app), replace the items without a ✓. Finish this before Production goes public. Otherwise it launches with the template author's name and icons.
4. Commit. If you haven't pushed anything yet, wait until step 5 to push. If you already work with pull requests, merge into `main` as usual.

### 3. Prepare XServer

From here on, the work is per environment.

#### 3-1. Connect over SSH

Do 1 to 3 once per server. For Production, use the same key, change only `DIR`, and run 4 and 5. If you move to a new computer, create a new key with 1 and add its public key under another label. You don't need to change the key saved in GitHub.

1. Create a key for GitHub Actions without a passphrase.
   ```bash
   ssh-keygen -t ed25519 -f ~/.ssh/my-app-xserver-deploy -N ""
   ```
2. In the server panel, open 「SSH設定」 (SSH) and set the following.
   - Turn SSH on
   - Register the public key (the contents of `my-app-xserver-deploy.pub`)
   - Under 「アクセス制限」 (access restrictions), turn off the block on access from outside Japan. It's on by default, and GitHub Actions connects from abroad
3. Confirm that you're connecting to the real server.
   ```bash
   ssh-keyscan -p 10022 "<server-id>.xsrv.jp" > ~/my-app-known-hosts
   ssh-keygen -lf ~/my-app-known-hosts
   ```
   Compare the `SHA256:` values with 「ホスト鍵フィンガープリント」 (host key fingerprints) on the 「SSHソフト設定」 (SSH client settings) tab of 「SSH設定」. The text at the end of each line, such as `(ED25519)`, is the key type. In `~/my-app-known-hosts`, keep only the lines for the key types whose values match, such as `ssh-ed25519`. You use this file again in step 4.
4. Set the values the commands below use. For Production, `DIR` is `/home/<server-id>/example.com/public_html`.
   ```bash
   KEY=~/.ssh/my-app-xserver-deploy
   XSERVER="<server-id>@<server-id>.xsrv.jp"
   DIR="/home/<server-id>/example.com/public_html/dev.example.com"
   ```
5. Test the connection. The first time, SSH asks whether to continue. If the `SHA256:` value is one you confirmed in 3, answer `yes`.
   ```bash
   ssh -i "$KEY" -p 10022 "$XSERVER" "cd '$DIR' && pwd && /usr/bin/php8.5 -v"
   ```

It worked if you see the same path as `$DIR` and a line that starts with `PHP 8.5`.

#### 3-2. Set up PHP

Change these in the server panel. For Develop, select `dev.example.com`. If you can't select it, change them for `example.com`.

- Set 「PHP Ver.切替」 (PHP version) to **PHP 8.5**.
- Under 「php.ini設定」 (php.ini), set `display_errors` to **Off**. This keeps errors that occur before the app starts from appearing on the page.

#### 3-3. Install Composer

`delivery` uses `~/opt/bin/composer-2.11.4` and doesn't install it for you. Log in to XServer with `ssh -i "$KEY" -p 10022 "$XSERVER"` and run the following. One copy on the server works for both environments.

```bash
mkdir -p ~/opt/bin
/usr/bin/php8.5 -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
expected=$(curl -fsSL https://composer.github.io/installer.sig)
actual=$(/usr/bin/php8.5 -r "echo hash_file('sha384', 'composer-setup.php');")
if [ -n "$expected" ] && [ "$expected" = "$actual" ]; then
  /usr/bin/php8.5 composer-setup.php --install-dir="$HOME/opt/bin" --filename=composer-2.11.4 --version=2.11.4
else
  echo "Checksum mismatch" >&2
fi
rm -f composer-setup.php
/usr/bin/php8.5 ~/opt/bin/composer-2.11.4 --version --no-ansi
```

It worked if you see `Composer version 2.11.4`. Run `exit` to return to your own machine.

#### 3-4. Create the database and email account

- Under 「MySQL設定」 (MySQL), create a database (character set `UTF-8`) and a user for each environment, and give the user access to the database. Write down the host name, database name, user name, and password.
- Under 「メールアカウント設定」 (email accounts), create the address the app sends from. Both environments can use the same address. The outgoing mail server is the host name (`sv***.xserver.jp`) shown under 「サーバー情報」 (server information).

#### 3-5. Close the deployment target

Refuse all access **before** you upload `.env`. This keeps `.env` from being exposed until the first deployment. The command uses the values you set in 3-1. If you work in another terminal, set them again.

```bash
ssh -i "$KEY" -p 10022 "$XSERVER" "cd '${DIR:?}' && printf '%s\n' 'Require all denied' 'SetEnvIf Request_URI \".*\" Ngx_Cache_NoCacheMode' > .htaccess"
```

The `Ngx_Cache_NoCacheMode` line keeps XServer's caching off. `delivery` still works while the target is closed, and a completed deployment opens it again.

If you run this on a live site, that environment answers 403 until the next deployment finishes. Closing Production doesn't stop a Develop environment that is already deployed.

#### 3-6. Upload `.env`

`delivery` neither creates nor overwrites `.env`. Create `~/my-app-develop.env` on your machine, **outside the repository**. For Production, change the file name, `APP_ENV`, and `APP_URL` to match.

```dotenv
APP_NAME=my-app
VITE_APP_NAME="My App"
# Use production for Production
APP_ENV=develop
APP_KEY=
PASSKEYS_USER_HANDLE_SECRET=
APP_DEBUG=false
APP_URL=https://dev.example.com

SESSION_SECURE_COOKIE=true

LOG_STACK=daily
LOG_LEVEL=info

DB_HOST=mysql***.xserver.jp
DB_PORT=3306
DB_DATABASE=
DB_USERNAME=
DB_PASSWORD=

MAIL_MAILER=smtp
MAIL_SCHEME=smtps
# The XServer host name. Your own domain doesn't work here
MAIL_HOST=sv***.xserver.jp
MAIL_PORT=465
MAIL_USERNAME=
MAIL_PASSWORD=
MAIL_FROM_ADDRESS=
MAIL_FROM_NAME="${VITE_APP_NAME}"
```

Fill in the blanks as follows. Use different values in each environment for `APP_KEY`, `PASSKEYS_USER_HANDLE_SECRET`, and the database.

- `APP_KEY`: the output of `docker compose exec app php artisan key:generate --show` in your local primary checkout, with the containers running
- `PASSKEYS_USER_HANDLE_SECRET`: the output of `openssl rand -hex 32`. **Don't change it once the site is in use.** If you change it, passkeys registered afterward get a different user ID than before.
- `DB_*` and `MAIL_*`: the values from 3-4. Set `MAIL_USERNAME` and `MAIL_FROM_ADDRESS` to the email address you created.

If you use Google sign-in or Discord alerts, add their variables too ([[Features and Customization|Features-and-Customization]]). Don't put the Cloudflare secret here.

If a value such as a password contains `#`, `$`, or a space, put it in single quotes, as in `DB_PASSWORD='…'`. Otherwise it may be cut off or changed.

Upload the file to XServer and make it readable only by you.

```bash
scp -i "$KEY" -P 10022 ~/my-app-develop.env "$XSERVER:$DIR/.env"
ssh -i "$KEY" -p 10022 "$XSERVER" "chmod 600 '$DIR/.env' && ls -l '$DIR/.env'"
```

It worked if the line starts with `-rw-------`. Move the local file's contents to a password manager, then delete the file. To change a value after you deploy, follow [Change a value in `.env`](https://github.com/lefmarna/harnavel/wiki/Deployment-and-Operations#change-a-value-in-env).

### 4. Set up GitHub

Open the environment under **Settings > Environments** and add these environment secrets.

| Secret | Value |
| --- | --- |
| `XSERVER_USER` | Server ID |
| `XSERVER_HOST` | `<server-id>.xsrv.jp` |
| `XSERVER_PRIVATE_KEY` | The contents of `~/.ssh/my-app-xserver-deploy` |
| `XSERVER_KNOWN_HOSTS` | The contents of `~/my-app-known-hosts` from 3-1 |
| `DEPLOY_DIRECTORY` | The same path as `$DIR` in 3-1 |
| `HEALTHCHECK_URL` | `https://dev.example.com/up`, or `https://example.com/up` for Production. No trailing `/` |
| `CLOUDFLARE_PROXY_SECRET` | Already added in [step 7 of Cloudflare Setup](https://github.com/lefmarna/harnavel/wiki/Cloudflare-Setup#7-set-up-the-secret-header) |
| `CLOUDFLARE_ACCESS_CLIENT_ID` | Already added in step 8-2 of the same page. **Don't add it** for a Production environment that doesn't use Access |
| `CLOUDFLARE_ACCESS_CLIENT_SECRET` | Same as above |

Change the repository settings too. You do this once.

- Under **Settings > Advanced Security**, turn on **Dependency graph** and **Dependabot alerts**. Leave **Dependabot security updates** off. The `security` workflow makes the fixes.
- Install [Mend Renovate](https://github.com/apps/renovate).
- Leave **Automatically delete head branches** off. If it's on, a release deletes `develop`.

### 5. Push

Before you push, go through the "Before the first deployment" items in the [[Verification Checklist|Verification-Checklist]]. In particular, use 2-1 to confirm that Develop stops unauthenticated requests.

#### Develop

If you already pushed `main`, first bring `main` up to date with `git pull` in the primary checkout.

```bash
git checkout -b develop
git push -u origin develop
```

When `delivery` succeeds under **Actions** on GitHub, do "Register the cron job" below and go through the [[Verification Checklist|Verification-Checklist]]. If it fails, fix the problem on `develop` and push again.

#### Production

Before you run this, finish the per-environment steps in [[Cloudflare Setup|Cloudflare-Setup]] and steps 3 and 4 on this page for Production.

If you use only `main`, run `git push -u origin main`. If it's already pushed, choose `main` under **Actions > delivery > Run workflow**.

If you use `develop`, run the following. `git merge` brings what you verified on Develop into `main`.

```bash
git checkout develop
git pull
git checkout main
git merge --ff-only develop
git push -u origin main
```

If `git merge` fails, `main` has commits that `develop` doesn't. Merge through a pull request instead, as in [Release](https://github.com/lefmarna/harnavel/wiki/Deployment-and-Operations#release).

If `main` is already pushed with the same contents, choose `main` under **Actions > delivery > Run workflow**.

If you pushed `develop` first, it's the default branch on GitHub. Change it to `main` under **Settings > General > Default branch**. `security` and Renovate work from the default branch.

Finally, register the cron job for Production too, and go through the [[Verification Checklist|Verification-Checklist]].

### 6. Register the cron job

Do this for each environment that deployed successfully. Cron results aren't recorded, so check first that the command works.

1. Run this. It worked if you see `No scheduled commands are ready to run.`
   ```bash
   ssh -i "$KEY" -p 10022 "$XSERVER" "cd '$DIR' && /usr/bin/php8.5 artisan schedule:run"
   ```
2. Add one job under 「Cron設定」 (cron) in the server panel. `<DEPLOY_DIRECTORY>` is the same path as `$DIR`.
   ```cron
   0 * * * * cd "<DEPLOY_DIRECTORY>" && /usr/bin/php8.5 artisan schedule:run >> /dev/null 2>&1
   ```
3. Confirm that the job appears in the list under 「Cron設定」.

## How deployment works

`delivery` replaces the files on the server in place ([TADR-0006](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0006-in-place-deployment.md)).

1. **Audit**: Stops if there are more vulnerabilities than in the last deployment. In an environment that has never deployed successfully, a single one stops it.
2. **Look for a verified build**: If there is none, it runs the checks and the build again.
3. **Verify before deploying**: Checks the format of the secrets, the required files, PHP and Composer on the server, and Cloudflare with the secret header.
4. **Switch to the maintenance page**
5. **Replace the files**: Keeps the following. **It deletes any other files you put there yourself.**
   - `.env` and `.user.ini`
   - `storage/app/private` and `storage/app/public`
   - Logs, sessions, and caches
   - The files used for certificate renewal
   - Subdomain directories listed in `--exclude`
6. **Run commands on the server**: Installs dependencies, builds caches, and runs migrations.
7. **Open the site and check it**: Turns off the maintenance page and confirms that `/up` returns 200.

**If a migration changes or deletes existing data, back up that environment's database, for example with [phpMyAdmin](https://www.xserver.ne.jp/manual/man_db_myadmin.php), right before you push or merge.** If it fails partway, a backup is the only way to get the data back.

`delivery` verifies only the host in `HEALTHCHECK_URL`. Check `www` and the settings you can't see from outside with the [[Verification Checklist|Verification-Checklist]].

### If a deployment fails

The name of the failed step under **Actions** tells you the state of the site.

| Failed step | State of the site | What to do |
| --- | --- | --- |
| `provenance`, `quality`, or any step up to and including "Verify Cloudflare before the release" | Unchanged. On a first deployment, still closed as in 3-5 | Fix the cause and run it again |
| From "Enable maintenance mode" to "Disable maintenance mode" | May be stuck on the maintenance page | **Fix the cause first.** If a migration failed, check the database too |
| "Verify release health" | The new version is live, but `/up` isn't responding properly | Fix the cause. If it's only in `.env`, you don't need to deploy again |

If a migration failed partway, run `/usr/bin/php8.5 artisan migrate:status` in the deployment directory on the server. Migrations that are missing or marked `Pending` haven't finished. Fix them in this order.

1. Back up the current database with a tool such as [phpMyAdmin](https://www.xserver.ne.jp/manual/man_db_myadmin.php).
2. Return the database to its state before the failed migration ran.
   - If that migration only adds tables or columns, remove only what it created before it failed.
   - If it changes or deletes existing data, restore a backup from before the deployment. To restore your own backup, delete all the current tables in phpMyAdmin, then import it. If you don't have one, use XServer's [automatic backups](https://www.xserver.ne.jp/manual/man_db_restore.php) from the past 14 days. Either way, you lose any data added after the backup.
3. Fix the migration and deploy again.

If only "Disable maintenance mode" failed, you can reopen the site by running `/usr/bin/php8.5 artisan up` in the deployment directory on the server. **Don't run it if any other step failed.** The site would go live with files and a database that don't match. Then use [checklist 2-3](https://github.com/lefmarna/harnavel/wiki/Verification-Checklist#2-3-up-returns-200) to check `/up`.

[Troubleshooting](https://github.com/lefmarna/harnavel/wiki/Troubleshooting#deployment) explains how to fix each error. To deploy the same contents again, choose the branch under **Actions > delivery > Run workflow**.

## Release

This is the flow when you use `develop`.

1. Merge your work branch into `develop`. It deploys to Develop automatically.
2. Open a **draft** pull request from `develop` into `main`.
3. When you're ready to release, mark it as ready. Once the checks pass, merge it **with a merge commit**. Squashing or rebasing makes the two branches' histories diverge, and the next release conflicts.

Merging deploys to Production automatically.

The pull request stays a draft until then because mutation testing would otherwise run on every push to `develop`.

## Day-to-day operations

### Investigate errors

- Logs are in `storage/logs/laravel-<date>.log` on the server. Search by `request_id`. They contain exception messages, so check the contents before you share them.
- It's normal for XServer's access log to show Cloudflare's IP addresses. The app records the visitor's address.
- To have an agent investigate, use the `runtime-investigate` skill ([[Working with AI Agents|Working-with-AI-Agents]]).

### Change a value in `.env`

In your local terminal, set the variables from item 4 of 3-1 first. If a deployment is still stuck at "Post-deploy commands failed", redeploy instead of doing step 3.

1. To change the database password, first change the user's password in 「MySQL設定」 (MySQL) in XServer. The site can't reach the database from now until you finish 3, so do this when traffic is low.
2. Recreate the `.env` file from your saved copy and upload it with the commands in [3-6](https://github.com/lefmarna/harnavel/wiki/Deployment-and-Operations#3-6-upload-env).
3. Run this. The old values stay in use until you do. If you get an error, the site is down. Fix the value named in the message and start again from 2.

   ```bash
   ssh -i "$KEY" -p 10022 "$XSERVER" "cd '$DIR' && /usr/bin/php8.5 artisan config:cache"
   ```

4. Open the site and check that you can sign in.

You don't need to deploy again.

### Check when certificates expire

XServer certificates last 90 days. XServer renews them automatically 30, 25, and 20 days before they expire, and emails you if renewal fails. The site goes down when a certificate expires, so **check the dates once a month.**

```bash
ORIGIN_IP=203.0.113.10
for host in example.com www.example.com dev.example.com; do
  printf '%s: ' "$host"
  openssl s_client -connect "$ORIGIN_IP:443" -servername "$host" </dev/null 2>/dev/null \
    | openssl x509 -noout -enddate
done
```

If fewer than 20 days remain, follow [A certificate doesn't renew automatically](https://github.com/lefmarna/harnavel/wiki/Troubleshooting#a-certificate-doesnt-renew-automatically).

### Reissue a certificate

Do this when neither automatic nor manual renewal works. If the certificate has already expired, you can start here without trying a manual renewal. The site can be down for up to about an hour until the new certificate is ready.

1. In XServer's 「SSL設定」 (SSL), turn off the free SSL certificate for the domain.
2. Issue it again with [step 6 of Cloudflare Setup](https://github.com/lefmarna/harnavel/wiki/Cloudflare-Setup#6-issue-the-xserver-certificate). Replace the validation records with the new values.
3. Confirm it with 1-3 in the [[Verification Checklist|Verification-Checklist]]. Then use section 3 of the same page to check the renewal path, and fix it if it fails. Otherwise the certificate expires again in 90 days.

### Update a service token

- **When it's about to expire**: Extend it under **Access controls > Service credentials > Service Tokens** in Zero Trust. You don't need to change the values in GitHub.
- **When it has expired, or you lost its values**: Create a new service token. Put it in the Include of the `my-app-develop-delivery` policy and in the two GitHub secrets.
- **When it leaks**: Generate a new Client Secret on the same screen and invalidate the old one right away. Save the new value as `CLOUDFLARE_ACCESS_CLIENT_SECRET` and run `delivery`.

### Change the secret header value

**If it leaked, first close the deployment target as in [3-5](https://github.com/lefmarna/harnavel/wiki/Deployment-and-Operations#3-5-close-the-deployment-target).** The server accepts the old value until the next deployment finishes.

1. Generate a new value with `openssl rand -hex 32`.
2. Update `CLOUDFLARE_PROXY_SECRET` in the GitHub environment.
3. Update the value in the Cloudflare Transform Rule. **The site answers 403 from now until the deployment in step 4 finishes.**
4. Right away, run **Actions > delivery > Run workflow** on the matching branch.

### Launch a Production site that was hidden

1. Delete `CLOUDFLARE_ACCESS_CLIENT_ID` and `CLOUDFLARE_ACCESS_CLIENT_SECRET` from GitHub's `Production` environment.
2. In Zero Trust, delete the two Production applications, the policies, and the service token. Keep `acme-challenge-bypass`, because Develop uses it too. Keep the Transform Rule as well.
3. Run `delivery` on `main` and go through the [[Verification Checklist|Verification-Checklist]].

### Dependencies and vulnerabilities

- **Routine updates**: Renovate opens pull requests. Small updates merge automatically once the checks pass.
- **Vulnerabilities**: `security` checks every day, applies the fixes it can, and deploys them to Develop and Production. Anything that needs a person is collected in one issue per branch. If an automatic deployment fails, the only notice is an issue titled `delivery failed on <branch>`. Fix the cause instead of closing either issue yourself.
- **PHP and Composer updates**: These arrive as template updates ([[Syncing with the Template|Syncing-with-the-Template]]). If the Composer version in `delivery.yml` changes, install that version as in 3-3 before you deploy.

[docs/branches-and-ci.md](https://github.com/lefmarna/harnavel/blob/main/docs/branches-and-ci.md) has the details.

---

← [[Cloudflare Setup|Cloudflare-Setup]] · [[Verification Checklist|Verification-Checklist]] →
