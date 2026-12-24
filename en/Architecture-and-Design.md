[[日本語|設計思想とアーキテクチャ]] | **English**

This page explains how Harnavel fits together and why it is designed this way. The steps are on the other pages.

## Overview

```mermaid
flowchart TB
  subgraph local["Local"]
    direction LR
    agent["Developer and<br/>AI agent"] --> worktree["Worktree<br/>own environment and DB"] --> hooks["Stop hook<br/>Pre-commit hook"]
  end
  subgraph github["GitHub"]
    direction LR
    pr["Pull request"] --> checks["quality<br/>mutation"] --> branch["develop<br/>main"] --> delivery["delivery"]
  end
  subgraph production["Live environments"]
    direction LR
    visitor["Visitor"] --> cloudflare["Cloudflare"] --> xserver["XServer<br/>Laravel and DB"]
  end
  local -- "push" --> github
  github -- "deploy over SSH" --> production
```

| Part | Role | Details |
| --- | --- | --- |
| Local | Gives each worktree its own environment and checks changes on the spot | [Development Environment](https://github.com/lefmarna/harnavel/wiki/Development-Environment) |
| Agent tooling | Keeps instructions short and feeds check results back to the agent | [Working with AI Agents](https://github.com/lefmarna/harnavel/wiki/Working-with-AI-Agents) |
| GitHub | Checks pull requests and deploys what passed | [Testing and Quality](https://github.com/lefmarna/harnavel/wiki/Testing-and-Quality) |
| Live environments | Accept only requests that come through Cloudflare | [Deployment and Operations](https://github.com/lefmarna/harnavel/wiki/Deployment-and-Operations) |

Improvements to the foundation go into the template, and each derived app pulls them in ([[Syncing with the Template|Syncing-with-the-Template]]).

## Enforce rules with checks, not prose

The output of AI agents varies, and in a dynamically typed language like PHP, some mistakes only surface at runtime. Instead of relying on prompts to repeat rules, Harnavel uses **harness engineering**—shaping the development environment and automated checks as a whole to keep agent output reliable.

At the core is turning mechanically checkable rules into **deterministic** checks (checks that always return the same result for the same code). Returning results right after a change lets the agent catch its own mistakes and fix them.

- **Design rules are checked deterministically too**: Custom static analysis rules and tests enforce Harnavel-specific design rules such as keeping secrets out of logs and not using queues.
- **Tests are the specification**: Every behavior change starts with a failing test.
- **Test strength is measured**: Mutation testing breaks important logic on purpose and confirms that the tests notice.
- **Let agents fix their own mistakes**: Checks run automatically at the end of an agent turn, returning failures so the agent can fix them.
- **Run multiple tasks in parallel**: Each worktree gets its own containers and databases, so tasks don't interfere with each other.
- **Instructions stay few**: Skills and guidelines are kept or dropped based on their measured effect. When the same mistake keeps happening, Harnavel prefers adding a check over adding more prose.

Even with a harness in place, AI output itself doesn't become deterministic, and passing checks doesn't mean there are no bugs or vulnerabilities. A person should review these changes directly ([docs/testing-as-spec.md](https://github.com/lefmarna/harnavel/blob/main/docs/testing-as-spec.md)).

- Security design
- Migrations
- Concurrency and side effects
- Deployment and quality checks

## Layered security

On shared hosting, you can't freely configure the server's firewall. Harnavel splits the work across layers.

| Layer | What it protects |
| --- | --- |
| Cloudflare | Blocks DDoS and common attacks. Access shows Develop only to people who sign in |
| Web server | Answers 403 to direct requests that bypass Cloudflare, except on the certificate renewal path |
| Laravel | Handles authentication, session revocation, CSP, and rate limits, and refuses to boot when misconfigured |
| CI/CD | Stops changes that add vulnerable dependencies and fixes what it can every day |

```mermaid
flowchart LR
  visitor["Visitor"] --> access["Access<br/>required on Develop"]
  access --> proxy["Cloudflare<br/>adds the secret header"]
  proxy --> check{"XServer<br/>checks the header"}
  direct["Direct request"] --> check
  check -- "match" --> app["Laravel"]
  check -- "no match" --> deny["403"]
```

[[Features and Customization|Features-and-Customization]] covers the Laravel layer. [[Cloudflare Setup|Cloudflare-Setup]] covers the Cloudflare and web server settings.

Before each deployment, `delivery` verifies Cloudflare and confirms that direct requests are refused. It can't verify every setting, so a person checks the rest with the [[Verification Checklist|Verification-Checklist]].

## Cost

### XServer and Cloudflare

These prices were checked on the official pages on December 24, 2026. Look at [XServer's pricing page](https://www.xserver.ne.jp/price/) again before you sign up.

| Item | Details |
| --- | --- |
| XServer Standard | No setup fee. 990 yen a month on a 36-month term, 1,100 yen on 12 months, or 1,320 yen on 3 months (tax included, paid up front) |
| Domain | New contracts get one free domain at 12 months or more, and two at 24 months or more. Auto-renewal is required, and only [certain domains](https://www.xserver.ne.jp/manual/man_order_present_domain.php) qualify |
| Cloudflare | The Free plan and [Zero Trust Free](https://www.cloudflare.com/plans/zero-trust-services/) (up to 50 users) are enough. Signing up for Zero Trust asks for payment details but doesn't charge you |

The XServer contract includes multiple domains, databases, free SSL, email, cron, and SSH. You can add apps with separate databases without adding contracts. Split across 10 apps, for example, the cost is about 100 yen per app per month.

That figure only divides the contract price. It doesn't promise that 10 apps will fit. Traffic and database load decide how many you can run. These limits give a rough idea.

- Each database should stay [within about 5 GB](https://www.xserver.ne.jp/manual/man_db_spec.php).
- You can send up to [1,500 emails an hour and 15,000 a day](https://www.xserver.ne.jp/manual/man_mail_spec.php).
- Guaranteed CPU and memory [depend on your server number](https://www.xserver.ne.jp/manual/man_server_spec.php). Standard gets either 6 cores and 8 GB or 4 cores and 4 GB.

### CI

Public repositories use GitHub Actions' standard runners for free. Private repositories draw on the [usage included in your plan](https://docs.github.com/en/billing/concepts/product-billing/github-actions). Harnavel keeps runs down in these ways.

- CI doesn't run on draft pull requests.
- When the content matches what passed within the last 3 days, the build is normally reused and the tests are skipped.
- You can move E2E and mutation testing to CircleCI's free tier ([docs/circleci.md](https://github.com/lefmarna/harnavel/blob/main/docs/circleci.md)).

To deploy from a private repository, you need a paid GitHub plan. `delivery` uses [Environments](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments), and GitHub Free offers them only for public repositories.

## Page speed and SEO

- **Navigation**: From the second page on, Inertia fetches only the data and JavaScript that the next page needs. The main links prefetch on hover.
- **Metadata**: The server puts the title, description, and OGP tags in the initial HTML, so crawlers that don't run JavaScript can read them.
- **Page body**: JavaScript renders the body. Only crawlers that run JavaScript can index it.
- **Static files**: Cloudflare caches the built files.

Harnavel doesn't use SSR because it needs a long-running Node.js process. It keeps XServer's own caching off because that cache can answer without applying the check that refuses direct requests.

Slow work runs after the response or on an hourly schedule ([[Features and Customization|Features-and-Customization]]).

## How this wiki relates to the repository docs

This wiki holds the steps and the big picture for people using Harnavel. The reasons behind design decisions and the operating assumptions live in the repository's [`docs/`](https://github.com/lefmarna/harnavel/tree/main/docs). If the two disagree, trust the code and `docs/`.

---

← [[Getting Started|Getting-Started]] · [[Development Environment|Development-Environment]] →
