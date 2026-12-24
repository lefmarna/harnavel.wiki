[[日本語|Cloudflareのセットアップ]] | **English**

This page sets up your domain on Cloudflare and XServer before the first deployment. When you finish, continue to [[Deployment and Operations|Deployment-and-Operations]].

Complete "2. Create a derived app" in [[Getting Started|Getting-Started]] first. If you started developing and already pushed `main`, you can still follow this page as is.

XServer's control panel is in Japanese, so this page gives its labels in Japanese with a translation.

## How it works

Every visitor goes through Cloudflare. The server behind it, XServer, is called the **origin**. XServer checks for a secret header that Cloudflare adds, and answers 403 when it's missing. Develop also asks people to sign in through Cloudflare Access.

| Environment | Cloudflare and the secret header | Cloudflare Access |
| --- | --- | --- |
| Develop | Required | Required |
| Production (before launch) | Required | Optional |
| Production (after launch) | Required | Not used |

[[Architecture and Design|Architecture-and-Design]] has a diagram. [TADR-0019](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0019-cloudflare-in-front-of-xserver.md) explains the reasons.

### Rules to keep

Never change these two settings, during setup or later. Relaxing them even briefly can leak the secret header or allow direct access.

- Keep the DNS records for web traffic **Proxied**
- Keep the encryption mode on **Full (strict)**

### Examples on this page

Replace these with your own values.

| Item | Example |
| --- | --- |
| Production | `example.com` (`www.example.com` redirects to it) |
| Develop | `dev.example.com` |
| XServer IP address | `203.0.113.10` |
| App name | `my-app` |
| Email address a user signs in to Cloudflare with | `alice@example.com` |

## Order of work

**Finish Develop first.** Once Develop is deployed and verified, repeat the per-environment steps for Production. If you use only `main`, set up only Production.

| Step | Scope |
| --- | --- |
| 1. Prepare the accounts | Once |
| 2. Add the domain to XServer | 2-1 and 2-3 once. 2-2 per environment |
| 3. Create DNS records in Cloudflare | Per domain |
| 4. Set up HTTPS | Per domain |
| 5. Switch the nameservers | Per domain |
| 6. Issue the XServer certificate | Per environment |
| 7. Set up the secret header | Per environment |
| 8. Set up Access | Develop, and Production before launch |
| 9. Add an exception for certificate renewal | Each environment that uses Access |
| 10. Check the other settings | Per domain |

If you are moving a site that is already running, read this before step 5.

