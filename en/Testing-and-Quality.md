[[日本語|テストと品質チェック]] | **English**

This page explains how Harnavel safeguards application behavior and maintainability across its **Inner Loop** and **Outer Loop**, along with the tests, custom PHPStan rules, commands, and CI workflows used daily.

## Inner Loop and Outer Loop quality enforcement

Harnavel treats **tests as the behavioral specification** ([TADR-0001](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0001-tests-as-specification.md), [docs/testing-as-spec.md](https://github.com/lefmarna/harnavel/blob/main/docs/testing-as-spec.md)). Every behavior change begins with a failing test before implementation so specifications and code stay aligned. At the same time, only durable specs that catch concrete defects beyond existing checks are retained—omitting duplicates, implementation restatements, one-off verifications, and CI wiring checks outside TADR-0001's deployment-safety exceptions.

Rather than running disconnected tools, fast **Inner Loop** feedback and continuous **Outer Loop** gates reinforce one another:

**Inner Loop (local development and agent turns)**
1. **Test-first specs and deterministic guards**: Feature, E2E, and frontend unit tests verify behavior; architecture and contract tests (minute-zero scheduling, write-route protection) plus PHPStan `level: max` with custom rules enforce design boundaries and shared-hosting constraints mechanically. Scoped mutation testing checks the changed `mutates()` classes.
2. **End-of-turn and pre-commit gates**: The AI-agent verification hook (`stop-verify.mjs`, including affected Pest `--tia` with a 3-block cap; [[Working with AI Agents|Working-with-AI-Agents]]) and Git pre-commit hooks (`pnpm check:hooks`; [[Development Environment|Development-Environment]]) run formatting, linting, type checks, unit tests, and PHPStan automatically.

**Outer Loop (PRs, CI, deployment, and maintenance)**
3. **Pull request CI**: `quality` runs repository-wide tests, builds, ratcheted dependency audits, workflow/shell lint, and deployment-contract checks; `mutation` runs all `mutates()` classes in parallel on `main` PRs (with optional CircleCI + GCS offload).
4. **Deployment gate and continuous remediation**: `delivery` reuses verified builds by Git tree, blocks releases that add vulnerabilities over the last deployed release, and pre-verifies Cloudflare and origin protection before updating XServer, while `security` / `security-fix` and Renovate keep dependencies patched.

## Kinds of checks

| Kind | Tool | Protects | Location |
| --- | --- | --- | --- |
| Feature tests | Pest | Server behavior and Inertia props | `tests/Feature` |
| Architecture & contract tests | Pest | Layer dependencies, naming, shared-hosting constraints (no `ShouldQueue`, minute-zero schedule), DI bindings, write-route protection | `tests/Feature/Architecture`, `tests/Feature/Console/ScheduleTest.php`, `tests/Feature/Security/RouteProtectionTest.php` |
| Mutation testing | Pest (mutate) | Whether tests catch real logic changes (100% score) | Tests declaring `mutates()` |
| E2E tests | Playwright | Critical browser flows, smoke checks, and per-screen Japanese accessible names | `e2e/tests` |
| Frontend & script unit tests | Node test runner | TypeScript logic, hooks, CI helpers, and template inventory scripts | `resources/js/**/*.test.ts(x)`, `scripts/**/*.test.ts` |
| PHP static analysis & formatting | Larastan (`level: max` + custom rules), Pint | Type safety, missing translations, logging policy (`LogContextRule`), repository seams (`RepositoryOwnedModelRule`), code style | `phpstan.neon.dist`, `tests/Support/PHPStan/` |
| Frontend static analysis & formatting | Vite+ (Oxlint / Oxfmt), TypeScript | Type-aware linting, browser/Node boundaries, formatting ([TADR-0009](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0009-frontend-quality-harness.md)) | `vite.config.ts`, `tsconfig.json` |
| Config & deployment-contract checks | `actionlint`, `shellcheck`, `lint:docs`, 3 deploy-contract scripts | Workflows, shell scripts, relative doc links, deploy lifecycle, rsync excludes, PHP series alignment (TADR-0001 exceptions) | `scripts/` |

- Every new user-visible Inertia page needs both a Pest test (server contract) and a Playwright test (browser flow).
- Test titles are written in Japanese.
- Pest uses `<db>_testing` (serialized per worktree via `scripts/run-pest-locked.sh`) and Playwright uses `<db>_e2e`, leaving the development database untouched.

## Architecture, contract tests, and custom PHPStan rules

Prose conventions erode over time for both humans and AI agents. Harnavel translates recurring architectural and operational invariants into deterministic tests and static-analysis rules that fail fast in the Inner Loop.

### Architecture and contract tests

- **Shared-hosting and safety rules**: Prohibits implementing `ShouldQueue` under `App`, direct `env()` calls under `App`, missing `strict_types`, and unsafe or debug helpers (`dd`, etc.) (`ArchTest.php`).
- **Minute-zero scheduler rule**: Verifies every scheduled task starts at minute zero and is not repeatable (`ScheduleTest.php`, [TADR-0017](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0017-hourly-scheduler.md)).
- **Write-route protection**: Verifies every state-changing route (outside `GET` / `HEAD` / `OPTIONS`) passes through authentication/guest checks (`Authenticate` / `RedirectIfAuthenticated`) or rate limiting (`ThrottleRequests`) (`RouteProtectionTest.php`).
- **Layer boundaries and naming**: Prevents Models, Actions, Services, Repositories, Params, and ViewModels from depending on Controllers; prevents Models from depending on Services, Repositories, or HTTP; restricts FormRequests to Controllers; enforces `final readonly` HTTP-independent classes in `App\Params` (`ArchTest.php`).
- **DI binding and repository completeness**: Verifies every `Repositories/*/*RepositoryContract` and `Services/*/*ServiceContract` is bound as a singleton and resolves cleanly, and that every class under `app/Repositories` implements its `*RepositoryContract` (`BindingCompletenessTest.php`).

### PHPStan `level: max` and custom rules

`phpstan.neon.dist` runs at `level: max` with strict flags (model properties, missing translations, requiring comments on `@phpstan-ignore`, etc.) plus two custom rules verified by their own specs (`tests/Feature/PHPStan/CustomRulesTest.php`):

- **`LogContextRule`**: Helps catch common [docs/logging-guidelines.md](https://github.com/lefmarna/harnavel/blob/main/docs/logging-guidelines.md) violations on explicit `Log::*()` facade calls in application code—requiring fixed English log messages and constant-keyed context arrays while rejecting sensitive key/property names (`password`, `token`, `secret`, `email`, `phone`, etc.), objects, and `$e->getMessage()` (it does not trace values stored in variables, and unhandled exceptions still retain their messages in server logs via Laravel's exception handler, so review against the guidelines still applies).
- **`RepositoryOwnedModelRule`**: Statically enforces [TADR-0005](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0005-backend-module-seams.md)—rejecting direct static calls or persistence methods (`save`, `update`, `delete`, etc.) on any model that has a `<Model>RepositoryContract` outside `App\Models`, `App\Repositories`, `Database`, `Tests`, and migrations.

## Mutation testing

High line coverage does not guarantee strong assertions. Mutation testing injects small breaking changes (mutants) into code and checks that tests fail; a surviving mutant indicates either a weak test or an unnecessary branch.

- **Scope**: Classes declared with `mutates(SomeClass::class)` in test files—deterministic business logic with observable branches, excluding thin wiring or external-I/O orchestration.
- **Threshold**: 100% mutation score.
- **Inner Loop vs. Outer Loop**: Run scoped `--class` checks locally in the Inner Loop for changed classes, and let `main` PR CI verify every declared class in parallel in the Outer Loop.
- **Resolving survivors**: Strengthen assertions or simplify the implementation. Weakening tests, adding ignore annotations, or removing `mutates()` requires human confirmation.

## Running checks

When invoked from an AI-agent session, `mise.toml` forwards agent environment variables into the container so `laravel/pao` compacts Pest and Larastan output automatically.

```bash
# PHP (Inner Loop)
mise run test                                            # Pest (with per-worktree lock)
mise run test --filter=ログイン                           # filter by title
mise run analyse                                         # Larastan (level: max + custom rules)
mise run pint                                            # format changed PHP files (--format=agent)
mise run verify:backend                                  # Pint → Larastan → Pest (coverage ≥ 90%)

# Mutation
mise run mutate --min=100 --class='App\Foo,App\Bar'      # fast scoped run on changed classes (Inner Loop)
mise run mutate --min=100                                # all declared classes

# Frontend, docs, and deploy contracts (test:deploy-rsync-excludes requires host rsync)
pnpm fix                                                 # Oxlint auto-fixes and Oxfmt formatting
pnpm lint:check && pnpm types:check && pnpm format:check
pnpm test:unit
pnpm lint:docs
pnpm test:deploy-lifecycle && pnpm test:deploy-rsync-excludes && pnpm test:toolchain-versions

# E2E (install browsers once with pnpm playwright:install)
pnpm test:e2e                                            # Chromium
pnpm test:e2e:ui                                         # interactive UI
pnpm test:e2e:all                                        # Chromium / Firefox / WebKit

# Full suite (backend checks + full mutation + Chromium E2E)
mise run verify:backend:full
```

Playwright starts Vite and its dedicated E2E server (web port + 5) automatically. Never run multiple Playwright invocations concurrently inside the same worktree.

## CI workflows (Outer Loop)

![CI/CD Pipeline and Optional CircleCI + GCS Flow](images/ci-cd-flow-en.png)

| Workflow | Trigger | What it runs |
| --- | --- | --- |
| `quality` | Non-draft PRs to `develop` / `main`, manual dispatch | Ratcheted dependency audit, Pint, Larastan (including custom rules), Oxlint / Oxfmt, TypeScript, `actionlint`, `shellcheck`, `lint:docs`, 3 deploy-contract checks, build, Pest (coverage ≥ 90%), E2E (the entire `reusable-quality` run is skipped on a same-repo `develop` → `main` release PR when its merged tree matches `develop`) |
| `mutation` | Non-draft PRs to `main`, manual dispatch | Shards declared `mutates()` classes via `scripts/ci/mutation-shard.php` across **3 parallel jobs** (skipped for docs-only or frontend-only changes; manual-dispatch only when CircleCI offload is enabled) |
| `delivery` | Pushes to `develop` / `main`, manual dispatch | Verified-tree build reuse (or `reusable-quality` fallback), dependency audit against last deployed release, Cloudflare pre-check, XServer deployment (disabled in the template repo itself; [Deployment and Operations](https://github.com/lefmarna/harnavel/wiki/Deployment-and-Operations)) |
| `security` | Daily, pushes to `main`, manual dispatch (runs only on schedule or the default branch) | Fixes resolvable vulnerable dependencies in lockfiles (and back-merges `main` fixes into `develop`) on `security-fix/<base>`, dispatches `security-fix`, and tracks unresolved manual cases in one issue per branch ([TADR-0018](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0018-audit-driven-security-fixes.md)) |
| `security-fix` | `workflow_dispatch` only (dispatched by `security` on `security-fix/<base>`; verification is skipped on any other ref) | Verifies `security-fix/<base>` with `reusable-quality` and fast-forwards `<base>` on success (if a protected branch refuses fast-forward or a step fails, comments on the branch issue with PR or troubleshooting details) |
| `branch-cleanup` | Merged PRs | Safely deletes merged feature branches while preserving `main`, `develop`, the default branch, and any branch referenced by an open PR |

- **Use draft PRs**: CI does not run on drafts, so open a draft early while relying on Inner Loop hooks locally, then mark it ready when prepared.
- **Verified build reuse**: When a merged commit has the exact Git tree already verified by a trusted PR run, `delivery` reuses the built artifacts instead of retesting.
- **Mutation testing on `develop` PRs**: `mutation` runs only on PRs into `main`, so run `mise run mutate --min=100 --class='...'` locally for changed classes before merging to `develop`.
- **Optional CircleCI + GCS offload**: Following [docs/circleci.md](https://github.com/lefmarna/harnavel/blob/main/docs/circleci.md), configure the CircleCI PR triggers and Google Cloud Storage (GCS) permissions first, then set the `E2E_RECORD_BUCKET` and `GCP_WORKLOAD_IDENTITY_PROVIDER` Actions variables last to switch pull request Playwright E2E and 4x parallel `main` PR mutation testing to CircleCI (setting `E2E_RECORD_BUCKET` beforehand disables GitHub Actions PR E2E and `main` PR mutation testing without an active replacement). CircleCI records passing Git trees (`<owner>/<repo>/e2e/<tree>.json`, deleted automatically after 3 days) in GCS over OIDC (Workload Identity Federation), and `delivery` verifies that record via OIDC to skip retesting. If no valid record exists—such as when CircleCI is out of credits—`delivery` falls back to running post-merge E2E on GitHub Actions (it does not run mutation testing; [TADR-0015](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0015-circleci-pull-request-checks.md)).

See [docs/branches-and-ci.md](https://github.com/lefmarna/harnavel/blob/main/docs/branches-and-ci.md) for the complete branching and CI design.

---

← [[Working with AI Agents|Working-with-AI-Agents]] · [[Cloudflare Setup|Cloudflare-Setup]] →
