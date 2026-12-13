[[日本語|同梱機能とカスタマイズ]] | **English**

This page summarizes what Harnavel ships out of the box, its shared-hosting design constraints, and what a derived app replaces or implements itself. Because authentication, security headers, SEO, and error reporting already work, you can focus on domain features and UI specific to your app.

## What ships vs. what your app owns

- **Ready to use out of the box**: Authentication flows (including email verification, passkeys, and Google sign-in), account settings pages, session revocation against account takeover, CSP and baseline security headers, server-side SEO metadata, error pages, daily request-correlated logs, Discord error alerts, and daily cleanup.
- **Replaced or implemented by the derived app**: Domain models, screens, and copy; branding assets (logo, icons, Open Graph image); domain configuration; localization if needed (bundled UI copy is Japanese; [TADR-0011](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0011-copy-management-without-internationalization.md)); and app-specific extensions such as custom scheduled jobs, relaxed CSP rules (for external forms or iframes), or API token revocation if you issue API tokens.

## Authentication and account settings

Built on Laravel Fortify with common modern sign-in methods and account management flows.

| Feature | Details |
| --- | --- |
| Registration, sign-in, sign-out | Every sign-in is remembered |
| Password reset | Via a signed email link |
| Email verification | Only verified accounts can open the dashboard |
| Passkeys (WebAuthn) | Built on Fortify's passkey support and `@laravel/passkeys` alongside passwords and Google; adding one requires a verified email, and registration/deletion lock the user row to prevent races with session revocation ([TADR-0013](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0013-passkey-credentials.md), [TADR-0016](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0016-account-takeover-defenses.md)) |
| Google sign-in and linking | The button appears only when `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` are set |

- TOTP two-factor authentication is not enabled.
- Passwords require 8–64 printable ASCII characters without spaces and reject compromised passwords ([TADR-0002](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0002-password-validation.md)).
- Sign-in (per IP+account attempts per minute including successes, and per-account failed attempts per hour), passkeys, verification mail resends, password confirmation (dedicated `confirm-password` limiter), registration, password resets, and email changes are rate-limited (`app/Providers/FortifyServiceProvider.php`, `routes/settings.php`). `RouteProtectionTest` verifies that every state-changing route passes through authentication/guest checks (`auth` / `guest`) or rate limiting.

### Enabling Google sign-in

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

- Opening Profile or Security requires identity confirmation (password re-entry, or Google re-authentication for passwordless accounts).
- A new email address takes effect only after opening the signed link mailed to it; the previous address receives a notice.
- Changing the password, adding a passkey, and linking Google each send a security notice email.

## Security baseline

### Account takeover defenses

Resetting or changing the password, deleting a passkey, unlinking Google, or signing out other devices revokes all prior sessions and remember cookies so stolen sessions cannot outlive remediation (see [TADR-0016](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0016-account-takeover-defenses.md) for accepted risks).

The template revokes web sessions only. If a derived app issues API tokens, revoke them on the same events.

### Security headers

Every response carries baseline headers including a CSP with a per-request nonce and `'strict-dynamic'`, plus `X-Frame-Options`. Combining middleware, PHP's `header_register_callback`, and `public/.htaccess` ensures maintenance pages, pre-boot errors, and static files are covered too ([TADR-0012](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0012-security-header-baseline.md)).

- **Every custom `<script>` tag must include the nonce** (`nonce="{{ Vite::cspNonce() }}"` in Blade).
- External form posts, intentional iframe embedding, `<object>` / `<embed>`, or `<base>` require replacing the CSP policy in the derived app.

## SEO, Open Graph, and analytics

Because there is no SSR, metadata is rendered on the server into the initial HTML so search engines and social crawlers read it reliably.

- Per-page `<title>` and description live in `*PageViewModel` classes (`app/ViewModels`) and `lang/ja/pages.php`.
- Canonical links, Open Graph tags, Twitter cards, and JSON-LD structured data are emitted automatically.
- Any `APP_ENV` other than `production` outputs `noindex, nofollow`; deploying Develop also replaces `robots.txt` with a full disallow.
- Setting `GA_TRACKING_ID` (Google Analytics) or `ADSENSE_PUBLISHER_ID` (AdSense) loads the scripts only in `production` and `develop`, never on URLs carrying secrets such as reset tokens. In GA4, disable the enhanced-measurement option "Page changes based on browser history events" to avoid double counting.

## Error pages, logs, and notifications

- 403, 404, and 429 render inside the Inertia app layout; full-page 500 and 503 (maintenance) render as standalone Blade views with no frontend dependency.
- Logs are plain-text daily files (`storage/logs/laravel-<date>.log`). Web requests carry a `request_id` exposed in the `X-Request-Id` response header and on the 500 page for fast `grep` correlation.
- Setting `ERROR_NOTIFIER_DISCORD_WEBHOOK_URL` sends 500 errors and rate-limit bursts to Discord in `production` and `develop` (deduplicated per route, omitting exception messages).
- See [docs/logging-guidelines.md](https://github.com/lefmarna/harnavel/blob/main/docs/logging-guidelines.md) for what to log and what never to log. Common violations in explicit `Log::*()` calls—non-English or dynamic messages, non-fixed context keys, sensitive key/property names (passwords, tokens, emails, etc.), objects, and `$e->getMessage()`—are caught during Inner Loop static analysis by the custom PHPStan rule `LogContextRule` (it does not trace variable origins and unhandled exceptions still retain their messages in server logs, so manual review against the logging guidelines remains necessary; [[Testing and Quality|Testing-and-Quality]]).

## Shared-hosting design constraints

To run reliably on XServer without resident processes, Harnavel relies on the hosting assumptions below. Key behavioral constraints—such as banning async queued jobs (`ShouldQueue`) and requiring minute-zero schedules—are enforced mechanically by automated tests, while configuration choices (disabling SSR, keeping sessions and cache on MariaDB, and bounding request work) are maintained as design assumptions:

- The queue driver is `sync`, and sessions and cache use MariaDB. Async queued jobs (`ShouldQueue`) are not used and are blocked by `ArchTest`.
- SSR is explicitly disabled (`config/inertia.php`).
- Slow work must either stay brief within the request or run as a scheduled task.
- `routes/console.php` schedules daily 04:00 cleanup (prunable models, reset tokens, expired cache). Because XServer's cron runs `schedule:run` once per hour at minute zero, **all scheduled tasks must run at minute zero**, verified automatically by `tests/Feature/Console/ScheduleTest.php` ([TADR-0017](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0017-hourly-scheduler.md)).

## Code layout

Layer responsibilities and dependency rules are documented in [TADR-0005](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0005-backend-module-seams.md) and enforced mechanically by architecture tests (`ArchTest`, `BindingCompletenessTest`) and the custom PHPStan rule `RepositoryOwnedModelRule`.

| Location | Role |
| --- | --- |
| `app/Actions` | Fortify and passkey flows |
| `app/Services` | Logic spanning multiple models or external services |
| `app/Repositories/<Model>` | Model persistence (models with a repository are accessed only via their Contract; direct access is rejected by `RepositoryOwnedModelRule`) |
| `app/ViewModels` | Inertia page props and SEO metadata |
| `app/Params` | HTTP-independent input normalization (`final readonly`) |
| `resources/js/pages` | Inertia page components (React) |
| `resources/js/components/ui` | UI components from shadcn/ui (with Japanese accessible labels, including customizable `closeLabel` on dialogs/sheets) |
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
