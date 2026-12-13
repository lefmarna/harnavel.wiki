[[日本語|AIエージェントとの開発]] | **English**

This page explains the AI-agent **Harness** powering Harnavel's **Software Factory**—covering its **Inner Loop** verification hook, Laravel Boost MCP, low-noise output, shared skills, spec-driven development, and the A/B harness that evaluates skills themselves.

## How the harness fits together

Repeating rules in every prompt breaks down quickly and yields inconsistent code. Harnavel embeds four cooperating pillars inside the repository (**Harness Engineering**) so humans and agents produce high-quality changes deterministically with low noise:

1. **Minimal, high-signal context**: `AGENTS.md`, `GLOSSARY.md`, `docs/`, and Template ADRs (TADRs) hold only design decisions, domain terms, and constraints that cannot be inferred from code or tests. `config/boost.php` also prunes conflicting or redundant guidelines and disables Boost `rules` when generating `docs/generated/boost.md`, keeping context sharp.
2. **Runtime inspection and shared procedures**: Repetitive workflows (app initialization, template merges, framework conventions, spec-driven development) are encoded as shared skills, while version-matched official docs, database schemas, and logs are queried live through the Laravel Boost MCP server.
3. **Automated Inner Loop gates and low-noise output**: An end-of-turn hook (`scripts/hooks/stop-verify.mjs`) runs formatting, static analysis, unit tests, and affected Pest tests (`--tia`) automatically, sending failures back up to three times before stopping. `laravel/pao` and `Pint --format=agent` compact diagnostic output for agent context windows, while per-worktree isolation lets multiple agents work concurrently without colliding.
4. **Empirical evaluation of the harness itself**: Rather than assuming more prose yields better agent output, `scripts/eval-skill.ts` runs A/B tasks ("with" vs. "without" a skill) in disposable worktrees—dropping skills that make no difference and replacing recurring failures with deterministic checks.

Because these rules, skills, hooks, and checks live in the template, every improvement to the harness propagates to all derived apps via [[Syncing with the Template|Syncing-with-the-Template]].

## Supported agents

| Agent | Repository configuration |
| --- | --- |
| Claude Code | `.claude/settings.json` (hook, MCP enablement), `.claude/skills/`, `.mcp.json` |
| Codex | `.codex/config.toml` (hook, MCP), `.codex/agents/` (`explorer`, `spec-reviewer` subagents), `.agents/skills/` |
| Antigravity / Gemini | `.gemini/settings.json`, `.agents/mcp_config.json`, `.agents/hooks.json`, `.agents/skills/` |

