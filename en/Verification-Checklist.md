[[日本語|動作確認チェックリスト]] | **English**

Use this checklist to verify that Cloudflare, XServer, and your deployment work as intended—covering settings the **Outer Loop** `delivery` workflow cannot inspect automatically (strict SSL mode, visitor IP settings, alternate hosts like `www`, and the ACME path). Run it after the first deployment (Develop, then Production), after changing infrastructure settings ([[Deployment and Operations|Deployment-and-Operations]]), and after pulling template updates ([[Syncing with the Template|Syncing-with-the-Template]]).

If any item fails, check the referenced setup step or diagnose it in [[Troubleshooting]].

## Ground rules

- **Through Cloudflare**: resolves via standard DNS. **Straight to the origin**: connects directly to XServer's IP via `curl --resolve` or `openssl s_client -connect <IP>`.
- Never disable TLS verification (`curl -k`, etc.) during HTTPS checks.
- Never pass secrets or Service Tokens directly on the command line (they leak into shell history and process lists); pass them via a temporary file with `curl -H @file`.

## Preparation

```bash
HOST=dev.example.com        # Host to verify (example.com for Production)
ORIGIN_IP=203.0.113.10      # XServer IP address (A record in 「DNSレコード設定」)
XSERVER="<server-id>@<ssh-host>"
DIR="<environment's DEPLOY_DIRECTORY>"
```

For Access-protected environments (Develop, pre-launch Production), store that environment's Service Token in a temporary header file and configure `auth`. For public Production, set `auth=()`.

```bash
headers=$(mktemp)
"${EDITOR:-vi}" "$headers"  # Write the two lines below and save
auth=(-H "@$headers")       # Use auth=() for public Production
```

```text
CF-Access-Client-Id: <Client ID>
CF-Access-Client-Secret: <Client Secret>
```

Commands with `"${auth[@]}"` check responses behind Access; commands testing anonymous behavior (2-1, 3-2, 3-3, etc.) omit it. Remove the header file with `rm -f "$headers"` when finished.

## 1. DNS and SSL

### 1-1. Nameservers point to Cloudflare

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

Expected: A record returns Cloudflare IPs rather than `$ORIGIN_IP`, and headers include `server: cloudflare` and `cf-ray`. Verify every web host (`example.com`, `www.example.com`, `dev.example.com`).
If it fails: Proxy status in **DNS Records** (step 3 of [[Cloudflare Setup|Cloudflare-Setup]]).

### 1-3. HTTPS works through Cloudflare

```bash
curl -sS -o /dev/null -w '%{http_code} %{redirect_url}\n' "https://$HOST/"
```

Expected: `200` for public Production; `302` starting with `https://<team-name>.cloudflareaccess.com/` for Develop (and pre-launch Production). Origin reachability behind Access is checked in 2-4.
If it fails: for `525` / `526`, see "525, 526, and other SSL errors" in [[Troubleshooting]].

### 1-4. Both edge and origin certificates are valid

```bash
# Cloudflare edge certificate (through Cloudflare)
openssl s_client -connect "$HOST:443" -servername "$HOST" </dev/null 2>/dev/null \
  | openssl x509 -noout -text | grep -E 'Issuer:|Not After|DNS:'

# XServer origin certificate (straight to the origin)
openssl s_client -connect "$ORIGIN_IP:443" -servername "$HOST" </dev/null 2>/dev/null \
  | openssl x509 -noout -text | grep -E 'Issuer:|Not After|DNS:'
curl -sS -o /dev/null -w '%{http_code}\n' --resolve "$HOST:443:$ORIGIN_IP" "https://$HOST/"
```

Expected: two distinct certificates with different issuers/expiries, both covering `$HOST` under `DNS:` (edge may use `*.example.com`), with future `Not After` dates. The final `curl` prints a status without TLS errors (`403` after deployment). Every host listed in the origin certificate's `DNS:` entries must be checked in section 3.
If it fails: "525, 526, and other SSL errors" in [[Troubleshooting]].

### 1-5. Full (strict) is enabled (dashboard)

Confirm **Full (strict)** under **Custom SSL/TLS** in **SSL/TLS > Overview**, and verify **Rules > Overview** has no rule lowering the encryption mode for Develop or Production hosts (`delivery` catches Flexible but cannot distinguish Full from Full (strict)).

### 1-6. HTTP redirects to HTTPS (through Cloudflare)

