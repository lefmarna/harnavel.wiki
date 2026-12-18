[[日本語|同梱機能とカスタマイズ]] | **English**

This page summarizes what Harnavel ships out of the box, its application-layer security baseline, shared-hosting design constraints, and what a derived app replaces or implements itself. (For the full multi-layer security picture including Cloudflare and CI/CD, see [[Architecture and Design|Architecture-and-Design]].)

## What ships vs. what your app owns

- **Ready to use out of the box**: Authentication flows (email verification, passkeys, Google sign-in), account settings pages, account takeover defenses and encrypted Inertia browser history, baseline security headers, boot and runtime safety guards, server-side SEO metadata, error pages, daily request-correlated logs, Discord alerts, and daily cleanup.
- **Replaced or implemented by the derived app**: Domain models, screens, and copy; branding assets (logo, icons, Open Graph image); domain configuration; localization if needed (bundled UI copy is Japanese; [TADR-0011](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0011-copy-management-without-internationalization.md)); and app-specific extensions such as custom scheduled tasks, relaxed CSP rules (external forms or iframes), or API token revocation if you issue API tokens.

## Authentication and account settings

Built on Laravel Fortify with modern sign-in options and account management flows.

| Feature | Details |
| --- | --- |
| Registration, sign-in, sign-out | Every sign-in is remembered |
| Password reset | Via a signed email link; returns the same response for unknown addresses to prevent account enumeration |
| Email verification | Only verified accounts can access the dashboard |
| Passkeys (WebAuthn) | Built on Fortify passkeys and `@laravel/passkeys` alongside passwords and Google (also serves `/.well-known/passkey-endpoints`); adding one requires a verified email, and registration/deletion lock the user row to avoid races with session revocation ([TADR-0013](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0013-passkey-credentials.md), [TADR-0016](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0016-account-takeover-defenses.md)) |
| Google sign-in and linking | The button appears only when `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` are set |

- TOTP two-factor authentication is not enabled.
- **Password policy**: Requires 8–64 printable ASCII characters without spaces and rejects compromised passwords (breach lookups fail open during third-party outages; [TADR-0002](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0002-password-validation.md)).
- **Unverified-address squatting defense**: When the rightful owner of an unverified email proves ownership via Google link or password reset, Harnavel wipes the registrant's password, passkeys, Google link, and sessions rather than merging accounts ([TADR-0016](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0016-account-takeover-defenses.md)).
- **Multi-layer rate limiting**: Covers sign-in (per IP+account attempts per minute plus per-account failed attempts per hour across distributed IPs), passkeys (per credential+IP and per IP), verification resends (per minute and per hour), password confirmation (dedicated `confirm-password` limiter), registration, password reset/update, email changes, and Google callback/linking (`app/Providers/FortifyServiceProvider.php`, `routes/settings.php`). `RouteProtectionTest` verifies that every state-changing route passes through auth/guest checks or rate limiting.

### Enabling Google sign-in (optional)

Create an OAuth client in Google Cloud, register `<APP_URL>/auth/google/callback` as an authorized redirect URI, and add the keys to `.env`:

```dotenv
GOOGLE_CLIENT_ID=...
GOOGLE_CLIENT_SECRET=...
```

`GOOGLE_REDIRECT_URI` works with its `.env.example` default (`${APP_URL}/auth/google/callback`). Locally, each worktree has a distinct port in `APP_URL`, so register the URI for each worktree you test with.

### Settings pages

| Page | Capabilities |
| --- | --- |
| Profile (`/settings/profile`) | Change name and email address, delete account |
| Security (`/settings/security`) | Change password, add/remove passkeys, unlink Google, sign out other devices |
| Appearance (`/settings/appearance`) | Light / dark / system |

- Opening Profile or Security requires identity confirmation (password re-entry, or Google re-authentication for passwordless accounts) and rotates the session ID upon confirmation.
- A new email address takes effect only after opening the signed link mailed to it; the previous address receives a notice.
- Changing the password, adding a passkey, and linking Google each send a security notice email.

## Application security baseline

### Account takeover defenses and browser history protection

