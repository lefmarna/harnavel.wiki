[[日本語|テストと品質チェック]] | **English**

This page explains Harnavel's layered quality enforcement (Inner Loop to Outer Loop): tests-as-specification, architecture and contract tests, custom PHPStan rules, automated Playwright E2E guards, mutation testing, verification commands, and CI workflows.

## Tests as specification

Harnavel treats **tests as the behavioral specification** ([TADR-0001](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0001-tests-as-specification.md), [docs/testing-as-spec.md](https://github.com/lefmarna/harnavel/blob/main/docs/testing-as-spec.md)). Every behavior change begins with a failing test, retaining only durable specs that catch concrete defects beyond existing checks (omitting duplicates, implementation restatements, one-off verification, and CI wiring tests outside TADR-0001's deployment-safety exceptions).

Direct human review remains required for areas automated checks cannot prove: security design, migrations, concurrency, side effects, and delivery or gate changes.

## Kinds of checks

| Kind | Tool | Protects | Location |
| --- | --- | --- | --- |
| Feature & security contract tests | Pest | Server behavior, Inertia props type parity (`PagePropTypesTest`), boot guards (`ProductionBootTest`), history encryption (`BrowserHistoryTest`), security headers, Year-2038 safety (`Year2038Test`) | `tests/Feature` |
| Architecture & contract tests | Pest | Layer dependencies, naming, shared-hosting constraints (no queueing, minute-zero schedule), DI & contract parity, no dev dependencies in `App`, write-route protection | `tests/Feature/Architecture`, `tests/Feature/Console/ScheduleTest.php`, `tests/Feature/Security/RouteProtectionTest.php` |
| Mutation testing | Pest (mutate) | Whether tests catch real logic changes (100% score on opted-in classes) | Tests declaring `mutates()` |
| E2E tests | Playwright | Critical browser flows, smoke checks, per-screen Japanese accessible names, **auto JS error & CSP violation detection**, and **full-run Inertia page coverage** | `e2e/tests`, `e2e/support/fixtures.ts`, `e2e/page-coverage-reporter.ts` |
| Unit tests (frontend, scripts & E2E helpers) | Vite+ (`vp test`) | TypeScript logic, end-of-turn hook, CI helpers, template inventory, E2E page-coverage logic, and deployment contracts (below) | `resources/js/**/*.test.ts(x)`, `scripts/**/*.test.ts`, `e2e/**/*.test.ts` |
| PHP static analysis & formatting | Larastan (`level: max` + custom rules), Pint | Type safety, missing translations, logging policy (`LogContextRule`), no queued mail (`QueuedMailRule`), repository seams (`RepositoryOwnedModelRule`), code style | `phpstan.neon.dist`, `tests/Support/PHPStan/` |
| Frontend static analysis & formatting | Vite+ (Oxlint / Oxfmt), TypeScript, Knip | Type-aware linting, no circular imports, browser/Node runtime separation, unused files and dependencies (`unused:check`), formatting ([TADR-0009](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0009-frontend-quality-harness.md)) | `vite.config.ts`, `tsconfig.json`, `knip.jsonc` |
| Config & deployment-contract checks | `actionlint`, `shellcheck`, `lint:docs`, deploy-contract tests (run by `vp test`; require host `rsync`) | Workflows, shell scripts, relative doc links, deploy lifecycle, rsync excludes, PHP series alignment (TADR-0001 exceptions) | `.github/workflows/`, `scripts/*.test.ts` |

- Test titles are written in Japanese.
- Pest uses `<db>_testing` (serialized per worktree via `scripts/run-pest-locked.sh`) and Playwright uses `<db>_e2e`, leaving the development database untouched.

## Mechanically enforced design rules and tests

### Architecture and contract tests

- **Shared-hosting and safety rules**: Prohibits implementing `ShouldQueue` or queueing (`dispatch`, `Queue`) under `App`, direct `env()` calls under `App`, missing `strict_types`, unsafe or debug helpers, and using dev dependencies (`packages-dev`, `tests/`) in `App` (`ArchTest.php`).
- **Minute-zero scheduler rule**: Verifies every scheduled task starts at minute zero and is not repeatable (`ScheduleTest.php`, [TADR-0017](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0017-hourly-scheduler.md)).
- **Write-route protection**: Verifies every state-changing route (outside `GET` / `HEAD` / `OPTIONS`) passes through auth/guest checks (`Authenticate` / `RedirectIfAuthenticated`) or rate limiting (`ThrottleRequests`) (`RouteProtectionTest.php`).
- **Layer boundaries and naming**: Prevents Models, Actions, Services, Repositories, Params, and ViewModels from depending on Controllers; restricts concrete repository classes to `App\Repositories` and `App\Providers`; prevents Models from depending on Services, Repositories, or HTTP; restricts FormRequests to Controllers; enforces `final readonly` HTTP-independent classes in `App\Params` (`ArchTest.php`).
- **DI binding and repository completeness**: Verifies every `Repositories/*/*RepositoryContract` and `Services/*/*ServiceContract` is bound as a singleton and resolves cleanly, every class under `app/Repositories` implements its `*RepositoryContract`, and each contract sits under its matching model name (`BindingCompletenessTest.php`).
- **Inertia props type contract**: Verifies `resources/js/types/page-props.ts` matches PHP `@return` array shapes and that no two ViewModels produce the same type name (`PagePropTypesTest.php`, [TADR-0005](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0005-backend-module-seams.md)).
- **Year-2038 and runtime contracts**: Prohibits `timestamp` columns across all tables and verifies post-2038 DB session writes (`Year2038Test.php`). `ProductionBootTest.php` verifies `APP_DEBUG=true` boot refusal and `trustHosts`, while `BrowserHistoryTest.php` verifies Inertia history encryption and clearing on logout, account deletion, and revoked sessions.

### PHPStan `level: max` and custom rules

`phpstan.neon.dist` runs at `level: max` with strict flags (model properties, missing translations, requiring comments on `@phpstan-ignore`, etc.) plus three custom rules covered by their own specs (`tests/Feature/PHPStan/CustomRulesTest.php`):

- **`LogContextRule`**: Catches common [docs/logging-guidelines.md](https://github.com/lefmarna/harnavel/blob/main/docs/logging-guidelines.md) violations across `Log::*()`, `LoggerInterface`, and `logger()` / `info()` helpers, requiring fixed English messages and constant-keyed context arrays while rejecting sensitive key/property names (`password`, `token`, `secret`, `email`, `phone`, etc.), objects, and `$e->getMessage()` (it does not trace variable origins, and unhandled exceptions still retain their messages in server logs via Laravel's handler, so manual review still applies).
- **`QueuedMailRule`**: Prevents silently synchronous mail sends on the `sync` connection by rejecting `Mail::queue()`, `later()`, etc., directing post-response mail to `send()` inside `defer()` ([docs/infrastructure.md](https://github.com/lefmarna/harnavel/blob/main/docs/infrastructure.md)).
- **`RepositoryOwnedModelRule`**: Statically enforces [TADR-0005](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0005-backend-module-seams.md), rejecting direct Eloquent access or direct `DB::table()` queries for any model with a `<Model>RepositoryContract` outside `App\Models`, `App\Repositories`, `Database`, `Tests`, and migrations.

### Frontend unused and cycle checks

- **Knip (`pnpm unused:check`, `knip.jsonc`)**: Reports unused files and unused or undeclared dependencies (unused exports stay unreported for bundled UI parts). Runs in pre-commit hooks, the end-of-turn hook, and CI ([TADR-0009](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0009-frontend-quality-harness.md)).
- **No circular imports (`import/no-cycle`)**: Oxlint flags circular module dependencies as errors.

### Automated Playwright E2E guards (JS errors, CSP violations, and Inertia page coverage)

In addition to explicit browser flows, two automatic guards run across Playwright tests:

- **Automatic JS error and CSP violation checks (`e2e/support/fixtures.ts`)**: Every E2E test automatically fails if any uncaught `pageerror` or `securitypolicyviolation` event occurs, catching missing script nonces even under local debug mode's `Content-Security-Policy-Report-Only`.
- **Inertia screen coverage (`e2e/page-coverage-reporter.ts` / `e2e/page-coverage.ts`)**: On a full E2E run, Playwright records every Inertia page component actually rendered (`inertia:navigate` and `inertia:success`, ignoring prefetches) and fails the suite if any `.tsx` page under `resources/js/pages` was never displayed, preventing new screens from shipping without browser coverage.
  - Files and directories prefixed with `_` under `resources/js/pages` are treated as helper components and excluded.
  - Pages that cannot reasonably be reached in E2E (such as `errors/server-error`) are registered with a rationale in `EXCLUDED_PAGES` inside `e2e/page-coverage.ts`.
  - Screen coverage is skipped automatically when sharding, filtering via `-g` / `--grep` / `--test-list`, running a subset of spec files, or when not all scheduled tests complete (printing the reason to stderr).

## Mutation testing

High line coverage does not guarantee strong assertions. Mutation testing injects small breaking changes (mutants) and verifies that tests fail.

- **Scope (not the whole codebase)**: Applies only to classes declared with `mutates(SomeClass::class)` in test files: deterministic business logic with observable branches, excluding thin wiring and external-I/O orchestration.
- **Threshold**: 100% mutation score on declared classes. Note that if a declaring test file's own tests never execute the class, zero mutants are generated and the run still passes; verify mutant counts after replacing a screen a declaration depended on.
- **Inner Loop vs. Outer Loop**: Run `mise run mutate:changed` locally in the Inner Loop to test only changed classes and specs, and let `main` PR CI verify every declared class in parallel in the Outer Loop.
- **Resolving survivors**: Strengthen assertions or simplify implementation. Weakening tests, adding ignore annotations, or removing `mutates()` requires human confirmation.

## Running checks

When run by an agent, Pest and Larastan output is compacted by `laravel/pao` ([[Working with AI Agents|Working-with-AI-Agents]]).

```bash
# PHP (Inner Loop)
mise run test                                            # Pest (with per-worktree lock)
mise run test --filter=ログイン                           # filter by title
mise run analyse                                         # Larastan (level: max + custom rules)
mise run pint                                            # format changed PHP files (--format=agent)
mise run page-props                                      # regenerate Inertia prop types from PHP @return
mise run verify:backend                                  # Pint → Larastan → Pest (coverage ≥ 90%)

# Mutation
mise run mutate:changed                                  # changed classes and specs only (Inner Loop)
mise run mutate --min=100                                # all declared classes

# Frontend, unit tests, and docs
pnpm fix                                                 # Oxlint auto-fixes and Oxfmt formatting
pnpm lint:check && pnpm types:check && pnpm unused:check && pnpm format:check
pnpm test:unit                                           # Vite+ (vp test) unit tests, including deploy contracts
pnpm lint:docs

# E2E (install browsers once with pnpm playwright:install)
pnpm test:e2e                                            # Chromium (includes Inertia page coverage on full runs)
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
| `quality` | Non-draft PRs to `develop` / `main`, manual dispatch | Ratcheted dependency audit, Pint, Boost output check (template repo only), Larastan (including custom rules), Oxlint / Oxfmt, TypeScript, Knip (`unused:check`), `actionlint`, `shellcheck`, `lint:docs`, `vp test` (including deploy contracts), build, Pest (coverage ≥ 90%), Playwright E2E (the entire `reusable-quality` run is skipped on a same-repo `develop` → `main` release PR when its merged tree matches `develop`) |
| `mutation` | Non-draft PRs to `main`, manual dispatch | Shards declared `mutates()` classes via `scripts/ci/mutation-shard.php` across **3 parallel jobs** (skipped via `paths-ignore` for docs/frontend/E2E-only changes; manual-dispatch only when CircleCI offload is enabled) |
| `delivery` | Pushes to `develop` / `main`, manual dispatch | Verified-tree build reuse (or `reusable-quality` fallback), dependency audit against last deployed release, Cloudflare pre-check, XServer deployment (disabled in the template repo itself; [Deployment and Operations](https://github.com/lefmarna/harnavel/wiki/Deployment-and-Operations)) |
| `security` | Daily, pushes to `main`, manual dispatch (runs only on schedule or the default branch) | Fixes resolvable vulnerable dependencies in lockfiles (and back-merges `main` fixes into `develop`) on `security-fix/<base>`, dispatches `security-fix`, and tracks unresolved manual cases in one issue per branch ([TADR-0018](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0018-audit-driven-security-fixes.md)) |
| `security-fix` | `workflow_dispatch` only (dispatched by `security` on `security-fix/<base>`; verification skipped on any other ref) | Verifies `security-fix/<base>` with `reusable-quality` and fast-forwards `<base>` on success (if a protected branch refuses fast-forward or a step fails, comments on the branch issue with PR or troubleshooting details) |
| `branch-cleanup` | Merged PRs | Safely deletes merged feature branches while preserving `main`, `develop`, the default branch, and any branch referenced by an open PR |

- **Use draft PRs**: CI does not run on drafts, so open a draft early while relying on local hooks, then mark it ready when prepared.
- **Verified build reuse**: When a merged commit has the exact Git tree already verified by a trusted PR run, `delivery` reuses the built artifacts instead of retesting.
- **Mutation testing on `develop` PRs**: `mutation` runs only on PRs into `main`, so run `mise run mutate:changed` locally before merging to `develop`.
- **Optional CircleCI + GCS offload (setup order matters)**: Following [docs/circleci.md](https://github.com/lefmarna/harnavel/blob/main/docs/circleci.md), **configure CircleCI PR triggers and Google Cloud Storage (GCS) IAM permissions first, and set the `E2E_RECORD_BUCKET` and `GCP_WORKLOAD_IDENTITY_PROVIDER` Actions variables last** to switch pull request Playwright E2E and 4x parallel `main` PR mutation testing to CircleCI (**setting `E2E_RECORD_BUCKET` beforehand disables GitHub Actions PR E2E and `main` PR mutation testing without an active replacement**). CircleCI writes passing Git tree proofs (`<owner>/<repo>/e2e/<tree>.json`, auto-deleted after 3 days) to GCS over OIDC (Workload Identity Federation), and `delivery` verifies that proof via OIDC to skip retesting. If no valid proof exists (such as when CircleCI is out of credits), `delivery` falls back to running post-merge E2E on GitHub Actions (it does not run mutation testing; [TADR-0015](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0015-circleci-pull-request-checks.md)).

See [docs/branches-and-ci.md](https://github.com/lefmarna/harnavel/blob/main/docs/branches-and-ci.md) for the complete branching and CI design.

---

← [[Working with AI Agents|Working-with-AI-Agents]] · [[Cloudflare Setup|Cloudflare-Setup]] →