```bash
curl -sS -o /dev/null -w '%{http_code} %{redirect_url}\n' "http://$HOST/"
```

Expected: `301 https://$HOST/`. Access-protected hosts may redirect straight to Access sign-in; in that case confirm Always Use HTTPS is On in **SSL/TLS > Edge Certificates**.
If it fails: Always Use HTTPS under **SSL/TLS > Edge Certificates**.

### 1-7. Alternate hosts redirect to the canonical URL (through Cloudflare, after Production deploy)

```bash
curl -sS -o /dev/null -w '%{http_code} %{redirect_url}\n' "${auth[@]}" "https://www.example.com/foo?bar=1"
```

Expected: `301 https://example.com/foo?bar=1` (using Production's `auth`; skip before Production is deployed).
If it fails: verify Production deployment, `.htaccess` domain edits ([[Deployment and Operations|Deployment-and-Operations]]), and `www.example.com` in the Transform Rule.

## 2. Access and origin protection

### 2-1. Anonymous requests redirect to Access sign-in (Develop, pre-launch Production)

```bash
for host in dev.example.com; do        # example.com www.example.com for pre-launch Production
  for target in / /up /favicon.ico; do
    curl -sS -o /dev/null -w "$host$target %{http_code} %{redirect_url}\n" "https://$host$target"
  done
done
```

Expected: every path on every host covered by the environment's Transform Rule returns `302` redirecting to `https://<team-name>.cloudflareaccess.com/`. `/up` must not be publicly accessible (`delivery` checks `HEALTHCHECK_URL`'s host only, so verify `www.example.com` here).
If it fails: "Anonymous requests are not redirected to Access's sign-in" in [[Troubleshooting]].

### 2-2. Permitted users can sign in

In a private browser window, open the environment URL (`https://dev.example.com/`; `https://example.com/` and `https://www.example.com/` for pre-launch Production). Confirm it goes straight to Cloudflare sign-in and displays the app for an allowed account email.
If it fails: "Access sign-in fails" in [[Troubleshooting]].

### 2-3. Unauthorized users are blocked

Confirm that an unlisted email or a non-member Cloudflare account is denied. If no separate test account is available, verify in the dashboard that the Allow policy combines "Include: Emails" with "Require: Cloudflare Account Member".

### 2-4. `/up` returns 200 with the Service Token (Develop, pre-launch Production)

```bash
curl -sS -o /dev/null -D - "${auth[@]}" "https://$HOST/up" | grep -iE '^(HTTP/|cf-cache-status:)'
```

Expected: `HTTP/2 200` (or `HTTP/1.1 200`) and `cf-cache-status: DYNAMIC` (or `BYPASS`).
If it fails: "The service token is not accepted" in [[Troubleshooting]].

### 2-5. Public Production `/up` returns 200

```bash
curl -sS -o /dev/null -D - "https://example.com/up" | grep -iE '^(HTTP/|cf-cache-status:)'
```

Expected: `HTTP/2 200` (or `HTTP/1.1 200`) and `cf-cache-status: DYNAMIC` (or `BYPASS`) without tokens.

### 2-6. Direct origin requests return 403 (straight to the origin)

```bash
for target in / /up /favicon.ico /public/favicon.ico /.well-known/passkey-endpoints; do
  curl -sS -o /dev/null -w "$target %{http_code}\n" --resolve "$HOST:443:$ORIGIN_IP" "https://$HOST$target"
done
```

Expected: all `403`. `/.well-known/passkey-endpoints` also verifies the origin exemption has not widened beyond the ACME path (effective after the first deployment).
If it fails: "Direct requests reach the origin" in [[Troubleshooting]].

### 2-7. `/public/` URLs redirect to canonical paths (through Cloudflare)

```bash
curl -sS -o /dev/null -w '%{http_code} %{redirect_url}\n' "${auth[@]}" "https://$HOST/public/favicon.ico"
```

Expected: `308 https://$HOST/favicon.ico`.

### 2-8. `.env` and root files are not exposed (through Cloudflare)

```bash
for target in /.env /.htaccess /composer.json; do
  curl -sS -o /dev/null -w "$target %{http_code}\n" "${auth[@]}" "https://$HOST$target"
done
```

Expected: `/.env 403`, `/.htaccess 403`, `/composer.json 404` (files outside `public/` are not served).

### 2-9. Only one Access exception exists (dashboard)

