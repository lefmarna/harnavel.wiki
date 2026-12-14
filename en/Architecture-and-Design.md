[[日本語|設計思想とアーキテクチャ]] | **English**

This page explains how Harnavel delivers **Harness Engineering**, **defense-in-depth security**, **lifecycle cost performance**, **a user experience that pairs SPA speed with SEO**, **AI-agent affinity that extends to the infrastructure**, and **continuous template evolution** as a single integrated architecture.

## 1. System overview and four-layer architecture

Harnavel is built as a **Software Factory** combining four cooperating layers: an **Inner Loop** for fast local iteration, an AI-agent **Harness**, an **Outer Loop** for CI/CD and operations, and a **Template Evolution Loop** that improves the foundation across derived apps.

![Harnavel System Architecture Overview](images/system-architecture-en.png)

- **Standard foundation (solid lines)**: GitHub Actions verifies quality and runs pre-flight Cloudflare checks before deploying to XServer. All Develop and Production web traffic flows through Cloudflare (Free / Zero Trust Free). See [[Development Environment|Development-Environment]] for the local Docker/worktree diagram.
- **Optional CI offload (dashed lines)**: Connecting CircleCI Free and Google Cloud Storage (via OIDC) offloads heavy PR E2E and mutation testing from GitHub Actions (see [[Testing and Quality|Testing-and-Quality]] for exact setup ordering and fallback conditions).
- **Optional external integrations (dashed lines)**: Google OAuth sign-in, Discord error/rate-limit notifications, and Google Analytics / AdSense can be enabled via environment variables ([[Features and Customization|Features-and-Customization]]).

