[[日本語|Home]] | **English**

# Harnavel Guide

Harnavel is a template for building Laravel 13 and Inertia React apps with AI agents and running them at low cost. It comes with a local development environment, automated checks, and deployment to Cloudflare and XServer, a Japanese shared hosting provider.

This guide calls an app made from the template a **derived app**. A derived app can keep pulling in template improvements after you create it.

## Find what you need

| I want to | Read |
| --- | --- |
| Run it locally or create a derived app | [Getting Started](https://github.com/lefmarna/harnavel/wiki/Getting-Started) |
| Understand the overall design, security, and cost | [Architecture and Design](https://github.com/lefmarna/harnavel/wiki/Architecture-and-Design) |
| Work in parallel with worktrees, or look up a command | [Development Environment](https://github.com/lefmarna/harnavel/wiki/Development-Environment) |
| See what is built in and where to replace it | [Features and Customization](https://github.com/lefmarna/harnavel/wiki/Features-and-Customization) |
| Hand work to an AI agent | [Working with AI Agents](https://github.com/lefmarna/harnavel/wiki/Working-with-AI-Agents) |
| Learn about the tests and CI | [Testing and Quality](https://github.com/lefmarna/harnavel/wiki/Testing-and-Quality) |
| Deploy for the first time | [Cloudflare Setup](https://github.com/lefmarna/harnavel/wiki/Cloudflare-Setup) → [Deployment and Operations](https://github.com/lefmarna/harnavel/wiki/Deployment-and-Operations) → [Verification Checklist](https://github.com/lefmarna/harnavel/wiki/Verification-Checklist) |
| Pull in template updates | [Syncing with the Template](https://github.com/lefmarna/harnavel/wiki/Syncing-with-the-Template) |
| Fix an error | [Troubleshooting](https://github.com/lefmarna/harnavel/wiki/Troubleshooting) |

## Strengths

- **Harness engineering backs up AI development**: Rather than relying on prompts alone, Harnavel uses its development environment and automated checks—the harness—to keep AI agent output consistent. Because AI output varies from run to run, rules are turned into deterministic checks that always return the same result for the same input. When an agent tries to finish a task, the stop hook automatically runs static analysis, custom rules, and tests, returning any failures so the agent fixes them itself. For important logic, mutation testing also confirms that the tests don't miss bugs. That makes it easier to delegate implementation with confidence. The checks don't guarantee bug-free code, so combine them with human review.
- **One contract runs several apps**: You need one XServer contract at around 1,000 yen a month and Cloudflare's free plans.
- **Layered defenses on shared hosting**: Cloudflare, the web server, and Laravel each have their own protections.
- **SEO without SSR**: The server puts each page's metadata in the initial HTML.
- **Agents can inspect live environments**: With read-only access, they can check XServer logs and Cloudflare settings.

## When it isn't a fit

- Your app needs a long-running process, such as a queue worker, SSR, or WebSockets.
- You need guaranteed compatibility or long-term stability. This is the author's personal development base, and it changes as needed.

---

[[Getting Started|Getting-Started]] →