Under **Zero Trust > Access controls > Applications**, confirm each Access-protected host has exactly two applications—the whole-host app and `/.well-known/acme-challenge/*`—with no other Bypass or path overrides.

## 3. ACME challenge path

Verify the auto-renewal path for XServer free SSL using a temporary probe file across every host listed in the origin certificate from 1-4 (`example.com` and `www.example.com` for Production; `dev.example.com` for Develop).

This verifies path reachability only; judge actual renewal results in "SSL certificate expiry and auto-renewal" under [[Deployment and Operations|Deployment-and-Operations]].

### 3-1. Create the probe file

```bash
probe="harnavel-acme-probe-$(openssl rand -hex 8)"
ssh -p 10022 "$XSERVER" \
  "mkdir -p -- '$DIR/.well-known/acme-challenge' && printf '%s' '$probe' > '$DIR/.well-known/acme-challenge/$probe'"
```

Place it under `.well-known/acme-challenge/` directly inside the deploy directory (not inside `public/`). Existing ACME challenge files remain untouched.

### 3-2. Verify exact HTTP and HTTPS retrieval (through Cloudflare, anonymous)

```bash
expected_url="https://$HOST/.well-known/acme-challenge/$probe"
for scheme in http https; do
  hdr=$(mktemp) body=$(mktemp)
  meta=$(curl -sS -L -D "$hdr" -o "$body" -w '%{http_code} %{url_effective}' "$scheme://$HOST/.well-known/acme-challenge/$probe")
  code=${meta%% *}; url=${meta#* }
  cache=$(awk '/^HTTP\//{c=""} tolower($0) ~ /^cf-cache-status:/{sub(/\r$/,""); c=$0} END{print c}' "$hdr")
  if [ "$code" = "200" ] && [ "$url" = "$expected_url" ] && printf '%s' "$probe" | cmp -s - "$body" \
    && printf '%s\n' "$cache" | grep -Eiq '^cf-cache-status: *(DYNAMIC|BYPASS)$'; then
    echo "OK: $scheme -> $code $url ($cache)"
  else
    echo "NG: $scheme -> $code $url (${cache:-no cf-cache-status})"
  fi
  rm -f "$hdr" "$body"
done
```

Expected: `OK:` for both `http` and `https`. This simultaneously verifies four requirements:

- Final HTTP status is `200`.
- Final URL matches `https://$HOST/.well-known/acme-challenge/$probe` exactly (`http://` redirects via Always Use HTTPS without landing on Access sign-in or another host).
- Response body matches `$probe` byte for byte.
- The final response's `cf-cache-status` is `DYNAMIC` or `BYPASS` (not served from cache).

If it fails: "The ACME challenge path does not work" in [[Troubleshooting]].

### 3-3. Other paths stay protected

```bash
for target in /.well-known/acme-challenge /.well-known/security.txt /up; do
  curl -sS -o /dev/null -w "$target %{http_code} %{redirect_url}\n" "https://$HOST$target"
done
```

Expected: all `302` redirecting to Access sign-in on Develop (and pre-launch Production).

### 3-4. Delete only the probe file

```bash
ssh -p 10022 "$XSERVER" "rm -f -- '$DIR/.well-known/acme-challenge/$probe'"
```

Delete only the specific probe file by name; leave the directory and any other files (potentially in-flight renewal challenges) intact.

## 4. Caching, visitor IPs, and mail

### 4-1. Static file delivery and caching

```bash
asset=$(curl -fsS "${auth[@]}" "https://$HOST/" | grep -oE '/build/assets/[^"]+\.js' | head -1)
if [ -z "$asset" ]; then
  echo "NG: could not extract /build/assets/*.js from HTML" >&2
else
  echo "asset: $asset"
  for i in 1 2; do
    printf -- '--- #%d ---\n' "$i"
    curl -sS -o /dev/null -D - "${auth[@]}" "https://$HOST$asset" \
      | grep -iE '^(HTTP/|(cf-cache-status|cache-control|age|set-cookie):)'
  done
fi
```

Expected:

