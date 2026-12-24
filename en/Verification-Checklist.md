[[日本語|動作確認チェックリスト]] | **English**

Use this page to check that Cloudflare, XServer, and your deployments work as expected. It also covers the settings that `delivery` can't verify for you.

| When | What to check |
| --- | --- |
| Before the first deployment | 1-1 to 1-4, 2-1, 2-2, and 6 |
| After the first deployment | Everything, for Develop and for Production |
| After you change a Cloudflare or XServer setting | The items related to that setting, and 6 |
| After you pull in changes to deployment files | The items listed in [Syncing with the Template](https://github.com/lefmarna/harnavel/wiki/Syncing-with-the-Template#when-deployment-files-change) |

If a check fails, follow the link under "If it fails".

## Before you start

The commands on this page need `gh` (signed in with `gh auth login`) and `jq`. Run them in the primary checkout. Elsewhere, your shell may not find `npm` or `cf`.

A derived app has two remotes, so choose once which one `gh` uses.

```bash
gh repo set-default <your-account>/my-app
```

### Set the variables

The commands on this page use the variables you set here. **Run this first even if you check only a few items.** If you open a new terminal, run it again.

- `SITE` is the host to check. For Production, use `example.com`.
- `ORIGIN_IP` is the XServer IP address.
- `KEY`, `XSERVER`, and `DIR` are the values you chose in [3-1 of Deployment and Operations](https://github.com/lefmarna/harnavel/wiki/Deployment-and-Operations#3-1-connect-over-ssh). If you don't have them yet, leave them empty.

```bash
ZONE=example.com
SITE=dev.example.com
ORIGIN_IP=203.0.113.10
KEY=~/.ssh/my-app-xserver-deploy
XSERVER="<server-id>@<server-id>.xsrv.jp"
DIR="<DEPLOY_DIRECTORY for this environment>"
```

### Pass the service token

For an environment behind Access, put the [service token you saved](https://github.com/lefmarna/harnavel/wiki/Cloudflare-Setup#8-2-create-a-service-token-for-deployment) in a file. If you type it into a command, it stays in your shell history. Write the two lines below in the file that opens, and save it.

```bash
headers=$(mktemp)
"${EDITOR:-vi}" "$headers"
auth=(-H "@$headers")
```

```text
CF-Access-Client-Id: <Client ID>
CF-Access-Client-Secret: <Client Secret>
```

- For a Production site that is live, run `auth=()` instead.
- When you finish all the checks, delete the file with `rm -f "$headers"` before you close the terminal.

### Set up read-only access for `cf`

`cf` is Cloudflare's official CLI. This page uses it to read settings. A person signs in once at the start.

```bash
npm install --global cf
cf auth create readonly --scopes zone.read zone-settings.read dns.read config-settings.read \
  managed-headers.read bot-management.read account-settings.read access.read access-org.read \
  access-service-token.read
```

Before you use it, check that the read-only sign-in is active.

```bash
cf auth whoami --profile readonly | jq '{authenticated, overridden: .profile.overridden}'
```

You can use it if `authenticated` is `true` and `overridden` is `false`.

- If `overridden` is `true`, `CLOUDFLARE_API_TOKEN` or `CF_API_TOKEN` takes priority. Remove both from your environment variables and from the repository's `.env`.
- **Add `--profile readonly` to every command.** The sign-in created by a plain `cf auth login` can change settings.
- If you have access to more than one account, find the domain's `account.id` with `cf zones list --profile readonly` and put it in the environment variable `CLOUDFLARE_ACCOUNT_ID`.
- The permissions leave out Transform Rules on purpose. Reading them would show the secret header value.

## 1. DNS and HTTPS

### 1-1. Nameservers

```bash
dig +short NS "$ZONE"
```

- **Expected**: Only the two Cloudflare nameservers appear.
- **If it fails**: [Switch the nameservers](https://github.com/lefmarna/harnavel/wiki/Cloudflare-Setup#5-switch-the-nameservers)

### 1-2. Web records are Proxied

```bash
dig +short A "$SITE"
curl -sS -o /dev/null -D - "https://$SITE/" | grep -iE '^(server|cf-ray):'
```

- **Expected**: The IP addresses differ from `$ORIGIN_IP`, and you see `server: cloudflare` and `cf-ray`. For Production, check `www.example.com` too.
- **If it fails**: [Create DNS records](https://github.com/lefmarna/harnavel/wiki/Cloudflare-Setup#3-create-dns-records-in-cloudflare)

### 1-3. The certificates are valid

This checks both the Cloudflare certificate and the XServer certificate.

```bash
for target in "$SITE" "$ORIGIN_IP"; do
  echo "--- $target"
  openssl s_client -connect "$target:443" -servername "$SITE" </dev/null 2>/dev/null \
    | openssl x509 -noout -text | grep -E 'Issuer:|Not After|DNS:'
done
curl -sS -o /dev/null -w '%{http_code}\n' --resolve "$SITE:443:$ORIGIN_IP" "https://$SITE/"
curl -sS -o /dev/null -w '%{http_code} %{redirect_url}\n' "https://$SITE/"
```

**Expected**:

- Both certificates have a `Not After` date in the future and list `$SITE` under `DNS:`. For Cloudflare, `*.example.com` is fine too.
- The first `curl` returns a number without a certificate error. After you deploy, the number is `403`.
- The second `curl` returns `200` for a live Production site, or `302` for an environment behind Access. For a Production site without Access, `403` is normal before the first deployment.

**If it fails**: [525, 526, and other SSL errors](https://github.com/lefmarna/harnavel/wiki/Troubleshooting#525-526-and-other-ssl-errors)

Don't add `-k` to `curl`. It hides certificate problems.

### 1-4. HTTP redirects to HTTPS

```bash
curl -sS -o /dev/null -w '%{http_code} %{redirect_url}\n' "http://$SITE/"
```

- **Expected**: `301 https://$SITE/`. If you're sent to the Access sign-in page instead, check `always_use_https` in 6.
- **If it fails**: [Set up HTTPS](https://github.com/lefmarna/harnavel/wiki/Cloudflare-Setup#4-set-up-https)

### 1-5. `www` redirects to the main URL (Production, after you deploy)

```bash
curl -sS -o /dev/null -w '%{http_code} %{redirect_url}\n' "${auth[@]}" "https://www.example.com/foo?bar=1"
```

- **Expected**: `301 https://example.com/foo?bar=1`
- **If it fails**: Check the [domain](https://github.com/lefmarna/harnavel/wiki/Deployment-and-Operations#1-replace-the-domain) in `.htaccess`, and check that the Transform Rule expression includes `www.example.com`.

## 2. Access and origin protection

### 2-1. People who aren't signed in are stopped (environments behind Access)

For a Production site before launch, change `dev.example.com` to `example.com www.example.com`.

```bash
for host in dev.example.com; do
  for target in / /up /favicon.ico; do
    curl -sS -o /dev/null -w "$host$target %{http_code} %{redirect_url}\n" "https://$host$target"
  done
done
```

- **Expected**: Every line shows `302` and a URL that starts with `https://<team-name>.cloudflareaccess.com/`.
- **If it fails**: [Unauthenticated requests aren't sent to the Access sign-in page](https://github.com/lefmarna/harnavel/wiki/Troubleshooting#unauthenticated-requests-arent-sent-to-the-access-sign-in-page)

### 2-2. Only allowed people can sign in (environments behind Access)

Open `https://$SITE/` in a private window.

- **Expected**: An allowed email address can sign in and see the app. Any other account is refused.
- Before the first deployment, you may see XServer's default page or an error instead of the app. The check passes if you get through the Access sign-in.
- If you have no other account to test with, confirm that the [policies](https://github.com/lefmarna/harnavel/wiki/Cloudflare-Setup#8-3-create-the-policies) match the table.
- **If it fails**: [You can't sign in through Access](https://github.com/lefmarna/harnavel/wiki/Troubleshooting#you-cant-sign-in-through-access)

### 2-3. `/up` returns 200

```bash
curl -sS -o /dev/null -D - "${auth[@]}" "https://$SITE/up" | grep -iE '^(HTTP/|cf-cache-status:)'
```

- **Expected**: `HTTP/2 200` and `cf-cache-status: DYNAMIC` (or `BYPASS`).
- **If it fails**: For 302, 401, or 403, see [The service token doesn't work](https://github.com/lefmarna/harnavel/wiki/Troubleshooting#the-service-token-doesnt-work). For `HIT`, see [`/up` is cached](https://github.com/lefmarna/harnavel/wiki/Troubleshooting#up-is-cached)

### 2-4. XServer refuses direct access

```bash
for target in / /up /favicon.ico /public/favicon.ico /.well-known/passkey-endpoints; do
  curl -sS -o /dev/null -w "$target %{http_code}\n" --resolve "$SITE:443:$ORIGIN_IP" "https://$SITE$target"
done
```

- **Expected**: Every line shows `403`.
- **If it fails**: [XServer can be reached directly](https://github.com/lefmarna/harnavel/wiki/Troubleshooting#xserver-can-be-reached-directly)

### 2-5. Internal files aren't public

```bash
for target in /.env /.htaccess /composer.json /public/favicon.ico; do
  curl -sS -o /dev/null -w "$target %{http_code} %{redirect_url}\n" "${auth[@]}" "https://$SITE$target"
done
```

**Expected**:

| Path | Response |
| --- | --- |
| `/.env`, `/.htaccess` | `403` |
| `/composer.json` | `404` |
| `/public/favicon.ico` | `308 https://$SITE/favicon.ico` |

## 3. Certificate renewal path

This uses a test file to check the path XServer needs for automatic renewal. Do it for every host listed under `DNS:` for the XServer certificate in 1-3.

**1. Create the file**

```bash
probe="acme-probe-$(openssl rand -hex 8)"
ssh -i "$KEY" -p 10022 "$XSERVER" \
  "mkdir -p '$DIR/.well-known/acme-challenge' && printf '%s' '$probe' > '$DIR/.well-known/acme-challenge/$probe'"
```

**2. Check that anyone can read it without signing in**

```bash
for scheme in http https; do
  echo "--- $scheme"
  curl -sSL -D - -w '\n%{http_code} %{url_effective}\n' "$scheme://$SITE/.well-known/acme-challenge/$probe" \
    | grep -iE "^(cf-cache-status:|$probe|[0-9]{3} )"
done
```

**Expected**: Both `http` and `https` show these three.

- `cf-cache-status: DYNAMIC` (or `BYPASS`)
- A line with only the same text as `$probe`
- `200 https://$SITE/.well-known/acme-challenge/$probe`

**3. Check that other paths are still protected** (environments behind Access)

```bash
for target in /.well-known/acme-challenge /.well-known/security.txt /up; do
  curl -sS -o /dev/null -w "$target %{http_code} %{redirect_url}\n" "https://$SITE$target"
done
```

**Expected**: Every line shows `302` and goes to the Access sign-in page.

**4. Delete only the test file**

```bash
ssh -i "$KEY" -p 10022 "$XSERVER" "rm -f '$DIR/.well-known/acme-challenge/$probe'"
```

Don't delete the directory or any other file. XServer may be using them for renewal.

**If it fails**: [The certificate renewal path doesn't work](https://github.com/lefmarna/harnavel/wiki/Troubleshooting#the-certificate-renewal-path-doesnt-work)

## 4. Caching, IP addresses, and email

### 4-1. Caching is correct

```bash
asset=$(curl -fsS "${auth[@]}" "https://$SITE/" | grep -oE '/build/assets/[^"]+\.js' | head -1)
for target in / /up "$asset" "$asset"; do
  echo "--- $target"
  curl -sS -o /dev/null -D - "${auth[@]}" "https://$SITE$target" | grep -iE '^(HTTP/|cf-cache-status:)'
done
```

**Expected**:

- `/` and `/up` show `DYNAMIC` or `BYPASS`. If either shows `HIT`, [fix the rule](https://github.com/lefmarna/harnavel/wiki/Troubleshooting#up-is-cached).
- `/build/assets/….js` returns `200`. On a live Production site, the second request shows `HIT`.
- In an environment behind Access, `/build/assets/….js` may never show `HIT`. That's normal as long as it returns `200`, and you don't need to add a cache rule.

### 4-2. The visitor's IP address arrives

1. Sign in to the app in your browser. If you have no user, register one. In the same browser, open `https://<host>/cdn-cgi/trace` and note the value of `ip=`.
2. Show the value recorded on the server. `EMAIL` is the email address of the user you signed in as.
   ```bash
   EMAIL=alice@example.com
   ssh -i "$KEY" -p 10022 "$XSERVER" "cd '$DIR' && /usr/bin/php8.5 artisan tinker --execute='echo DB::table(\"sessions\")->join(\"users\", \"users.id\", \"=\", \"sessions.user_id\")->where(\"users.email\", \"$EMAIL\")->orderByDesc(\"sessions.last_activity\")->value(\"sessions.ip_address\"), PHP_EOL;'"
   ```

- **Expected**: The two values match.
- **If it fails**: [The visitor's IP address is wrong](https://github.com/lefmarna/harnavel/wiki/Troubleshooting#the-visitors-ip-address-is-wrong)

### 4-3. Email works

Check this if the app sends its email through XServer.

```bash
dig +short MX example.com
dig +short A mail.example.com
dig +short TXT example.com
dig +short TXT _dmarc.example.com
dig +short TXT <name shown under DKIM設定>
```

**Expected**:

- MX returns `mail.example.com`, and `mail.example.com` returns the XServer IP address.
- The SPF, DKIM, and DMARC values match what XServer shows.
- You can send and receive between an XServer address and an outside address.
- In the message that arrives outside, `Authentication-Results` contains `spf=pass`, `dkim=pass`, and `dmarc=pass`.
- Email from the app arrives, such as a password reset.

## 5. Deployment

For Production, change `develop` to `main`.

```bash
gh run list --workflow delivery.yml --branch develop --limit 1
gh run view <ID from the output> --verbose
```

- **Expected**: These three steps succeeded.
  - "Verify Cloudflare before the release"
  - "Deploy to XServer via Rsync"
  - "Verify release health"
- **If it fails**: [Deployment errors](https://github.com/lefmarna/harnavel/wiki/Troubleshooting#deployment)

## 6. Settings you can't see from outside

If you don't use `cf`, compare the tables in steps 4, 8, 9, and 10 of [Cloudflare Setup](https://github.com/lefmarna/harnavel/wiki/Cloudflare-Setup) with the dashboard.

### Check with `cf`

Finish [the setup](https://github.com/lefmarna/harnavel/wiki/Verification-Checklist#set-up-read-only-access-for-cf) first, then run these commands. They don't change any settings.

```bash
cf dns records list --zone "$ZONE" --name-exact "$SITE" --profile readonly | jq -c '.[] | {type, name, proxied}'
for name in ssl always_use_https pseudo_ipv4; do
  printf '%s: ' "$name"; cf zones settings get "$name" --zone "$ZONE" --profile readonly | jq -c .value
done
cf rulesets entrypoint get http_config_settings --zone "$ZONE" --profile readonly
cf managed-transforms list --zone "$ZONE" --profile readonly \
  | jq '.managed_request_headers[] | select(.id == "remove_visitor_ip_headers").enabled'
cf bot-management get --zone "$ZONE" --profile readonly | jq .fight_mode
cf zero-trust organization get --profile readonly | jq .warp_auth_non_browser_401
cf zero-trust access service-tokens list --profile readonly | jq -c '.[] | {name, expires_at}'
```

| What to check | Expected value |
| --- | --- |
| `proxied` on the A records for web traffic | `true` |
| `ssl` | `"strict"` |
| `always_use_https` | `"on"` |
| `pseudo_ipv4` | Anything but `"overwrite_header"` |
| `http_config_settings` | `"status":404` (no rules). If there are rules, none of them changes `ssl` |
| `remove_visitor_ip_headers` | `false` |
| `fight_mode` | `false` |
| `warp_auth_non_browser_401` | Anything but `true` |
| `expires_at` of the deployment service token | A future date |

For an environment that uses Access, check the applications too.

```bash
cf zero-trust access applications list --profile readonly | jq '.[] | {
  name, uris: [.destinations[]?.uri],
  policies: [.policies[]? | {name, decision}
    + ({include, require, exclude} | map_values([.[]? | keys[]]))],
  service_auth_401_redirect, managed_oauth: .oauth_configuration.enabled}'
```

- For your hosts, `bypass` appears only on the application for `/.well-known/acme-challenge/*`, and its `include` contains only `everyone`.
- The deployment policy has the `decision` `non_identity`.
- Neither `service_auth_401_redirect` nor `managed_oauth` is `true`.
- If the output is empty, the sign-in lacks the `access.read` permission. Run `cf auth create` again.

[docs/infrastructure.md](https://github.com/lefmarna/harnavel/blob/main/docs/infrastructure.md#cloudflare) explains why each setting matters. If a value is wrong, a person fixes it in the dashboard.

### Check on screen

| Where | Expected setting |
| --- | --- |
| Cloudflare **Rules > Overview** | Each environment's Transform Rule is active, and its expression includes `and ssl` |
| Cloudflare **SSL/TLS > Edge Certificates** | Universal SSL is active |
| Cloudflare **Security > Settings** | Cloudflare Free Managed Ruleset is on |
| Cloudflare **Caching > Configuration** | Browser Cache TTL is Respect Existing Headers |
| Zero Trust **Access controls > Applications** | For your hosts, only the certificate renewal application has a Bypass |
| Zero Trust **Integrations > Identity providers** | Restrict to account members is on for `Cloudflare` |
| XServer 「サーバーキャッシュ設定」 (server cache), 「Xアクセラレータ」 (X Accelerator), and 「ブラウザキャッシュ設定」 (browser cache) | All off |
| XServer 「SSL設定」 (SSL) | On for your domain and subdomain |

---

← [[Deployment and Operations|Deployment-and-Operations]] · [[Syncing with the Template|Syncing-with-the-Template]] →
