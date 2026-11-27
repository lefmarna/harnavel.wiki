[[日本語|AIエージェントとの開発]] | **English**

This page explains how Harnavel's built-in AI-agent **harness** works as a cohesive system—connecting context documents, skills, MCP, and automated verification hooks—and how to delegate work effectively.

## How the harness fits together

Repeating rules in every prompt breaks down quickly and yields inconsistent code. Harnavel embeds three cooperating layers in the repository (Harness Engineering) so agents work under predictable discipline:

1. **Minimal, high-signal context**: `AGENTS.md`, `GLOSSARY.md`, `docs/`, and ADRs hold only design decisions, domain terms, and constraints that cannot be inferred from code or tests. Keeping noise out lets agents load the right assumptions before planning.
2. **Reusable procedures and runtime inspection**: Repetitive workflows (app initialization, template merges, framework conventions, spec-driven development) are encoded as skills, while version-matched official docs, database schemas, and logs are queried live through the Laravel Boost MCP server.
3. **Automated enforcement and isolated workspaces**: An end-of-turn hook automatically runs formatting, linting, type checks, unit tests, and PHPStan based on the files changed, sending failures back to the agent before it stops. Per-worktree isolation lets multiple agents work concurrently without interfering.

Because these rules, skills, and hooks live in the template, every improvement to the harness can be propagated to all derived apps via [[Syncing with the Template|Syncing-with-the-Template]].

## Supported agents

| Agent | Repository configuration |
| --- | --- |
| Claude Code | `.claude/` (skills, hook), `.mcp.json` |
| Codex | `.codex/` (hook, MCP, subagents), `.agents/skills/` |
| Antigravity / Gemini | `.gemini/settings.json`, `.agents/hooks.json`, `.agents/skills/` |

Every agent starts from [`AGENTS.md`](https://github.com/lefmarna/harnavel/blob/main/AGENTS.md), which states the core project rules (run PHP in Docker, start behavior changes with failing tests, etc.) and key validation commands concisely.

## Built-in components

### Laravel Boost (MCP)

Through the Laravel Boost MCP server, agents search version-matched official documentation, inspect database schemas, and read logs and errors directly. Because the server runs inside the `app` container, **keep containers running** while agents work.

### End-of-turn verification hook

When an agent attempts to finish a turn, `scripts/hooks/stop-verify.mjs` runs automatically. Depending on which file types changed, it applies formatting and safe fixes (Pint, Oxlint, Oxfmt) and runs lint, type checks, frontend unit tests, doc link checks, and Larastan (PHPStan). Any failure is returned to the agent with details, so you do not need to remind it to verify its work.

### Skills

Skills are structured task procedures. Shared template procedures live in `.agents/skills/` and are referenced by thin Claude Code wrappers under `.claude/skills/` so instructions stay consistent across agents (generated skills such as Laravel Boost's are installed in each agent's directory).

**Template operations (invoked explicitly when requested)**

| Skill | Purpose |
| --- | --- |
| `project-docs-init` | Initializes a derived app ([Getting Started](https://github.com/lefmarna/harnavel/wiki/Getting-Started)) |
| `merge-template` | Pulls template updates into a derived app ([Syncing with the Template](https://github.com/lefmarna/harnavel/wiki/Syncing-with-the-Template)) |
| `absorb-from-apps` | Feeds generic improvements from derived apps back into the template |
| `update-laravel-packages` | Upgrades Laravel, toolchain, and dependencies in the template repository itself |
| `runtime-investigate` | Inspects a deployed environment read-only ([Deployment and Operations](https://github.com/lefmarna/harnavel/wiki/Deployment-and-Operations)) |
| `adr-compact` | Compacts ADRs down to currently active decisions |
| `infer-conventions` | Surveys and records codebase conventions |

**Implementation guides (activated automatically for matching work)**

`laravel-best-practices`, `testing-best-practices`, `fortify-development`, `socialite-development`, `inertia-react-development`, `wayfinder-development`, `tailwindcss-development`, `frontend-design`

**Spec-driven development (`kiro-*`)**

For larger features, these skills move step by step—requirements, design, tasks, implementation—with a human review gate at each stage. Specs are stored in `.kiro/specs/`. Small changes do not need this flow.

```text
/kiro-discovery "what you want to build"   # research and path selection
/kiro-spec-init "feature description"
/kiro-spec-requirements <feature>          # requirements
/kiro-spec-design <feature>                # design
/kiro-spec-tasks <feature>                 # task breakdown
/kiro-impl <feature>                       # implementation
/kiro-spec-status <feature>                # progress check
```

See [docs/generated/specs.md](https://github.com/lefmarna/harnavel/blob/main/docs/generated/specs.md) for the full workflow and supporting skills.

## Practical tips

- **Use one worktree per task**: Separate databases and ports allow multiple agents to work concurrently without collisions (up to nine extra worktrees at once; [[Development Environment|Development-Environment]]).
- **Start behavior changes with failing tests**: Encoded in `AGENTS.md`, reinforcing tests as the executable specification ([[Testing and Quality|Testing-and-Quality]]).
- **Run Playwright serially within a worktree**: Runs in the same worktree share its E2E database.
- **Keep terms and decisions recorded**: Put domain vocabulary in `GLOSSARY.md` and hard-to-reverse trade-offs in `docs/adr/`; agents read both before planning.
- **Keep docs and comments minimal**: Avoid duplicating facts already visible in code, tests, or general knowledge so context stays sharp.

## Context document ownership

| Document | Role | Owner |
| --- | --- | --- |
| `AGENTS.md` | Agent rules and validation commands | Shared rules: template; app summary: app |
| `GLOSSARY.md` | Domain terminology | App |
| `docs/adr/template/` | Template design decisions (TADR) | Template (read-only in derived apps) |
| `docs/adr/NNNN-*.md` | App design decisions (ADR) | App |
| `docs/generated/` | Generated guidance (Laravel Boost, etc.) | Generated (do not hand-edit) |

---

← [[Features and Customization|Features-and-Customization]] · [[Testing and Quality|Testing-and-Quality]] →
