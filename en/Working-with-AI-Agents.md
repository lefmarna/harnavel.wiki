[[日本語|AIエージェントとの開発]] | **English**

The repository includes settings for Claude Code, Codex, and Antigravity. This page covers what to prepare before you hand work to an agent, and how the harness (such as the stop hook and bundled skills) supports agent output.

## Get started

1. Create a worktree for the task and run `mise run setup` ([[Development Environment|Development-Environment]]).
2. Keep the containers running and start your agent in that worktree.
3. Describe the task. The agent reads [`AGENTS.md`](https://github.com/lefmarna/harnavel/blob/main/AGENTS.md) and follows the project's rules.

Laravel Boost and the PHP checks don't work while the containers are stopped.

| Agent | Settings |
| --- | --- |
| Claude Code | `.claude/`, `.mcp.json` |
| Codex | `.codex/`, `.agents/skills/` |
| Antigravity | `.agents/` |

The [Laravel Boost](https://github.com/laravel/boost) MCP server is also set up. Agents can use it to look up documentation for the installed Laravel version and the database schema.

## Stop hook

When an agent tries to finish its turn, `scripts/hooks/stop-verify.mjs` checks the changes. If a check fails, the hook returns the output so the agent can fix the problem.

| Situation | What runs |
| --- | --- |
| There are uncommitted changes | Auto-fixes on the changed files, a format check, and a documentation link check |
| Some changes aren't `.md` files | The above, plus lint, type checks, unused code checks, unit tests, and Larastan |
| There are uncommitted changes or unmerged commits | The convention tests, and the Pest tests affected by the changes |

If none of these apply, nothing runs. Larastan and Pest run only while the `app` container is running.

In these cases, **the turn ends with checks still failing or skipped.** Read the message that appears. Antigravity shows no message, so check with `mise run verify:backend` and `pnpm check:hooks`.

- The hook returned failures three times and they still weren't fixed.
- The `app` container was stopped. You may be told only once, partway through.
- Another Pest process was running in the same worktree.

## Bundled skills

### Skills you ask for by name

| Skill | Use |
| --- | --- |
| `project-docs-init` | Sets up a new derived app ([Getting Started](https://github.com/lefmarna/harnavel/wiki/Getting-Started)) |
| `merge-template` | Pulls in template updates ([Syncing with the Template](https://github.com/lefmarna/harnavel/wiki/Syncing-with-the-Template)) |
| `runtime-investigate` | Investigates live environments (see below) |
| `adr-compact` | Tidies up design decision records |
| `prune-noise` | Removes comments, docs, and tests that aren't needed |
| `absorb-from-apps` | Brings improvements from derived apps back (used in the template) |
| `update-laravel-packages` | Updates Laravel and its dependencies (used in the template) |

Agents load the implementation guides for Laravel, Inertia, Tailwind CSS, testing, and so on by themselves when a task needs them.

### Build large features in stages (`kiro-*`)

These skills take a feature through requirements, design, tasks, and implementation, with your review at each stage. Don't use them for small changes.

| Stage | What to type |
| --- | --- |
| Decide how to proceed | `/kiro-discovery "what you want to build"` |
| Start a spec | `/kiro-spec-init "feature description"` |
| Requirements | `/kiro-spec-requirements <feature>` |
| Design | `/kiro-spec-design <feature>` |
| Tasks | `/kiro-spec-tasks <feature>` |
| Implementation | `/kiro-impl <feature>` |
| Check progress | `/kiro-spec-status <feature>` |

[docs/generated/specs.md](https://github.com/lefmarna/harnavel/blob/main/docs/generated/specs.md) explains how to run the stages together and how to configure reviews.

### General-purpose skills for your own setup (optional)

General-purpose skills, such as design discussions or TDD, aren't bundled. You can install them in your own environment by following [mattpocock/skills](https://github.com/mattpocock/skills#installation-30-second-setup).

- **Don't install them inside the repository.** `.agents/skills/` and `.claude/skills/` must stay identical to the template.
- Choose either the plugin or the copied files. Installing both gives you duplicate skills.

## Investigate live environments

Ask the `runtime-investigate` skill something like "Production is returning 500 errors" or "Is the cron job registered?" The agent checks as much as it needs, in this order.

1. The deployed release and the response from `/up`
2. Cloudflare settings
3. XServer error log
4. XServer access log
5. The list of cron jobs

It doesn't change any settings. If a change is needed, it reports what a person should do and stops.

It can't read Laravel's logs this way. To investigate a 500 error, give it the Discord alert or the `X-Request-Id` from the response.

### Prepare access

You do this once.

1. **GitHub**: Sign in with `gh auth login`.
2. **XServer**: In your [XServer account](https://secure.xserver.ne.jp/xapanel/login/xserver/), issue a key under 「APIキー管理」 (API key management). Set the permission to 「**読み取り専用**」 (read-only), limit it to the server you deploy to, and set an expiry date.
3. Install the XServer CLI and register the key (Node.js 18 or later). Enter the key at the prompt. Passing it with `--api-key` leaves it in your shell history.
   ```bash
   npm install -g xserver-cli
   xserver auth login
   xserver --format json server cron list
   ```
   If the last command returns the list of cron jobs, you're done.
4. **Cloudflare**: Set up read-only access for `cf` ([Verification Checklist](https://github.com/lefmarna/harnavel/wiki/Verification-Checklist#set-up-read-only-access-for-cf)).

### Don't widen the permissions

XServer's [API](https://www.xserver.ne.jp/manual/man_tool_api.php), [CLI](https://www.xserver.ne.jp/manual/man_tool_cli.php), and [MCP server](https://www.xserver.ne.jp/manual/man_tool_mcp.php) can also change server settings.

- Give agents read-only access and nothing more. That limit is what keeps the environment safe ([TADR-0010](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0010-runtime-investigation.md)).
- Leave deployment to `delivery`. Uploading files directly with XServer's official skills or MCP server skips the checks that run before a deployment.

## Measure whether a skill or guideline helps

`scripts/eval-skill.ts` has an agent solve the same task with and without a skill or guideline, then compares the results. It runs Claude Code many times, so **it costs money.** By default it runs three attempts with and three without, capped at 10 dollars each.

```bash
node scripts/eval-skill.ts <target> <task> [runs]
```

Commit what you want to compare first. The [top of the script](https://github.com/lefmarna/harnavel/blob/main/scripts/eval-skill.ts) explains how to write the target and the task.

## What each document is for

| Document | Contents | In a derived app |
| --- | --- | --- |
| `AGENTS.md` | Rules for agents | Rewrite only the app summary |
| `GLOSSARY.md` | Definitions of terms | Write the app's own terms |
| `docs/adr/NNNN-*.md` | The app's design decisions | Write them in the app |
| `docs/adr/template/` | The template's design decisions (TADRs) | Don't edit |
| `docs/generated/` | Generated guidelines | Don't edit |

---

← [[Features and Customization|Features-and-Customization]] · [[Testing and Quality|Testing-and-Quality]] →
