[[日本語|Home]] | **English**

Harnavel is a Laravel 13 + Inertia React foundation built as a **Software Factory** where AI agents and humans collaborate to ship high-quality changes continuously. You start your own app (a **derived app**) with authentication, settings pages, layered quality gates, a pre-verified deployment workflow, and an AI-agent **harness** already wired together.

This guide explains Harnavel's design philosophy and layer architecture, how to run it locally and create a derived app, how to work with AI agents, how to deploy and operate on Cloudflare + XServer, and how to keep sharing improvements with the template.

> The application's UI copy, code comments, and root README are written in Japanese, and the deployment target is [XServer](https://www.xserver.ne.jp/), a Japanese shared-hosting service, behind Cloudflare. The in-repository docs and ADRs are in English.

## Design philosophy and strengths

Harnavel is not a scaffold you copy once and forget. It brings development ergonomics, quality gates, production operations, and AI-agent workflows together as a reusable foundation. Rather than relying on repeated prompt reminders, Harnavel embeds **deterministic checks and isolated environments directly into the repository** so agent autonomy stays consistent and low-noise.

- **Isolated worktrees and a unified Inner Loop**: Docker and `mise` standardize the local runtime and command interface, while Orca (or `git worktree`) gives each task its own containers, databases, and port block. Combined with `laravel/pao` agent-compact output and locked Pest execution, multiple tasks and AI agents run in parallel without colliding or flooding context windows.
- **A harness for AI agents (Harness Engineering)**: `AGENTS.md`, `GLOSSARY.md`, Template ADRs, the Laravel Boost MCP server, shared skills, Kiro spec-driven development, and an end-of-turn verification hook (`stop-verify.mjs`) live inside the repository. Design rationale and constraints stay minimal and high-signal so agents such as Claude Code, Codex, and Antigravity work under consistent discipline.
- **Prose rules turned into mechanical checks**: Behavior changes start with failing tests and retain only durable specs. Layer boundaries and shared-hosting constraints are enforced by architecture and contract tests, logging rules and repository seams by custom PHPStan `level: max` rules, and test effectiveness by mutation testing.
- **Practical production operations on Cloudflare + XServer**: A shared-hosting design requiring no long-running processes or SSR sits behind Cloudflare (Free / Zero Trust Free) for CDN caching, WAF, DDoS protection, and Access. Origin protection and user authentication stay separate, and GitHub Actions (`delivery`) validates Cloudflare settings before deploying. (XServer hosting and domain fees are separate.)
- **A template loop that evolves the Software Factory itself**: Clear three-tier ownership (Shared, Hybrid, App-owned) lets derived apps pull Laravel, CI, and harness upgrades (`merge-template`) while feeding generic improvements back into the template (`absorb-from-apps`).

## Layer architecture (Software Factory overview)

Harnavel integrates four cooperating layers: the **Inner Loop** for fast local iteration, the **Harness** that disciplines AI agents, the **Outer Loop** for CI/CD and operations, and the **Template Evolution Loop** that improves the foundation across apps.

