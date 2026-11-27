[[日本語|テンプレート更新の取り込み]] | **English**

Harnavel is not a scaffold you copy once. Improvements are meant to travel both ways: template updates flow into derived apps, and generic improvements grown in an app flow back to the template ([TADR-0003](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0003-template-ownership.md)).

## Who owns what

Every file and hunk falls into one of three groups.

| Group | Rule | Examples |
| --- | --- | --- |
| **Shared** | Follow the template | Authentication and settings foundations, test infrastructure, architecture rules, CI, Template ADRs, bundled skills |
| **Hybrid** | Take template-origin changes, keep app content | `README.md`, `AGENTS.md`, `delivery.yml`, `mise.toml`, `renovate.json`, dependency manifests |
| **App-owned** | Preserve the app | Domain behavior, pages and copy, branding, environment values, lockfiles, `GLOSSARY.md`, App ADRs |

The closer a derived app keeps the template's names and structure, the easier later merges are. A generic improvement belongs in the template, not in one app's private variation.

## Pulling template updates

Prerequisite: the template is registered as a remote named `template` ([[Getting Started|Getting-Started]]).

In a worktree for the merge, ask an agent to run the [`merge-template`](https://github.com/lefmarna/harnavel/blob/main/.agents/skills/merge-template/SKILL.md) skill. It:

1. Runs `git pull --no-commit --no-ff template main`, which stops before committing even without conflicts.
2. Resolves each conflict by the ownership groups above.
3. Reviews the README and dependencies, including files that merged cleanly.
4. Runs checks and stops with the result staged, so you review before committing.

The skill takes care of these in particular:

- **README**: a derived app's README comes from a dedicated scaffold. Only the bodies of the `app:overview`, `app:development`, and `app:notices` blocks belong to the app; everything else follows the scaffold. `README.en.md`, the template's own English introduction, is deleted.
- **Dependencies**: constraints the template declares are shared, and lockfiles are app-owned. The template's lockfiles are never adopted as they are.
- **Calibration points**: where shared tests reach app pages (`home` in `config/fortify.php`, `e2e/support/auth.ts`, `tests/Pest.php`, and a few more), the app's values stay.
- **Migrations**: when the template folds migrations, an app whose production database cannot be rebuilt keeps the ones it already applied.
- **Bundled skills**: kept identical to the template's.

Keep a template merge separate from routine dependency updates and unrelated fixes, so a regression stays attributable.

### When Cloudflare or delivery settings change

When a merge touches `delivery.yml`, `.htaccess`, `.htaccess.develop`, `public/.htaccess`, or `public/index.php`, the skill reports these checks as remaining work. Delivery does not check the ACME path or alternate hosts such as `www`, so a person does.

1. **Before deploying** (environments with Access): on every host the Transform Rules cover, anonymous requests for `/`, `/up`, and a static file redirect to Access's sign-in, and Zero Trust's only exception is the `/.well-known/acme-challenge/*` Bypass ([[Verification Checklist|Verification-Checklist]] 2-1 and 2-9).
2. **After deploying** (every environment host): an unauthenticated `http://` request for a probe file placed under `/.well-known/acme-challenge/` returns the expected body (section 3 of the same page), and alternate hosts such as `www` redirect to the canonical URL (1-7).

## Sending improvements back

When a derived app produces an improvement every app could use, move it into the template.

- **You own the template** (for example a fork of Harnavel that serves as your own template): in the template repository, ask for the [`absorb-from-apps`](https://github.com/lefmarna/harnavel/blob/main/.agents/skills/absorb-from-apps/SKILL.md) skill. It compares several derived apps with the template, picks the best version of each change worth sharing, and applies it to the template. Each app then pulls and converges.
- **You want to propose it to Harnavel itself**: open an [issue](https://github.com/lefmarna/harnavel/issues) or a pull request. Harnavel is the author's personal foundation, so adoption is not promised.

## Laravel and toolchain upgrades

Upgrades of Laravel, PHP, Node, pnpm, and the like happen in the template (the `update-laravel-packages` skill), and derived apps receive them through the merge above. Renovate and the `security` workflow handle a derived app's routine updates ([[Deployment and Operations|Deployment-and-Operations]]).
