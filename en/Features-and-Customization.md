[[日本語|同梱機能とカスタマイズ]] | **English**

What the template ships, and what a derived app replaces.

## Authentication

Built on Laravel Fortify.

| Feature | Notes |
| --- | --- |
| Registration, sign-in, sign-out | Every sign-in is remembered |
| Password reset | Through a mailed link |
| Email verification | Only verified accounts can open the dashboard |
| Passkeys (WebAuthn) | A credential beside passwords and Google, for registration and sign-in. Adding one needs a verified email |
| Google sign-in and linking | The button appears only when `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` are set |

- TOTP two-factor authentication is not enabled.
- Passwords are 8–64 printable ASCII characters without spaces, and breached passwords are refused ([TADR-0002](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0002-password-validation.md)).
- Sign-in, registration, reset mail, and similar endpoints are rate limited (`app/Providers/FortifyServiceProvider.php`).

### Enabling Google sign-in

Create an OAuth client in Google Cloud, register `<APP_URL>/auth/google/callback` as a redirect URI, and set the keys in `.env`.

```dotenv
GOOGLE_CLIENT_ID=...
GOOGLE_CLIENT_SECRET=...
```

`GOOGLE_REDIRECT_URI` works with its `.env.example` default (`${APP_URL}/auth/google/callback`). Locally, each worktree has a different port in `APP_URL`, so register the URI of the worktree you use.

## Settings pages

| Page | What users can do |
| --- | --- |
| Profile (`/settings/profile`) | Change name and email address, delete the account |
| Security (`/settings/security`) | Change password, add and remove passkeys, unlink Google, sign out other devices |
| Appearance (`/settings/appearance`) | Light / dark / system |

- Opening Profile or Security asks the user to confirm their identity, for example by re-entering the password.
- A new email address takes effect only after the link mailed to it is opened. The previous address is notified.
- Changing the password, adding a passkey, and linking Google each mail a notice to the account's address.

## Account takeover defenses

Resetting or changing the password, deleting a passkey, unlinking Google, and signing out other devices invalidate earlier sessions and remember cookies, so a stolen session does not outlive the owner's response. [TADR-0016](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0016-account-takeover-defenses.md) records the design and the risks it accepts.

The template revokes sessions only. An app that issues API tokens must revoke them on the same events.

## Security headers

Every response carries a baseline that includes a CSP with a per-request nonce and `'strict-dynamic'`. Maintenance pages and errors raised before the app boots carry it too.

- **Every `<script>` tag you add needs the nonce** (`nonce="{{ Vite::cspNonce() }}"` in Blade).
- Form posts to other sites, intentional framing, `<object>` / `<embed>`, and `<base>` need the app to replace the policy.
- Details: [TADR-0012](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0012-security-header-baseline.md).

## SEO, Open Graph, and analytics

- Each page's `<title>` and description come from the server (`*PageViewModel` classes in `app/ViewModels` and `lang/ja/pages.php`), because there is no SSR to put them in the initial HTML.
- The app emits canonical, Open Graph, Twitter card, and JSON-LD structured data.
- Any `APP_ENV` other than `production` sends `noindex, nofollow`. Deploying Develop also replaces `robots.txt` with a full disallow.
- Setting `GA_TRACKING_ID` (Google Analytics) or `ADSENSE_PUBLISHER_ID` (AdSense) loads the scripts in the `production` and `develop` environments only, and never on pages whose URL carries a secret such as a reset token. In GA4, turn off the enhanced-measurement option "Page changes based on browser history events"; it would count page views twice.

## Error pages, logs, and notifications

- 403, 404, and 429 render inside the app layout. 500 and 503 (maintenance) render as Blade views that do not depend on the frontend.
- Logs are plain-text daily files in `storage/logs`. Web entries share a `request_id`, which also appears in the `X-Request-Id` response header and on the 500 page.
- Setting `ERROR_NOTIFIER_DISCORD_WEBHOOK_URL` reports 500 errors and rate-limit rejections to Discord in the `production` and `develop` environments, deduplicated per route.
- What to log and what never to log: [docs/logging-guidelines.md](https://github.com/lefmarna/harnavel/blob/main/docs/logging-guidelines.md).

## Scheduled tasks

`routes/console.php` defines daily cleanup at 04:00 (prunable models, reset tokens, expired cache). XServer's cron calls `schedule:run` once an hour, so **tasks can only be scheduled at minute zero** ([TADR-0017](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0017-hourly-scheduler.md)).

## Shared-hosting constraints

- The queue is `sync` and sessions and cache live in the database. Do not add code that needs a queue worker.
- There is no SSR.
- Slow work must finish quickly inside the request or move to a scheduled task.

## Code layout

| Location | Role |
| --- | --- |
| `app/Actions` | Fortify and passkey flows |
| `app/Services` | Work spanning several models or external services |
| `app/Repositories/<Model>` | Reads and writes of a model. A model that has a repository is accessed only through it |
| `app/ViewModels` | Props and SEO data for Inertia pages |
| `app/Params` | Input normalization independent of HTTP |
| `resources/js/pages` | Inertia pages (React) |
| `resources/js/components/ui` | UI components from shadcn/ui |
| `resources/js/routes`, `actions` | Typed route helpers generated by Wayfinder; URLs are never hard-coded |
| `lang/ja` | Server-side copy. Copy in `resources/js` is written inline in components |

The layering rules are in [TADR-0005](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0005-backend-module-seams.md).

## What a derived app replaces

These hold the template's placeholder content. ✓ marks what `project-docs-init` updates.

| Item | Location |
| --- | --- |
| App name and display name ✓ | `APP_NAME` and `VITE_APP_NAME` in `.env.example` |
| Site description and author | `description` and `author` in `config/app.php` |
| Web app manifest ✓ | `public/manifest.webmanifest` |
| Icons | `public/favicon*`, `apple-touch-icon.png`, `android-chrome-*.png` |
| Open Graph image (**required to deploy**) | `public/opengraph-image.jpg` (1200×630 px recommended). It is not in the repository, and delivery stops without it |
| Welcome page and dashboard | `resources/js/pages/welcome.tsx`, `dashboard.tsx` |
| Navigation and logo | `resources/js/navigation.ts`, `resources/js/components/app-logo*.tsx` |
| Page titles and descriptions | `lang/ja/pages.php` |
| X (Twitter) account and the structured-data feature list | `resources/views/app.blade.php`, `resources/views/partials/structured-data.blade.php` |
| Where sign-in lands | `home` in `config/fortify.php` |
| Mail sender | `MAIL_FROM_ADDRESS` in `.env` |
| Domain | `.htaccess`, `.htaccess.develop`, `.github/workflows/delivery.yml` ([Deployment and Operations](https://github.com/lefmarna/harnavel/wiki/Deployment-and-Operations)) |
| Glossary and decisions ✓ | `GLOSSARY.md`, App ADRs in `docs/adr/` |

When you add or change behavior, the template's rule is to write a failing test first ([[Testing and Quality|Testing-and-Quality]]).