| Layer | Role | Concrete mechanisms in Harnavel | Learn more |
| --- | --- | --- | --- |
| **Inner Loop** | Fast, deterministic feedback during local coding and agent turns | Per-worktree Docker & DB isolation, `mise` tasks, test-first Pest / Playwright / Node unit tests, PHPStan `level: max` + custom rules, Vite+ (Oxlint / Oxfmt), scoped class-level mutation testing, `laravel/pao` low-noise output, end-of-turn hook (`stop-verify.mjs`), Git pre-commit hooks | [Development Environment](https://github.com/lefmarna/harnavel/wiki/Development-Environment) · [Testing and Quality](https://github.com/lefmarna/harnavel/wiki/Testing-and-Quality) |
| **Harness** | Keeps agent decisions and checks disciplined without re-prompting | Minimal context (`AGENTS.md`, `GLOSSARY.md`, `docs/`, TADRs, pruned `docs/generated/boost.md`), Laravel Boost MCP, shared skills, Kiro spec-driven development (independent review required by default), Codex subagents, A/B skill evaluation (`scripts/eval-skill.ts`) | [Working with AI Agents](https://github.com/lefmarna/harnavel/wiki/Working-with-AI-Agents) |
| **Outer Loop** | Continuous QA across PRs, release gates, remediation, and live observability | GitHub Actions (`quality`, 3-shard `mutation`, `delivery`, `security` / `security-fix`, `branch-cleanup`), optional CircleCI + GCS OIDC offload, Cloudflare pre-verified XServer deploys, Mend Renovate, Discord alerts, `request_id` logs, `runtime-investigate` | [Testing and Quality](https://github.com/lefmarna/harnavel/wiki/Testing-and-Quality) · [Deployment and Operations](https://github.com/lefmarna/harnavel/wiki/Deployment-and-Operations) |
| **Template Evolution Loop** | Evolves shared infrastructure and harness across derived apps | Three-tier ownership (TADR-0003), `project-docs-init`, `merge-template`, `absorb-from-apps` (with automated drift inventory via `inventory.mjs`), `update-laravel-packages` | [Syncing with the Template](https://github.com/lefmarna/harnavel/wiki/Syncing-with-the-Template) |

## System architecture

![Harnavel System Architecture Overview](images/system-architecture-en.png)

- **Standard foundation (solid lines)**: GitHub Actions runs quality checks and pre-flight verification before deploying to XServer, and all Develop and Production web traffic goes through Cloudflare (Free / Zero Trust Free). For the local Docker, worktree, Orca, and AI-harness layout, see the diagram in [[Development Environment|Development-Environment]].
- **Optional CI offload (dashed lines)**: Configure the CircleCI PR triggers and Google Cloud Storage (GCS) permissions first, then set the Actions variables (`E2E_RECORD_BUCKET` and `GCP_WORKLOAD_IDENTITY_PROVIDER`) last to switch PR E2E and mutation testing to CircleCI (setting `E2E_RECORD_BUCKET` beforehand disables GitHub Actions PR E2E and `main` PR mutation testing without an active replacement). CircleCI writes tree-keyed E2E proofs to GCS over OIDC, and `delivery` reads that proof to avoid retesting—falling back to post-merge E2E on GitHub Actions when no valid proof exists (mutation testing is not run by `delivery`; see [[Testing and Quality|Testing-and-Quality]]).
- **Optional external integrations (dashed lines)**: Google Cloud (Google OAuth sign-in), Discord (error notifications), and Google Analytics / AdSense can be enabled via environment variables as needed ([[Features and Customization|Features-and-Customization]]).

## When it is not a fit

- Your app needs **long-running processes**: queue workers, SSR, or WebSockets.
- You need **compatibility or stability guarantees** (Harnavel is the author's personal foundation and evolves as needed).

## What is included

| Area | Contents |
| --- | --- |
| Authentication | Registration, sign-in, password reset, email verification, passkeys (Fortify + `@laravel/passkeys`), Google sign-in and linking |
| Settings pages | Profile and email change, password, passkey management, sign out other devices, appearance (light / dark) |
| Security | Security headers including CSP, rate limits with dedicated limiters, session revocation against account takeover, origin protection accepting only traffic through Cloudflare |
| Public-site basics | Server-rendered SEO meta, Open Graph, JSON-LD structured data, Google Analytics / AdSense hooks, error pages, Discord error notifications |
| Development environment (Inner Loop) | Docker (Nginx / PHP / MariaDB / Mailpit), `mise` tasks, per-worktree isolated databases and ports, locked Pest execution |
| Quality checks (Inner / Outer Loop) | Pest (feature, architecture, contract, mutation), Playwright (including accessibility), Larastan `level: max` + custom rules, Pint, Vite+ (Oxlint / Oxfmt), TypeScript, `actionlint` / `shellcheck`, deployment contract tests, pre-commit hooks |
| CI / deployment (Outer Loop) | GitHub Actions (`quality`, 3-shard `mutation`, `delivery` with Cloudflare pre-flight verification, `security` / `security-fix`, `branch-cleanup`), optional CircleCI + GCS offload, Mend Renovate |
| AI agents (Harness) | `AGENTS.md`, shared skills, Laravel Boost MCP, `laravel/pao` compact output, end-of-turn verification hook (affected Pest `--tia` + retry cap), Kiro spec-driven development, skill evaluation harness (`eval-skill.ts`), ADRs |

## How to read this guide

If you are new to Harnavel, read the pages in order to move smoothly from standing up the Inner Loop to production operation and template syncing.

1. [[Getting Started|Getting-Started]] — run the template locally and initialize a derived app
2. [[Development Environment|Development-Environment]] — Inner Loop execution foundation (Orca / worktree parallelism, ports, everyday commands, pre-commit hooks)
3. [[Features and Customization|Features-and-Customization]] — bundled features, mechanically enforced constraints, and what a derived app replaces or builds
4. [[Working with AI Agents|Working-with-AI-Agents]] — how the harness and Inner Loop hook work, skills, MCP, spec-driven development, and skill evaluation
5. [[Testing and Quality|Testing-and-Quality]] — Inner-to-Outer Loop quality gates, custom PHPStan rules, mutation testing, and CI workflows
6. [[Cloudflare Setup|Cloudflare-Setup]] — why Cloudflare + XServer is used, and pre-deployment setup steps
7. [[Deployment and Operations|Deployment-and-Operations]] — Outer Loop release gates, XServer preparation, first push and deployment, and day-to-day observability
8. [[Verification Checklist|Verification-Checklist]] — verifying functionality and security, including settings automated checks cannot observe
9. [[Syncing with the Template|Syncing-with-the-Template]] — three-tier ownership boundaries, pulling template updates, and feeding improvements back
10. [[Troubleshooting]] — common errors and fixes across local development, harness/hooks, tests, deployment, Cloudflare, and SSL

## How this guide relates to the in-repository docs

- **This guide** covers the overall picture, setup procedures, and day-to-day operations for users.
- **[`docs/`](https://github.com/lefmarna/harnavel/tree/main/docs) and [`AGENTS.md`](https://github.com/lefmarna/harnavel/blob/main/AGENTS.md)** are the canonical English references recording design rationale (Template ADRs) and operational facts; AI agents read them too, and derived apps inherit them.

The guide links to those documents instead of repeating detailed trade-offs. It follows the `main` branch; where the two disagree, the repository's code and docs are canonical.

---

[[Getting Started|Getting-Started]] →
