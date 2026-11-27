[[日本語|動作確認チェックリスト]] | **English**

A checklist for confirming yourself that the Cloudflare and XServer settings and the deployment work as intended. Use it:

- After the first deployment (Develop, then Production)
- After changing Cloudflare or XServer settings ([[Deployment and Operations|Deployment-and-Operations]])
- After taking a template update ([[Syncing with the Template|Syncing-with-the-Template]])

For a failing item, revisit the place it names, or look for the cause in [[Troubleshooting]].

## Ground rules

- Checks **through Cloudflare** resolve the host name through normal DNS. Checks **straight to the origin** connect to XServer's IP address with `curl --resolve` or `openssl s_client -connect <IP>`. Each item says which one it is.
- HTTPS checks never disable certificate validation (no `curl -k` or similar).
- Never type secrets or service token values on the command line; they stay in shell history and process lists. Pass the service token from a file with `curl -H @file`, as below.

## Preparation

```bash
HOST=dev.example.com        # the host to check; example.com for Production
ORIGIN_IP=203.0.113.10      # XServer's IP address (A record in 「DNSレコード設定」)
XSERVER="<server-id>@<ssh-host>"
DIR="<the environment's DEPLOY_DIRECTORY>"
```

For an environment behind Access (Develop, pre-launch Production), put **that environment's** service token in a header file and set `auth`. For a public Production, leave `auth` empty.

```bash
headers=$(mktemp)           # creates a file only you can read
"${EDITOR:-vi}" "$headers"  # write the two lines below and save
auth=(-H "@$headers")       # auth=() for a public Production
```

```text
CF-Access-Client-Id: <Client ID>
CF-Access-Client-Secret: <Client Secret>
```

Commands containing `"${auth[@]}"` pass Access with the token on an environment behind Access and check the response behind it. Commands that check anonymous redirects (2-1, 3-2, 3-3, and so on) never use it. Delete the file with `rm -f "$headers"` when you are done.

## 1. DNS and SSL

### 1-1. The nameservers are Cloudflare's

```bash
dig +short NS example.com
```

Expected: only the two Cloudflare nameservers shown on the zone's **Overview**.
If it fails: step 5 of [[Cloudflare Setup|Cloudflare-Setup]].

### 1-2. Web records are Proxied (through Cloudflare)

```bash
dig +short A "$HOST"
curl -sS -o /dev/null -D - "https://$HOST/" | grep -iE '^(server|cf-ray):'
```

Expected: `$HOST`'s A record returns Cloudflare's IP addresses, not `$ORIGIN_IP`, and the response carries `server: cloudflare` and `cf-ray`. Check every web host you built (whichever of `example.com`, `www.example.com`, and `dev.example.com` have DNS records). The mail host is checked in 4-4.
If it fails: Proxy status in **DNS Records** (step 3 of [[Cloudflare Setup|Cloudflare-Setup]]).

### 1-3. HTTPS works through Cloudflare

```bash
curl -sS -o /dev/null -w '%{http_code} %{redirect_url}\n' "https://$HOST/"
```

Expected: `200` for a public Production. Develop (and a pre-launch Production) answers `302` with a location starting with `https://<team-name>.cloudflareaccess.com/`. This `302` only covers Cloudflare and Access; check that requests reach the origin with 2-4.
If it fails: for `525` or `526`, "525, 526, and other SSL errors" in [[Troubleshooting]].

### 1-4. Both the edge and origin certificates are valid

```bash
# Cloudflare's edge certificate (through Cloudflare)
openssl s_client -connect "$HOST:443" -servername "$HOST" </dev/null 2>/dev/null \
  | openssl x509 -noout -text | grep -E 'Issuer:|Not After|DNS:'

# XServer's origin certificate (straight to the origin)
openssl s_client -connect "$ORIGIN_IP:443" -servername "$HOST" </dev/null 2>/dev/null \
  | openssl x509 -noout -text | grep -E 'Issuer:|Not After|DNS:'
curl -sS -o /dev/null -w '%{http_code}\n' --resolve "$HOST:443:$ORIGIN_IP" "https://$HOST/"
```

