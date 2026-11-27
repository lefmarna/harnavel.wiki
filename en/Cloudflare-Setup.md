[[日本語|Cloudflareのセットアップ]] | **English**

This page explains why Harnavel fronts XServer with Cloudflare (Free / Zero Trust Free) and walks through every Cloudflare and XServer step needed before the first deployment. Continue in [[Deployment and Operations|Deployment-and-Operations]] for XServer preparation and your first deployment, then verify everything with the [[Verification Checklist|Verification-Checklist]].

Design rationale and `delivery` assumptions live in [docs/infrastructure.md](https://github.com/lefmarna/harnavel/blob/main/docs/infrastructure.md) and [TADR-0019](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0019-cloudflare-in-front-of-xserver.md).

> XServer's server panel is in Japanese. Screen names are quoted in Japanese with an English gloss on first mention.

## Architecture and rationale

```text
Visitor ──HTTPS──▶ Cloudflare ──HTTPS (Full (strict))──▶ XServer (nginx → Apache .htaccess → Laravel)
                  ├ DNS, CDN, WAF, DDoS protection
                  ├ Access (authenticates Develop's users)
                  └ adds the secret header (origin protection)
```

XServer shared hosting cannot run resident processes or network-level access controls. Fronting it with Cloudflare provides:

- **Security and CDN delivery on Cloudflare Free**: DNS, static-asset caching, DDoS protection, the Free Managed Ruleset (WAF), and Zero Trust Access at no additional Cloudflare cost.
- **Separation of origin protection and user authentication**: Proving traffic came through your Cloudflare zone (origin protection) stays separate from restricting human access to Develop (Cloudflare Access), allowing clean Develop / Production isolation without Basic auth.
- **Pre-flight verified deployments**: GitHub Actions (`delivery`) validates Cloudflare routing, Access redirects, and origin protection before replacing live files.

| Environment | Cloudflare proxy | Origin protection | Cloudflare Access |
| --- | --- | --- | --- |
| Local | Not used | Not used | Not used |
| Develop | Required | Required | Required |
| Production (pre-launch) | Required | Required | Optional |
| Production (public) | Required | Required | Not used, in principle |

- **Cloudflare proxy**: Web DNS records stay Proxied at all times.
- **Origin protection**: Cloudflare injects a secret header only on HTTPS requests, and XServer's Apache (`.htaccess`) checks it to refuse direct requests with 403.
- **Cloudflare Access**: Authenticates human visitors to Develop (and optionally pre-launch Production) using their Cloudflare accounts.

### Cost

The Cloudflare side uses only the **Free** plan and the **Zero Trust Free** plan, adding no Cloudflare charges (Zero Trust Free asks for payment details during signup but does not bill you). **XServer hosting fees and domain registration/renewal fees are separate.**

### Examples on this page

| Purpose | Host name |
| --- | --- |
| Production | `example.com` |
| Production alternate host (redirects to `example.com`) | `www.example.com` |
| Develop | `dev.example.com` |
| Mail | `mail.example.com` |

This guide uses `my-app` as the app name, `alice@example.com` as a user address, and `203.0.113.10` as XServer's IP address. Replace them with your own values.

## Order of work

Build Develop first. Finish Develop's initial deployment and verification checklist before repeating the per-environment steps for Production. Zone-wide settings are configured once.

| Step | Work | Scope |
| --- | --- | --- |
| 1 | Prepare accounts and repository prerequisites | Once |
| 2 | Add domains on XServer and disable its caches | Per environment |
| 3 | Add the domain to Cloudflare and arrange DNS records | Zone (records per environment) |
| 4 | Configure SSL/TLS | Zone |
| 5 | Switch nameservers to Cloudflare | Zone |
| 6 | Issue XServer's free SSL via DNS validation | Per environment |
| 7 | Configure origin protection | Per environment |
| 8 | Configure Cloudflare Access | Develop (optional for pre-launch Production) |
| 9 | Add the ACME challenge Bypass exception | Per Access-protected host |
| 10 | Configure WAF, bots, caching, and visitor IPs | Zone |
| 11 | Enable DNSSEC (optional) | Zone |
| — | XServer setup, GitHub Secrets, first push and deployment | [Deployment and Operations](https://github.com/lefmarna/harnavel/wiki/Deployment-and-Operations) |
| — | Post-deploy verification | [Verification Checklist](https://github.com/lefmarna/harnavel/wiki/Verification-Checklist) |

Configure the SSL/TLS encryption mode and set web records to Proxied **before** switching nameservers. Because creating a Cloudflare Access self-hosted application with a public hostname managed by Cloudflare DNS requires an **Active** zone, steps 8 and 9 run after the nameserver switch, followed by the first deployment.

An app running on `main` alone skips all Develop-specific steps (subdomain, `dev` record and certificate, Develop Transform Rule and Access, and the `Develop` GitHub environment).

### Migrating an existing site

- **Existing private site**: Between switching nameservers (when the zone becomes Active) and completing step 8 (Access) plus the first deployment (which activates origin protection), traffic can reach the origin. **Before switching nameservers**, keep existing access restrictions (such as Basic auth or IP rules) in place or close the origin using "Close the deploy directory" in [[Deployment and Operations|Deployment-and-Operations]].
- **Live public Production**: Skip step 6 if a valid XServer free SSL certificate already exists. Cloudflare issues Universal SSL only after the zone becomes Active (15 minutes to 24 hours), so switch during low-traffic hours.

## 1. Prepare accounts and repository prerequisites

### 1-1. XServer and custom domain

- Have an active XServer rental-server plan with access to the server panel.
- Have a custom domain whose nameservers you can change (transferring the registrar to Cloudflare is not required).
- Check whether DNSSEC is currently enabled on the domain. If the command below returns a DS record, follow "If DNSSEC is currently enabled" in step 5.

  ```bash
  dig +short DS example.com
  ```

### 1-2. Cloudflare account

Create a Cloudflare account, verify your email address, and enable two-factor authentication (WebAuthn, authenticator app, etc.); see Cloudflare's official [Create an account](https://developers.cloudflare.com/fundamentals/account/create-account/) and [Two-factor authentication](https://developers.cloudflare.com/fundamentals/user-profiles/2fa/) guides.

- **Harnavel-specific setup**: Harnavel uses the Cloudflare Free and Zero Trust Free plans.
- Because this Cloudflare account controls DNS, certificates, origin-protection secrets, and Access—and users also authenticate to Develop via their Cloudflare accounts—enabling two-factor authentication is mandatory.

### 1-3. Members and roles

If you operate alone, your Super Administrator account is all you need. For teams, invite members from the account's **Members** page (see [Member roles](https://developers.cloudflare.com/fundamentals/manage-members/roles/)).

| Responsibility | Example role |
| --- | --- |
| Full management (including members and billing) | Super Administrator - All Privileges (keep minimal) |
| Zone configuration management | Administrator |
| Zero Trust (Access) management only | Cloudflare Zero Trust |
| Viewing Develop only | Minimal Account Access |

- **People who only view Develop must still be invited as Cloudflare account members** to satisfy the Access policy in step 8. Assign `Minimal Account Access` so they cannot change zone settings.
- Anyone with permission to read zone rules can see the origin-protection secret (step 7); grant configuration permissions sparingly.
- Turning on "2FA Enforcement" for all members is recommended.

### 1-4. Zero Trust (Free plan)

Open **Zero Trust** in the dashboard and activate the **Zero Trust Free** plan (payment details are requested during activation, but nothing is billed; see [Zero Trust setup](https://developers.cloudflare.com/cloudflare-one/setup/)).

- The team name you pick becomes the public sign-in URL `https://<team-name>.cloudflareaccess.com/`.
- **`delivery` validates this team name against lowercase letters, digits, and hyphens (`[a-z0-9-]+`).** Follow that format and omit sensitive internal names (you can check it later under **Zero Trust > Settings**).

### 1-5. GitHub Environments

In the empty GitHub repository created in [[Getting Started|Getting-Started]], open **Settings > Environments** and create `Develop` and `Production` (the names used by `delivery.yml`).

- Add Cloudflare secrets as you generate them in steps 7 and 8; add the remaining secrets in [[Deployment and Operations|Deployment-and-Operations]].
- **Do not push `main` or `develop` yet.** The first push happens in [[Deployment and Operations|Deployment-and-Operations]] once all prerequisites are ready.
- On GitHub Free, Environments are available only for public repositories; private repositories require a paid GitHub plan.

## 2. Add domains on XServer

### 2-1. Add the domain and subdomain

In the server panel's 「ドメイン設定」 (domain settings) and 「サブドメイン設定」 (subdomain settings):

1. Add `example.com` with **「無料独自SSLを利用する」 (use free SSL) unchecked** (SSL is issued via DNS validation in step 6).
2. Add the `dev` subdomain with document root `example.com/public_html/dev.example.com`, again leaving 「無料独自SSLを利用する」 unchecked.
3. Wait for provisioning (XServer documents a few hours to 24 hours for a domain and roughly half a day for a subdomain). 「NS相違」 (nameserver mismatch) is expected when using external nameservers.

- **First-level subdomain constraint**: Cloudflare Free Universal SSL covers only the apex (`example.com`) and first-level subdomains (`www.example.com`, `dev.example.com`). Never use deeper hostnames like `a.dev.example.com`.
- Develop's directory sits inside Production's public directory; `delivery.yml` excludes `dev.example.com` during Production rsync deploys.

### 2-2. Disable XServer caches

For each of `example.com` and `dev.example.com` (every entry shown separately), turn off caches **in this exact order**:

| Order | Server panel screen | Setting |
| --- | --- | --- |
| 1 | 「サーバーキャッシュ設定」 (server cache) | OFF |
| 2 | 「Xアクセラレータ」 (X Accelerator) | OFF |
| 3 | 「ブラウザキャッシュ設定」 (browser cache) | OFF |

- **Server cache and X Accelerator**: XServer warns that these caches can serve responses without evaluating `.htaccess` access rules. Because Harnavel's origin protection lives in `.htaccess`, both must be OFF (enabling server cache also enables X Accelerator, so turn server cache OFF first). Cloudflare handles static asset caching instead.
- Harnavel's `.htaccess` includes `SetEnvIf Request_URI ".*" Ngx_Cache_NoCacheMode` so deployments preserve disabled caches.
- **Browser cache**: When ON, XServer adds `Expires` / `Cache-Control` up to 7 days on static files—including unhashed assets like favicons and Open Graph images—which Cloudflare also respects. Keep it OFF so cache control stays with the app and Cloudflare.

### 2-3. Note XServer values for Cloudflare

Record your server-specific values from the server panel:

- **XServer IP address**: The `A` record value for `example.com` in 「DNSレコード設定」 (DNS records).
- **Mail DNS records** (if using XServer mail):
  - MX record (including priority) and SPF TXT record (`v=spf1…`) from 「DNSレコード設定」.
  - Enable the domain under 「DKIM設定」 (DKIM settings) and note the TXT record name and value in 「DKIM設定一覧」.
  - Configure policy and report address under 「DMARC設定」 (DMARC settings) and note the `_dmarc` TXT record (starting with 「何もしない」 / `p=none` while monitoring reports is recommended; the report address is published in DNS).

## 3. Add the domain to Cloudflare

### 3-1. Back up existing DNS records

Before switching nameservers, export your current DNS records from your provider and capture the key names with `dig` (plus your DKIM record name):

```bash
dig +noall +answer example.com A example.com AAAA example.com MX example.com TXT \
  www.example.com A dev.example.com A mail.example.com A _dmarc.example.com TXT
```

### 3-2. Onboard the domain and arrange DNS records

Add the apex (`example.com`) under **Domains > Onboard a domain** on the **Free** plan, and configure **DNS Records** as follows:

| Type | Name | Content | Proxy status | TTL | Purpose |
| --- | --- | --- | --- | --- | --- |
| A | `example.com` (`@`) | XServer IP address | Proxied | Auto | Production |
| A | `www` | XServer IP address | Proxied | Auto | Production alternate host |
| A | `dev` | XServer IP address | Proxied | Auto | Develop |
| A | `mail` | XServer IP address | DNS only | Auto | Mail (MX target) |
| MX | `example.com` (`@`) | `mail.example.com` (same priority as XServer) | DNS only | Auto | Receiving mail |
| TXT | `example.com` (`@`) | XServer SPF value (`v=spf1…`) | DNS only | Auto | SPF |
| TXT | Name from 「DKIM設定一覧」 | Shown value | DNS only | Auto | DKIM |
| TXT | `_dmarc` | Value from 「DMARC設定」 | DNS only | Auto | DMARC |

- **Web records stay Proxied at all times**: Never switch them to DNS only, not even for SSL issuance or renewal (Proxied TTL is fixed at Auto).
- **Do not create AAAA records**: XServer IPv6 serving is not confirmed.
- **Mail records stay DNS only**: Cloudflare's proxy relays web traffic only, so MX must point to the DNS-only `mail.example.com`. Omit mail rows if you do not use XServer mail.
- Delete unused web records (such as XServer's default wildcard `*`).
- Because DNS-only records expose the origin IP, direct access to XServer is blocked by origin protection in step 7.

Note the two assigned Cloudflare nameservers, but **wait until after step 4 to switch them**.

## 4. Configure SSL/TLS

Both hops—visitor to Cloudflare (edge Universal SSL) and Cloudflare to XServer (origin XServer free SSL)—use HTTPS. Full (strict) verifies that XServer's certificate is unexpired, signed by a publicly trusted CA, and valid for the requested hostname.

| Setting | Screen | Value |
| --- | --- | --- |
| SSL/TLS encryption mode | **SSL/TLS > Overview** | **Custom SSL/TLS** → **Full (strict)** |
| Always Use HTTPS | **SSL/TLS > Edge Certificates** | On |
| Universal SSL | **SSL/TLS > Edge Certificates** | Enabled (automatic on Free) |
| Encryption-mode override rules | **Rules > Overview** | None |

- **Why pin Full (strict)**: Flexible sends plain HTTP to XServer and Full skips certificate validation—neither protects the origin secret header. Select **Custom SSL/TLS** instead of "Automatic SSL/TLS".
- **Why Always Use HTTPS**: The secret header is attached only to HTTPS requests, so plain HTTP reaching the origin gets 403 before redirecting. Redirect at the edge first.
- Never add Configuration Rules that lower the encryption mode for Develop or Production hosts.
- On a new environment, Full (strict) returns 526 or similar until step 6 issues the origin certificate. This is expected; do not disable Proxy or relax the encryption mode.

## 5. Switch nameservers to Cloudflare

> **Migrating an existing private site**
> Once the zone becomes Active after switching nameservers, traffic routes through Cloudflare to the origin before step 8 (Access) and the first deployment complete. **Before switching nameservers**, keep existing access restrictions (Basic auth, IP restrictions, etc.) active or close the origin using "Close the deploy directory" in [[Deployment and Operations|Deployment-and-Operations]].

### If DNSSEC is currently enabled

If `dig +short DS example.com` in step 1-1 returned a value, disable DNSSEC at your registrar (remove DS records) and wait for the DS TTL to expire (often 24–48 hours) until `dig +short DS example.com` returns nothing before switching nameservers. Leaving stale DS records breaks resolution. (Cloudflare DNSSEC can be enabled in step 11 afterward.)

### Switch and verify Active status

1. At your registrar, replace all nameservers with only the two Cloudflare nameservers shown on the zone's **Overview**.
2. Wait for activation (up to 24 hours), confirm **Active** status under **Domains**, and verify:

```bash
dig +short NS example.com
```

Expected: only the two Cloudflare nameservers shown on Overview.

Confirm Universal SSL is active under **SSL/TLS > Edge Certificates** (15 minutes to 24 hours after activation). On a new environment, HTTPS returns 526 until step 6 completes.

## 6. Issue XServer's free SSL via DNS validation

Keeping Proxy enabled, issue origin certificates using XServer's 「他社ネームサーバーでのDNS認証」 (DNS validation for external nameservers) for Develop (`dev.example.com`) and Production (`example.com`), starting with Develop.

1. In XServer's 「SSL設定」 (SSL settings), select 「ON」 for the domain or subdomain and choose **「他社ネームサーバーでのDNS認証」**.
2. Add **every** validation DNS record XServer displays (type, name, value) in Cloudflare **DNS Records**:
   - Set Proxy status to **DNS only** (including if a CNAME is shown), TTL Auto.
   - Verify `example.com` is not duplicated in the record name.
3. Confirm both Cloudflare's authoritative nameserver and a public resolver return the expected values (replace `<type>` and `<name>`):

   ```bash
   ns=$(dig +short NS example.com | head -1)
   dig +short <type> <name> "@$ns"
   dig +short <type> <name> @1.1.1.1
   ```

   Expected: both match XServer's shown value.
4. Return to XServer, click 「ONにする」, and confirm the entry shows ON in 「SSL設定」 (up to about 1 hour to apply).
5. Verify the origin certificate and Full (strict) connectivity through Cloudflare (check `www.example.com` too for Production):

   ```bash
   ORIGIN_IP=203.0.113.10
   HOST=dev.example.com
   openssl s_client -connect "$ORIGIN_IP:443" -servername "$HOST" </dev/null 2>/dev/null \
     | openssl x509 -noout -text | grep -E 'Subject:|Issuer:|Not (Before|After)|DNS:'
   curl -sS -o /dev/null -w '%{http_code}\n' --resolve "$HOST:443:$ORIGIN_IP" "https://$HOST/"
   curl -sS -o /dev/null -D - "https://$HOST/" | grep -iE '^(HTTP/|cf-cache-status:)'
   ```

   Expected:
   - `DNS:` includes `$HOST` and `Not After` is in the future.
   - The first `curl` prints an HTTP status without certificate errors.
   - The second `curl` returns a non-`52x` status with `cf-cache-status: DYNAMIC` or `BYPASS`.

Keep the DNS validation records afterward (XServer does not specify deleting them) and replace them with newly shown values the next time you run DNS validation. If issuance fails, see "SSL cannot be issued with DNS validation" in [[Troubleshooting]].

## 7. Configure origin protection

Even with Proxied records, anyone who knows XServer's IP can connect directly. Harnavel injects `X-Cloudflare-Proxy-Secret` via a Cloudflare Transform Rule and checks its SHA-1 in XServer's Apache (`.htaccess`) so only requests routed through your zone are accepted.

### 7-1. Generate per-environment secrets

Generate **distinct values** for Develop and Production:

```bash
openssl rand -hex 32
```

Paste each 64-character value only into 7-2 (Transform Rule) and 7-3 (GitHub Secrets); do not save it in files or chats.

### 7-2. Create Request Header Transform Rules

Under **Rules > Overview > Create rule > Request Header Transform Rule**, create and deploy one rule per environment (Free allows up to 10 active rules):

| Field | Develop | Production |
| --- | --- | --- |
| Rule name | `add-origin-secret-develop` | `add-origin-secret-production` |
| Expression (Expression Editor) | `(http.host eq "dev.example.com" and ssl)` | `(http.host in {"example.com" "www.example.com"} and ssl)` |
| Modify request header | Set static | Set static |
| Header name | `X-Cloudflare-Proxy-Secret` | `X-Cloudflare-Proxy-Secret` |
| Value | Develop secret | Production secret |

- Include `www.example.com` in Production's rule because requests to `www` hit the origin before redirecting to `example.com`.
- `and ssl` ensures the header is added only on HTTPS requests from visitors; Full (strict) encrypts the origin hop.
- `Set static` overwrites any client-supplied header of the same name.

### 7-3. Register in GitHub Secrets

Under **Settings > Environments**, open the target environment and save the same value as `CLOUDFLARE_PROXY_SECRET`.

### 7-4. How it works and caveats

- During deployment, `delivery` injects the secret's SHA-1 into `{CLOUDFLARE_PROXY_SECRET_SHA1}` inside `.htaccess` (`.htaccess.develop` for Develop) and `public/index.php`. Never edit that placeholder manually, store the secret in `.env`, or add custom middleware.
- `public/.htaccess` redirects direct `/public/...` requests (308) so all traffic passes root `.htaccess` host checks and normalization.
- **Origin protection becomes active only after the first deployment writes the new `.htaccess`.**
- Only `/.well-known/acme-challenge/` is exempt from the secret check for SSL auto-renewal.
- Because shared hosting lacks network-level isolation and the origin does not verify Access JWTs, **a leaked Develop secret bypasses Access**. See [[Deployment and Operations|Deployment-and-Operations]] for emergency closure and rotation.

## 8. Configure Cloudflare Access

Required for Develop; use the same steps to protect a pre-launch Production (public Production does not use Access in principle).

### 8-1. Verify Identity Provider and organization settings

1. Under **Zero Trust > Integrations > Identity providers**, confirm `Cloudflare` is present with **Restrict to account members** set to **On** (add it if missing). No external IdP is needed; only account members (1-3) can sign in.
2. Under **Zero Trust > Access controls > Access settings**, confirm **Return 401 response for non-browser traffic** is **Off** (shown only if Cloudflare One Client authentication is enabled).

### 8-2. Create the delivery service token

Provides credentials for GitHub Actions to verify an Access-protected environment.

1. Under **Zero Trust > Access controls > Service credentials > Service Tokens**, create `my-app-develop-delivery` with your chosen Service Token Duration.
2. Immediately store the generated **Client ID** and **Client Secret** (shown once only) in GitHub's `Develop` Environment secrets (and in a password manager if you also run manual checks):

   | Secret | Value |
   | --- | --- |
   | `CLOUDFLARE_ACCESS_CLIENT_ID` | Client ID |
   | `CLOUDFLARE_ACCESS_CLIENT_SECRET` | Client Secret |

3. Enable an **Expiring Access Service Token** alert under account **Notifications** (notifies one week before expiry).

Keep Service Tokens (proving `delivery` to Cloudflare Access) completely separate from Proxy Secrets (proving Cloudflare routing to XServer).

### 8-3. Create policies

Under **Zero Trust > Access controls > Policies**, create these three policies (keep Session duration at "Same as application session timeout"):

| Policy name | Action | Include | Require |
| --- | --- | --- | --- |
| `my-app-develop-allow` | Allow | Emails: `alice@example.com`, `bob@example.com` | Cloudflare Account Member (leave account ID empty for current account) |
| `my-app-develop-delivery` | Service Auth | Service Token: `my-app-develop-delivery` | None |
| `acme-challenge-bypass` | Bypass | Everyone | None |

- Rules in Include combine with OR, while Require combines with AND. Placing emails in Include and account membership in Require enforces "listed email **and** account member" (putting both in Include loosens the check to OR).
- `acme-challenge-bypass` is environment-independent and can be shared across Develop and pre-launch Production in step 9.

### 8-4. Create the whole-host application

Under **Zero Trust > Access controls > Applications > Create new application > Self-hosted and private**:

| Field | Value |
| --- | --- |
| Application name | `my-app-develop` |
| Session Duration | 24 hours (default; shorter is stricter) |
| Public hostname | Subdomain: `dev`, Domain: `example.com`, **Path: empty** |
| Access policies | `my-app-develop-allow`, `my-app-develop-delivery` |
| Identity providers | Select `Cloudflare` only |
| Apply instant authentication | On (skips the provider chooser screen) |
| 401 Response for Service Auth policies (Additional settings) | Off |

After creation, open "Edit" and verify **Advanced settings > Managed OAuth** is **Off**.

- **Why Path is empty**: Protects every path on the host including `/up` and static assets. Never Bypass `/up`; `delivery` verifies `/up` with the Service Token.
- **Why all three 401-related settings stay Off** (Return 401 response for non-browser traffic, 401 Response for Service Auth policies, Managed OAuth): `delivery` expects anonymous requests to redirect to Access sign-in; returning 401 causes deployments to stop.

### 8-5. Protecting a pre-launch Production

Repeat with Production names and hostnames:

- Service Token: `my-app-production-delivery` (stored in GitHub `Production` Environment secrets)
- Policies: `my-app-production-allow` (Allow), `my-app-production-delivery` (Service Auth)
- Application: `my-app-production`, covering both `example.com` and `www.example.com` (empty Path on both)

See "Making a pre-launch Production public" in [[Deployment and Operations|Deployment-and-Operations]] when ready to launch publicly.

## 9. Add the ACME challenge Bypass exception

XServer's routine free SSL auto-renewal uses ACME HTTP-01 validation, where the CA fetches `http://<host>/.well-known/acme-challenge/<token>` anonymously. On Access-protected hosts, exempt this path alone.

Under **Zero Trust > Access controls > Applications > Create new application > Self-hosted and private** (not needed for public Production):

| Field | Develop | Pre-launch Production |
| --- | --- | --- |
| Application name | `my-app-develop-acme-challenge` | `my-app-production-acme-challenge` |
| Public hostname | `dev.example.com` | `example.com`, `www.example.com` |
| Path | `.well-known/acme-challenge/*` | Same |
| Access policies | `acme-challenge-bypass` (Bypass, Include: Everyone) | Same |

- The more specific path application overrides the whole-host application without inheriting its policies, exempting only the ACME challenge path.
- Because Bypass disables all Access checks and logging, restrict it strictly to `/.well-known/acme-challenge/*`. Never Bypass `/.well-known/*`, `/up`, or normal app routes, and add no other public path overrides.
- Origin-side ACME exemptions (secret check, `public/` rewrite, `www`/HTTPS normalization, and rsync exclusion) are already built into Harnavel.

### Pre-deploy check

Before the first deployment, run [[Verification Checklist|Verification-Checklist]] items 2-1 and 2-9 across every Access-protected host (including `www.example.com` for pre-launch Production), because `delivery` only tests `HEALTHCHECK_URL`'s host. Test the ACME path itself in checklist section 3 after the first deployment.

## 10. Configure WAF, bots, caching, and visitor IPs

Set or verify once for the zone:

| Setting | Screen | Value | Kind |
| --- | --- | --- | --- |
| DDoS protection | None | Enabled automatically on all plans | Automatic |
| Cloudflare Free Managed Ruleset | **Security > Settings** (Web application exploits) | On (default on Free; enable if off) | Check |
| Bot Fight Mode | **Security > Settings** (Bot traffic) | **Off** | Set |
| Browser Cache TTL | **Caching > Configuration** | **Respect Existing Headers** (default is 4 hours) | Set |
| Pseudo IPv4 | **Network** | Anything other than "Overwrite Headers" (default Off) | Check |
| Remove visitor IP headers | **Rules > Settings > Managed Transforms** | **Off** | Check |

- **WAF and Bot Fight Mode**: Keep DDoS protection and the Free Managed Ruleset enabled; never disable the WAF globally for ACME or GitHub Actions. Keep Bot Fight Mode Off because it can challenge automated `curl` checks from GitHub Actions and cannot be exempted via custom rules.
- **App-specific WAF / Rate Limiting Rules (optional)**: Add only when concretely needed, and never block or challenge `/.well-known/acme-challenge/*`, `/up`, or deployment checks. XServer's 「WAF設定」 is not required; combining it adds blocks that never appear in Cloudflare's logs.
- **Caching**: By default, Cloudflare caches only static file extensions (JS, CSS, images, fonts—including Vite's `/build/assets/`), leaving HTML and extensionless `/up` uncached (`DYNAMIC`). Never configure Cache Everything or make `/up` cacheable, to prevent leaking session-dependent responses or breaking deployment health checks. Setting Browser Cache TTL to `Respect Existing Headers` honors application response headers.
- **Visitor IP restoration**: `public/index.php` trusts `CF-Connecting-IP` only when the secret header matches (used by rate limiters and app logs). Keep `Pseudo IPv4: Overwrite Headers` and `Remove visitor IP headers` off so `CF-Connecting-IP` stays intact, and do not add `X-Forwarded-For` trust or custom IP-restoring middleware.

## 11. Enable DNSSEC (optional)

Not required for Harnavel. To enable it after the zone is Active, click **DNS > Settings > Enable DNSSEC**, register the shown DS record at your registrar, and verify:

```bash
dig +short DS example.com
dig +dnssec example.com @1.1.1.1 | grep -E 'flags:'
```

Expected: the DS record matches Cloudflare's value and `flags:` includes `ad`.

## Next

Proceed to XServer preparation, GitHub Secrets, and the first push and deployment → [[Deployment and Operations|Deployment-and-Operations]]

## Official documentation

- XServer (Japanese): [free SSL](https://www.xserver.ne.jp/manual/man_server_ssl.php), [domain settings](https://www.xserver.ne.jp/manual/man_domain_setting.php), [subdomain settings](https://www.xserver.ne.jp/manual/man_domain_subdomain_setting.php), [server cache](https://www.xserver.ne.jp/manual/man_server_cache.php), [X Accelerator](https://www.xserver.ne.jp/manual/man_server_xaccelerator.php), [browser cache](https://www.xserver.ne.jp/manual/man_server_expires.php), [DKIM](https://www.xserver.ne.jp/manual/man_mail_dkim.php), [DMARC](https://www.xserver.ne.jp/manual/man_mail_dmarc.php), [SPF](https://www.xserver.ne.jp/manual/man_mail_spf.php), [WAF](https://www.xserver.ne.jp/manual/man_server_waf.php)
- Cloudflare: [Create an account](https://developers.cloudflare.com/fundamentals/account/create-account/), [Two-factor authentication](https://developers.cloudflare.com/fundamentals/user-profiles/2fa/), [Member roles](https://developers.cloudflare.com/fundamentals/manage-members/roles/), [Full setup](https://developers.cloudflare.com/dns/zone-setups/full-setup/setup/), [Proxy status](https://developers.cloudflare.com/dns/proxy-status/), [DNSSEC](https://developers.cloudflare.com/dns/dnssec/), [Universal SSL limitations](https://developers.cloudflare.com/ssl/edge-certificates/universal-ssl/limitations/), [Encryption modes](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/), [Always Use HTTPS](https://developers.cloudflare.com/ssl/edge-certificates/additional-options/always-use-https/), [Request Header Transform Rules](https://developers.cloudflare.com/rules/transform/request-header-modification/), [Managed Transforms](https://developers.cloudflare.com/rules/transform/managed-transforms/reference/), [Pseudo IPv4](https://developers.cloudflare.com/network/pseudo-ipv4/), [Zero Trust setup](https://developers.cloudflare.com/cloudflare-one/setup/), [Cloudflare as identity provider](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/cloudflare/), [Self-hosted application](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/self-hosted-public-app/), [Application paths](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/app-paths/), [Access policies](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/), [Service tokens](https://developers.cloudflare.com/cloudflare-one/access-controls/service-credentials/service-tokens/), [Managed OAuth](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/managed-oauth/), [Session management and 401 settings](https://developers.cloudflare.com/cloudflare-one/access-controls/access-settings/session-management/), [Get started with WAF](https://developers.cloudflare.com/waf/get-started/), [Bot Fight Mode](https://developers.cloudflare.com/bots/get-started/bot-fight-mode/), [Default cache behavior](https://developers.cloudflare.com/cache/concepts/default-cache-behavior/), [Browser Cache TTL](https://developers.cloudflare.com/cache/how-to/edge-browser-cache-ttl/)
- Let's Encrypt: [Challenge Types](https://letsencrypt.org/docs/challenge-types/)
- GitHub: [Managing environments for deployment](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments)