- **Session and remember-cookie revocation**: Resetting or changing the password, deleting a passkey, unlinking Google, or signing out other devices advances the user's session generation and revokes all prior sessions and remember cookies (see [TADR-0016](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0016-account-takeover-defenses.md) for accepted risks). Because the template revokes web sessions only, derived apps issuing API tokens must revoke them on the same events.
- **Inertia encrypted browser history**: `config/inertia.php` enables `history.encrypt = true`, and logout, account deletion, and revoked-session rejection clear history (`BrowserHistoryTest`) to curb Back-button disclosure on shared devices (if the first request after revocation is a JSON request, already-viewed pages can still redraw until the next navigation; [TADR-0016](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0016-account-takeover-defenses.md)).

### Security headers

Baseline headers (restrictive CSP such as `frame-ancestors 'none'`, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, and `Referrer-Policy: strict-origin-when-cross-origin`) are enforced across static files, maintenance pages, and pre-boot PHP errors via `public/.htaccess` and `public/index.php` (`header_register_callback`, which also strips `X-Powered-By` on PHP responses). On top of that baseline, the `AddSecurityHeaders` middleware adds per-request nonce + `'strict-dynamic'` `script-src`, `Referrer-Policy: no-referrer` on URLs carrying secrets, and `Strict-Transport-Security` (HSTS) on non-local HTTPS requests ([TADR-0012](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0012-security-header-baseline.md)).

- **Every custom `<script>` tag must include the nonce** (`nonce="{{ Vite::cspNonce() }}"` in Blade). Every Playwright E2E test automatically fails on CSP violations.
- External form posts, iframe embedding, `<object>` / `<embed>`, or `<base>` require replacing the CSP policy in the derived app (`'unsafe-eval'` is appended automatically only when AdSense is configured).

### Boot and runtime safety guards

- **Environment boot guards**: `production` and `develop` refuse to boot if `APP_DEBUG=true` without exposing debug details (`ProductionBootTest`); `production` also refuses to boot without `PASSKEYS_USER_HANDLE_SECRET` (`PasskeyTest`).
- **Strict trusted hosts**: `trustHosts` is pinned strictly to `APP_URL`'s host (`subdomains: false`), preventing Host-header spoofing in generated reset or verification links.
- **Leakage and operator-error guards**: `bootstrap/app.php` enforces `zend.exception_ignore_args=1` regardless of server `php.ini`, and `AppServiceProvider` enables SQL binding masking in DB exceptions on all connections, `DB::prohibitDestructiveCommands` in production, `Model::shouldBeStrict` outside production, and `CarbonImmutable` as the default date class.

## SEO, Open Graph, and analytics

Because there is no SSR, metadata is rendered on the server into the initial HTML so search engines and social crawlers read it reliably.

- Per-page `<title>` and description live in `*PageViewModel` classes (`app/ViewModels`) and `lang/ja/pages.php`.
- Canonical links, Open Graph tags, Twitter cards, and JSON-LD structured data are emitted automatically.
- During Inertia navigation, the shared `SeoHead` component (`resources/js/components/seo-head.tsx`) updates `<head>` from the same ViewModel values, so titles and Open Graph tags switch correctly per page after navigation too.
- Any `APP_ENV` other than `production` outputs `noindex, nofollow`; deploying Develop also replaces `robots.txt` with a full disallow and removes `sitemap.xml`.
- Setting `GA_TRACKING_ID` (Google Analytics) or `ADSENSE_PUBLISHER_ID` (AdSense) loads the scripts only in `production` and `develop`, never on URLs carrying secrets (`SensitiveUrl`). In GA4, disable the enhanced-measurement option "Page changes based on browser history events" to avoid double counting.

## Error pages, logs, and notifications

