[[日本語|テストと品質チェック]] | **English**

In Harnavel, tests are the behavioral specification. To change behavior, first write a failing test, then make it pass ([docs/testing-as-spec.md](https://github.com/lefmarna/harnavel/blob/main/docs/testing-as-spec.md)).

## Kinds of checks

| Kind | Tool | Covers | Location |
| --- | --- | --- | --- |
| Feature tests | Pest | Server behavior and the data passed to Inertia | `tests/Feature` |
| Architecture tests | Pest | Structural rules such as layer dependencies | `tests/Feature/Architecture` |
| Mutation testing | Pest (mutate) | Whether tests really detect a change in the implementation | Tests that declare `mutates()` |
| E2E tests | Playwright | Critical flows in a browser | `e2e/tests` |
| Frontend unit tests | Node's test runner | TypeScript logic | `resources/js/**/*.test.ts(x)` |
| Static analysis and formatting (PHP) | Larastan, Pint | PHP | — |
| Static analysis and formatting (frontend) | Oxlint, Oxfmt, TypeScript | JS / TS / CSS / Markdown | — |
| Link check | `pnpm lint:docs` | Relative links in the README and `docs/` | — |

- A new user-visible page needs both a Pest test and a Playwright test.
- Test titles are written in Japanese.
- Pest uses its own database (`<name>_testing`) and Playwright another (`<name>_e2e`), so neither touches development data.

## Running them

```bash
# PHP
mise run test                          # Pest
mise run test --filter=ログイン         # filter by title
mise run analyse                       # Larastan
mise run pint                          # format changed PHP files
mise run verify:backend                # Pint → Larastan → Pest (coverage ≥ 90%)

# Mutation
mise run mutate --min=100

# Frontend
pnpm fix                               # safe fixes and formatting
pnpm lint:check && pnpm types:check && pnpm format:check
pnpm test:unit
pnpm lint:docs

# E2E (install browsers once with pnpm playwright:install)
pnpm test:e2e                          # Chromium
pnpm test:e2e:ui                       # interactive UI
pnpm test:e2e:all                      # Chromium / Firefox / WebKit

# Everything (backend checks + mutation + E2E)
mise run verify:backend:full
```

E2E starts Vite and a dedicated server (the web port + 5) by itself. Do not run it in parallel within one worktree.

## Mutation testing

Mutation testing makes small breaking changes (mutants) to the implementation and checks that a test catches each one. A surviving mutant means a weak test or an unnecessary branch.

- It targets classes a test file declares with `mutates(SomeClass::class)`: deterministic logic with observable branches, not thin wiring or external-I/O orchestration.
- The passing score is 100%.
- Kill a survivor by strengthening assertions or simplifying the implementation. Weakening tests, adding mutation ignores, or removing `mutates()` needs a human's confirmation.

## CI

The GitHub Actions workflows:

| Workflow | When | What |
| --- | --- | --- |
| `quality` | Pull requests into `develop` / `main`, except drafts | Dependency audit, Pint, Larastan, lint, type check, build, Pest, E2E |
| `mutation` | Pull requests into `main` | Mutation testing; skipped for docs-only and frontend-only changes |
| `delivery` | Pushes to `develop` / `main` | Checks and deployment ([Deployment and Operations](https://github.com/lefmarna/harnavel/wiki/Deployment-and-Operations)). It does not run in the template repository itself |
| `security` | Daily and on pushes to `main` | Fixes vulnerable dependencies |

- Checks do not run on draft pull requests. Open a draft early and mark it ready when it is; until then the commit hooks check locally.
- Pull requests into `develop` do not run mutation testing, so run `mise run mutate --min=100` locally.
- Pull request E2E and mutation testing can move to CircleCI (optional; [docs/circleci.md](https://github.com/lefmarna/harnavel/blob/main/docs/circleci.md)).

Branching and the CI design are in [docs/branches-and-ci.md](https://github.com/lefmarna/harnavel/blob/main/docs/branches-and-ci.md).