- An asset path (`asset: /build/assets/…js`) is extracted and returns `HTTP/2 200` (or `HTTP/1.1 200`) on both requests (HTML fetch or extraction failures report `NG:`).
- **Caching behavior**: Under Cloudflare defaults, static extensions such as `.js` are cached when returning `200` with no `Set-Cookie`, no cache-preventing `Cache-Control` (`private`, `no-store`, `no-cache`, `max-age=0`), and no authentication-triggered bypass.
  - **Public Production**: Request #1 shows `cf-cache-status: MISS` (or `HIT` if already warm), and request #2 hitting the same edge node shows `cf-cache-status: HIT` with an `age` header.
  - **Access-protected environments (Develop, pre-launch Production)**: Access authentication and headers can cause `cf-cache-status` to be `BYPASS` or `DYNAMIC`. As long as the asset returns HTTP `200`, this is expected—do **not** add a Cache Rule solely to force `HIT`.

### 4-2. `/up` and dynamic pages are not cached

```bash
for target in / /up; do
  curl -sS -o /dev/null -D - "${auth[@]}" "https://$HOST$target" | grep -iE '^(HTTP/|(cf-cache-status|cache-control|age):)'
done
```

Expected: both show `cf-cache-status: DYNAMIC` (or `BYPASS`), no `age`, and Laravel's `cache-control` (such as `no-cache, private`).
If it fails: "`/up` is cached" in [[Troubleshooting]].

### 4-3. Visitor IP addresses are restored

1. Sign in to the app in a browser, then open `https://<host>/cdn-cgi/trace` in the same browser and note `ip=`.
2. Query the user's latest session IP on the server:

   ```bash
   EMAIL=alice@example.com
   ssh -p 10022 "$XSERVER" "cd '$DIR' && /usr/bin/php8.5 artisan tinker --execute='echo DB::table(\"sessions\")->join(\"users\", \"users.id\", \"=\", \"sessions.user_id\")->where(\"users.email\", \"$EMAIL\")->orderByDesc(\"sessions.last_activity\")->value(\"sessions.ip_address\"), PHP_EOL;'"
   ```

Expected: step 2 matches `ip=` from step 1 (Cloudflare edge IPs in XServer's access log are normal).
If it fails: "Visitor IP addresses are not restored" in [[Troubleshooting]].

### 4-4. Mail delivery works (if using XServer mail)

```bash
dig +short MX example.com
dig +short A mail.example.com
dig +short TXT example.com | grep 'v=spf1'
dig +short TXT _dmarc.example.com
dig +short TXT <name shown in 「DKIM設定一覧」>
```

Expected: MX points to `mail.example.com.` with XServer's priority, `mail.example.com` returns `$ORIGIN_IP`, and SPF, DMARC, and DKIM match XServer.

Also send and receive a test email with an external provider (such as Gmail), confirming `spf=pass`, `dkim=pass`, and `dmarc=pass` in `Authentication-Results`, and test an application email (such as password reset).

## 5. Deployment

```bash
gh run list --workflow delivery.yml --branch develop --limit 1
gh run view <run ID> --verbose
```

Expected: the run succeeded, including "Verify Cloudflare before the release", "Deploy to XServer via Rsync", and "Verify release health" (use `--branch main` for Production).
If it fails: "Deployment" in [[Troubleshooting]].

## 6. Dashboard-only checks

Settings that neither commands nor `delivery` verify automatically. Review after configuration changes and periodically.

| Where | Expected setting |
| --- | --- |
| Cloudflare **SSL/TLS > Overview** | Custom SSL/TLS set to Full (strict) |
| Cloudflare **SSL/TLS > Edge Certificates** | Always Use HTTPS On; Universal SSL enabled |
| Cloudflare **Rules > Overview** | One Transform Rule per environment; no encryption-mode override rules |
| Cloudflare **Rules > Settings** (Managed Transforms) | Remove visitor IP headers Off |
| Cloudflare **Network** | Pseudo IPv4 not set to Overwrite Headers |
| Cloudflare **Security > Settings** | Bot Fight Mode Off; Cloudflare Free Managed Ruleset On |
| Cloudflare **Caching > Configuration** | Browser Cache TTL set to Respect Existing Headers |
| Zero Trust **Integrations > Identity providers** | Cloudflare enabled with Restrict to account members On |
| Zero Trust **Access controls > Access settings** | Return 401 response for non-browser traffic Off |
| Each Zero Trust application | 401 Response for Service Auth policies and Managed OAuth Off |
| XServer 「サーバーキャッシュ設定」, 「Xアクセラレータ」, 「ブラウザキャッシュ設定」 | All OFF |
| XServer 「SSL設定」 | ON for the domain and subdomain |

---

← [[Deployment and Operations|Deployment-and-Operations]] · [[Syncing with the Template|Syncing-with-the-Template]] →
