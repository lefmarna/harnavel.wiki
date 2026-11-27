[[日本語|Home]] | **English**

Harnavel is an application template for Laravel 13 + Inertia React. You start your own app (a **derived app**) with authentication, settings pages, quality checks, a deployment workflow, and AI-agent configuration already in place.

This guide helps a first-time user see what Harnavel offers, run it locally, create a derived app, take it to production on Cloudflare + XServer, and operate it.

> The application's UI copy, code comments, and the repository README are written in Japanese, and the deployment target is [XServer](https://www.xserver.ne.jp/), a Japanese shared-hosting service, behind Cloudflare. The in-repository docs and ADRs are in English.

## Who it is for

- You deploy Laravel apps to **XServer shared hosting** **behind Cloudflare (Free / Zero Trust Free)**, with no long-running processes and no SSR.
- You want **AI agents** (Claude Code, Codex, Antigravity) to work in parallel, one worktree per task.
- You want **tests as the specification**, including mutation testing, from day one.

## When it is not a fit

- Your app needs **long-running processes**: queue workers, SSR, WebSockets.
- You need **compatibility or stability guarantees**. Harnavel is the author's personal foundation and changes whenever needed.
- You need a multilingual UI out of the box. Copy is Japanese; localization is left to the derived app.

## What is included

| Area | Contents |
| --- | --- |
| Authentication | Registration, sign-in, password reset, email verification, passkeys, Google sign-in |
| Settings pages | Profile and email change, password, passkey management, signing out other devices, appearance (light / dark) |
| Security | Security headers including CSP, rate limits, session revocation against account takeover, origin protection that accepts only traffic through Cloudflare |
| Public-site basics | SEO meta, Open Graph, structured data, hooks for Google Analytics / AdSense, error pages |
| Development environment | Docker (Nginx / PHP / MariaDB / Mailpit) with a database and ports isolated per worktree |
| Quality checks | Pest, Playwright, mutation testing, Larastan, Pint, Oxlint / Oxfmt, commit hooks |
| CI / delivery | GitHub Actions checks and deployment to XServer after verifying the Cloudflare setup, automated dependency and vulnerability updates |
| AI agents | `AGENTS.md`, skills, the Laravel Boost MCP server, an end-of-turn verification hook, ADRs |

## How to read this guide

If you are new, read in order.

1. [[Getting Started|Getting-Started]] — run it locally, then create a derived app
2. [[Development Environment|Development-Environment]] — worktrees, ports, everyday commands
3. [[Features and Customization|Features-and-Customization]] — what ships, and what a derived app replaces
4. [[Working with AI Agents|Working-with-AI-Agents]] — skills, MCP, hooks, spec-driven work
5. [[Testing and Quality|Testing-and-Quality]] — kinds of tests, how to run them, CI
6. [[Cloudflare Setup|Cloudflare-Setup]] — configuring Cloudflare and XServer, starting from account creation
7. [[Deployment and Operations|Deployment-and-Operations]] — first deployment and day-to-day operation, including SSL monitoring and secret handling
8. [[Verification Checklist|Verification-Checklist]] — what to check after a deployment or a settings change
9. [[Syncing with the Template|Syncing-with-the-Template]] — pulling template improvements into a derived app
10. [[Troubleshooting]] — common errors and fixes

## How this guide relates to the in-repository docs

- **This guide** gives users the procedures and the overall picture.
- **[`docs/`](https://github.com/lefmarna/harnavel/tree/main/docs) and [`AGENTS.md`](https://github.com/lefmarna/harnavel/blob/main/AGENTS.md)** record design rationale (ADRs) and operational facts. AI agents read them too, and derived apps inherit them.

The guide links to those documents instead of repeating their reasoning. It follows the `main` branch; where the two disagree, the repository's code and docs are correct.
