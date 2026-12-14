[[日本語|Cloudflareのセットアップ]] | **English**

This page walks through the Cloudflare (Free / Zero Trust Free) and XServer setup steps required before the first deployment. Next, prepare XServer and deploy via [[Deployment and Operations|Deployment-and-Operations]], then verify everything with the [[Verification Checklist|Verification-Checklist]].

Canonical design rationale and `delivery` assumptions live in [docs/infrastructure.md](https://github.com/lefmarna/harnavel/blob/main/docs/infrastructure.md) and [TADR-0019](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0019-cloudflare-in-front-of-xserver.md); see [[Architecture and Design|Architecture-and-Design]] for the full security and cost overview.

> XServer's server panel is in Japanese. Screen names are quoted in Japanese with an English gloss on first mention.

## Architecture prerequisites

![Cloudflare + XServer Traffic, Access, and Origin Protection](images/cloudflare-xserver-en.png)

| Environment | Cloudflare proxy | Origin protection | Cloudflare Access |
| --- | --- | --- | --- |
| Local | Not used | Not used | Not used |
| Develop | Required | Required | Required |
| Production (pre-launch) | Required | Required | Optional |
| Production (public) | Required | Required | Not used, in principle |

- **Cloudflare proxy**: Web DNS records stay Proxied at all times—including during SSL issuance and renewal.
- **Origin protection**: Cloudflare injects a secret header only on HTTPS requests, and XServer's Apache (`.htaccess`) checks its SHA-1 to reject direct hits with 403 before PHP boots.
- **Cloudflare Access**: Authenticates human visitors to Develop (and optionally pre-launch Production) via Cloudflare accounts, cleanly separated from origin protection without Basic auth.
- **Cost**: Uses only Cloudflare Free + Zero Trust Free (up to 50 users; logins beyond 50 are blocked rather than auto-billed; payment details may be requested on activation without billing). XServer hosting fees, and fees for any domain not covered by XServer's free-domain perk, are separate (see [[Architecture and Design|Architecture-and-Design]] for what the XServer plan includes).

### Example values used on this page

Production is `example.com` (with `www.example.com` redirecting to `example.com`), Develop is `dev.example.com`, mail is `mail.example.com`, app name is `my-app`, user email is `alice@example.com`, and XServer's IP is `203.0.113.10`. Replace them with your own values.

## Order of work

Configure Develop first, finish Develop's initial deployment and [[Verification Checklist|Verification-Checklist]], then repeat per-environment steps for Production. Apps running on `main` alone skip Develop-specific steps.

| Step | Work | Scope |
| --- | --- | --- |
| 1 | Prepare accounts, Zero Trust, and GitHub Environments | Once |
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

> **Ordering constraints**: Configure SSL/TLS mode and Proxied web records **before** switching nameservers. Because Cloudflare Access self-hosted apps require an **Active** zone, steps 8–9 run after the nameserver switch, followed by the first deployment.

> **Migrating an existing site**:
> - **Existing private site**: To prevent exposure between zone activation and completing step 8 + first deployment, keep existing access restrictions in place or close the origin ("Close the deploy directory" in [[Deployment and Operations|Deployment-and-Operations]]) **before** switching nameservers.
> - **Live public Production**: Skip step 6 if a valid XServer free SSL certificate already exists. Universal SSL activates 15 minutes to 24 hours after zone activation, so switch during low traffic.

## 1. Prepare accounts and repository prerequisites

1. **XServer and custom domain**: Have an active XServer plan and a custom domain whose nameservers you can change (no registrar transfer needed). Check for existing DNSSEC—if the command returns a DS record, follow the DNSSEC removal step in step 5:
   ```bash
   dig +short DS example.com
   ```
2. **Cloudflare account and 2FA**: Create an account and **enable two-factor authentication (2FA)** (mandatory, since this account controls DNS, origin secrets, Access, and Develop sign-in). For teams, invite members under **Members** with least privilege (anyone viewing Develop must still be invited with `Minimal Account Access` to satisfy step 8's Access policy; anyone who can view zone rules can read the origin secret, so limit admin roles and enable "2FA Enforcement").
3. **Activate Zero Trust Free**: Open **Zero Trust** and enable the Free plan. Choose a team name (`https://<team-name>.cloudflareaccess.com/`) using only **lowercase letters, digits, and hyphens (`[a-z0-9-]+`)** because `delivery`'s pre-check validates that format, and avoid internal names you want to keep private.
4. **Create GitHub Environments**: In your empty GitHub repository under **Settings > Environments**, create `Develop` and `Production` (add secrets in steps 7–8 and [[Deployment and Operations|Deployment-and-Operations]]; **do not push yet**).
   - On GitHub Free, Environments are available for public repositories only; private repositories require a paid GitHub plan.

## 2. Add domains on XServer

### 2-1. Add the domain and subdomain

In 「ドメイン設定」 (domain settings) and 「サブドメイン設定」 (subdomain settings) — 「NS相違」 (nameserver mismatch) is normal with external nameservers:

1. Add `example.com` with **「無料独自SSLを利用する」 (use free SSL) unchecked** (SSL is issued via DNS validation in step 6).
2. Add subdomain `dev` with document root `example.com/public_html/dev.example.com`, also leaving free SSL unchecked.
3. Wait for provisioning (XServer states a few hours to 24 hours for a domain and roughly half a day for a subdomain).

- **First-level subdomain constraint**: Cloudflare Free Universal SSL covers only the apex (`example.com`) and first-level subdomains (`www.example.com`, `dev.example.com`). Never use deeper hostnames like `a.dev.example.com`.

### 2-2. Disable XServer caches (exact order)

For each of `example.com` and `dev.example.com`, turn caches OFF **in this exact order**:

| Order | Server panel screen | Setting |
| --- | --- | --- |
| 1 | 「サーバーキャッシュ設定」 (server cache) | OFF |
| 2 | 「Xアクセラレータ」 (X Accelerator) | OFF |
| 3 | 「ブラウザキャッシュ設定」 (browser cache) | OFF |

- **Server cache and X Accelerator**: XServer warns these can serve responses without evaluating `.htaccess` access rules, so both must be OFF for origin protection (enabling server cache also enables X Accelerator, so turn server cache OFF first). Harnavel's `.htaccess` keeps `SetEnvIf Request_URI ".*" Ngx_Cache_NoCacheMode` across deployments.
- **Browser cache**: When ON, XServer adds up to 7-day cache headers even to unhashed files (favicon, OGP image). Keep it OFF so the app and Cloudflare control caching.

### 2-3. Note XServer values for Cloudflare

Record from the server panel:

- **XServer IP address**: The `A` record for `example.com` in 「DNSレコード設定」.
- **Mail DNS records** (if using XServer mail): MX (with priority) and SPF TXT (`v=spf1…`) in 「DNSレコード設定」; TXT name and value after enabling 「DKIM設定」; and the `_dmarc` TXT record from 「DMARC設定」 (starting with `p=none` / 「何もしない」 is recommended; the report address is published in DNS).

## 3. Add the domain to Cloudflare

Export existing DNS records and capture key records with `dig` before switching nameservers:

```bash
dig +noall +answer example.com A example.com AAAA example.com MX example.com TXT \
  www.example.com A dev.example.com A mail.example.com A _dmarc.example.com TXT
```

Add the apex (`example.com`) under **Domains > Onboard a domain** on the **Free** plan and arrange **DNS Records**:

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

- **Keep web records Proxied at all times**: Never toggle them to DNS only, even for SSL issuance or renewal.
- **Do not create AAAA records**: XServer IPv6 serving is not confirmed.
- **Keep mail records DNS only**: Cloudflare's proxy relays HTTP/HTTPS only (omit mail rows if unused). Delete unused wildcard `*` records.
- Because DNS-only records expose the origin IP, direct access is blocked by origin protection in step 7.

Note the two assigned Cloudflare nameservers, and **wait until after step 4 to switch them**.

## 4. Configure SSL/TLS

Encrypt both hops—visitor to Cloudflare (Universal SSL) and Cloudflare to XServer (XServer free SSL):

| Setting | Screen | Value |
| --- | --- | --- |
| SSL/TLS encryption mode | **SSL/TLS > Overview** | **Custom SSL/TLS** → **Full (strict)** |
| Always Use HTTPS | **SSL/TLS > Edge Certificates** | On |
| Universal SSL | **SSL/TLS > Edge Certificates** | Enabled (automatic on Free) |
| Encryption-mode override rules | **Rules > Overview** | None |

- **Why pin Full (strict)**: Flexible sends plain HTTP to XServer and Full skips certificate validation—neither protects the origin secret header. Pin **Custom SSL/TLS** (not "Automatic SSL/TLS") and create no Configuration Rules that lower the mode.
- **Why Always Use HTTPS**: The secret header is attached only to HTTPS requests, so plain HTTP reaching the origin gets 403 before redirecting.
- On a new environment, 526 errors until step 6 completes are expected; never disable Proxy or relax the encryption mode.

## 5. Switch nameservers to Cloudflare

> **Migrating an existing private site**: Keep existing access restrictions active or close the origin ("Close the deploy directory" in [[Deployment and Operations|Deployment-and-Operations]]) **before** switching nameservers.

- **If DNSSEC is currently enabled**: When `dig +short DS example.com` in step 1 returned a value, disable DNSSEC at your registrar (remove DS records) and wait until `dig +short DS example.com` is empty (often 24–48 hours) before switching nameservers.

1. At your registrar, replace all nameservers with only the two Cloudflare nameservers shown on the zone's **Overview**.
2. Wait for **Active** status under **Domains** (up to 24 hours), confirm `dig +short NS example.com` returns only those two nameservers, and verify Universal SSL is active under **SSL/TLS > Edge Certificates** (15 minutes to 24 hours after activation).

## 6. Issue XServer's free SSL via DNS validation

Keeping Proxy enabled, issue origin certificates via XServer's 「他社ネームサーバーでのDNS認証」 (DNS validation for external nameservers), starting with Develop (`dev.example.com`) then Production (`example.com`):

1. In XServer's 「SSL設定」 (SSL settings), select 「ON」 for the host and choose **「他社ネームサーバーでのDNS認証」**.
2. Add **every** shown DNS record to Cloudflare **DNS Records** with Proxy status **DNS only** (including CNAMEs) and TTL Auto (verify `example.com` is not duplicated in the name).
3. Verify both Cloudflare's authoritative nameserver and `1.1.1.1` return the expected values:
   ```bash
   ns=$(dig +short NS example.com | head -1)
   dig +short <type> <name> "@$ns"
   dig +short <type> <name> @1.1.1.1
   ```
4. Click 「ONにする」 in XServer and wait for 「SSL設定」 to show ON (up to ~1 hour).
5. Verify the origin certificate and Full (strict) connectivity (check `www.example.com` too for Production):
   ```bash
   ORIGIN_IP=203.0.113.10
   HOST=dev.example.com
   openssl s_client -connect "$ORIGIN_IP:443" -servername "$HOST" </dev/null 2>/dev/null \
     | openssl x509 -noout -text | grep -E 'Subject:|Issuer:|Not (Before|After)|DNS:'
   curl -sS -o /dev/null -w '%{http_code}\n' --resolve "$HOST:443:$ORIGIN_IP" "https://$HOST/"
   curl -sS -o /dev/null -D - "https://$HOST/" | grep -iE '^(HTTP/|cf-cache-status:)'
   ```
   Expected: `DNS:` includes `$HOST` with future `Not After`, the first `curl` succeeds with no TLS error, and the second returns a non-`52x` status with `cf-cache-status: DYNAMIC` or `BYPASS`.

Keep the validation records afterward and replace them when re-running DNS validation later (see [[Troubleshooting]] if issuance fails).

## 7. Configure origin protection

Generate **distinct values** for Develop and Production (64 hex chars; paste only into the Transform Rule and GitHub Secrets):

```bash
openssl rand -hex 32
```

1. **Create Request Header Transform Rules**: Under **Rules > Overview > Create rule > Request Header Transform Rule**, create and deploy one per environment (Free allows up to 10 active rules per zone):

   | Field | Develop | Production |
   | --- | --- | --- |
   | Rule name | `add-origin-secret-develop` | `add-origin-secret-production` |
   | Expression (Expression Editor) | `(http.host eq "dev.example.com" and ssl)` | `(http.host in {"example.com" "www.example.com"} and ssl)` |
   | Modify request header | Set static | Set static |
   | Header name | `X-Cloudflare-Proxy-Secret` | `X-Cloudflare-Proxy-Secret` |
   | Value | Develop secret | Production secret |

   - Include `www.example.com` in Production (it hits the origin before redirecting 301 to `example.com`). `and ssl` restricts injection to HTTPS requests; `Set static` overwrites spoofed client headers.
2. **Register in GitHub Secrets**: Save the same value as `CLOUDFLARE_PROXY_SECRET` in that environment.

- `delivery` injects the secret's SHA-1 into `{CLOUDFLARE_PROXY_SECRET_SHA1}` in `.htaccess*` and `public/index.php` automatically (never put it in `.env`). **Origin protection activates only after the first deployment writes `.htaccess`.**
- Only `/.well-known/acme-challenge/` is exempt. Because the origin does not verify Access JWTs, **a leaked Develop secret bypasses Access** (see [[Deployment and Operations|Deployment-and-Operations]] for emergency closure and rotation).

## 8. Configure Cloudflare Access

Required for Develop; optional for pre-launch Production (not used in principle for public Production).

1. **Verify Identity Provider and org settings**:
   - Under **Zero Trust > Integrations > Identity providers**, confirm `Cloudflare` is configured with **Restrict to account members** set to **On**.
   - Under **Zero Trust > Access controls > Access settings**, confirm **Return 401 response for non-browser traffic** is **Off** (if shown).
2. **Create the delivery service token**:
   - Under **Zero Trust > Access controls > Service credentials > Service Tokens**, create `my-app-develop-delivery` and save the one-time **Client ID** and **Client Secret** in GitHub's `Develop` Environment secrets (`CLOUDFLARE_ACCESS_CLIENT_ID` / `CLOUDFLARE_ACCESS_CLIENT_SECRET`). Never reuse or mix up Service Tokens with Proxy Secrets.
   - Enable an **Expiring Access Service Token** alert under account **Notifications**.
3. **Create three policies** (**Zero Trust > Access controls > Policies**, default Session duration):

   | Policy name | Action | Include | Require |
   | --- | --- | --- | --- |
   | `my-app-develop-allow` | Allow | Emails: `alice@example.com`, `bob@example.com` | Cloudflare Account Member (leave account ID blank for current account) |
   | `my-app-develop-delivery` | Service Auth | Service Token: `my-app-develop-delivery` | None |
   | `acme-challenge-bypass` | Bypass | Everyone | None |

   - Include combines with OR; Require combines with AND. Emails in Include + account membership in Require enforces "listed email **and** account member" (`acme-challenge-bypass` can be shared with pre-launch Production).
4. **Create the whole-host application** (**Zero Trust > Access controls > Applications > Create new application > Self-hosted and private**):

   | Field | Value |
   | --- | --- |
   | Application name | `my-app-develop` |
   | Session Duration | 24 hours (default; shorten for stricter re-auth) |
   | Public hostname | Subdomain: `dev`, Domain: `example.com`, **Path: empty** |
   | Access policies | `my-app-develop-allow`, `my-app-develop-delivery` |
   | Identity providers | Select `Cloudflare` only |
   | Apply instant authentication | On |
   | 401 Response for Service Auth policies (Additional settings) | **Off** |

   After saving, open "Edit" and verify **Advanced settings > Managed OAuth** is **Off**.
   - **Why Path is empty**: Protects every path including `/up` and static files (never Bypass `/up`; `delivery` checks it with the Service Token).
   - **Why all three 401 settings must stay Off** (Return 401 response for non-browser traffic, 401 Response for Service Auth policies, Managed OAuth): `delivery` expects anonymous requests to redirect to Access login; returning 401 stops deployments.
5. **Protecting a pre-launch Production**: Repeat with Production names (`my-app-production-delivery`, `my-app-production-allow`, `my-app-production`) covering both `example.com` and `www.example.com` (empty Path on both; see [[Deployment and Operations|Deployment-and-Operations]] when making Production public).

## 9. Add the ACME challenge Bypass exception

To allow XServer's routine ACME HTTP-01 SSL auto-renewal on Access-protected hosts, add a dedicated Bypass application strictly for `/.well-known/acme-challenge/*` (not needed for public Production).

Under **Zero Trust > Access controls > Applications > Create new application > Self-hosted and private**:

| Field | Develop | Pre-launch Production |
| --- | --- | --- |
| Application name | `my-app-develop-acme-challenge` | `my-app-production-acme-challenge` |
| Public hostname | `dev.example.com` | `example.com`, `www.example.com` |
| Path | `.well-known/acme-challenge/*` | Same |
| Access policies | `acme-challenge-bypass` (Bypass, Include: Everyone) | Same |

- **Because Bypass disables Access checks and logging completely, restrict it strictly to `.well-known/acme-challenge/*`.** Never Bypass `/.well-known/*`, `/up`, or app routes. Origin-side ACME exemptions are already built into Harnavel.
- **Pre-deploy check**: Run [[Verification Checklist|Verification-Checklist]] items 2-1 and 2-9 across every Access-protected host (including `www.example.com` for pre-launch Production), because `delivery` checks only `HEALTHCHECK_URL`'s host.

## 10. Configure WAF, bots, caching, and visitor IPs

Configure or verify once for the zone:

| Setting | Screen | Value | Kind |
| --- | --- | --- | --- |
| DDoS protection | None | Enabled automatically on all plans | Automatic |
| Cloudflare Free Managed Ruleset | **Security > Settings** (Web application exploits) | **On** (default on Free) | Check |
| Bot Fight Mode | **Security > Settings** (Bot traffic) | **Off** | Set |
| Browser Cache TTL | **Caching > Configuration** | **Respect Existing Headers** (default is 4 hours) | Set |
| Pseudo IPv4 | **Network** | Anything other than "Overwrite Headers" (default Off) | Check |
| Remove visitor IP headers | **Rules > Settings > Managed Transforms** | **Off** | Check |

- **WAF and Bot Fight Mode**: Keep DDoS protection and Free Managed Ruleset On (never disable WAF globally). Keep Bot Fight Mode Off because it can challenge GitHub Actions `curl` checks and cannot be exempted via custom rules. Optional custom WAF or Rate Limiting rules must never block `/.well-known/acme-challenge/*`, `/up`, or deployment probes (XServer's 「WAF設定」 is optional and adds blocks invisible in Cloudflare logs).
- **Caching**: Rely on Cloudflare's default extension-based static caching (including Vite's `/build/assets/`); never add Cache Everything or cache `/up`.
- **Visitor IP restoration**: `public/index.php` adopts `CF-Connecting-IP` only when the secret header matches. Keep `Pseudo IPv4: Overwrite Headers` and `Remove visitor IP headers` off, and do not trust `X-Forwarded-For` or add custom IP middleware.

## 11. Enable DNSSEC (optional)

After the zone is Active, enable **DNS > Settings > Enable DNSSEC**, register the shown DS record at your registrar, and verify:

```bash
dig +short DS example.com
dig +dnssec example.com @1.1.1.1 | grep -E 'flags:'   # flags should include ad
```

## Official manuals

- XServer (Japanese): [free SSL](https://www.xserver.ne.jp/manual/man_server_ssl.php) · [domain settings](https://www.xserver.ne.jp/manual/man_domain_setting.php) · [server cache](https://www.xserver.ne.jp/manual/man_server_cache.php) · [X Accelerator](https://www.xserver.ne.jp/manual/man_server_xaccelerator.php) · [browser cache](https://www.xserver.ne.jp/manual/man_server_expires.php) · [DKIM / DMARC / SPF](https://www.xserver.ne.jp/manual/man_mail_dkim.php)
- Cloudflare: [Full setup](https://developers.cloudflare.com/dns/zone-setups/full-setup/setup/) · [SSL/TLS modes](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/) · [Universal SSL limitations](https://developers.cloudflare.com/ssl/edge-certificates/universal-ssl/limitations/) · [Request Header Transform Rules](https://developers.cloudflare.com/rules/transform/request-header-modification/) · [Zero Trust Access](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/self-hosted-public-app/) · [Service Tokens](https://developers.cloudflare.com/cloudflare-one/access-controls/service-credentials/service-tokens/) · [Bot Fight Mode](https://developers.cloudflare.com/bots/get-started/bot-fight-mode/) · [Default cache behavior](https://developers.cloudflare.com/cache/concepts/default-cache-behavior/)
- GitHub: [Managing environments for deployment](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments)

---

← [[Testing and Quality|Testing-and-Quality]] · [[Deployment and Operations|Deployment-and-Operations]] →