| Layer | Role | Concrete mechanisms | Details |
| --- | --- | --- | --- |
| **Inner Loop** | Fast, deterministic feedback during local coding and agent turns | Per-worktree Docker & DB isolation, `mise` tasks, test-first Pest / Playwright / `vp test`, PHPStan `level: max` + custom rules, scoped mutation testing, `laravel/pao` compact output, end-of-turn & pre-commit hooks | [Development Environment](https://github.com/lefmarna/harnavel/wiki/Development-Environment) · [Testing and Quality](https://github.com/lefmarna/harnavel/wiki/Testing-and-Quality) |
| **Harness** | Keeps agent decisions and checks disciplined without re-prompting | Minimal context (`AGENTS.md`, `GLOSSARY.md`, TADRs, pruned `docs/generated/boost.md`), Laravel Boost MCP, shared skills, Kiro spec-driven development, A/B skill evaluation | [Working with AI Agents](https://github.com/lefmarna/harnavel/wiki/Working-with-AI-Agents) |
| **Outer Loop** | Continuous QA across PRs, release gates, remediation, and live observability | GitHub Actions (`quality`, 3-shard `mutation`, pre-verified `delivery`, `security` / `security-fix`, `branch-cleanup`), optional CircleCI + GCS offload, Mend Renovate, Discord alerts, `runtime-investigate` | [Testing and Quality](https://github.com/lefmarna/harnavel/wiki/Testing-and-Quality) · [Deployment and Operations](https://github.com/lefmarna/harnavel/wiki/Deployment-and-Operations) |
| **Template Evolution Loop** | Evolves shared infrastructure across derived apps | Three-tier ownership ([TADR-0003](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0003-template-ownership.md)), `project-docs-init`, `merge-template`, `absorb-from-apps`, `update-laravel-packages` | [Syncing with the Template](https://github.com/lefmarna/harnavel/wiki/Syncing-with-the-Template) |

## 2. Harness Engineering — bounding non-determinism with deterministic checks

PHP is dynamically typed, and AI agent output varies across runs. Rather than repeating prose guidelines in prompts, Harnavel moves **every mechanically checkable invariant into deterministic verification**.

- **Enforcing project-specific design rules**: Beyond standard linting, custom PHPStan `level: max` rules block sensitive keys or `$e->getMessage()` in `Log::*()` calls (`LogContextRule`) and reject direct model queries bypassing repositories (`RepositoryOwnedModelRule`). Architecture and contract tests enforce shared-hosting constraints (no `ShouldQueue`, minute-zero schedules), write-route protection, and Year-2038 safety (no `timestamp` columns). Every Playwright E2E test automatically fails on uncaught JS errors or CSP violations, and full runs enforce Inertia page coverage across `resources/js/pages`.
- **Tests as executable specs with verified strength**: Behavior changes start with failing tests and keep only durable specs. Deterministic business-logic classes opt into 100% mutation testing via `mutates()` to prevent weak assertions.
- **Minimal context and low-noise feedback loops**: `AGENTS.md` stays around a dozen lines and `config/boost.php` prunes conflicting or duplicate generated guidelines. `laravel/pao` and the end-of-turn verification hook (`stop-verify.mjs`, capped at 3 blocks) let agents self-correct with minimal token overhead.
- **Isolated parallelism and empirical skill benchmarking**: Per-worktree containers, databases, and ports keep concurrent agents from colliding, while `scripts/eval-skill.ts` runs A/B benchmarks ("with" vs. "without" a skill) in disposable worktrees—dropping skills that make no difference and replacing recurring failures with deterministic checks.

> **Scope and limits of automated guarantees**
> A harness does not make AI output deterministic, turn PHP into a statically typed language, or guarantee zero bugs or vulnerabilities. Direct human review remains essential for security design, migrations, concurrency, side effects, and delivery/gate changes ([docs/testing-as-spec.md](https://github.com/lefmarna/harnavel/blob/main/docs/testing-as-spec.md)). Likewise, the 100% mutation threshold applies only to classes explicitly opted in with `mutates()`.

## 3. Defense-in-depth security model and responsibility split

Shared hosting lacks network-level access controls and resident processes. Harnavel distributes defense across Cloudflare, Apache, Laravel/Inertia, and CI/CD while clearly separating what ships out of the box, what requires user configuration, what is optional, and what is verified automatically versus manually.

| Layer | Built into the template | Requires user configuration | Optional additions |
| --- | --- | --- | --- |
| **Edge (Cloudflare)** | Secret SHA-1 injection and pre-flight verification logic (`delivery.yml`) | Proxied DNS, `Full (strict)` + `Always Use HTTPS`, Free Managed Ruleset (WAF), per-environment Transform Rules (`and ssl`, `Set static`), Cloudflare Access for Develop (ACME-only Bypass), account 2FA | Pre-launch Production Access, DNSSEC, app-specific WAF / Rate Limiting rules |
| **Origin web layer (XServer)** | `.htaccess` secret SHA-1 verification (403 before PHP boots on direct hits), dotfile deny, `/public/` 308 redirect; `public/index.php` timing-safe verification, `CF-Connecting-IP` restoration, immediate secret unset, `X-Powered-By` removal | Disabling all three XServer caches in order, PHP `display_errors = Off`, free SSL via DNS validation, fingerprint-verified SSH host keys, SHA-384 verified Composer PHAR | App-specific `.user.ini` overrides when needed |
| **Application (Laravel / Inertia)** | Fortify + passkeys (including `.well-known/passkey-endpoints`), breach-checked password policy, anti-enumeration password reset, unverified-address squatting defense, account takeover defenses (session generation & remember-cookie revocation, user-row locking, session rotation on confirmation), Inertia encrypted browser history & logout clearing, security headers (baseline headers cover pre-boot / 503 / static responses; Laravel responses add nonce + `'strict-dynamic'` `script-src`, `no-referrer` on secret URLs, and HSTS on non-local HTTPS), multi-layer rate limits, `APP_DEBUG` / `PASSKEYS_USER_HANDLE_SECRET` boot guards, `trustHosts` pinning, `zend.exception_ignore_args`, DB exception binding masking, production destructive-command guard | Server `.env` (per-env `APP_KEY` & `PASSKEYS_USER_HANDLE_SECRET`, `APP_DEBUG=false`, `SESSION_SECURE_COOKIE=true`, `LOG_LEVEL=info`) | Google OAuth sign-in, Discord alerts, API token revocation (if derived app issues API tokens), custom CSP extensions |
| **CI / Supply chain & Ops** | Ratcheted PR and last-deployed vulnerability audits, daily lockfile remediation (`security` / `security-fix`), Renovate 14-day `minimumReleaseAge`, OIDC (CircleCI / GCS), pre-flight Cloudflare checks | GitHub Environment Secrets, Dependency graph & Dependabot alerts On (Dependabot security updates Off), Mend Renovate installation | `runtime-investigate` (read-only XServer API inspection) |

### Automated verification vs. manual verification

- **Verified automatically**: Write-route auth/throttle coverage (`RouteProtectionTest`), security headers, boot guards, history encryption, and session revocation tests; CSP violation checks in every Playwright E2E test; explicit `Log::*()` hygiene (`LogContextRule`); ratcheted dependency audits; and `delivery` pre-flight checks on `HEALTHCHECK_URL`'s host (direct 403, Access redirect, HTTPS secret delivery, uncached `/up`).
- **Requires manual verification or routine operation**: `Full (strict)` vs. `Full` mode and absence of mode-lowering rules, `Always Use HTTPS` behind Access, visitor IP settings (`Pseudo IPv4`, `Remove visitor IP headers`), `Bot Fight Mode`, alternate hosts such as `www`, ACME path verification and origin SSL expiry monitoring / DNS-validation recovery, Service Token expiry and Proxy Secret rotation, and human security review of application logic ([[Verification Checklist|Verification-Checklist]], [[Deployment and Operations|Deployment-and-Operations]]).

## 4. Lifecycle cost performance

Harnavel optimizes costs across hosting, AI token consumption, CI compute, and multi-app maintenance—not just monthly server rent.

### Infrastructure costs (multi-app economics)

For indie developers, what matters most is the recurring total cost of running multiple apps over time. Harnavel targets XServer shared hosting paired with Cloudflare's free plans.

- **XServer Standard Plan (official specs)**: ¥0 setup fee, **¥990–¥1,320/month (tax included)** depending on contract term (¥990/mo for 36 months, ¥1,045/mo for 24 months, ¥1,100/mo for 12 months, ¥1,210/mo for 6 months, ¥1,320/mo for 3 months, prepaid for the full term; check [XServer](https://www.xserver.ne.jp/price/) for current rates and promotions). Includes 500 GB NVMe SSD and unmetered transfer.
- **What the plan covers at no extra charge**: Every XServer feature Harnavel's standard setup relies on is included in the monthly fee, so adding apps or environments adds no host charges.

  | XServer feature | Official spec (Standard) | How Harnavel uses it |
  | --- | --- | --- |
  | Custom domain | [Free-for-life domain perk](https://www.xserver.ne.jp/manual/man_order_present_domain.php) (new contracts: 1 domain for 12+ months, 2 for 24+ months; requires auto-renewal; renewals stay free while the server contract is active) | The app's public domain |
  | Custom domains and subdomains | Unlimited | A domain per app, the Develop environment (`dev.example.com`) |
  | MySQL (MariaDB) | Unlimited databases and users (5 GB per database guideline) | A separate database and user per app and environment (Develop / Production) |
  | Free SSL (無料独自SSL) | Free and unlimited | The origin certificate that keeps Cloudflare-to-XServer traffic on Full (strict) |
  | Mail | Unlimited mail accounts (sending guideline: 1,500/hour, 15,000/day) | SMTP for email verification, password resets, and security notices—no separate email delivery service needed |
  | Cron | Included | One hourly Laravel scheduler (`schedule:run`) entry per environment |
  | SSH | Included | rsync deployments and server-side commands from GitHub Actions |

  *The free-domain perk does not apply to contracts shorter than 12 months and covers only certain TLDs; domains beyond the perk or outside those TLDs incur their own registration and renewal fees.*
- **What "5 GB per database" means**: Per XServer's official documentation, **5 GB per database is a recommended guideline**, not a hard write lock triggered at 5.0 GB. Exceeding it significantly—or generating heavy DB load even below 5 GB—can still trigger shared-host resource throttling.
- **Cloudflare Free / Zero Trust Free (official specs)**: DNS, static CDN caching, Universal SSL, DDoS protection, Free Managed Ruleset (WAF), and up to 10 active Request Header Transform Rules per zone are included at $0. Zero Trust Free includes **up to 50 users** at $0 and blocks logins beyond 50 rather than auto-billing overages (payment details may be requested during signup without billing).
- **Illustrative multi-app math**: Running 10 small apps with separate databases on one ~¥1,000/month XServer plan works out to **~¥100/month per app** in shared server cost (registration/renewal fees for domains outside the perk are separate). Unlike contracting hosting, a managed database, an email delivery service, SSL certificates, and a job scheduler separately for each app, adding apps does not linearly multiply fixed infrastructure bills.
  - *This is an illustrative cost-allocation example, not a guarantee that 10 apps will fit without contention. Actual capacity depends on traffic, DB load, and storage usage.*

### AI, CI, and development/maintenance costs

- **AI usage costs**: Compact context (`AGENTS.md`, pruned `boost.md`, `prune-noise`), compacted diagnostic output (`laravel/pao`, `Pint --format=agent`, 40-line hook summaries), scoped checks (`--tia`, file-type triggers, 3-block cap), and A/B skill benchmarking (`eval-skill.ts`) reduce wasted tokens, re-investigation, and runaway retry loops.
- **CI costs**: Draft PRs keep CI idle while local hooks validate changes, and `delivery` reuses PR-verified build artifacts matching the pushed Git tree (same-repo `develop` → `main` release PRs skip `reusable-quality` entirely when trees match). Optional offload to CircleCI Free (30,000 monthly credits for private repos, up to 10 projects/org, stops without billing when exhausted) + Google Cloud Storage Always Free (5 GB-months in `us-central1` / `us-east1` / `us-west1`, requires a billing account) preserves GitHub Free's 2,000 private Linux minutes/month. *(Note: GitHub Free includes deployment Environments for public repositories only; private repositories require a paid GitHub plan.)*
- **Development and maintenance costs**: Authentication, security hardening, SEO, worktree dev tooling, quality gates, CI/CD, and automated vulnerability remediation work from day one, and three-tier ownership ([[Syncing with the Template|Syncing-with-the-Template]]) centralizes shared foundation upgrades in one template rather than across every app.

*Because actual savings vary by app size and workflow, Harnavel does not claim fixed percentage or dollar reductions for AI, CI, or maintenance.*

## 5. User experience — SPA speed and SEO together

Harnavel combines Laravel + Inertia.js with XServer's server performance to deliver both SPA-fast page transitions and correct per-page metadata, without SSR.

| Experience | How it works |
| --- | --- |
| **SPA-like navigation** | Only the first visit returns HTML; after that, Inertia.js fetches just the next page's props (JSON) and swaps the page component. Pages never fully reload, so navigation feels like an SPA. Key links such as the sidebar and user menu use `prefetch`, loading the next page's data as soon as the pointer hovers over them |
| **Per-page metadata (SEO)** | Per-page titles and descriptions are defined in server-side `*PageViewModel` classes and rendered into `<head>` along with canonical links, Open Graph tags, and Twitter cards. On the first visit, Blade writes them into the initial HTML, so search engines and social-media crawlers can read the metadata without running JavaScript. During navigation, the shared `SeoHead` component updates `<head>` from the same server-provided values (Blade and `SeoHead` each fill in defaults such as the canonical link and Open Graph image). The result is SEO close to SSR, without SSR |
| **Fast server responses** | XServer's Standard plan guarantees CPU and memory resources: 6 virtual CPU cores and 8 GB of memory on servers such as sv13001 and later (guarantees vary by server number, and some servers have 4 cores and 4 GB; see the [server specifications](https://www.xserver.ne.jp/manual/man_server_spec.php)). Storage is NVMe in RAID 10. PHP runs on FastCGI with OPcache, and deployments run `config:cache`, `route:cache`, and `view:cache` to trim Laravel's boot work |
| **Static asset delivery** | Vite's hashed assets (`/build/assets/`) are cached at Cloudflare's edge and served close to visitors |
| **Mail without a queue, without the wait** | Shared hosting cannot run persistent queue workers, so mail is sent synchronously within the request. It goes to the same XServer's mail server (SMTP), so for short messages such as email verification, password resets, and security notices, the synchronous wait is barely noticeable |

- **Why no SSR**: SSR needs a persistent Node.js process, which shared hosting cannot run. Harnavel instead renders only the metadata into the initial HTML on the server, securing what SEO needs. Page bodies are rendered with JavaScript, so body indexing relies on crawlers that execute JavaScript, such as Google's.
- **XServer's speed-up caches stay off**: XServer's server cache (サーバーキャッシュ設定) and X Accelerator (Xアクセラレータ) can answer requests without going through the origin-protection `.htaccess`, so they are turned off ([[Cloudflare Setup|Cloudflare-Setup]]). The speed in the table above comes from server performance, OPcache, Laravel's caches, and Cloudflare's static caching, not from those caches.
- **Handling heavy work**: Split slow work such as bulk mail or waiting on external APIs so each request finishes quickly, or move it to scheduled runs (cron) ([[Features and Customization|Features-and-Customization]]).

## 6. AI-agent affinity — from code to infrastructure

Harnavel extends what AI agents can work with beyond the repository to the deployment infrastructure itself.

| Scope | What agents can use | Details |
| --- | --- | --- |
| **Code and local environment** | Configuration for Claude Code, Codex, and Antigravity / Gemini, Laravel Boost MCP (version-matched documentation search and DB schema inspection), the end-of-turn hook, and bundled skills | [Working with AI Agents](https://github.com/lefmarna/harnavel/wiki/Working-with-AI-Agents) |
| **Deployment target (XServer)** | XServer's official API, CLI (`xserver-cli`), MCP server, and agent skills; Harnavel bundles the `runtime-investigate` skill, which inspects live environments with a read-only API key and the CLI | [Working with AI Agents](https://github.com/lefmarna/harnavel/wiki/Working-with-AI-Agents) |

- **Operational visibility for agents, even on shared hosting**: XServer officially provides an API, a CLI, and an MCP server, so agents can work with logs, cron, databases, mail, domains, SSL, DNS, and more. Harnavel uses them so agents can cross-check the live release, `/up`, XServer error and access logs, and cron without changing anything.
- **Permissions are bounded by the API key**: Agents receive only a **read-only** API key scoped to the target server. They neither change settings nor deploy: `delivery` deploys with pre-checks, and people change settings ([TADR-0010](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0010-runtime-investigation.md)).

## 7. How this guide relates to the in-repository docs

- **This Wiki**: User-facing architecture overview, onboarding steps, operations runbooks, verification checklists, and troubleshooting.
- **In-repository [`AGENTS.md`](https://github.com/lefmarna/harnavel/blob/main/AGENTS.md), [`docs/`](https://github.com/lefmarna/harnavel/tree/main/docs), and [`docs/adr/template/`](https://github.com/lefmarna/harnavel/tree/main/docs/adr/template)**: Canonical English references recording design trade-offs (TADRs) and operational facts, read by AI agents and inherited by derived apps.

Where this guide and the repository disagree, the repository's code and canonical docs win.

---

← [[Harnavel Guide|Harnavel-Guide]] · [[Getting Started|Getting-Started]] →