Expected: two different certificates, with different issuers or expiry dates. Both cover `$HOST` in their `DNS:` names (the edge one may cover it through `*.example.com`), with `Not After` in the future. The last `curl` prints a status without a certificate error (`403` after deployment). Every host in the origin certificate's `DNS:` names is a target of the ACME checks in section 3.
If it fails: "525, 526, and other SSL errors" in [[Troubleshooting]].

### 1-5. Full (strict) is set (dashboard)

Confirm **Full (strict)** under "Custom SSL/TLS" in **SSL/TLS > Overview**, and that **Rules > Overview** has no rule changing the encryption mode for the Develop or Production hosts. Delivery detects Flexible but cannot tell Full from Full (strict).

### 1-6. HTTP redirects to HTTPS (through Cloudflare)

```bash
curl -sS -o /dev/null -w '%{http_code} %{redirect_url}\n' "http://$HOST/"
```

Expected: `301 https://$HOST/`. A host behind Access may redirect to Access's sign-in instead; in that case, confirm Always Use HTTPS is on in **SSL/TLS > Edge Certificates**.
If it fails: Always Use HTTPS in **SSL/TLS > Edge Certificates**.

### 1-7. Alternate hosts redirect to the canonical URL (through Cloudflare, after Production is deployed)

```bash
curl -sS -o /dev/null -w '%{http_code} %{redirect_url}\n' "${auth[@]}" "https://www.example.com/foo?bar=1"
```

Expected: `301 https://example.com/foo?bar=1`. Check it with Production's `auth`. Skip it while Production is not deployed yet.
If it fails: whether Production is deployed, the domain replacement in `.htaccess` ([[Deployment and Operations|Deployment-and-Operations]]), and whether the Transform Rule covers `www.example.com`.

## 2. Access and origin protection

### 2-1. Anonymous requests go to Access's sign-in (Develop, pre-launch Production)

```bash
for host in dev.example.com; do        # example.com www.example.com for a pre-launch Production
  for target in / /up /favicon.ico; do
    curl -sS -o /dev/null -w "$host$target %{http_code} %{redirect_url}\n" "https://$host$target"
  done
done
```

Expected: on every host the environment's Transform Rule covers, every line is `302` with a location starting with `https://<team-name>.cloudflareaccess.com/`. `/up` is not public either. Delivery's pre-check covers only `HEALTHCHECK_URL`'s host, so `www.example.com` is checked here.
If it fails: "Anonymous requests are not redirected to Access's sign-in" in [[Troubleshooting]].

### 2-2. Allowed users can sign in

In a private browser window, open the environment's URL (`https://dev.example.com/` for Develop; `https://example.com/` and `https://www.example.com/` for a pre-launch Production). You go straight to the Cloudflare sign-in (Apply instant authentication), and signing in with the Cloudflare account of an address the environment's Allow policy permits shows the app.
If it fails: "Access sign-in fails" in [[Troubleshooting]].

### 2-3. Other users cannot get in

Signing in with a Cloudflare account whose address is not on the allow list, or one that is not an account member, is refused and the app does not appear. Use the same URLs as 2-2. Without such an account to try, confirm the environment's Allow policy (`my-app-develop-allow`, or `my-app-production-allow` for a pre-launch Production) combines "Include: Emails" with "Require: Cloudflare Account Member".

### 2-4. `/up` answers 200 with the service token (Develop, pre-launch Production)

```bash
curl -sS -o /dev/null -D - "${auth[@]}" "https://$HOST/up" | grep -iE '^(HTTP/|cf-cache-status:)'
```

Expected: `HTTP/2 200` and `cf-cache-status: DYNAMIC` (or `BYPASS`).
If it fails: "The service token is not accepted" in [[Troubleshooting]].

### 2-5. A public Production's `/up` answers 200

```bash
curl -sS -o /dev/null -D - "https://example.com/up" | grep -iE '^(HTTP/|cf-cache-status:)'
```

Expected: `HTTP/2 200` and `cf-cache-status: DYNAMIC` (or `BYPASS`) without any token.

### 2-6. Direct requests to the origin get 403 (straight to the origin)

```bash
for target in / /up /favicon.ico /public/favicon.ico /.well-known/passkey-endpoints; do
  curl -sS -o /dev/null -w "$target %{http_code}\n" --resolve "$HOST:443:$ORIGIN_IP" "https://$HOST$target"
done
```

