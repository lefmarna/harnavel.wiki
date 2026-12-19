[[日本語|テンプレート更新の取り込み]] | **English**

This page explains how Harnavel separates template-owned and app-owned responsibilities so upgrades and reusable improvements flow cleanly in both directions (see [[Architecture and Design|Architecture-and-Design]] for the overall model).

## Continuous improvement loop

Harnavel is designed for ongoing two-way improvement rather than one-time project generation ([TADR-0003](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0003-template-ownership.md)).

```text
Harnavel (Template / Software Factory)
  ├─ Create derived app (git clone + project-docs-init)
  ├─ Pull template updates (merge-template skill)                 ──▶ Derived apps A / B / ...
  └─ Feed generic improvements back (absorb-from-apps + inventory) ◀── Lessons from derived apps
```

- Upgrades to Laravel, toolchains, CI, security baselines, and the AI-agent harness (custom PHPStan rules, end-of-turn hooks, skills) land once in the template and flow into every derived app.
- Generic improvements discovered while building a derived app can move back into the template so all apps benefit.

## Responsibility boundaries

To make template merges predictable, every file and section falls into one of three ownership groups:

| Group | Rule | Examples |
| --- | --- | --- |
| **Shared** | Match the template | Authentication & settings base, test harness, architecture rules & custom PHPStan rules, CI, Template ADRs, bundled skills |
| **Hybrid** | Take template changes while preserving app content | `README.md`, `AGENTS.md`, `docs/infrastructure.md`, `.htaccess*`, `delivery.yml`, `mise.toml`, `knip.jsonc`, `phpstan.neon.dist`, `renovate.json`, dependency manifests, architecture tests |
| **App-owned** | Keep the app's version | Domain behavior, custom pages and copy, branding assets, environment values, lockfiles, `GLOSSARY.md`, App ADRs |

Keeping the template's naming and structure minimizes merge friction. Put generic improvements in the template rather than maintaining app-specific forks of shared code.

## Pulling template updates

Prerequisite: the template is registered as a remote named `template` ([[Getting Started|Getting-Started]]).

In a dedicated worktree, ask an AI agent to run the [`merge-template`](https://github.com/lefmarna/harnavel/blob/main/.agents/skills/merge-template/SKILL.md) skill. It:

1. Runs `git pull --no-commit --no-ff template main`, stopping before committing even if there are no conflicts.
2. Resolves conflicts according to the ownership groups above.
3. Audits `README.md`, dependency manifests, UI-bound E2E tests, and Cloudflare / deployment files (including cleanly merged files) and runs the bundled check script to report upstream leftovers, conflict markers, skill drift, and `README.md` structure issues.
4. Runs checks and stops with changes staged for human review before committing.

Key details handled by the skill:

- **`README.md`**: Derived apps use a scaffold where only the bodies of `app:overview`, `app:development`, and `app:notices` are app-owned; text outside those markers tracks the scaffold, and `README.en.md` is deleted.
- **Generated files**: Do not hand-merge Wayfinder output or `resources/js/types/page-props.ts`; regenerate them (`mise run wayfinder` / `mise run page-props`).
- **Dependencies**: Shared version constraints come from the template, while lockfiles remain app-owned; template lockfiles are never copied verbatim.
- **App-specific adjustment points**: Places where shared tests reference app pages (`home` in `config/fortify.php`, `e2e/support/auth.ts`, `EXCLUDED_PAGES` in `e2e/page-coverage.ts`, `tests/Pest.php`, `tests/Feature/SeoMetaContractTest.php`, etc.) keep the app's values.
- **UI-bound E2E tests**: Shared E2E specs tied to screen layout (such as `e2e/tests/accessible-names-*.spec.ts`) are retained for **UI rendered before the pull or newly added by the merge**, then kept (adjusting wording if needed), adapted, or removed to match the derived app so any regression that drops existing UI still fails its test instead of being skipped.
- **Migrations**: If the template squashes migrations, apps with an existing production database retain already-applied migrations.
- **Bundled skills**: Both `.agents/skills/` and `.claude/skills/` stay byte-identical to the template (whitespace-only drift is detected and restored).

Keep each template merge in its own commit/PR, separate from routine dependency updates or feature changes, so regressions remain easy to trace.

### When Cloudflare or deployment files change

If a merge changes how the servers answer requests (`.htaccess*`, `public/.htaccess`, `public/index.php`, the Cloudflare settings in `docs/infrastructure.md`, or the rsync excludes and target in `delivery.yml`) or drops or loosens a routing or Access check in `delivery.yml`, the skill cites the triggering changes and reports two manual checks for the operator (since `delivery` does not verify the ACME path or alternate hosts such as `www`). Other `delivery.yml` changes, such as retries or failure notifications, do not trigger these follow-ups.

1. **Before deploying** (Access-protected environments): confirm anonymous requests to `/`, `/up`, and static files redirect to Access sign-in on every Transform Rule host, and that the only Zero Trust exception is the `/.well-known/acme-challenge/*` Bypass (`Include Everyone`) ([[Verification Checklist|Verification-Checklist]] 2-1 and 2-9).
2. **After deploying** (all environment hosts): confirm an unauthenticated `http://` request to a probe file the operator places temporarily under `/.well-known/acme-challenge/` returns its exact expected body under the new `.htaccess` and WAF rules (section 3 of the [[Verification Checklist|Verification-Checklist]] checks both HTTP and HTTPS; also check section 1-7 if alternate-host redirects changed).

## Feeding generic improvements back

When a derived app develops a reusable improvement, promote it into the template:

- **If you maintain your own template fork**: run the [`absorb-from-apps`](https://github.com/lefmarna/harnavel/blob/main/.agents/skills/absorb-from-apps/SKILL.md) skill in the template repository. Its inventory script (`.agents/skills/absorb-from-apps/scripts/inventory.mjs`) automatically surfaces drift on shared paths (`trackedDrift`) and recurring additions across apps (`samePath` / `sameContent`), letting you adopt the cleanest design by quality rather than majority vote. Commit harness, skill, or guideline changes before benchmarking them with `scripts/eval-skill.ts` ([[Working with AI Agents|Working-with-AI-Agents]]). Then sync each derived app via `merge-template`.
- **To propose changes upstream to Harnavel**: open an [issue](https://github.com/lefmarna/harnavel/issues) or pull request (note that adoption is not guaranteed, as Harnavel is the author's personal foundation).

## Laravel and toolchain upgrades

Major framework and runtime upgrades (Laravel, PHP, Composer, Node, pnpm) happen in the template via `update-laravel-packages` (a two-phase sync against a fresh Laravel reference app), and derived apps pull them through `merge-template`. Routine updates and vulnerability fixes in derived apps are handled automatically by Renovate and the `security` / `security-fix` workflows ([[Deployment and Operations|Deployment-and-Operations]]).

---

← [[Verification Checklist|Verification-Checklist]] · [[Troubleshooting]] →
