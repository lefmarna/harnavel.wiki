[[日本語|Cloudflareのセットアップ]] | **English**

How to run Develop and Production on Harnavel's standard setup, **Cloudflare (Free / Zero Trust Free) + XServer**. Start without a Cloudflare account and work down the steps; you finish just before the first deployment. Continue in [[Deployment and Operations|Deployment-and-Operations]] (GitHub secrets, server preparation, first deployment), then check everything with the [[Verification Checklist|Verification-Checklist]].

The reasons for each value and the assumptions delivery relies on are recorded in [docs/infrastructure.md](https://github.com/lefmarna/harnavel/blob/main/docs/infrastructure.md) and [TADR-0019](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0019-cloudflare-in-front-of-xserver.md). This page covers only the procedure.

> XServer's server panel is in Japanese. Its screen and button names are quoted in Japanese, with an English gloss the first time.

## Architecture

```text
Visitor ──HTTPS──▶ Cloudflare ──HTTPS (Full (strict))──▶ XServer (nginx → Apache .htaccess → Laravel)
                  ├ DNS, CDN, WAF, DDoS protection
                  ├ Access (authenticates Develop's users)
                  └ adds the secret header (origin protection)
```

| Environment | Cloudflare proxy | Origin protection | Cloudflare Access |
| --- | --- | --- | --- |
| Local | Not used | Not used | Not used |
| Develop | Required | Required | Required |
| Production (pre-launch) | Required | Required | Optional |
| Production (public) | Required | Required | Not used, in principle |

- **Cloudflare proxy**: web DNS records are always Proxied, so all web traffic goes through Cloudflare.
- **Origin protection**: Cloudflare adds a secret header only to the requests it sends to XServer, and XServer's Apache (`.htaccess`) checks it. Turning on the proxy alone does not stop requests sent straight to XServer's IP address.
- **Cloudflare Access**: people who open Develop sign in with their Cloudflare account.

### Cost

The Cloudflare side uses only the Free plan and the Zero Trust Free plan, at no extra cost. Signing up for Zero Trust Free asks for payment details, but nothing is charged. XServer's fees and the domain's registration and renewal fees are separate.

### Examples on this page

| Use | Host name |
| --- | --- |
| Production | `example.com` |
| Production's alternate host (redirects to `example.com`) | `www.example.com` |
| Develop | `dev.example.com` |
| Mail | `mail.example.com` |

The app is named `my-app`, a user's email address is `alice@example.com`, and XServer's IP address is `203.0.113.10`. Replace them all with your own values.

## Order of work

Build Develop first. After Develop's first deployment and verification, repeat the per-environment steps for Production. Zone-wide settings are made once.

| Step | Work | Scope |
| --- | --- | --- |
| 1 | Prepare the accounts | Once |
| 2 | Set up the domain on XServer and turn off its caches | Per environment |
| 3 | Add the domain to Cloudflare and arrange the DNS records | Zone (records per environment) |
| 4 | Configure SSL/TLS | Zone |
| 5 | Switch the nameservers to Cloudflare | Zone |
| 6 | Issue XServer's free SSL with DNS validation | Per environment |
| 7 | Set up origin protection | Per environment |
| 8 | Set up Cloudflare Access | Develop (optional for pre-launch Production) |
| 9 | Add the ACME challenge exception | Per Access-protected host |
| 10 | Configure WAF, bots, caching, and visitor IPs | Zone |
| 11 | Enable DNSSEC (optional) | Zone |
| — | GitHub secrets, server preparation, first deployment | [Deployment and Operations](https://github.com/lefmarna/harnavel/wiki/Deployment-and-Operations) |
| — | Verification | [Verification Checklist](https://github.com/lefmarna/harnavel/wiki/Verification-Checklist) |

Set the SSL/TLS encryption mode and make the web records Proxied **before** switching the nameservers. Access applications can only be created for domains in an Active zone, so do steps 8 and 9 after the switch, and the first deployment after them.

An app that runs on `main` alone skips the Develop work (the subdomain, the `dev` record and certificate, Develop's Transform Rule and Access, and the `Develop` GitHub environment). Set up Access only to protect a pre-launch Production.

### Migrating an existing site

- **A private site** stays private until Access and origin protection are both in place. Origin protection takes effect when delivery places the new `.htaccess`, so until then keep the existing access restriction or close the origin ("Prepare the server" in [[Deployment and Operations|Deployment-and-Operations]]).
- **A public Production** with a valid XServer free SSL certificate skips step 6. The edge certificate is issued only after the zone becomes Active (15 minutes to 24 hours), and HTTPS can fail until then. Switch when traffic is low.

## 1. Prepare the accounts

### 1-1. XServer and your domain

- Sign up for XServer rental server and make sure you can sign in to the server panel.
- Have your own domain. You do not need to transfer the registrar to Cloudflare; any registrar works as long as you can change the nameservers.
- Check whether the domain uses DNSSEC. If this command prints anything, follow "If DNSSEC is set up" in step 5.

  ```bash
  dig +short DS example.com
  ```

### 1-2. Cloudflare account

1. On the [Cloudflare sign-up page](https://dash.cloudflare.com/sign-up), enter an email address and password and select "Create Account".
2. Open the link in Cloudflare's email to verify the address. If it does not arrive, resend it with "Send verification email" under **Email Address** in **My Profile**. A verified address shows "(verified)".
3. Under **My Profile > Authentication**, select "Set up" in "Two-Factor Authentication".
   - **Security Key Authentication**: register a WebAuthn authenticator. Built-in authenticators that work like passkeys (Touch ID, Windows Hello, and the like) and hardware keys both work. Registering at least two is recommended as a fallback.
   - **Mobile App Authentication**: register an authenticator app.
   - Store the **backup codes** (recovery codes) outside Cloudflare, for example in a password manager. Each code works once. Regenerate them under **Two-Factor Authentication > Manage > Backup codes**.

The Cloudflare account controls DNS, certificates, secrets, and Access, so always set up two-factor authentication. Signing in to the dashboard (set up here) and signing in to Develop through Access (step 8) are different things, but Access also uses the same Cloudflare accounts, so each person's two-factor authentication protects Develop too.

### 1-3. Members and roles

If you manage everything alone, your own account (Super Administrator) is enough. You do not need a separate administrator account.

To add people, select "Invite members" on the account's **Members** page, enter their email addresses and a permission (role), and invite them. An invitation stays "Pending" until the person accepts it with their own Cloudflare account.

| Who | Example role |
| --- | --- |
| Manages everything, including members and billing | Super Administrator - All Privileges. Keep this to as few people as possible |
| Changes settings but not members or billing | Administrator |
| Manages only Zero Trust (Access) | Cloudflare Zero Trust |
| Only views Develop | Minimal Account Access (can view the account and nothing else) |

- People who only view Develop must also be **invited as account members**, to meet the Access rule in step 8. They need no settings access, so invite them with Minimal Account Access.
- Anyone who can view the zone's rules can read the origin secret (step 7). Give settings access only to those who need it.
- A Super Administrator can turn on "2FA Enforcement" to require two-factor authentication from every member.

### 1-4. Zero Trust (Free plan)

1. Open **Zero Trust** in the dashboard.
2. Choose a team name. Access's sign-in page becomes `https://<team-name>.cloudflareaccess.com/` and is visible to anyone. Delivery checks that URL as a name made of lowercase letters, digits, and hyphens, so use that form and keep internal information out of it. You can look it up later under **Zero Trust > Settings**.
3. Choose the **Zero Trust Free** plan and finish by entering payment details (Free is not charged).

### 1-5. GitHub repository and environments

1. Prepare the derived app's repository ([[Getting Started|Getting-Started]]).
2. In the repository's **Settings > Environments**, select "New environment", enter `Develop`, and select "Configure environment". Create `Production` the same way. The delivery workflow uses these two names.
3. Add secrets as their values come up in steps 7 and 8 of this page, and the rest in [[Deployment and Operations|Deployment-and-Operations]].

On GitHub Free, environments are available only to public repositories. A private repository needs a paid GitHub plan to use them.

## 2. Set up the domain on XServer

### 2-1. Add the domain and subdomain

1. In the server panel's 「ドメイン設定」 (domain settings), select 「ドメインを追加」 (add domain) and enter `example.com`. Clear 「無料独自SSLを利用する」 (use free SSL) and select 「追加する」 (add). Step 6 issues SSL with DNS validation.
2. In 「サブドメイン設定」 (subdomain settings), choose `example.com` and add `dev` with 「サブドメインを追加」 (add subdomain). Choose `example.com/public_html/dev.example.com` as the document root, and clear 「無料独自SSLを利用する」 here too.
3. Changes take time to apply (XServer's manual says a few hours to 24 hours for a domain and about half a day for a subdomain). While the nameservers are not XServer's, the domain list shows 「NS相違」 (nameserver mismatch); that is expected when you use another provider's nameservers.

- Make Develop a first-level subdomain such as `dev.example.com`. Cloudflare Free's Universal SSL covers only the zone apex (`example.com`) and first-level subdomains (`www.example.com`, `dev.example.com`); deeper names such as `a.dev.example.com` are not covered.
- Develop's directory sits inside Production's deploy directory. The template's delivery excludes this directory (`dev.example.com`) so Production's deployments do not delete it.

### 2-2. Turn off XServer's caches

For each of `example.com` and `dev.example.com` (every entry that appears separately in the list), set these in order.

| Order | Server panel screen | Setting |
| --- | --- | --- |
| 1 | 「サーバーキャッシュ設定」 (server cache) | OFF |
| 2 | 「Xアクセラレータ」 (X Accelerator) | 「OFF」 |
| 3 | 「ブラウザキャッシュ設定」 (browser cache) | 「OFF」 |

- **Server cache and X Accelerator**: XServer warns that this cache may serve content without passing the access restrictions in `.htaccess`. Harnavel's origin protection lives in `.htaccess`, so both are turned off. Turning the server cache on also turns X Accelerator on, so turn the server cache off first. Cloudflare caches static files instead.
- The template's `.htaccess` contains the line XServer writes when its cache is turned off (`SetEnvIf Request_URI ".*" Ngx_Cache_NoCacheMode`), so the caches stay off when a deployment replaces `.htaccess`.
- **Browser cache**: a feature separate from Cloudflare's CDN. XServer adds Expires and Cache-Control (up to 7 days) to static responses, which keeps files without a hash (favicon, Open Graph image, and so on) for a long time, and Cloudflare follows those values too. Turn it off and let the app (`.htaccess` and Laravel's response headers) decide cache lifetimes.

### 2-3. Note the values you will move to Cloudflare

- **XServer's IP address**: in 「DNSレコード設定」 (DNS records), read the value of the A record for `example.com`. Cloudflare's A records and this guide's check commands use it.
- **Mail DNS records** (if you use XServer's mail): from the same 「DNSレコード設定」, note the MX record and the SPF TXT record (the value starting with `v=spf1`).
  - **DKIM**: turn the domain ON in 「DKIM設定」 (DKIM settings), then check the record to add to DNS with ［表示］ (show) in 「DKIM設定一覧」 (DKIM list).
  - **DMARC**: set the policy and the report address in 「DMARC設定」 (DMARC settings), then check the DNS record it creates (the `_dmarc` TXT record). XServer's manual recommends starting with the policy 「何もしない」 (do nothing) while receiving reports, and tightening it once you know nothing breaks. The report address becomes public in DNS.

The values differ per server, so always use what your own server panel shows.

## 3. Add the domain to Cloudflare

### 3-1. Record the current DNS records

After the nameserver switch, the current DNS service's records stop being used. Before switching, save the record list from your registrar's or DNS provider's dashboard, and record the main names with `dig` as well.

```bash
dig +noall +answer example.com A example.com AAAA example.com MX example.com TXT \
  www.example.com A dev.example.com A mail.example.com A _dmarc.example.com TXT
```

Record the DKIM name you found in XServer's 「DKIM設定一覧」 the same way.

### 3-2. Add the domain

1. On the account's **Domains** page, select "Onboard a domain", enter the apex (`example.com`), and select "Continue".
2. Choose the **Free** plan.
3. Cloudflare reads the current DNS records and lists them in **DNS Records**.

### 3-3. Arrange the DNS records

Compare the imported list with what you recorded in 3-1 and the XServer values from 2-3, and bring it into this form.

| Type | Name | Content | Proxy status | TTL | Use |
| --- | --- | --- | --- | --- | --- |
| A | `example.com` (`@`) | XServer's IP address | Proxied | Auto | Production |
| A | `www` | XServer's IP address | Proxied | Auto | Production's alternate host |
| A | `dev` | XServer's IP address | Proxied | Auto | Develop |
| A | `mail` | XServer's IP address | DNS only | Auto | Mail (target of MX) |
| MX | `example.com` (`@`) | `mail.example.com` (same priority as XServer's MX) | DNS only | Auto | Receiving mail |
| TXT | `example.com` (`@`) | XServer's SPF value (starts with `v=spf1`) | DNS only | Auto | SPF |
| TXT | The name shown in 「DKIM設定一覧」 | The value shown | DNS only | Auto | DKIM |
| TXT | `_dmarc` | The value 「DMARC設定」 created | DNS only | Auto | DMARC |

- **Web records (A, AAAA, CNAME) are Proxied from the start** and never switch to DNS only later, not even to issue or renew SSL. A Proxied record's TTL is fixed at Auto (300 seconds).
- **Do not create AAAA records.** It is not confirmed that XServer serves over IPv6.
- **The mail host is DNS only.** Cloudflare's proxy relays only web traffic, so mail stops arriving if MX points to a Proxied name. That is why MX points to the DNS-only `mail.example.com` rather than `example.com`. MX and TXT records cannot be Proxied.
- Copy the MX priority and the SPF, DKIM, and DMARC values exactly as XServer shows them. If you do not use XServer's mail, skip the mail rows.
- Delete web records that are not in the table and not in use (such as the wildcard `*` XServer creates by default).
- A DNS-only record reveals XServer's IP address. Origin protection in step 7 refuses direct requests to XServer.

When the list is in order, continue. Cloudflare shows the two nameservers it assigned, but switch them only after step 4.

## 4. Configure SSL/TLS

Both legs of the connection use HTTPS: visitor to Cloudflare (the **edge certificate**) and Cloudflare to XServer (the **origin certificate**).

| Leg | Certificate | Issuance and renewal |
| --- | --- | --- |
| Visitor → Cloudflare | Cloudflare's Universal SSL | Cloudflare, automatically |
| Cloudflare → XServer | XServer's free SSL (無料独自SSL) | Issued in step 6, then renewed automatically by XServer |

Under Full (strict), Cloudflare validates XServer's certificate (unexpired, issued by a publicly trusted CA, matching host name).

Set these for the zone.

| Setting | Screen | Value |
| --- | --- | --- |
| SSL/TLS encryption mode | **SSL/TLS > Overview** | Choose "Custom SSL/TLS", then **Full (strict)** |
| Always Use HTTPS | **SSL/TLS > Edge Certificates** | On |
| Universal SSL | **SSL/TLS > Edge Certificates** | Keep enabled (on automatically with Free) |
| Rules that change the encryption mode | **Rules > Overview** | Do not create any |

- **Why pin Full (strict)**: Flexible sends requests to XServer over plain HTTP, and Full does not validate the certificate, so neither protects the origin secret. Set it explicitly under "Custom SSL/TLS" instead of the default "Automatic SSL/TLS".
- **Why Always Use HTTPS**: the secret is added only to HTTPS requests, so a request that reaches the origin over HTTP is refused with 403 before any redirect. Cloudflare redirects to HTTPS first.
- **Rules that change the encryption mode**: the SSL setting of Configuration Rules can override the mode per host. Do not create such rules for the Develop or Production hosts.
- **Without a valid origin certificate, Full (strict) cannot serve the site** (Cloudflare returns errors such as 526). In a new environment this is normal until step 6. You do not need to switch the proxy to DNS only or lower the mode.

## 5. Switch the nameservers to Cloudflare

### If DNSSEC is set up

If `dig +short DS example.com` in 1-1 returned a value, turn off DNSSEC at the registrar (delete the DS record) before switching. Wait until the DS record's TTL expires (often 24–48 hours) and `dig +short DS example.com` returns nothing, then switch. Switching with the DS record still in place makes the name unresolvable for validating DNS resolvers. You can enable DNSSEC on Cloudflare in step 11 after the switch.

### Switch

1. Read the two Cloudflare nameservers on the zone's **Overview**.
2. In your registrar's dashboard, replace the domain's nameservers with exactly those two names. Leave no other nameservers.
3. Wait for the registrar to apply it (up to 24 hours). You can ask for an earlier check from the zone's **Overview**.
4. On the **Domains** page, confirm the domain's status is **Active**.

```bash
dig +short NS example.com
```

Expected: only the two Cloudflare nameservers shown on Overview.

Once Active, web traffic goes through Cloudflare. In **SSL/TLS > Edge Certificates**, confirm the Universal SSL certificate is active (it is issued 15 minutes to 24 hours after the zone becomes Active). In a new environment, HTTPS through Cloudflare fails with 526 or similar until step 6 issues the origin certificate.

## 6. Issue XServer's free SSL with DNS validation

Keep the proxy on and issue the origin certificate with XServer's 「他社ネームサーバーでのDNS認証」 (DNS validation for another provider's nameservers). Do this for `example.com` and for `dev.example.com` (Develop first).

1. Open 「SSL設定」 (SSL settings) in the server panel.
2. Select the settings button to the right of the domain or subdomain and choose 「ON」.
3. Choose 「他社ネームサーバーでのDNS認証」 as the validation method.
4. Read the DNS records XServer shows for validation (type, name, value). **If it shows more than one, add all of them.** Always use the name, type, and value from this screen.
5. In Cloudflare's **DNS Records**, select "Add record" and add each one as shown.
   - Set Proxy status to **DNS only** (TXT records are always DNS only; if a CNAME is shown, do not make it Proxied either). Auto TTL is fine.
   - When you enter a full host name in Name, Cloudflare shows it without the trailing `example.com`. Make sure `example.com` does not end up twice.
6. Confirm the authoritative DNS (Cloudflare) answers it. Replace `<type>` and `<name>` with what XServer shows.

   ```bash
   ns=$(dig +short NS example.com | head -1)
   dig +short <type> <name> "@$ns"
   dig +short <type> <name> @1.1.1.1
   ```

   Expected: both return the value XServer showed.
7. Back in XServer, select 「ONにする」 (turn on) to run the validation and issuance.
8. Confirm the entry appears in the 「SSL設定」 list and is ON. It can take up to about an hour to apply.
9. Check XServer's origin certificate. The IP address is the one you noted in 2-3.

   ```bash
   ORIGIN_IP=203.0.113.10
   HOST=dev.example.com
   openssl s_client -connect "$ORIGIN_IP:443" -servername "$HOST" </dev/null 2>/dev/null \
     | openssl x509 -noout -text | grep -E 'Subject:|Issuer:|Not (Before|After)|DNS:'
   curl -sS -o /dev/null -w '%{http_code}\n' --resolve "$HOST:443:$ORIGIN_IP" "https://$HOST/"
   ```

   Expected: the certificate's names (`DNS:` lines) include `$HOST`, and the expiry (Not After) is in the future. `curl` prints an HTTP status without a certificate error (the status itself does not matter yet). For Production, check `www.example.com` too.
10. Check that HTTPS through Cloudflare works under Full (strict).

    ```bash
    curl -sS -o /dev/null -D - "https://$HOST/" | grep -iE '^(HTTP/|cf-cache-status:)'
    ```

    Expected: `cf-cache-status` is `DYNAMIC` or `BYPASS`, and the status is not a `52x` (`520`–`527`). The request reached the origin (the status itself can be XServer's default page, a `403`, or similar).

XServer's manual does not say how to handle the validation records afterwards. Keep them, and replace them with the values XServer shows the next time you validate by DNS.

If issuance fails, see "SSL cannot be issued with DNS validation" in [[Troubleshooting]].

## 7. Set up origin protection

Proxied records hide XServer's IP address, but anyone who learns it can reach XServer directly. Harnavel has Cloudflare add the secret header `X-Cloudflare-Proxy-Secret` to the requests it sends to XServer, and Apache checks it, so only application traffic that passed through your own zone is accepted.

### 7-1. Generate the secrets

Generate a **different value** for Develop and for Production.

```bash
openssl rand -hex 32
```

Paste the 64 characters only into the two places in 7-2 and 7-3. Do not keep them in files, chats, or issues. You never need the same value again; to change it, generate a new one.

### 7-2. Create the Transform Rules

In **Rules > Overview**, select "Create rule" > "Request Header Transform Rule" and create one rule per environment.

| Field | Develop | Production |
| --- | --- | --- |
| Rule name | `add-origin-secret-develop` | `add-origin-secret-production` |
| When incoming requests match (enter in the Expression Editor) | `(http.host eq "dev.example.com" and ssl)` | `(http.host in {"example.com" "www.example.com"} and ssl)` |
| Modify request header | Set static | Set static |
| Header name | `X-Cloudflare-Proxy-Secret` | `X-Cloudflare-Proxy-Secret` |
| Value | Develop's secret | Production's secret |

Select "Deploy".

- **Hosts**: every web host of the environment. Production includes `www.example.com`, because requests for `www` reach the origin before it redirects them to `example.com`.
- **`ssl`**: the header is added only to requests that are HTTPS from the visitor to Cloudflare. Full (strict) from step 4 encrypts the leg from Cloudflare to XServer, so never lower it.
- **Set static** overrides a header of the same name. If a client sends that header itself, Cloudflare replaces it with the right value.
- The Free plan allows up to 10 active Transform Rules; this needs one per environment.

### 7-3. Add it to GitHub

In the repository's **Settings > Environments**, open the environment and, under "Environment secrets", select "Add Secret" to store the same value as `CLOUDFLARE_PROXY_SECRET`.

### 7-4. How it works, and caveats

- Delivery embeds the secret's SHA-1 into `{CLOUDFLARE_PROXY_SECRET_SHA1}` in `.htaccess` and `public/index.php`. Do not edit that string by hand, put the secret in Laravel's `.env`, or write your own middleware.
- `.htaccess.develop` is deployed to Develop as `.htaccess`; `.htaccess` is for Production. Both check allowed hosts, refuse dotfiles, redirect to HTTPS, route into `public/`, check the secret, and carry the line that keeps XServer's cache off. The Production file also redirects `www.example.com` to `example.com`.
- `public/.htaccess` redirects direct requests for `/public/...` to the URL without `public` (308), so every request passes the root `.htaccess` host check and normalization.
- **Origin protection takes effect when delivery deploys the new `.htaccess`.** Until then, the origin answers as it did before.
- Only the ACME challenge path (`/.well-known/acme-challenge/`) is exempt from the check, so certificates can renew (step 9).
- Shared hosting offers no network-level protection such as IP filtering; this protection works at the HTTP level. The origin also does not validate Access credentials, so **a leaked Develop secret bypasses Access.** Handling a leak and rotating secrets are in [[Deployment and Operations|Deployment-and-Operations]].
- The design decisions are in [TADR-0019](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0019-cloudflare-in-front-of-xserver.md).

## 8. Set up Cloudflare Access

Required for Develop. Use the same steps to protect a pre-launch Production (see below). Public Production does not use it.

### 8-1. Check the login method (identity provider)

Confirm "Cloudflare" is listed under **Zero Trust > Integrations > Identity providers**. A newly created Zero Trust organization has it already.

| Setting | Value |
| --- | --- |
| Identity provider | Cloudflare |
| Restrict to account members | On |

If it is missing, select "Add new identity provider", choose "Cloudflare", turn "Restrict to account members" on, and select "Save". If it is present, open it and confirm the option is on. With it on, only members of your Cloudflare account (1-3) can sign in this way. You do not need an external identity provider.

### 8-2. Check the organization settings

In **Zero Trust > Access controls > Access settings**, confirm "Return 401 response for non-browser traffic" is off (it sits under "Cloudflare One Client authentication" and appears only when Cloudflare One Client authentication is enabled).

### 8-3. Create the service token for delivery

These are the credentials GitHub Actions uses to check an environment behind Access.

1. In **Zero Trust > Access controls > Service credentials > Service Tokens**, select "Create Service Token".
2. Name it `my-app-develop-delivery`, choose an expiry in "Service Token Duration", and select "Generate token".
3. Store the **Client ID** and **Client Secret** right away as Environment secrets of the `Develop` environment on GitHub. **This is the only time the Client Secret is shown.** If you also use it for local checks ([[Verification Checklist|Verification-Checklist]]), keep it in a password manager.

   | Secret | Value |
   | --- | --- |
   | `CLOUDFLARE_ACCESS_CLIENT_ID` | Client ID |
   | `CLOUDFLARE_ACCESS_CLIENT_SECRET` | Client Secret |

4. To notice expiry, select "Add" under the account's **Notifications** and create an "Expiring Access Service Token" notification (it arrives a week before expiry).

**The service token and the proxy secret serve different purposes.** The service token proves the delivery workflow's identity to Cloudflare Access. The proxy secret (step 7) proves to XServer that a request passed through your zone. Never reuse one for the other; manage them separately.

### 8-4. Create the policies

In **Zero Trust > Access controls > Policies**, select "Add a policy" and create these.

| Policy name | Action | Include | Require |
| --- | --- | --- | --- |
| `my-app-develop-allow` | Allow | Emails: `alice@example.com`, `bob@example.com` | Cloudflare Account Member (leave the account ID empty for the current account) |
| `my-app-develop-delivery` | Service Auth | Service Token: `my-app-develop-delivery` | None |
| `acme-challenge-bypass` | Bypass | Everyone | None |

- Conditions in Include are joined with OR, and Require with AND. With the addresses in Include and account membership in Require, only people who use a listed address **and** are members of this account get through. Putting both in Include makes an OR condition and loosens the restriction.
- Keep Session duration at the default ("Same as application session timeout").
- `acme-challenge-bypass` is used in step 9. It does not depend on the environment, so Develop and Production can share it.

### 8-5. Create the application

In **Zero Trust > Access controls > Applications**, select "Create new application", then "Self-hosted and private".

| Field | Value |
| --- | --- |
| Application name | `my-app-develop` |
| Session Duration | 24 hours (default). How often users must sign in again; shorter is stricter |
| Public hostname ("Add public hostname") | Subdomain: `dev`, Domain: `example.com`, Path: empty |
| Access policies | `my-app-develop-allow`, `my-app-develop-delivery` |
| Identity providers | Select Cloudflare only |
| Apply instant authentication | On |
| 401 Response for Service Auth policies (Additional settings) | Off |

After "Create", open the application's "Edit" and confirm **Managed OAuth** under **Advanced settings** is off.

- **Why the Path is empty**: the whole host is covered, every path including `/up` and static files. Never Bypass `/up`; delivery checks `/up` with the service token.
- **Apply instant authentication**: there is only one login method, so users skip the method chooser and go straight to the Cloudflare sign-in.
- **The three settings kept off** (Return 401 response for non-browser traffic, 401 Response for Service Auth policies, Managed OAuth): the delivery workflow checks that anonymous requests are redirected to Access's sign-in page (`https://<team-name>.cloudflareaccess.com/…`). Each of these settings replaces that redirect with a 401 for some requests, and delivery would stop.

### 8-6. Protecting a pre-launch Production

Repeat the same steps with Production's values.

- Service token: `my-app-production-delivery`, stored in the `Production` environment's secrets.
- Policies: `my-app-production-allow` (Allow) and `my-app-production-delivery` (Service Auth).
- Application: `my-app-production`, with two public hostnames, `example.com` and `www.example.com` (both with an empty Path).

Switching to public is described in "Making a pre-launch Production public" in [[Deployment and Operations|Deployment-and-Operations]].

## 9. Add the ACME challenge exception

XServer's free SSL renews through the ACME HTTP-01 challenge. The certificate authority fetches `http://<host>/.well-known/acme-challenge/<token>` without signing in, so on Access-protected hosts this path alone is exempted.

In **Zero Trust > Access controls > Applications**, select "Create new application" > "Self-hosted and private", once per Access-protected host.

| Field | Develop | Pre-launch Production |
| --- | --- | --- |
| Application name | `my-app-develop-acme-challenge` | `my-app-production-acme-challenge` |
| Public hostname | Subdomain: `dev`, Domain: `example.com` | `example.com` and `www.example.com` |
| Path | `.well-known/acme-challenge/*` (`/.well-known/acme-challenge/*` in the URL) | Same |
| Access policies | `acme-challenge-bypass` (Bypass, Include: Everyone) | Same |

- The application with the more specific path wins, and it inherits nothing from the whole-host application. So only this path leaves Access; every other path stays protected.
- Bypass removes all Access controls and is not logged. Use it only for ACME challenges; never Bypass all of `/.well-known/*`, `/up`, or regular pages and APIs, and add no other per-path applications or public exceptions.
- A public Production without Access does not need this application.

Harnavel already implements the following; you add nothing yourself.

- The ACME challenge path is exempt from the origin's secret check.
- It is excluded from Laravel's internal routing (the rewrite into `public/`).
- It is excluded from origin-side normalization that would get in the way, such as the `www`-to-apex and HTTPS redirects.
- Delivery's rsync never deletes `/.well-known/acme-challenge/`.

### Check

After step 9, and before the first deployment, run 2-1 and 2-9 of the [[Verification Checklist|Verification-Checklist]] on every Access-protected host (including `www.example.com` for a pre-launch Production). Delivery checks only `HEALTHCHECK_URL`'s host. Check the ACME path after the first deployment with "ACME challenge path" in the same checklist.

## 10. Configure WAF, bots, caching, and visitor IPs

Zone-wide; set once.

| Setting | Screen | Value | Kind |
| --- | --- | --- | --- |
| DDoS protection | None | On automatically on every plan | Automatic (nothing to do) |
| Cloudflare Free Managed Ruleset | **Security > Settings** (filter by "Web application exploits") | On. It is deployed by default on Free plans; turn it on if it is off | Check |
| Bot Fight Mode | **Security > Settings** (filter by "Bot traffic") | Off | Set |
| Browser Cache TTL | **Caching > Configuration** | Respect Existing Headers (default is 4 hours) | Set |
| Pseudo IPv4 | **Network** | Anything but "Overwrite Headers" (keep the default Off) | Check |
| Remove visitor IP headers | "Managed Transforms" tab in **Rules > Settings** | Off | Check |

### WAF and DDoS protection

- DDoS protection and the Free Managed Ruleset work without configuration. Do not turn off the WAF as a whole for ACME or GitHub Actions.
- **Why Bot Fight Mode is off**: it can challenge automated requests such as delivery's checks (`curl` from GitHub Actions), and WAF custom rules and similar cannot exempt them.
- **WAF Custom Rules and Rate Limiting Rules are optional, per app** (Free allows 5 WAF custom rules and 1 rate limiting rule). Without concrete requirements, create none. If you add some, keep `/.well-known/acme-challenge/*`, `/up`, and delivery's checks out of their block and challenge actions.
- **XServer's 「WAF設定」 (WAF settings) is not part of Harnavel's required setup.** Cloudflare's WAF inspects requests at the edge, while XServer's inspects requests that reached XServer. They can be combined, but requests XServer's WAF blocks never appear in Cloudflare's logs, which adds a place to look for false positives.

### Caching

- By default, Cloudflare decides by file extension and caches only static files (JS, CSS, images, fonts, and so on); it does not cache HTML or JSON. Vite's hashed files (`/build/assets/`) are cached under these defaults, and their names change with every build, so stale copies do not linger.
- Laravel's dynamic responses (pages, `/up`) have no extension and are not cached; their `cf-cache-status` is `DYNAMIC`. Do not create rules that cache whole pages (so-called Cache Everything); responses that depend on a session or sign-in could reach other people.
- Never make `/up` cacheable. Delivery's health check treats an `/up` answered from cache as a failure.
- **Why Respect Existing Headers**: with the default 4 hours, Cloudflare rewrites the browser cache lifetime. Change it so the app's response headers apply as they are.
- App-specific Cache Rules, for images and the like, are optional. If you add any, keep HTML, `/up`, and `/.well-known/acme-challenge/*` out of them.

### Visitor IPs

Through Cloudflare, XServer sees Cloudflare's edge IP address as the client. Harnavel's `public/index.php` uses Cloudflare's `CF-Connecting-IP` as the visitor's address only for requests whose secret header matches. Rate limits and logs use that address.

- **Pseudo IPv4's "Overwrite Headers"** replaces `CF-Connecting-IP` with an IPv4 address that is not the visitor's, so do not use it.
- **"Remove visitor IP headers"** removes `CF-Connecting-IP`; with it on, rate limits would count Cloudflare's edges.
- Do not add settings that trust `X-Forwarded-For` or similar headers unconditionally, or your own middleware to restore the IP address.

## 11. Enable DNSSEC (optional)

Harnavel does not need DNSSEC to work. If you use it, set it up after the zone is Active.

1. In the zone's **DNS > Settings**, select "Enable DNSSEC".
2. Register the DS record values it shows in your registrar's dashboard.
3. Confirm they took effect.

   ```bash
   dig +short DS example.com
   dig +dnssec example.com @1.1.1.1 | grep -E 'flags:'
   ```

   Expected: the first returns the DS values Cloudflare showed, and the second's `flags:` include `ad`.

## Next

Prepare GitHub secrets, the server's `.env`, and the rest, then deploy for the first time → [[Deployment and Operations|Deployment-and-Operations]]

## Official documentation consulted

- XServer: [free SSL](https://www.xserver.ne.jp/manual/man_server_ssl.php), [domain settings](https://www.xserver.ne.jp/manual/man_domain_setting.php), [subdomain settings](https://www.xserver.ne.jp/manual/man_domain_subdomain_setting.php), [server cache](https://www.xserver.ne.jp/manual/man_server_cache.php), [X Accelerator](https://www.xserver.ne.jp/manual/man_server_xaccelerator.php), [browser cache](https://www.xserver.ne.jp/manual/man_server_expires.php), [DKIM](https://www.xserver.ne.jp/manual/man_mail_dkim.php), [DMARC](https://www.xserver.ne.jp/manual/man_mail_dmarc.php), [SPF](https://www.xserver.ne.jp/manual/man_mail_spf.php), [WAF](https://www.xserver.ne.jp/manual/man_server_waf.php) (all in Japanese)
- Cloudflare: [Create an account](https://developers.cloudflare.com/fundamentals/account/create-account/), [Two-factor authentication](https://developers.cloudflare.com/fundamentals/user-profiles/2fa/), [Member roles](https://developers.cloudflare.com/fundamentals/manage-members/roles/), [Full setup](https://developers.cloudflare.com/dns/zone-setups/full-setup/setup/), [Proxy status](https://developers.cloudflare.com/dns/proxy-status/), [DNSSEC](https://developers.cloudflare.com/dns/dnssec/), [Universal SSL limitations](https://developers.cloudflare.com/ssl/edge-certificates/universal-ssl/limitations/), [Encryption modes](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/), [Always Use HTTPS](https://developers.cloudflare.com/ssl/edge-certificates/additional-options/always-use-https/), [Request Header Transform Rules](https://developers.cloudflare.com/rules/transform/request-header-modification/), [Managed Transforms](https://developers.cloudflare.com/rules/transform/managed-transforms/reference/), [Pseudo IPv4](https://developers.cloudflare.com/network/pseudo-ipv4/), [Zero Trust setup](https://developers.cloudflare.com/cloudflare-one/setup/), [Cloudflare as identity provider](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/cloudflare/), [Self-hosted application](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/self-hosted-public-app/), [Application paths](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/app-paths/), [Access policies](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/), [Service tokens](https://developers.cloudflare.com/cloudflare-one/access-controls/service-credentials/service-tokens/), [Managed OAuth](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/managed-oauth/), [Session management and 401 settings](https://developers.cloudflare.com/cloudflare-one/access-controls/access-settings/session-management/), [Get started with WAF](https://developers.cloudflare.com/waf/get-started/), [Bot Fight Mode](https://developers.cloudflare.com/bots/get-started/bot-fight-mode/), [Default cache behavior](https://developers.cloudflare.com/cache/concepts/default-cache-behavior/), [Browser Cache TTL](https://developers.cloudflare.com/cache/how-to/edge-browser-cache-ttl/)
- Let's Encrypt: [Challenge Types](https://letsencrypt.org/docs/challenge-types/)
- GitHub: [Managing environments for deployment](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments)
