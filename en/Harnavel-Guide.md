[[日本語|Home]] | **English**

Harnavel is an application development foundation built on Laravel 13 + Inertia React. You start your own app (a **derived app**) with authentication, settings pages, a layered quality harness, a deployment workflow, and AI-agent configuration already wired together.

This guide explains Harnavel's design philosophy and overall architecture, how to run it locally and create a derived app, how to deploy and operate it on Cloudflare + XServer, and how to keep sharing improvements with the template.

> The application's UI copy, code comments, and root README are written in Japanese, and the deployment target is [XServer](https://www.xserver.ne.jp/), a Japanese shared-hosting service, behind Cloudflare. The in-repository docs and ADRs are in English.

## Design philosophy and strengths

Harnavel is not a scaffold you copy once and forget. It brings development ergonomics, quality gates, production operations, and AI-agent workflows together as a reusable foundation.

- **Isolated worktrees and a unified local toolchain**: Docker and `mise` standardize the local runtime and command interface, while Orca (or `git worktree`) gives each task its own containers, databases, and port block. Multiple tasks and AI agents can run in parallel without interfering, and every derived app shares the same daily workflow.
- **A harness for AI agents (Harness Engineering)**: `AGENTS.md`, skills, Template ADRs, the Laravel Boost MCP server, and an end-of-turn verification hook are built into the repository. Design decisions and quality bars live as structured context so agents such as Claude Code, Codex, and Antigravity work under consistent discipline without repeated prompting.
- **Tests as the specification and layered quality checks**: Behavior changes start with failing tests, architecture tests enforce layer boundaries and shared-hosting constraints, mutation testing checks whether tests truly detect broken logic, and static analysis, linting, formatting, commit hooks, and CI work together to protect maintainability.
- **Practical production operations on Cloudflare + XServer**: A shared-hosting design requiring no long-running processes or SSR sits behind Cloudflare (Free / Zero Trust Free) for CDN caching, WAF, DDoS protection, and Access. Origin protection and user authentication stay separate, and GitHub Actions validates Cloudflare settings before deploying. (XServer hosting and domain fees are separate.)
- **Continuous two-way template evolution**: Clear ownership boundaries between shared and app-owned files let derived apps pull template improvements and feed generic improvements back into the template.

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
| Authentication | Registration, sign-in, password reset, email verification, passkeys, Google sign-in and linking |
| Settings pages | Profile and email change, password, passkey management, sign out other devices, appearance (light / dark) |
| Security | Security headers including CSP, rate limits, session revocation against account takeover, origin protection accepting only traffic through Cloudflare |
| Public-site basics | Server-rendered SEO meta, Open Graph, JSON-LD structured data, Google Analytics / AdSense hooks, error pages, Discord error notifications |
| Development environment | Docker (Nginx / PHP / MariaDB / Mailpit), `mise` tasks, per-worktree isolated databases and ports |
| Quality checks | Pest (feature, architecture, mutation), Playwright, Larastan, Pint, Vite+ (Oxlint / Oxfmt), TypeScript, pre-commit hooks |
| CI / deployment | GitHub Actions checks and XServer deployment with Cloudflare pre-flight verification, optional CircleCI + GCS offload, automated dependency and vulnerability updates via Renovate and `security` |
| AI agents | `AGENTS.md`, skills, Laravel Boost MCP, end-of-turn verification hook, ADRs |

## How to read this guide

If you are new to Harnavel, read the pages in order to move smoothly from local setup to production operation.

1. [[Getting Started|Getting-Started]] — run the template locally and initialize a derived app
2. [[Development Environment|Development-Environment]] — parallel development with Orca / worktrees, ports, and everyday commands
3. [[Features and Customization|Features-and-Customization]] — bundled features and what a derived app replaces or builds
4. [[Working with AI Agents|Working-with-AI-Agents]] — how the harness works, skills, MCP, hooks, and spec-driven development
5. [[Testing and Quality|Testing-and-Quality]] — how quality is enforced, test commands, and CI workflows
6. [[Cloudflare Setup|Cloudflare-Setup]] — why Cloudflare + XServer is used, and pre-deployment setup steps
7. [[Deployment and Operations|Deployment-and-Operations]] — XServer preparation, first push and deployment, and day-to-day operations
8. [[Verification Checklist|Verification-Checklist]] — verifying functionality and security after deploying or changing settings
9. [[Syncing with the Template|Syncing-with-the-Template]] — ownership boundaries, pulling template updates, and feeding improvements back
10. [[Troubleshooting]] — common errors and fixes across local development, deployment, Cloudflare, and SSL

## How this guide relates to the in-repository docs

- **This guide** covers the overall picture, setup procedures, and day-to-day operations for users.
- **[`docs/`](https://github.com/lefmarna/harnavel/tree/main/docs) and [`AGENTS.md`](https://github.com/lefmarna/harnavel/blob/main/AGENTS.md)** are the canonical English references recording design rationale (Template ADRs) and operational facts; AI agents read them too, and derived apps inherit them.

The guide links to those documents instead of repeating detailed trade-offs. It follows the `main` branch; where the two disagree, the repository's code and docs are canonical.

---

[[Getting Started|Getting-Started]] →
