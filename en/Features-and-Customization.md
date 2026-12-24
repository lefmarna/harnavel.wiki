[[日本語|同梱機能とカスタマイズ]] | **English**

This page lists what is built in and what to replace in a derived app.

## What to replace in a derived app

[`project-docs-init`](https://github.com/lefmarna/harnavel/blob/main/.agents/skills/project-docs-init/SKILL.md) rewrites the items marked ✓. Replace the rest yourself.

| Item | Location |
| --- | --- |
| App name and display name ✓ | `APP_NAME` and `VITE_APP_NAME` in `.env.example` |
| Web app manifest ✓ | `public/manifest.webmanifest` |
| Glossary and design decisions ✓ | `GLOSSARY.md`, `docs/adr/` |
| OGP image (**deployment stops without it**) | `public/opengraph-image.jpg` (1200×630 px) |
| Site description and author | `description` and `author` in `config/app.php` |
| Icons | `favicon*`, `apple-touch-icon.png`, and `android-chrome-*.png` in `public/` |
| Home page and dashboard | `resources/js/pages/welcome.tsx`, `dashboard.tsx` |
| Navigation and logo | `resources/js/navigation.ts`, `resources/js/components/app-logo*.tsx` |
| Page titles and descriptions | `lang/ja/pages.php` |
| X account | `resources/views/app.blade.php`, `tests/Feature/SeoMetaContractTest.php` |
| Structured data | `resources/views/partials/structured-data.blade.php` |
| Destination after sign-in | `home` in `config/fortify.php`, `HOME_URL` in `e2e/support/auth.ts` |
| Email sender | `MAIL_FROM_ADDRESS` in `.env` |
| Assignee of dependency update pull requests | `assignees` in `renovate.json` |
| Domain | `.htaccess`, `.htaccess.develop`, `.github/workflows/delivery.yml`, `scripts/deploy-rsync-excludes.test.ts` ([Deployment and Operations](https://github.com/lefmarna/harnavel/wiki/Deployment-and-Operations#1-replace-the-domain)) |

- Where a row lists a test file, change both files. If you change only one, the test fails.
- If you remove the sign-in link from the home page, also update `e2e/tests/seo-meta.spec.ts` and `e2e/tests/appearance.spec.ts`, which use it.

The interface text is written in Japanese, and there is no internationalization layer ([TADR-0011](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0011-copy-management-without-internationalization.md)).

## Authentication and accounts

| Feature | Details |
| --- | --- |
| Registration, sign-in, sign-out | Users always stay signed in, except after the automatic sign-in that follows registration |
| Email verification | Users can't open the dashboard until they verify |
| Password reset | Uses an emailed link. Unregistered addresses get the same response |
| Passkeys | Available after email verification |
| Google sign-in | The button appears only when the keys are set |

Two-factor authentication with an authenticator app (TOTP) isn't enabled.

Passwords are 8 to 64 ASCII characters without spaces. Known leaked passwords are rejected ([TADR-0002](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0002-password-validation.md)).

### Settings pages

| Page | What users can do |
| --- | --- |
| `/settings/profile` | Change their name and email address, delete their account |
| `/settings/security` | Manage their password, passkeys, and Google link, sign out other devices |
| `/settings/appearance` | Switch between light, dark, and system |

The profile and security pages ask users to confirm their identity when they open them. A new email address takes effect when the user opens the link sent to it and presses the button on the page.

### Set up Google sign-in

1. Create an OAuth client in Google Cloud.
2. Add `<APP_URL>/auth/google/callback` as an authorized redirect URI.
3. Put these in `.env`. The button appears only when all three are set.

```dotenv
GOOGLE_CLIENT_ID=...
GOOGLE_CLIENT_SECRET=...
GOOGLE_REDIRECT_URI="${APP_URL}/auth/google/callback"
```

- Each local worktree has a different port. Register the URI of the worktree you test in.
- In a live environment, [change `.env` on the server](https://github.com/lefmarna/harnavel/wiki/Deployment-and-Operations#change-a-value-in-env).

## Security

The full reasoning is in each TADR, a record of the template's design decisions.

| Protection | Details |
| --- | --- |
| Session revocation | Changing or resetting a password, deleting a passkey, or unlinking Google invalidates earlier sign-ins ([TADR-0016](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0016-account-takeover-defenses.md)) |
| Defense against address squatting | When someone else registered an unverified address first and its owner reclaims it by resetting the password or linking Google, the squatter's credentials are erased (TADR-0016) |
| History protection | Inertia's history is encrypted and cleared so the back button shows nothing after sign-out (TADR-0016) |
| Rate limits | Sign-in, registration, password reset, resending email, and similar actions are limited |
| Security headers | CSP, HSTS, `X-Frame-Options`, and others are set ([TADR-0012](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0012-security-header-baseline.md)) |
| Refusing to boot | `production` and `develop` don't start with `APP_DEBUG=true`. `production` also requires `PASSKEYS_USER_HANDLE_SECRET` |
| Fixed host | Requests for a host other than `APP_URL` are refused |

Watch for these when you change a derived app.

- **When you add a `<script>`**: Add `nonce="{{ Vite::cspNonce() }}"` in Blade. Without it, the script may run locally but won't run in live environments.
- **When you post forms to other sites or allow embedding in an iframe**: The default CSP blocks both. Make the same change in `bootstrap/security-headers.php` and `public/.htaccess`. To allow embedding, update `X-Frame-Options` in the same places too.
- **When you issue API tokens**: Only web sessions are revoked. Write your own token revocation.

## SEO and analytics

- Set titles and descriptions in `lang/ja/pages.php` and `app/ViewModels`. OGP tags, canonical URLs, and structured data are generated for you.
- Unless `APP_ENV` is `production`, pages tell search engines not to index them.
- With `GA_TRACKING_ID` and `ADSENSE_PUBLISHER_ID` set, `production` and `develop` load Google Analytics and AdSense. URLs that contain secrets, such as password reset links, don't load them.
- In GA4, turn off "Page changes based on browser history events" under enhanced measurement. Leaving it on counts page views twice.

## Error pages, logs, and alerts

- There are pages for 403, 404, 429, 500, and 503.
- Logs go to `storage/logs/laravel-<date>.log`. Each request has a `request_id`, which also appears in the `X-Request-Id` response header.
- Set `ERROR_NOTIFIER_DISCORD_WEBHOOK_URL` to send 500 errors and rate limiting in live environments to Discord. Exception messages aren't sent.

[docs/logging-guidelines.md](https://github.com/lefmarna/harnavel/blob/main/docs/logging-guidelines.md) defines what may be logged.

## Limits of shared hosting

XServer can't run long-running processes. Keep new features within these limits.

- **Don't use queues**: Wrap work that can wait until after the response in `defer()`. Send email with `send()` inside `defer()`.
- **Schedule tasks on the hour**: Write them in `routes/console.php`. Cron starts only at minute 0 of each hour ([TADR-0017](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0017-hourly-scheduler.md)).
- **Don't use `timestamp` columns for dates**: They can't store dates past 2038. The `make:migration` stub already avoids them.
- **Don't use SSR**: It needs a long-running Node.js process.

Tests or static analysis catch most violations ([[Testing and Quality|Testing-and-Quality]]).

## Where code goes

| Location | Role |
| --- | --- |
| `app/Actions` | Authentication actions |
| `app/Services` | Work that spans several models or external services |
| `app/Repositories/<Model>` | Reads and writes of a model, used through its contract |
| `app/ViewModels` | Values passed to pages, and SEO details |
| `app/Params` | Normalized input, independent of HTTP |
| `resources/js/pages` | Pages. Names starting with `_` are treated as supporting parts |
| `resources/js/components/ui` | UI components based on shadcn/ui |
| `resources/js/types/page-props.ts` | Types generated from PHP. Don't edit by hand |
| `resources/js/routes`, `actions` | Route functions. Use them instead of hard-coded URLs, and don't edit them by hand |
| `lang/ja` | Server-side text |

[TADR-0005](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0005-backend-module-seams.md) explains why the layers are separate.

To add a page, work in this order. The `dashboard` route in `routes/web.php` is a good example to copy.

1. Write a failing test in `tests/Feature`.
2. Add the title and description to `lang/ja/pages.php`, and add a route to `routes/web.php`. If the page needs only a title and description, use `StaticPageViewModel`. Otherwise, use a class that extends `PageViewModel`.
3. Run `mise run wayfinder` and `mise run page-props` to regenerate the TypeScript functions and types.
4. Create the page in `resources/js/pages`.
5. Add an E2E test that opens the page to `e2e/tests`.

---

← [[Development Environment|Development-Environment]] · [[Working with AI Agents|Working-with-AI-Agents]] →
