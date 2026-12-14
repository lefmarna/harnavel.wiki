[[日本語|AIエージェントとの開発]] | **English**

This page details Harnavel's built-in AI-agent **Harness**: supported agents, Laravel Boost MCP, the end-of-turn verification hook, low-noise output, shared skills, spec-driven development, empirical skill evaluation, and using the deployment target XServer's API, CLI, and MCP. (For the overarching design rationale and limits of automated guarantees, see [[Architecture and Design|Architecture-and-Design]].)

## Supported agents and entry point

| Agent | Repository configuration |
| --- | --- |
| Claude Code | `.claude/settings.json` (hook, MCP enablement), `.claude/skills/`, `.mcp.json` |
| Codex | `.codex/config.toml` (hook, MCP), `.codex/agents/` (`explorer`, `spec-reviewer` subagents), `.agents/skills/` |
| Antigravity / Gemini | `.gemini/settings.json`, `.agents/mcp_config.json`, `.agents/hooks.json`, `.agents/skills/` |

Every agent starts from [`AGENTS.md`](https://github.com/lefmarna/harnavel/blob/main/AGENTS.md), which condenses core rules (run PHP in Docker, start behavior changes with failing tests, run scoped mutation testing on changed `mutates()` classes, keep only durable specs and essential comments) into roughly a dozen lines.

## Built-in verification and context mechanisms

### Laravel Boost (MCP and generated guidance)

Through the Laravel Boost MCP server, agents search version-matched official documentation (`search-docs`), inspect database schemas (`database-schema`), run read-only queries (`database-query`), and check browser logs. Because the server runs inside the `app` container, **keep containers running** while agents work.

Generated guidelines live in `docs/generated/boost.md`, with `config/boost.php` excluding defaults that conflict with Docker/XServer or overlap with static checks (`deployments`, `inertia-laravel/core`, `pest/core`, `php`, `pint/core`), Boost `rules`, and `infer-conventions`.

### End-of-turn verification hook (`stop-verify.mjs`)

Whenever Claude Code, Codex, or Antigravity attempts to end a turn, `scripts/hooks/stop-verify.mjs` runs automatically:

1. **Auto-format and safe fixes**: Runs `vendor/bin/pint --format=agent` on changed PHP files, Oxlint safe fixes on JS / TS, and Oxfmt on configs, CSS, Markdown, and source files.
2. **File-type-gated parallel verification**: Based on changed file types, runs Oxlint (`lint:check` / `vp lint`), Oxfmt check, TypeScript (`types:check`), unit tests (`test:unit` / `vp test`), Markdown link checks (`lint:docs`), Larastan (`composer analyse`), and **affected Pest tests (`vendor/bin/pest --tia --compact`)** in parallel.
   - Pest runs through `scripts/run-pest-locked.sh` with per-worktree locking; if another Pest process holds the lock (exit code 75), the hook skips only the affected-test step.
   - If PHP files changed while the `app` container is stopped, the hook blocks once to remind the agent to start it with `mise run up`.
3. **Bounded feedback loop**: Each failure is trimmed to its first 40 lines. To prevent infinite loops on unfixable issues, **blocking is capped at 3 consecutive verification failures**; on the 4th attempt, the hook deletes the counter and permits stopping (sending remaining failures in `systemMessage` for Claude Code and Codex, or empty JSON `{}` for Antigravity, which has no message field; the counter resets on stop allowance, passing checks, or cleared changes, so the next stop request in the same session starts counting from 1 again).

### Low-noise agent output (`laravel/pao` and `--format=agent`)

`mise.toml` forwards agent environment variables (`AI_AGENT`, `CLAUDECODE`, `CODEX_THREAD_ID`, `ANTIGRAVITY_AGENT`, `GEMINI_CLI`) into the `app` container so `laravel/pao` automatically compacts Pest and Larastan output. Pint likewise runs with `--format=agent` so only actionable edits appear.

### Skill evaluation harness (`scripts/eval-skill.ts`)

Accumulating skills bloats context and degrades quality and token efficiency. `scripts/eval-skill.ts` invokes the `claude` CLI (Claude Code) across disposable worktrees created from `HEAD` to benchmark a skill ("with" vs. "without") on concrete tasks (`static-page`, `slow-mail`, `schedule`, `list-page`; defaults to 3 runs per arm, `--max-budget-usd=10` per run; commit changes before running):

- Compares spec pass/fail, standard check pass/fail, skill invocations, hook rejections, turns, output tokens, USD cost, and runtime.
- Operationalizes a core Harness Engineering rule: **remove skills that do not improve outcomes, and when both arms fail, add a deterministic check instead of more prose.**

## Bundled skills

Shared template procedures live in `.agents/skills/`, and Claude Code uses thin pointer wrappers under `.claude/skills/` referencing them (the two directories legitimately differ in frontmatter, wrappers, and sidecars, so derived apps keep each path byte-identical to its matching template path rather than reconciling the two trees against each other).

### Template operations (invoked explicitly)

| Skill | Purpose |
| --- | --- |
| `project-docs-init` | Initializes a derived app ([Getting Started](https://github.com/lefmarna/harnavel/wiki/Getting-Started)) |
| `merge-template` | Pulls template updates and reconciles UI-bound E2E tests and upstream deletions ([Syncing with the Template](https://github.com/lefmarna/harnavel/wiki/Syncing-with-the-Template)) |
| `absorb-from-apps` | Inventories drift across derived apps with `inventory.mjs` and adopts the cleanest improvements into the template |
| `update-laravel-packages` | Upgrades Laravel, toolchain, and dependencies in two phases from a fresh reference app (template repo only) |
| `runtime-investigate` | Inspects a deployed XServer environment read-only (see "Working with the deployment target XServer" on this page) |
| `adr-compact` | Compacts ADRs down to active decisions (App ADRs only in derived apps) |
| `prune-noise` | Audits and prunes redundant or obsolete comments, docs, ADRs, and tests against `AGENTS.md` and `docs/testing-as-spec.md` |

### Implementation guides (activated automatically)

`laravel-best-practices`, `testing-best-practices`, `fortify-development`, `socialite-development`, `inertia-react-development`, `wayfinder-development`, `tailwindcss-development`, `frontend-design`

### Spec-driven development (`kiro-*`)

For larger features, these skills step through requirements → design → tasks → implementation with human review gates. Kiro reads canonical context (`AGENTS.md`, `GLOSSARY.md`, `docs/adr/`) directly without duplicate steering docs ([TADR-0008](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0008-kiro-without-steering.md)). Specs live in `.kiro/specs/`; small changes do not need this flow.

```text
# Discovery and path selection (creates brief.md and roadmap.md for multi-spec work)
/kiro-discovery "what you want to build"

# Path A: Step-by-step specification with human review at each phase (standard)
/kiro-spec-init "feature description"
/kiro-spec-requirements <feature>          # requirements
/kiro-spec-design <feature>                # design (optional: /kiro-validate-gap, /kiro-validate-design)
/kiro-spec-tasks <feature>                 # task breakdown

# Path B: Single-spec quick generation (prompts by default; --auto runs without prompts)
/kiro-spec-quick <feature> [--auto]

# Path C: Multi-spec batch generation from roadmap.md (-y fast-track + cross-spec review)
/kiro-spec-batch

# Implementation and progress check
/kiro-impl <feature>                       # implementation (independent task review required by default)
/kiro-spec-status <feature>                # progress check
```

- Without task numbers, `/kiro-impl` runs in autonomous mode (fresh subagent per sub-task); with task numbers (or on single-agent hosts), it implements in the main context. **By default (`--review required`), it uses an independent `kiro-review` adversarial reviewer subagent on capable hosts—even in manual mode** (falling back to main-context review otherwise); `--review inline` reviews in the parent/main context, and `--review off` skips task-local review.
- Repeated rejections or blockers escalate to `kiro-debug` (capped at 2 rounds), and `kiro-verify-completion` requires fresh verification evidence before marking tasks done. `/kiro-validate-impl` runs automatically as the final GO/NO-GO gate in autonomous mode and is mandatory before claiming feature completion under `--review off` (see [docs/generated/specs.md](https://github.com/lefmarna/harnavel/blob/main/docs/generated/specs.md)).

## Local engineering skills (`mattpocock/skills`, optional)

Project-agnostic engineering skills are kept out of the repository and installed locally from [mattpocock/skills](https://github.com/mattpocock/skills) (optional, though `grill-with-docs` and `domain-modeling` pair naturally with Harnavel's `GLOSSARY.md` and `docs/adr/`, alongside `tdd`, `codebase-design`, and `diagnosing-bugs`).

- **Avoid double registration**: Pick either plugin installation (auto-updating) or file-based installation (manual updates) per agent—never both.
- **Install globally, not inside the repo**: Because `.agents/skills/` and `.claude/skills/` are synced via `merge-template`, pass `-g` when using `skills.sh`.

```bash
# Claude Code (plugin, auto-updates)
claude plugin install mattpocock-skills@claude-plugins-official

# Codex (plugin, auto-updates at startup)
codex plugin marketplace add mattpocock/skills
codex plugin add mattpocock-skills@mattpocock

# Gemini CLI (manual updates)
gemini skills install https://github.com/mattpocock/skills.git --path skills/engineering
gemini skills install https://github.com/mattpocock/skills.git --path skills/productivity

# Antigravity / other agents (skills.sh, user-global, Node.js 22.20+)
npx skills@latest add mattpocock/skills -g    # update with: npx skills@latest update -g
```

If picking individual skills, include `grilling` and `domain-modeling` with `grill-with-docs` (see the [mattpocock/skills installation guide](https://github.com/mattpocock/skills#installation-30-second-setup) for other hosts).

- **Using `/setup-matt-pocock-skills`**: Harnavel already ships `GLOSSARY.md`, `docs/adr/`, and references to both in `AGENTS.md`, so you do not need `/setup-matt-pocock-skills` for `grill-with-docs`, `tdd`, or `diagnosing-bugs`. Run it in a derived app only if you use issue-tracker skills (`triage`, `to-spec`, `to-tickets`), keeping the generated `docs/agents/*.md` and `## Agent skills` section in `AGENTS.md` as app-owned config.

## Working with the deployment target XServer

XServer, the deployment target, officially supports server operations from AI agents and provides the following four tools in its [developer documentation](https://developer.xserver.ne.jp/) (available on the Standard, Premium, and Business plans). Because agents can work with the deployment target itself, the same agent can take you from local implementation to investigating live environments.

| Tool | What it is |
| --- | --- |
| [XServer API](https://www.xserver.ne.jp/manual/man_tool_api.php) | A REST API for server information, cron, access / error logs, databases, mail, domains, SSL, DNS, and more. Each API key can be limited by permission ("all operations", "read-only", or "custom"), target servers, client IP, and expiry |
| [XServer CLI](https://www.xserver.ne.jp/manual/man_tool_cli.php) | The npm package `xserver-cli` (the `xserver` command). `--format json` returns machine-readable output that agents can interpret directly |
| [XServer MCP Server](https://www.xserver.ne.jp/manual/man_tool_mcp.php) | A local version (`xserver-mcp`) for Claude Code, Codex, Cursor, VS Code, and others, and a [remote version](https://www.xserver.ne.jp/manual/man_tool_mcp_remote.php) used as a Claude connector |
| [XServer skills](https://developer.xserver.ne.jp/ai/skills/) | Agent skills for AI coding environments such as Claude Code, Cursor, and Gemini CLI |

### Investigating live environments with `runtime-investigate`

Harnavel bundles the `runtime-investigate` skill, which uses the XServer CLI and a **read-only API key**. Ask an agent something like "production is returning 500 errors" or "is cron registered?", and it narrows down the answer with the fewest queries, in this order ([TADR-0010](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0010-runtime-investigation.md)):

1. Identify the live commit from `delivery` run history (`gh` CLI) and check the `/up` response
2. XServer error log (500s that never reached Laravel, TLS, rewrite, or permission problems)
3. XServer access log (whether requests arrived, their status and frequency)
4. XServer cron entries

When a change turns out to be needed, the agent does not look for another route; it reports the exact command for a person to run and stops. Laravel application logs (`storage/logs`) are not readable through the API, so hand the agent the `request_id` from the Discord notification or the response's `X-Request-Id` to correlate.

**Setup (once, on each developer's machine)**:

1. Issue a key under "API key management" (APIキー管理) in your [XServer account](https://secure.xserver.ne.jp/xapanel/login/xserver/). Choose **read-only** permission, limit the target to the deployment server, and set an expiry (also restrict the client IP if you work from a fixed address).
2. Install and authenticate the XServer CLI (Node.js 18 or later). Also sign in to the `gh` CLI.
   ```bash
   npm install -g xserver-cli   # or, with mise: mise use -g npm:xserver-cli
   xserver auth login           # enter the API key interactively (masked)
   xserver --format json server cron list   # connectivity check
   ```
   Do not pass the API key with `--api-key` (it would remain in your shell history).

### Rules for safe use

- **Give agents read-only keys only**: The API, CLI, and MCP can also change cron, DNS, SSL, php.ini, and cache settings. A write-capable key lets an agent alter settings Harnavel depends on (caches off, `display_errors = Off`, DNS-validated SSL, cron, and so on).
- **Leave deployment to `delivery`**: Harnavel deploys through `delivery`, which verifies Cloudflare and origin protection before replacing files. File uploads or direct deployments through the official skills or MCP skip those checks, so do not mix them in.
- **Why Harnavel does not bundle an MCP server**: The safety boundary is the read-only key scoped to the target server; an MCP server or wrapper would add maintenance without strengthening it. An explicitly invoked skill also keeps operational detail out of ordinary development sessions (TADR-0010). If you use the MCP server personally, keep it read-only as well: give the local version a read-only API key, and for the remote version, which uses no API key, choose the "read-only" permission when linking your account.
- **Rate limits**: The Standard plan allows 60 requests per minute and 10,000 per day (per server account). The skill starts from the smallest query, so ordinary investigations stay well within these limits.

## Practical tips

- **Use one worktree per task**: Separate databases and ports keep concurrent agents from colliding (up to nine extra worktrees; [[Development Environment|Development-Environment]]).
- **Start behavior changes with failing tests and keep only durable specs**: Avoid duplicate or one-off tests, and run `mise run mutate --min=100 --class='App\Foo,App\Bar'` locally for changed `mutates()` classes ([[Testing and Quality|Testing-and-Quality]]).
- **Keep the `app` container running**: Laravel Boost MCP, `stop-verify.mjs`, and Git pre-commit PHP checks all run inside the active `app` container.
- **Run Playwright serially within a worktree**: Runs in one worktree share its E2E database.
- **Keep docs and comments minimal**: Retain only facts an agent would err without, and run `prune-noise` periodically to trim drift.

## Context document ownership

| Document | Role | Owner |
| --- | --- | --- |
| `AGENTS.md` | Agent rules and validation commands | Shared rules: template; app summary: app |
| `GLOSSARY.md` | Domain terminology (current state only, no implementation details) | App |
| `docs/adr/template/` | Template design decisions (TADR) | Template (read-only in derived apps) |
| `docs/adr/NNNN-*.md` | App design decisions (App ADR) | App |
| `docs/generated/` | Generated guidance for Laravel Boost and Kiro (pruned via `config/boost.php`) | Generated (do not hand-edit; Kiro exception in [TADR-0008](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0008-kiro-without-steering.md)) |

---

← [[Features and Customization|Features-and-Customization]] · [[Testing and Quality|Testing-and-Quality]] →