Expected: every line is `403`. `/.well-known/passkey-endpoints` also shows the origin-protection exception is no wider than the ACME path. This takes effect once delivery has placed the new `.htaccess`.
If it fails: "Direct requests reach the origin" in [[Troubleshooting]].

### 2-7. `/public/` URLs redirect to the canonical URL (through Cloudflare)

```bash
curl -sS -o /dev/null -w '%{http_code} %{redirect_url}\n' "${auth[@]}" "https://$HOST/public/favicon.ico"
```

Expected: `308 https://$HOST/favicon.ico` (with `$HOST` as the host you check).

### 2-8. `.env` and similar files are not public (through Cloudflare)

```bash
for target in /.env /.htaccess /composer.json; do
  curl -sS -o /dev/null -w "$target %{http_code}\n" "${auth[@]}" "https://$HOST$target"
done
```

Expected: `/.env 403`, `/.htaccess 403`, `/composer.json 404` (files outside `public/` are never served).

### 2-9. The only Access exception is the ACME one (dashboard)

In **Zero Trust > Access controls > Applications**, each Access-protected host has exactly two applications, the whole-host one and the `/.well-known/acme-challenge/*` one, and no other application or Bypass covers paths under the host.

## 3. ACME challenge path

Check the path XServer's free SSL auto-renewal uses, with a temporary probe file. Do this for `example.com` and `www.example.com` on Production and `dev.example.com` on Develop: every host that appeared in the origin certificate in 1-4.

A passing check does not mean a renewal actually succeeded. Check renewal results with "SSL certificate expiry and auto-renewal" in [[Deployment and Operations|Deployment-and-Operations]].

### 3-1. Place the probe file

```bash
probe="harnavel-acme-probe-$(openssl rand -hex 8)"
ssh -p 10022 "$XSERVER" \
  "mkdir -p -- '$DIR/.well-known/acme-challenge' && printf '%s' '$probe' > '$DIR/.well-known/acme-challenge/$probe'"
```

The file goes under `.well-known/acme-challenge/` directly in the deploy directory, not inside `public/`.

### 3-2. Read it over HTTP and HTTPS (through Cloudflare, without credentials)

```bash
for scheme in http https; do
  curl -sS -L -D - -w '\n%{http_code} %{url_effective}\n' "$scheme://$HOST/.well-known/acme-challenge/$probe" \
    | grep -iE '^cf-cache-status:|^harnavel-acme-probe-|^[0-9]{3} https?://'
done
```

Expected: for both `http` and `https`, these three lines appear.

- `cf-cache-status: DYNAMIC` (or `BYPASS`): the origin answered, not the cache.
- `harnavel-acme-probe-…`: the probe file's contents.
- `200 https://<host>/.well-known/acme-challenge/harnavel-acme-probe-…`: even the HTTP request was redirected to HTTPS by Always Use HTTPS and read.

A redirect to Access's sign-in shows no file contents, and the URL becomes `cloudflareaccess.com`.
If it fails: "The ACME challenge path does not work" in [[Troubleshooting]].

### 3-3. Other paths stay protected

```bash
for target in /.well-known/acme-challenge /.well-known/security.txt /up; do
  curl -sS -o /dev/null -w "$target %{http_code} %{redirect_url}\n" "https://$HOST$target"
done
```

Expected: on Develop (and a pre-launch Production), every line is a `302` to Access's sign-in. 2-6 checks that the origin-side exception did not grow wider.

### 3-4. Delete only the probe file

```bash
ssh -p 10022 "$XSERVER" "rm -f -- '$DIR/.well-known/acme-challenge/$probe'"
```

Delete only the file you placed, by name. Leave the directory and any other files alone; they may be validation files a real renewal is using.

## 4. Caching, visitor IPs, and mail

### 4-1. Cloudflare caches static files

```bash
asset=$(curl -sS "${auth[@]}" "https://$HOST/" | grep -oE '/build/assets/[^"]+\.js' | head -1)
for i in 1 2; do
  curl -sS -o /dev/null -D - "${auth[@]}" "https://$HOST$asset" | grep -iE '^(cf-cache-status|cache-control|age):'
done
```

