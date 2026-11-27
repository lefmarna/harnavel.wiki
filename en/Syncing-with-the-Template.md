[[日本語|テンプレート更新の取り込み]] | **English**

This page explains how Harnavel operates as a continuously improved shared foundation—separating template-owned and app-owned responsibilities so updates flow cleanly in both directions.

## Continuous improvement loop

Harnavel is designed for ongoing two-way improvement rather than one-time project generation ([TADR-0003](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0003-template-ownership.md)).

```text
Harnavel (Template)
  ├─ Create derived app (git clone + project-docs-init)
  ├─ Pull template updates (merge-template skill)   ──▶ Derived apps A / B / ...
  └─ Feed generic improvements back (absorb-from-apps) ◀── Lessons from derived apps
```

- Upgrades to Laravel, toolchains, CI, security baselines, and the AI-agent harness land once in the template and flow into every derived app.
- Generic improvements discovered while building a derived app can move back into the template so all apps benefit.

## Responsibility boundaries

To make template merges predictable, every file and section falls into one of three ownership groups:

| Group | Rule | Examples |
| --- | --- | --- |
| **Shared** | Match the template | Authentication & settings base, test harness, architecture tests, CI, Template ADRs, bundled skills |
| **Hybrid** | Take template changes while preserving app content | `README.md`, `AGENTS.md`, `delivery.yml`, `mise.toml`, `renovate.json`, dependency manifests |
| **App-owned** | Keep the app's version | Domain behavior, custom pages and copy, branding assets, environment values, lockfiles, `GLOSSARY.md`, App ADRs |

Keeping the template's naming and structure minimizes merge friction. Put generic improvements in the template rather than maintaining app-specific forks of shared code.

## Pulling template updates

Prerequisite: the template is registered as a remote named `template` ([[Getting Started|Getting-Started]]).

In a dedicated worktree, ask an AI agent to run the [`merge-template`](https://github.com/lefmarna/harnavel/blob/main/.agents/skills/merge-template/SKILL.md) skill. It:

1. Runs `git pull --no-commit --no-ff template main`, stopping before committing even if there are no conflicts.
2. Resolves conflicts according to the ownership groups above.
3. Audits `README.md` and dependency manifests, including files that merged cleanly.
4. Runs checks and stops with changes staged for human review before committing.

Key details handled by the skill:

- **`README.md`**: Derived apps use a scaffold where only the bodies of `app:overview`, `app:development`, and `app:notices` are app-owned; text outside those markers tracks the scaffold, and `README.en.md` is deleted.
- **Dependencies**: Shared version constraints come from the template, while lockfiles remain app-owned; template lockfiles are never copied verbatim.
- **Calibration points**: Places where shared tests reference app pages (`home` in `config/fortify.php`, `e2e/support/auth.ts`, `tests/Pest.php`, etc.) keep the app's values.
- **Migrations**: If the template squashes migrations, apps with an existing production database retain already-applied migrations.
- **Bundled skills**: Kept identical to the template.

Keep each template merge in its own commit/PR, separate from routine dependency updates or feature changes, so regressions remain easy to trace.

### When Cloudflare or deployment files change

If a merge touches `delivery.yml`, `.htaccess`, `.htaccess.develop`, `public/.htaccess`, or `public/index.php`, the skill reports two manual checks (since `delivery` does not verify the ACME path or alternate hosts such as `www`):

1. **Before deploying** (Access-protected environments): confirm anonymous requests to `/`, `/up`, and static files redirect to Access sign-in on every Transform Rule host, and that the only Zero Trust exception is the `/.well-known/acme-challenge/*` Bypass ([[Verification Checklist|Verification-Checklist]] 2-1 and 2-9).
2. **After deploying** (all environment hosts): confirm an unauthenticated HTTP/HTTPS probe under `/.well-known/acme-challenge/` returns the exact expected body (section 3), and alternate hosts such as `www` redirect to the canonical URL (1-7).

## Feeding generic improvements back

When a derived app develops a reusable improvement, promote it into the template:

- **If you maintain your own template fork**: run the [`absorb-from-apps`](https://github.com/lefmarna/harnavel/blob/main/.agents/skills/absorb-from-apps/SKILL.md) skill in the template repository. It compares multiple derived apps against the template, adopts the cleanest design into the template, and prepares apps to converge via `merge-template`.
- **To propose changes upstream to Harnavel**: open an [issue](https://github.com/lefmarna/harnavel/issues) or pull request (note that adoption is not guaranteed, as Harnavel is the author's personal foundation).

## Laravel and toolchain upgrades

Major framework and runtime upgrades (Laravel, PHP, Node, pnpm) happen in the template via `update-laravel-packages`, and derived apps pull them through `merge-template`. Routine updates and vulnerability fixes in derived apps are handled automatically by Renovate and the `security` workflow ([[Deployment and Operations|Deployment-and-Operations]]).

---

← [[Verification Checklist|Verification-Checklist]] · [[Troubleshooting]] →