- **A private site**: Right after the switch, neither Access nor the secret header check is in place. Keep your current restrictions, or [close the deployment target](https://github.com/lefmarna/harnavel/wiki/Deployment-and-Operations#3-5-close-the-deployment-target) before you switch.
- **A public site**: HTTPS may not work until Cloudflare issues its certificate. Switch when traffic is low. If the site already has a valid free SSL certificate from XServer, you can skip step 6.
- **A site whose files you still need**: The first deployment deletes the files that are there now. Copy them somewhere else first.
- **Other sites running on the same domain**, such as `blog.example.com`: In step 3, create a Proxied A record for each of them too. Without one, the site goes down when you switch nameservers. The encryption mode applies to the whole domain, so each site also needs a valid certificate.

## 1. Prepare the accounts

1. Get a domain whose nameservers you can change.
2. Create a Cloudflare account and **turn on two-factor authentication.** If other people need to see Develop, invite them from **Members** as follows.
   - Give them the `Minimal Account Access` role. Anyone who can read your rules can also read the secret header value
   - Turn on **2FA Enforcement** so that every member must use two-factor authentication
3. Open **Zero Trust** in the dashboard, choose a team name, and pick the Free plan. It asks for payment details but doesn't charge you. The team name appears in the sign-in URL (`https://<team-name>.cloudflareaccess.com/`).
4. In your GitHub repository, open **Settings > Environments** and create `Develop` and `Production`. GitHub Free offers environments only for public repositories.

## 2. Add the domain to XServer

### 2-1. Domain and subdomain

Add both in the server panel (サーバーパネル). **Clear** the 「無料独自SSLを利用する」 (use free SSL) checkbox for both. You issue the certificates in step 6.

1. Under 「ドメイン設定」 (domains), add `example.com`.
2. Under 「サブドメイン設定」 (subdomains), add `dev`. Set the document root to `example.com/public_html/dev.example.com`.

A domain can take up to 24 hours to take effect, and a subdomain about half a day. You can go on to step 3 without waiting, as long as both are ready by step 6. You can ignore the 「NS相違」 (nameserver mismatch) label.

You can't use deeper subdomains such as `a.dev.example.com`. Cloudflare's free certificate [doesn't cover them](https://developers.cloudflare.com/ssl/edge-certificates/universal-ssl/limitations/).

### 2-2. Turn off caching

For each environment's domain, turn these off **in this order.**

1. 「サーバーキャッシュ設定」 (server cache)
2. 「Xアクセラレータ」 (X Accelerator)
3. 「ブラウザキャッシュ設定」 (browser cache)

If 1 or 2 is on, XServer can answer without applying access restrictions. Turning on the server cache also turns on X Accelerator, so turn off the server cache first.

### 2-3. Write down these values

- The A record for `example.com` under 「DNSレコード設定」 (DNS records). This is the XServer IP address.
- The MX, SPF, DKIM, and DMARC values. In this guide, the app sends its email through XServer. If you use another email service, you don't need them. Enable DKIM and DMARC under 「DKIM設定」 and 「DMARC設定」 before you copy them.

## 3. Create DNS records in Cloudflare

First, save your current DNS records.

```bash
dig +noall +answer example.com A example.com MX example.com TXT www.example.com A mail.example.com A
```

Add `example.com` on the Free plan from **Domains > Onboard a domain**, and set the DNS records as follows.

| Type | Name | Content | Proxy status |
| --- | --- | --- | --- |
| A | `@` | XServer IP address | **Proxied** |
| A | `www` | XServer IP address | **Proxied** |
| A | `dev` | XServer IP address | **Proxied** |

Add these for email. Without them, messages from the app may be treated as spam. Email can't go through Cloudflare, so set them to DNS only.

| Type | Name | Content | Proxy status |
| --- | --- | --- | --- |
| A | `mail` | XServer IP address | DNS only |
| MX | `@` | `mail.example.com` (use the priority you wrote down) | DNS only |
| TXT | `@`, the DKIM name, `_dmarc` | The SPF, DKIM, and DMARC values you wrote down | DNS only |

- Don't create AAAA records.
- Delete imported records you don't use, such as `*`.

Write down the two nameservers shown. **You switch to them after step 4.**

## 4. Set up HTTPS

| Screen | Setting | Value |
| --- | --- | --- |
| **SSL/TLS > Overview** | Encryption mode | **Full (strict)** under **Custom SSL/TLS** |
| **SSL/TLS > Edge Certificates** | Always Use HTTPS | **On** |

- Any mode other than Full (strict) can send the secret header in plain text or to a fake server.
- Don't create a rule under **Rules** that changes the encryption mode.

Until step 6 is done, the site shows errors such as 526.

## 5. Switch the nameservers

First, confirm that DNSSEC is off.

```bash
dig +short DS example.com
```

If anything appears, turn off DNSSEC at your domain registrar and wait until the output is empty. If you switch while DNSSEC is on, both the site and email stop working.

1. At your registrar, set the nameservers to the two from Cloudflare and nothing else.
2. Wait for the change to take effect. It can take up to 24 hours.

You're done when all three are true.

- **Domains** shows the status **Active**
- `dig +short NS example.com` returns only those two
- **SSL/TLS > Edge Certificates** shows Universal SSL as active (15 minutes to 24 hours after the domain becomes Active)

## 6. Issue the XServer certificate

Issue the certificate through DNS validation and leave the records Proxied.

1. In XServer's 「SSL設定」 (SSL), select the domain and choose 「他社ネームサーバーでのDNS認証」 (DNS validation with another company's nameservers).
2. Add **all** the validation records shown to Cloudflare's DNS. Set Proxy status to **DNS only**.
3. Confirm that the records resolve.
   ```bash
   dig +short <type> <name> @1.1.1.1
   ```
4. In XServer, click 「ONにする」 (turn on) and wait for it to take effect. It can take about an hour.
5. Check the certificate. For Production, check `www.example.com` too.
   ```bash
   ORIGIN_IP=203.0.113.10
   SITE=dev.example.com
   openssl s_client -connect "$ORIGIN_IP:443" -servername "$SITE" </dev/null 2>/dev/null \
     | openssl x509 -noout -text | grep -E 'Not After|DNS:'
   curl -sS -o /dev/null -w '%{http_code}\n' "https://$SITE/"
   ```

It worked if `DNS:` includes `$SITE`, `Not After` is in the future, and `curl` returns anything other than 52x. If it fails, see [Troubleshooting](https://github.com/lefmarna/harnavel/wiki/Troubleshooting#dns-validation-doesnt-issue-a-certificate).

Keep the validation records until the next time you issue a certificate.

## 7. Set up the secret header

1. Generate a secret. **Always use different values for Develop and Production.**
   ```bash
   openssl rand -hex 32
   ```
2. In Cloudflare, create one rule per environment from **Rules > Overview > Create rule > Request Header Transform Rule**.

   | Field | Develop | Production |
   | --- | --- | --- |
   | Name | `add-origin-secret-develop` | `add-origin-secret-production` |
   | Expression | `(http.host eq "dev.example.com" and ssl)` | `(http.host in {"example.com" "www.example.com"} and ssl)` |
   | Action | Set static | Set static |
   | Header name | `X-Cloudflare-Proxy-Secret` | `X-Cloudflare-Proxy-Secret` |
   | Value | The Develop secret | The Production secret |

   Don't remove `and ssl` from the expression. It keeps the secret from being sent over plain HTTP.
3. Save the same value as the secret `CLOUDFLARE_PROXY_SECRET` in the matching GitHub environment.

Keep the secret in those two places only. Don't put it in `.env` or the repository. If it leaks, anyone can reach XServer directly without going through Cloudflare or Access. [[Deployment and Operations|Deployment-and-Operations]] explains what to do if that happens.

XServer starts checking the header after the first deployment.

## 8. Set up Access

Do this for Develop, and for Production if you want to hide it before launch. For Production, replace `develop` with `production` and `Develop` with `Production` in steps 8 and 9. Everything here is under **Zero Trust**.

### 8-1. Check the sign-in method

- **Integrations > Identity providers** lists `Cloudflare` with **Restrict to account members** on. If it's missing, add it with **Add new identity provider**
- **Return 401 response for non-browser traffic** under **Access controls > Access settings** is off

### 8-2. Create a service token for deployment

1. Under **Access controls > Service credentials > Service Tokens**, create `my-app-develop-delivery`. Choose a duration and note when it expires.
2. Save the values shown as secrets in GitHub's `Develop` environment. **Save them in your password manager too.** The Client Secret appears only on this screen, and you need it again for the checks after deployment.
   - Client ID → `CLOUDFLARE_ACCESS_CLIENT_ID`
   - Client Secret → `CLOUDFLARE_ACCESS_CLIENT_SECRET`
3. In your account's **Notifications**, turn on "Expiring Access Service Token Alert". Deployments stop when the token expires.

### 8-3. Create the policies

Create three policies under **Access controls > Policies**. Both environments use `acme-challenge-bypass`, so don't create it a second time.

| Name | Action | Include | Require |
| --- | --- | --- | --- |
| `my-app-develop-allow` | Allow | Emails: `alice@example.com` | Cloudflare Account Member |
| `my-app-develop-delivery` | Service Auth | Service Token: `my-app-develop-delivery` | None |
| `acme-challenge-bypass` | Bypass | Everyone | None |

Use the email address each person signs in to Cloudflare with. To let in more people, add their addresses to Include in `my-app-develop-allow`. If you list them under Require, nobody can get in.

### 8-4. Create the application

Create it from **Access controls > Applications > Create new application > Self-hosted and private**.

| Field | Value |
| --- | --- |
| Application name | `my-app-develop` |
| Public hostname | `dev.example.com`. **Leave Path empty** |
| Access policies | `my-app-develop-allow` and `my-app-develop-delivery` |
| Identity providers | `Cloudflare` only |
| Apply instant authentication | On |
| 401 Response for Service Auth policies | **Off** |

After you create it, open **Advanced settings** on the edit screen and confirm that **Managed OAuth** is off.

- For Production, add both `example.com` and `www.example.com` as public hostnames.
- If any of the 401 settings is on, `delivery` fails its checks.

## 9. Add an exception for certificate renewal

XServer renews certificates through requests to `/.well-known/acme-challenge/`. In each environment that uses Access, create one more application that lets only this path through.

| Field | Value |
| --- | --- |
| Application name | `my-app-develop-acme-challenge` |
| Public hostname | The same hosts as step 8-4 |
| Path | `.well-known/acme-challenge/*` |
| Access policies | `acme-challenge-bypass` only |

**Don't create a Bypass for any other path,** not even `/up`.

Then go through 2-1 and 2-2 in the [[Verification Checklist|Verification-Checklist]]. This confirms that unauthenticated requests are stopped before the first deployment.

## 10. Check the other settings

| Screen | Setting | Value | Reason |
| --- | --- | --- | --- |
| **Security > Settings** | Bot Fight Mode | **Off** | It can block `delivery`'s checks, and you can't add exceptions |
| **Security > Settings** | Cloudflare Free Managed Ruleset | On | Blocks common attacks |
| **Network** | Pseudo IPv4 | Anything but Overwrite Headers | It would change the visitor's IP address |
| **Rules > Settings** | Remove visitor IP headers | Off | The visitor's IP address would never arrive |
| **Caching > Configuration** | Browser Cache TTL | Respect Existing Headers | Uses the app's own settings |

Don't create rules that cache whole pages or `/up`.

Once the nameserver switch is complete, you can turn on DNSSEC under **DNS > Settings** (optional). Register the DS record shown with your domain registrar.

## Where to go next

Continue to "Prepare the first deployment" in [[Deployment and Operations|Deployment-and-Operations]].

## Official documentation

- Cloudflare: [adding a domain](https://developers.cloudflare.com/dns/zone-setups/full-setup/setup/), [encryption modes](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/), [Request Header Transform Rules](https://developers.cloudflare.com/rules/transform/request-header-modification/), [Access applications](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/self-hosted-public-app/), [service tokens](https://developers.cloudflare.com/cloudflare-one/access-controls/service-credentials/service-tokens/), [Bot Fight Mode](https://developers.cloudflare.com/bots/get-started/bot-fight-mode/)
- XServer (in Japanese): [domains](https://www.xserver.ne.jp/manual/man_domain_setting.php), [free SSL](https://www.xserver.ne.jp/manual/man_server_ssl.php), [server cache](https://www.xserver.ne.jp/manual/man_server_cache.php), [X Accelerator](https://www.xserver.ne.jp/manual/man_server_xaccelerator.php), [browser cache](https://www.xserver.ne.jp/manual/man_server_expires.php), [DKIM](https://www.xserver.ne.jp/manual/man_mail_dkim.php)

---

← [[Testing and Quality|Testing-and-Quality]] · [[Deployment and Operations|Deployment-and-Operations]] →
