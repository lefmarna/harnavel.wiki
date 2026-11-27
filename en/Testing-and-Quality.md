[[日本語|テストと品質チェック]] | **English**

This page explains how Harnavel continuously safeguards application behavior and maintainability, along with the test, static-analysis, and CI commands used in daily work.

## How quality is enforced

Harnavel treats **tests as the behavioral specification** ([TADR-0001](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0001-tests-as-specification.md), [docs/testing-as-spec.md](https://github.com/lefmarna/harnavel/blob/main/docs/testing-as-spec.md)). Every behavior change begins with a failing test before implementation, keeping specifications and code aligned.

Rather than relying on isolated tools, four stages reinforce one another:

1. **Local implementation and testing**: Feature, E2E, and frontend unit tests verify behavior; architecture tests enforce layer boundaries and shared-hosting constraints; mutation testing confirms that tests actually catch broken logic.
2. **End-of-turn and pre-commit gates**: The AI-agent verification hook ([[Working with AI Agents|Working-with-AI-Agents]]) and Git pre-commit hooks ([[Development Environment|Development-Environment]]) automatically run formatting, linting, type checks, unit tests, and PHPStan.
3. **Pull request CI**: `quality` and `mutation` run repository-wide tests, builds, dependency audits, and workflow checks.
4. **Deployment gate**: `delivery` verifies untested commits, blocks releases that introduce new vulnerabilities, and validates Cloudflare and origin protection before updating the server.

## Kinds of checks

| Kind | Tool | Protects | Location |
| --- | --- | --- | --- |
| Feature tests | Pest | Server behavior and Inertia props | `tests/Feature` |
| Architecture tests | Pest | Layer dependencies, naming, shared-hosting constraints, DI bindings | `tests/Feature/Architecture` |
| Mutation testing | Pest (mutate) | Whether tests catch real logic changes | Tests declaring `mutates()` |
| E2E tests | Playwright | Critical browser flows and smoke checks | `e2e/tests` |
| Frontend unit tests | Node test runner | TypeScript logic and dev scripts | `resources/js/**/*.test.ts(x)`, `scripts/**/*.test.ts` |
| PHP static analysis & formatting | Larastan, Pint | Type safety and code style | — |
| Frontend static analysis & formatting | Vite+ (Oxlint / Oxfmt), TypeScript | Type-aware linting, browser/Node boundaries, formatting ([TADR-0009](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0009-frontend-quality-harness.md)) | — |
| Docs & deployment checks | `lint:docs`, deploy & toolchain scripts | Relative doc links, rsync excludes, PHP version alignment | `scripts/` |

- Every new user-visible Inertia page needs both a Pest test (server contract) and a Playwright test (browser flow).
- Test titles are written in Japanese.
- Pest uses `<db>_testing` and Playwright uses `<db>_e2e`, leaving the development database untouched.

## Architecture tests

`tests/Feature/Architecture/` mechanically prevents both humans and AI agents from introducing structural regressions or violating shared-hosting constraints:

- **Shared-hosting and safety rules**: Prohibits implementing `ShouldQueue` under `App`, direct `env()` calls under `App`, missing `strict_types`, and unsafe or debug helpers (`dd`, etc.).
- **Layer boundaries and naming**: Prevents Models, Actions, Services, Repositories, Params, and ViewModels from depending on Controllers; restricts FormRequests to Controllers; enforces `final readonly` HTTP-independent classes in `App\Params`.
- **DI binding completeness**: Verifies that every `Repositories/*/*RepositoryContract` and `Services/*/*ServiceContract` is bound as a singleton and resolves cleanly.

## Mutation testing

High line coverage does not guarantee strong assertions. Mutation testing injects small breaking changes (mutants) into code and checks that tests fail; a surviving mutant indicates either a weak test or an unnecessary branch.

- **Scope**: Classes declared with `mutates(SomeClass::class)` in test files—deterministic business logic with observable branches, excluding thin wiring or external-I/O orchestration.
- **Threshold**: 100% mutation score.
- **Resolving survivors**: Strengthen assertions or simplify the implementation. Weakening tests, adding ignore annotations, or removing `mutates()` requires human confirmation.

## Running checks

```bash
# PHP
mise run test                          # Pest
mise run test --filter=ログイン         # filter by title
mise run analyse                       # Larastan
mise run pint                          # format changed PHP files
mise run verify:backend                # Pint → Larastan → Pest (coverage ≥ 90%)

# Mutation
mise run mutate --min=100

# Frontend and docs
pnpm fix                               # Oxlint auto-fixes and Oxfmt formatting
pnpm lint:check && pnpm types:check && pnpm format:check
pnpm test:unit
pnpm lint:docs

# E2E (install browsers once with pnpm playwright:install)
pnpm test:e2e                          # Chromium
pnpm test:e2e:ui                       # interactive UI
pnpm test:e2e:all                      # Chromium / Firefox / WebKit

# Full suite (backend checks + mutation + Chromium E2E)
mise run verify:backend:full
```

Playwright starts Vite and its dedicated E2E server (web port + 5) automatically. Never run multiple Playwright invocations concurrently inside the same worktree.

## CI workflows

| Workflow | Trigger | What it runs |
| --- | --- | --- |
| `quality` | Non-draft PRs to `develop` / `main` | Dependency audit, Pint, Larastan, Oxlint / Oxfmt, TypeScript, `actionlint`, `lint:docs`, deploy-config checks, build, Pest, E2E |
| `mutation` | Non-draft PRs to `main` | Mutation testing (skipped for docs-only or frontend-only changes) |
| `delivery` | Pushes to `develop` / `main`, manual dispatch | Quality checks for unverified trees, dependency audit, Cloudflare pre-check, XServer deployment (disabled in the template repo itself; [Deployment and Operations](https://github.com/lefmarna/harnavel/wiki/Deployment-and-Operations)) |
| `security` | Daily and on pushes to `main` | Automated lockfile vulnerability fixes and branch issues for manual cases ([TADR-0018](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0018-audit-driven-security-fixes.md)) |

- **Use draft PRs**: CI does not run on drafts, so open a draft early while relying on pre-commit hooks locally, then mark it ready when prepared.
- **Verified build reuse**: When a merged commit has the exact Git tree already verified by a PR run, `delivery` reuses the built artifacts instead of retesting.
- **Mutation testing on `develop` PRs**: `mutation` runs only on PRs into `main`, so run `mise run mutate --min=100` locally before merging to `develop`.
- **Optional CircleCI offload**: Pull request E2E and mutation testing can be offloaded to CircleCI ([docs/circleci.md](https://github.com/lefmarna/harnavel/blob/main/docs/circleci.md)).

See [docs/branches-and-ci.md](https://github.com/lefmarna/harnavel/blob/main/docs/branches-and-ci.md) for the complete branching and CI design.

---

← [[Working with AI Agents|Working-with-AI-Agents]] · [[Cloudflare Setup|Cloudflare-Setup]] →
