[[日本語|テストと品質チェック]] | **English**

This page explains how to run Harnavel's deterministic checks (tests and automated checks that always return the same result for the same code), which custom rules exist, and what CI does.

## Common commands

The PHP checks and the E2E tests use the containers. Start them first with `mise run up`.

| I want to | Command |
| --- | --- |
| Run the PHP tests | `mise run test` |
| Filter by name | `mise run test --filter=ログイン` |
| Run PHP formatting, static analysis, and tests together | `mise run verify:backend` |
| Run static analysis only | `mise run analyse` |
| Format the PHP files you changed | `mise run pint` |
| Apply lint fixes and formatting | `pnpm fix` |
| Check the frontend | `pnpm lint:check`, `pnpm types:check`, `pnpm unused:check`, `pnpm format:check` |
| Run the unit tests | `pnpm test:unit` |
| Check documentation links | `pnpm lint:docs` |
| Run E2E tests | `pnpm test:e2e` |
| Run mutation testing on what you changed | `mise run mutate:changed` |
| Run all backend checks, mutation testing, and E2E | `mise run verify:backend:full` |

Before your first E2E run, install the browsers with `pnpm playwright:install`. The tests start Vite and their own PHP server, so you don't have to build first. `pnpm test:e2e:ui` opens an interactive window, and `pnpm test:e2e:all` runs in three browsers.

Don't run Pest or Playwright twice at the same time in one worktree. Both runs would use the same test database.

## What runs when

| Check | Commit | End of agent turn | Pull request |
| --- | :-: | :-: | :-: |
| Lint, types, unused code, unit tests, documentation links, Larastan | ✓ | ✓ | ✓ |
| Pest | | Affected tests | ✓ |
| E2E | | | ✓ |
| Mutation testing | | | Only for pull requests into `main` |

[[Working with AI Agents|Working-with-AI-Agents]] explains the stop hook. Mutation testing doesn't run on pull requests into `develop`. If you change a class covered by `mutates()`, run `mise run mutate:changed` locally.

## Testing approach

- Start every behavior change with a failing test.
- Keep only tests that protect behavior you want to preserve. Don't keep duplicates or one-off checks.
- Write test names in Japanese.

See [docs/testing-as-spec.md](https://github.com/lefmarna/harnavel/blob/main/docs/testing-as-spec.md) for details.

## Custom rules

On top of the usual checks, Harnavel has rules that protect its own design. [[Troubleshooting]] explains how to fix each error.

### Custom PHPStan rules

| Identifier | What it prevents |
| --- | --- |
| `app.logContext` | Writing secrets or personal data to logs, or embedding values in log messages |
| `app.pageProps` | Passing values to a page without declaring their shape in a `PageViewModel` |
| `app.queuedMail` | Putting email on a queue |
| `app.repositoryOwnedModel` | Reading or writing a model directly when it has a repository |

`app.logContext` detects only common patterns. It doesn't follow what variables contain, so check for this in review too.

### Convention tests

Pest tests under `tests/Feature` check these rules.

- No queues in `app/`
- Layers depend on each other in the right direction and follow the naming rules
- Scheduled tasks run on the hour
- Routes that write data check whether the user is signed in, or have a rate limit
- Date columns don't use the `timestamp` type
- TypeScript page types match the PHP declarations

### Automatic E2E checks

E2E tests fail if a JavaScript exception or a CSP violation occurs on the standard `page`.

A full E2E run also confirms that every page was shown at least once. When you add a page, add an E2E test that opens it. Partial runs skip this check.

## Mutation testing

Mutation testing breaks the implementation slightly on purpose and checks whether a test fails. If the tests still pass, they don't protect that part.

To include a class, declare it in a test with `mutates(ClassName::class)`. The run passes when the tests catch every mutation.

| Target | Command |
| --- | --- |
| Only the classes and tests you changed | `mise run mutate:changed` |
| Every declared class | `mise run mutate` |
| Specific classes, separated by commas | `mise run mutate "App\Support\SensitiveUrl"` |

- If a mutation survives, strengthen the test or simplify the implementation.
- The run fails if a declared class produces no mutations at all. You can't declare enums.
- Get a person's approval before weakening a test, adding an ignore directive, or removing `mutates()`.

## CI

```mermaid
flowchart TB
  pr["Mark the pull request<br/>as ready"] --> quality["quality<br/>checks, Pest, E2E"]
  pr -- "into main only" --> mutation["mutation"]
  quality --> merge["Merge into<br/>develop / main"]
  merge --> delivery
  subgraph delivery["delivery"]
    direction TB
    provenance["provenance<br/>audits vulnerabilities,<br/>looks for a verified build"]
    provenance -- "none" --> retest["Run quality<br/>again"]
    provenance -- "found" --> deploy["deploy<br/>verify, replace,<br/>check health"]
    retest --> deploy
  end
```

| Workflow | Runs on | What it does |
| --- | --- | --- |
| `quality` | Pull requests into `develop` / `main` | Checks, build, Pest, and E2E. Skipped if the contents match what `develop` already verified |
| `mutation` | Pull requests into `main`, unless they change only documents or the front end | Mutation testing |
| `delivery` | Pushes to `develop` / `main` | Audit and deployment ([Deployment and Operations](https://github.com/lefmarna/harnavel/wiki/Deployment-and-Operations)) |
| `security` | Every day, and pushes to `main` | Fixes vulnerable dependencies and starts `security-fix` |
| `security-fix` | Started by `security` | Checks the fix and applies it if it passes. On a protected branch, an issue asks you for a pull request |
| `branch-cleanup` | Merged pull requests | Deletes merged work branches |

- **Keep a pull request as a draft until it's ready.** `quality` and `mutation` don't run on drafts.
- When the merged content is the same as content that passed within the last 3 days, `delivery` normally reuses its build and skips the tests. It never skips the vulnerability audit.
- `quality` fails if coverage drops below 90%.
- `delivery` doesn't run in the template repository itself.

### Move checks to CircleCI (optional)

You can move E2E and mutation testing for pull requests to CircleCI. Follow [docs/circleci.md](https://github.com/lefmarna/harnavel/blob/main/docs/circleci.md).

**Set the Actions variable `E2E_RECORD_BUCKET` last.** The checks on GitHub Actions stop as soon as you set it. If you set it too early, neither service runs them.

## Related documents

- [docs/branches-and-ci.md](https://github.com/lefmarna/harnavel/blob/main/docs/branches-and-ci.md): how branches and CI are designed
- [TADR-0009](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0009-frontend-quality-harness.md): frontend checks

---

← [[Working with AI Agents|Working-with-AI-Agents]] · [[Cloudflare Setup|Cloudflare-Setup]] →
