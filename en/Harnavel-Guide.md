[[日本語|Home]] | **English**

**Build with AI agents. Run multiple apps safely at low cost.**

Harnavel is a **shared Laravel 13 + Inertia React foundation** integrating an AI-agent harness, deterministic quality gates, defense-in-depth security, and pre-verified Cloudflare + XServer operations. Rather than a starter kit you copy once and leave behind, it is built for continuously developing and operating multiple applications (**derived apps**).

> UI copy, code comments, and the root README are in Japanese, targeting [XServer](https://www.xserver.ne.jp/) (a Japanese shared-hosting service) behind Cloudflare. In-repository docs and ADRs are in English.

## Core strengths

- **Harness Engineering**: Bounds non-deterministic AI output and dynamic typing with deterministic checks—strict static analysis with custom rules, architecture and contract tests, mutation testing, automatic E2E screen coverage, and an end-of-turn verification hook. Minimal context design, per-worktree isolation, and A/B skill evaluation keep quality consistent without relying on repeated prompts. *(Does not make AI deterministic or guarantee zero bugs; human review remains essential.)*
- **A fast user experience that is also strong on SEO**: Pairs SPA-like navigation through Inertia.js with per-page metadata (title, description, Open Graph, and more) rendered on the server, achieving SEO close to SSR without SSR. XServer's ample CPU, memory, and NVMe storage keep responses fast, and even without queue workers on shared hosting, short notification emails are sent synchronously with barely any wait.
- **AI agents reach the infrastructure too**: XServer, the deployment target, officially provides an API, a CLI, an MCP server, and agent skills, so agents can work with logs, cron, databases, domains, SSL, and more. Harnavel bundles the `runtime-investigate` skill, which uses a read-only API key and the XServer CLI to inspect live environments without changing them—so the same agent can take you from local implementation to production incident investigation.
- **Defense-in-depth security**: Combines Cloudflare (Free / Zero Trust Free) WAF, DDoS protection, and Access with Apache-level origin protection (blocking direct hits with 403) and Laravel-level passkeys, session revocation, encrypted browser history, strict CSP, rate limits, boot guards, and daily vulnerability remediation—verifying key invariants in tests and pre-deploy checks.
- **Lifecycle cost performance**: One ~¥1,000/month XServer plan plus Cloudflare's free tiers lets you host multiple apps with separate databases without multiplying fixed costs. Everything the stack needs from the host—a custom domain (free for life with the plan's domain perk), subdomains, databases, outgoing mail, free SSL certificates, and cron—comes with the plan, and databases, subdomains, mail accounts, and SSL certificates have no count limit (e.g., ~¥100/month per app in shared server cost across 10 apps; fees for domains outside the perk are separate, capacity not guaranteed). Compact agent output, verified-build reuse, and shared foundations also curb AI, CI, and maintenance costs.
- **A foundation that evolves**: Three-tier ownership lets template upgrades flow into derived apps and reusable improvements flow back into the template.

See [[Architecture and Design|Architecture-and-Design]] for the system diagram, security responsibility matrix, and verified hosting/service specifications.

## When it is not a fit

- Apps requiring **long-running processes** such as queue workers, SSR, or WebSockets.
- Projects requiring **compatibility or long-term stability guarantees** (Harnavel is the author's personal foundation and evolves as needed).

## Start from your goal

- **Try locally or create a derived app** → [[Getting Started|Getting-Started]]
- **Explore architecture, security boundaries, costs, user experience, and AI affinity** → [[Architecture and Design|Architecture-and-Design]]
- **Use parallel worktrees and everyday commands** → [[Development Environment|Development-Environment]]
- **Review bundled features and customization points** → [[Features and Customization|Features-and-Customization]]
- **Work with AI agents (skills, hooks, MCP, XServer API / CLI)** → [[Working with AI Agents|Working-with-AI-Agents]]
- **Understand quality gates, custom rules, mutation, and CI** → [[Testing and Quality|Testing-and-Quality]]
- **Deploy, operate, and verify on Cloudflare + XServer** → [[Cloudflare Setup|Cloudflare-Setup]] · [[Deployment and Operations|Deployment-and-Operations]] · [[Verification Checklist|Verification-Checklist]]
- **Pull template upgrades or feed improvements back** → [[Syncing with the Template|Syncing-with-the-Template]]
- **Fix errors** → [[Troubleshooting]]

Canonical design rationale and operational facts live in [`AGENTS.md`](https://github.com/lefmarna/harnavel/blob/main/AGENTS.md) and [`docs/`](https://github.com/lefmarna/harnavel/tree/main/docs) inside the repository.

---

[[Architecture and Design|Architecture-and-Design]] →