- **Error pages**: 403, 404, 429, and Inertia-navigation 500s (when debug is off) render Inertia pages, and 419 (page expired) returns an Inertia form error; full-page 500 and 503 (maintenance) render standalone Blade views with no frontend dependency.
- **Logs and correlation**: Plain-text daily files (`storage/logs/laravel-<date>.log`), with a `request_id` exposed in the `X-Request-Id` header and on the 500 page for `grep` correlation.
- **Discord notifications (optional)**: Setting `ERROR_NOTIFIER_DISCORD_WEBHOOK_URL` sends 500 errors and rate-limit bursts in `production` and `develop`, deduplicated per route and never sending exception messages.
- **Logging policy and static checks**: Follow [docs/logging-guidelines.md](https://github.com/lefmarna/harnavel/blob/main/docs/logging-guidelines.md). The custom PHPStan rule `LogContextRule` helps catch common violations (scope and limits in [[Testing and Quality|Testing-and-Quality]]).

## Shared-hosting design constraints

To run reliably on XServer without resident processes, Harnavel enforces key behavioral invariants mechanically via tests while maintaining runtime configuration choices as design assumptions:

- The queue driver is `sync`, and sessions and cache use MariaDB. Queueing (`ShouldQueue`, `dispatch`, `Queue`, `Mail::queue()`, etc.) is prohibited by automated checks; wrap mail or light follow-up work that can run after the response in `defer()`.
- SSR is disabled (`config/inertia.php` and `vite.config.ts`). Keep slow work brief within the request or move it to a scheduled task.
- `routes/console.php` schedules daily 04:00 cleanup (prunable models, reset tokens, expired cache). Because XServer's cron runs `schedule:run` once per hour at minute zero, **all scheduled tasks must run at minute zero**, verified automatically by `ScheduleTest` ([TADR-0017](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0017-hourly-scheduler.md)).
- `Year2038Test` verifies that no database table uses `timestamp` columns (which overflow in 2038) and that database sessions work past 2038-01-19.

## Code layout

Layer responsibilities and dependency rules are fixed in [TADR-0005](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0005-backend-module-seams.md), architecture tests (`ArchTest`, `BindingCompletenessTest`), and `RepositoryOwnedModelRule`.

| Location | Role |
| --- | --- |
| `app/Actions` | Fortify and passkey flows |
| `app/Services` | Logic spanning multiple models or external services |
| `app/Repositories/<Model>` | Model persistence (models with a repository must be accessed via their Contract; direct access is rejected by tests and static analysis) |
| `app/ViewModels` | Inertia page props and SEO metadata |
| `app/Params` | HTTP-independent input normalization (`final readonly`) |
| `resources/js/pages` | Inertia page components (React + React Compiler; `_`-prefixed files/directories are treated as helper modules) |
| `resources/js/components/ui` | UI components from shadcn/ui (with Japanese accessible labels, including customizable `closeLabel` on dialogs/sheets) |
| `resources/js/types/page-props.ts` | Inertia props TypeScript types generated from PHP `@return` array shapes (regenerate via `mise run page-props`) |
| `resources/js/routes`, `actions` | Typed Wayfinder route helpers (avoid hard-coded URLs) |
| `lang/ja` | Server-side copy (frontend copy in `resources/js` stays inline in components) |

## What a derived app replaces

Placeholder content shipped by the template (✓ marks items updated by `project-docs-init`):

| Item | Location |
| --- | --- |
| App name and display name ✓ | `APP_NAME` and `VITE_APP_NAME` in `.env.example` |
| Site description and author | `description` and `author` in `config/app.php` |
| Web app manifest ✓ | `public/manifest.webmanifest` |
| Icons | `public/favicon*`, `apple-touch-icon.png`, `android-chrome-*.png` |
| Open Graph image (**required to deploy**) | `public/opengraph-image.jpg` (1200×630 px recommended; deployment stops without it) |
| Welcome page and dashboard | `resources/js/pages/welcome.tsx`, `dashboard.tsx` |
| Navigation and logo | `resources/js/navigation.ts`, `resources/js/components/app-logo*.tsx` |
| Page titles and descriptions | `lang/ja/pages.php` |
| X (Twitter) handle and structured-data features | `resources/views/app.blade.php`, `resources/views/partials/structured-data.blade.php` |
| Post-sign-in destination | `home` in `config/fortify.php` |
| Mail sender | `MAIL_FROM_ADDRESS` in `.env` |
| Domain configuration | `.htaccess`, `.htaccess.develop`, `.github/workflows/delivery.yml` ([Deployment and Operations](https://github.com/lefmarna/harnavel/wiki/Deployment-and-Operations)) |
| Glossary and App ADRs ✓ | `GLOSSARY.md`, `docs/adr/` |

Whenever you add or modify behavior, write a failing test first ([[Testing and Quality|Testing-and-Quality]]).

---

← [[Development Environment|Development-Environment]] · [[Working with AI Agents|Working-with-AI-Agents]] →