Expected: `cf-cache-status: MISS` the first time (`HIT` if already cached), then `HIT` with an `age` header.

### 4-2. `/up` and dynamic pages are not cached

```bash
for target in / /up; do
  curl -sS -o /dev/null -D - "${auth[@]}" "https://$HOST$target" | grep -iE '^(HTTP/|(cf-cache-status|cache-control|age):)'
done
```

Expected: both show `cf-cache-status: DYNAMIC` (or `BYPASS`) and no `age`. `cache-control` is Laravel's value (such as `no-cache, private`).
If it fails: "`/up` is cached" in [[Troubleshooting]].

### 4-3. Visitor IP addresses are restored

1. In a browser, sign in to the environment's app with the account you use for checks. In the same browser, open `https://<host>/cdn-cgi/trace` and note the `ip=` value.
2. On the server, print the IP address of that account's newest session.

   ```bash
   EMAIL=alice@example.com   # the account you signed in with
   ssh -p 10022 "$XSERVER" "cd '$DIR' && /usr/bin/php8.5 artisan tinker --execute='echo DB::table(\"sessions\")->join(\"users\", \"users.id\", \"=\", \"sessions.user_id\")->where(\"users.email\", \"$EMAIL\")->orderByDesc(\"sessions.last_activity\")->value(\"sessions.ip_address\"), PHP_EOL;'"
   ```

Expected: the value from step 2 matches `ip=` from step 1. XServer's access log keeps Cloudflare's edge IP addresses, which is expected.
If it fails: "Visitor IP addresses are not restored" in [[Troubleshooting]].

### 4-4. Mail is sent and received (with XServer's mail)

```bash
dig +short MX example.com
dig +short A mail.example.com
dig +short TXT example.com | grep 'v=spf1'
dig +short TXT _dmarc.example.com
dig +short TXT <name shown in 「DKIM設定一覧」>
```

Expected: MX points to `mail.example.com.` with XServer's priority, and `mail.example.com` returns `$ORIGIN_IP`. SPF, DMARC, and DKIM return the values you confirmed on XServer.

Then send a message from an XServer address to an external address (Gmail, for example) and confirm a reply arrives. In the received message's headers (`Authentication-Results`), look for `spf=pass`, `dkim=pass`, and `dmarc=pass`. Also confirm the app's mail (password reset, for example) arrives.

## 5. Deployment

```bash
gh run list --workflow delivery.yml --branch develop --limit 1
gh run view <run ID shown above> --verbose
```

Expected: the run succeeded, and its step list shows "Verify Cloudflare before the release" (the pre-check), "Deploy to XServer via Rsync", and "Verify release health" (the post-deploy health check). Use `--branch main` for Production.
If it fails: "Deployment" in [[Troubleshooting]].

## 6. Dashboard-only checks

Settings that neither commands nor delivery can verify. Review them after a change and periodically.

| Where | Expected setting |
| --- | --- |
| Cloudflare **SSL/TLS > Overview** | Full (strict) under Custom SSL/TLS |
| Cloudflare **SSL/TLS > Edge Certificates** | Always Use HTTPS on; Universal SSL not disabled |
| Cloudflare **Rules > Overview** | One Transform Rule per environment; no rule changing the encryption mode |
| Cloudflare **Rules > Settings** (Managed Transforms) | Remove visitor IP headers off |
| Cloudflare **Network** | Pseudo IPv4 not set to Overwrite Headers |
| Cloudflare **Security > Settings** | Bot fight mode off; Cloudflare Free Managed Ruleset on |
| Cloudflare **Caching > Configuration** | Browser Cache TTL set to Respect Existing Headers |
| Zero Trust **Integrations > Identity providers** | Cloudflare present, with Restrict to account members on |
| Zero Trust **Access controls > Access settings** | Return 401 response for non-browser traffic off |
| Each Zero Trust application | 401 Response for Service Auth policies and Managed OAuth off |
| XServer 「サーバーキャッシュ設定」, 「Xアクセラレータ」, 「ブラウザキャッシュ設定」 | All OFF |
| XServer 「SSL設定」 | ON for the domain and subdomain |