Every agent starts from [`AGENTS.md`](https://github.com/lefmarna/harnavel/blob/main/AGENTS.md), which distills the core project rules (run PHP in Docker, start behavior changes with failing tests, run scoped mutation testing on changed `mutates()` classes, keep only durable specs and essential comments) into roughly a dozen lines.

## Inner Loop mechanisms

### Laravel Boost (MCP and generated guidance)

Through the Laravel Boost MCP server, agents search version-matched official documentation (`search-docs`), inspect database schemas (`database-schema`), run read-only queries (`database-query`), and read browser logs directly. Because the server runs inside the `app` container, **keep containers running** while agents work.

Generated guidelines are consolidated in `docs/generated/boost.md`, with `config/boost.php` excluding defaults that conflict with Docker/XServer or overlap with static checks (`deployments`, `inertia-laravel/core`, `pest/core`, `php`, `pint/core`) as well as `infer-conventions`.

### End-of-turn verification hook (`stop-verify.mjs`)

Whenever Claude Code, Codex, or Antigravity attempts to end a turn, `scripts/hooks/stop-verify.mjs` runs automatically:

1. **Auto-format and safe fixes**: Runs `vendor/bin/pint --format=agent` on changed PHP files, Oxlint safe fixes on JS / TS, and Oxfmt on configs, CSS, Markdown, and source files.
2. **Parallel verification**: Based on changed file types, runs Oxlint (`lint:check` / `vp lint`), Oxfmt check, TypeScript (`types:check`), frontend and script unit tests (`test:unit`), Markdown link checks (`lint:docs`), Larastan (`composer analyse`), and **affected Pest tests (`vendor/bin/pest --tia --compact`)** in parallel.
   - Pest runs through `scripts/run-pest-locked.sh` with per-worktree locking; if another Pest process already holds the lock (exit code 75), the hook skips the affected-test step rather than deadlocking.
   - If PHP files changed while the `app` container is stopped, the hook blocks once to remind the agent to start it with `mise run up`.
3. **Bounded feedback loop**: Failures are trimmed to the first 40 lines per check and returned to the agent. To prevent infinite loops on unfixable issues, **blocking is capped at 3 consecutive verification failures**; on the 4th attempt, the hook deletes the counter and permits stopping (sending remaining failures in `systemMessage` for Claude Code and Codex, or returning empty JSON `{}` for Antigravity, which has no user-facing message field; because the counter resets on stop allowance, passing checks, or cleared changes, the next stop request in the same session starts counting from 1 again).

### Low-noise agent output (`laravel/pao` and `--format=agent`)

Verbose passing output wastes agent context and degrades reasoning. `mise.toml` forwards agent environment variables (`AI_AGENT`, `CLAUDECODE`, `CODEX_THREAD_ID`, `ANTIGRAVITY_AGENT`, `GEMINI_CLI`) into the `app` container so `laravel/pao` automatically compacts Pest and Larastan output. Pint likewise runs with `--format=agent` so only actionable edits appear.

### Skill evaluation harness (`scripts/eval-skill.ts`)

Accumulating skills bloats context and can hurt quality. The template ships `scripts/eval-skill.ts`, which invokes the `claude` CLI (Claude Code) across fresh disposable worktrees created from `HEAD` to benchmark a skill ("with" vs. "without") on concrete tasks (`static-page`, `slow-mail`, `schedule`, `list-page`; defaults to 3 runs per arm with `--max-budget-usd=10` per run; commit skill changes before running an evaluation):

- Records spec pass/fail, standard check pass/fail, skill invocations, hook rejections, turns, output tokens, USD cost, and runtime.
- Operationalizes a core Harness Engineering rule: **remove skills that do not improve outcomes, and when both arms fail, add a deterministic check instead of more prose.**

### Skills

Skills are structured task procedures. Shared template procedures live in `.agents/skills/`, and Claude Code uses thin pointer wrappers under `.claude/skills/` that reference those shared procedures so instructions stay consistent across agents (the two directories legitimately differ in frontmatter, pointers, and sidecars, so derived apps keep each path byte-identical to its corresponding template path rather than reconciling the two trees against each other).

**Template operations (invoked explicitly when requested)**

| Skill | Purpose |
| --- | --- |
| `project-docs-init` | Initializes a derived app ([Getting Started](https://github.com/lefmarna/harnavel/wiki/Getting-Started)) |
| `merge-template` | Pulls template updates and reconciles UI-bound E2E tests and upstream deletions ([Syncing with the Template](https://github.com/lefmarna/harnavel/wiki/Syncing-with-the-Template)) |
| `absorb-from-apps` | Inventories drift across derived apps with `inventory.mjs` and adopts the cleanest improvements into the template |
| `update-laravel-packages` | Upgrades Laravel, toolchain, and dependencies in two phases from a fresh reference app (template repository only) |
| `runtime-investigate` | Inspects a deployed XServer environment read-only ([Deployment and Operations](https://github.com/lefmarna/harnavel/wiki/Deployment-and-Operations)) |
| `adr-compact` | Compacts ADRs down to currently active decisions (App ADRs only in derived apps) |
| `prune-noise` | Audits and prunes redundant or obsolete comments, docs, ADRs, and tests against `AGENTS.md` and `docs/testing-as-spec.md` |

**Implementation guides (activated automatically for matching work)**

`laravel-best-practices`, `testing-best-practices`, `fortify-development`, `socialite-development`, `inertia-react-development`, `wayfinder-development`, `tailwindcss-development`, `frontend-design`

**Spec-driven development (`kiro-*`)**

For larger features, these skills move step by step—requirements, design, tasks, implementation—with a human review gate at each stage. Instead of maintaining duplicate steering docs, Kiro reads canonical project context (`AGENTS.md`, `GLOSSARY.md`, `docs/adr/`, etc.) directly ([TADR-0008](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0008-kiro-without-steering.md)). Specs are stored in `.kiro/specs/`; small changes do not need this flow.

```text
# Discovery and path selection (creates brief.md and roadmap.md for multi-spec work)
/kiro-discovery "what you want to build"

# Path A: Step-by-step specification with human review at each phase (standard)
/kiro-spec-init "feature description"
/kiro-spec-requirements <feature>          # requirements
/kiro-spec-design <feature>                # design (optional: /kiro-validate-gap, /kiro-validate-design)
/kiro-spec-tasks <feature>                 # task breakdown

# Path B: Single-spec quick generation (runs init through requirements, design, tasks, and sanity review)
/kiro-spec-quick <feature> [--auto]        # prompts between phases by default; --auto runs without prompts

# Path C: Multi-spec batch generation from roadmap.md (uses -y fast-track approvals and cross-spec review)
/kiro-spec-batch

# Implementation and progress check
/kiro-impl <feature>                       # implementation (independent task review required by default)
/kiro-spec-status <feature>                # progress check
```

- Without task numbers, `/kiro-impl` runs in autonomous mode—dispatching a fresh implementer subagent per sub-task—while specifying task numbers (or falling back on hosts without multi-agent support) runs implementation in the main context in manual mode. Task-local review depends on the review setting: **by default (`--review required`), it uses a fresh independent `kiro-review` adversarial reviewer subagent whenever the host supports it—even in manual mode** (falling back to main-context review otherwise)—whereas `--review inline` runs `kiro-review` in the parent/main context and `--review off` skips task-local review.
- Repeated rejections or blockers escalate to a `kiro-debug` root-cause subagent (capped at 2 rounds), and `kiro-verify-completion` enforces fresh verification evidence before marking tasks done. After all tasks finish, `/kiro-validate-impl` runs automatically as the final GO/NO-GO gate in autonomous mode; in manual mode it is suggested rather than auto-executed, except under `--review off`, where running `/kiro-validate-impl` is mandatory before any feature-level completion claim.
- See [docs/generated/specs.md](https://github.com/lefmarna/harnavel/blob/main/docs/generated/specs.md) for the full workflow and supporting skills.

## Local engineering skills to install (`mattpocock/skills`)

The repository bundles only template operations, Laravel/React implementation guides, and spec-driven development (`kiro-*`) under `.agents/skills/` and `.claude/skills/`. Project-agnostic engineering skills from [mattpocock/skills](https://github.com/mattpocock/skills) are expected to be installed locally in each developer's agent environment:

- **Growing `GLOSSARY.md` and `docs/adr/`**: Harnavel's `GLOSSARY.md` format (current-state domain terms only with no implementation details, splitting via `GLOSSARY-MAP.md` only when multiple bounded contexts emerge) and `docs/adr/` policy (recording only hard-to-reverse, non-obvious trade-offs) are designed to be grown inline during design interviews with [`grill-with-docs`](https://github.com/mattpocock/skills/tree/main/skills/engineering/grill-with-docs) (a composite skill invoking `grilling` and `domain-modeling`) and `domain-modeling`.
- **Complementary daily-engineering skills**: Model-invoked skills such as `tdd`, `codebase-design`, `diagnosing-bugs`, and `writing-for-agents` reinforce Harnavel's `AGENTS.md` discipline (failing-test-first changes, deep module seams, reproducible bug-diagnosis loops, and minimal high-signal docs).

### Installation

Plugin installations update themselves, whereas file-based installs (`gemini skills` / `skills.sh`) are updated manually. **Pick only one method per agent—installing both registers every skill twice.**

Because `.agents/skills/` and `.claude/skills/` in a Harnavel repo are synced with the template (`merge-template`), use **`-g` (user-global installation)** when installing with `skills.sh` rather than writing external skills into the repository.

**Claude Code (plugin, auto-updates by default)**

```bash
claude plugin install mattpocock-skills@claude-plugins-official
```

**Codex (plugin, auto-updates at startup)**

```bash
codex plugin marketplace add mattpocock/skills
codex plugin add mattpocock-skills@mattpocock
```

**Gemini CLI (manual updates; re-run to update)**

```bash
gemini skills install https://github.com/mattpocock/skills.git --path skills/engineering
gemini skills install https://github.com/mattpocock/skills.git --path skills/productivity
```

**Antigravity, other agents, or editable local files ([skills.sh](https://skills.sh/mattpocock/skills), manual updates)**

```bash
# Interactively pick target agents and skills to install globally for your user (requires Node.js 22.20+)
npx skills@latest add mattpocock/skills -g

# Update installed skills (re-run `add` above to pick up newly added skills)
npx skills@latest update -g
```

- When choosing individual skills, include `grilling` and `domain-modeling` alongside `grill-with-docs`, as `grill-with-docs` invokes both (for GitHub Copilot and other agents, see the [mattpocock/skills installation guide](https://github.com/mattpocock/skills#installation-30-second-setup)).

### Using `/setup-matt-pocock-skills` with Harnavel

- While the `mattpocock/skills` README recommends running `/setup-matt-pocock-skills` once per repo, Harnavel already ships a single-context `GLOSSARY.md`, `docs/adr/`, and references to both in `AGENTS.md`.
- If you only use `grill-with-docs`, `domain-modeling`, `tdd`, `codebase-design`, and `diagnosing-bugs` with `GLOSSARY.md` and `docs/adr/`, they work out of the box without running `/setup-matt-pocock-skills`.
- Run `/setup-matt-pocock-skills` in a derived app only if you also use issue-tracker skills (`triage`, `to-spec`, `to-tickets`, etc.); it generates `docs/agents/*.md` and appends an `## Agent skills` section to `AGENTS.md`, which you then preserve as app-specific config during template merges.

## Practical tips

- **Use one worktree per task**: Separate databases and ports allow multiple agents to work concurrently without collisions (up to nine extra worktrees at once; [[Development Environment|Development-Environment]]).
- **Start behavior changes with failing tests and keep only durable specs**: Follow `AGENTS.md` and [docs/testing-as-spec.md](https://github.com/lefmarna/harnavel/blob/main/docs/testing-as-spec.md), omitting duplicate or one-off tests. For changed `mutates()` classes, run `mise run mutate --min=100 --class='App\Foo,App\Bar'` inside the Inner Loop ([[Testing and Quality|Testing-and-Quality]]).
- **Keep the `app` container running**: Laravel Boost MCP runs against it, and while `stop-verify.mjs` and Git pre-commit hooks launch on the host, their PHP checks (Pint, Larastan, Wayfinder, etc.) execute inside the running `app` container.
- **Run Playwright serially within a worktree**: Runs in the same worktree share its E2E database.
- **Keep terms and decisions recorded**: Put domain vocabulary in `GLOSSARY.md` and hard-to-reverse trade-offs in `docs/adr/`. Running [`/grill-with-docs`](https://github.com/mattpocock/skills/tree/main/skills/engineering/grill-with-docs) (from `mattpocock/skills`) during design sessions grows both inline so agents read up-to-date context before planning.
- **Keep docs and comments minimal**: Retain only facts an agent would err without so context stays sharp.

## Context document ownership

| Document | Role | Owner |
| --- | --- | --- |
| `AGENTS.md` | Agent rules and validation commands | Shared rules: template; app summary: app |
| `GLOSSARY.md` | Domain terminology (grown via `/grill-with-docs` / `domain-modeling`, etc.) | App |
| `docs/adr/template/` | Template design decisions (TADR) | Template (read-only in derived apps) |
| `docs/adr/NNNN-*.md` | App design decisions (ADR; grown via `/grill-with-docs` / `domain-modeling`, etc.) | App |
| `docs/generated/` | Generated guidance for Laravel Boost and Kiro (pruned via `config/boost.php`) | Generated (do not hand-edit; Kiro exception in [TADR-0008](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0008-kiro-without-steering.md)) |

---

← [[Features and Customization|Features-and-Customization]] · [[Testing and Quality|Testing-and-Quality]] →
