[[日本語|テンプレート更新の取り込み]] | **English**

This page explains how to pull template improvements into a derived app, and how to send a derived app's improvements back.

## How it works

Laravel updates, CI, security, and the agent tooling are improved in the template. Derived apps pull those improvements in together.

Files fall into three groups, depending on who decides their contents.

| Group | When you sync | Examples |
| --- | --- | --- |
| Shared | Follow the template | Authentication foundation, test infrastructure, CI, bundled skills, `docs/adr/template/` |
| Mixed | Take the template's changes and keep the app's own parts | `README.md`, `AGENTS.md`, `.htaccess`, `delivery.yml`, `mise.toml` |
| App | Keep the app's version | The app's own features and pages, text, lockfiles, `GLOSSARY.md` |

The less you change shared files in your app, the easier each sync becomes.

## Pull in updates

### Before you start

- You created the derived app as described in [Getting Started](https://github.com/lefmarna/harnavel/wiki/Getting-Started). If `git remote -v` shows `template`, you're set. If it doesn't, for example in a fresh clone, add it with `git remote add template https://github.com/lefmarna/harnavel.git`, then run `mise trust` and `mise run setup` too.
- You have no uncommitted changes.
- Don't mix the sync with new features or fixes.

### Steps

1. Create a worktree for the sync and run `mise run setup` ([[Development Environment|Development-Environment]]).
2. Start an AI agent in that worktree and ask for the [`merge-template`](https://github.com/lefmarna/harnavel/blob/main/.agents/skills/merge-template/SKILL.md) skill. The skill does the following and **stops before committing.**
   - Pulls the template's `main` and resolves conflicts
   - Confirms that files without conflicts also follow the groups above
   - Brings dependencies and generated files in line
   - Runs the checks
3. Read the report and the diff.
   ```bash
   git diff --staged
   ```
4. Commit, push, and open a pull request into `develop`, or into `main` if there is no `develop`.
5. **Merge the pull request with a merge commit.** Squashing or rebasing drops the template's history, and the same conflicts come back at the next sync.

### What to look for in the diff

- **The app's own values are still there**: host names, any `--exclude` you added to `delivery.yml`, `home` in `config/fortify.php`, and so on.
- **Applied migrations haven't disappeared**: When the template consolidates migrations, the sync deletes the old ones. If you can't rebuild your production database, restore both the deleted migrations and the ones that absorbed their contents with `git restore --source=HEAD --staged --worktree <file>`.
- **E2E tests for your pages haven't disappeared**: Keep the tests for pages your app still has, and adjust the names.
- **Whether the Composer version changed**: If the version in `delivery.yml` changed, [install that version on the server](https://github.com/lefmarna/harnavel/wiki/Deployment-and-Operations#3-3-install-composer) before you deploy.

### When deployment files change

Changes to `.htaccess` or `delivery.yml` can change how the server responds. When they do, the skill reports what a person must check. `delivery` can't verify these, so always go through them with the [[Verification Checklist|Verification-Checklist]].

| When | What to check |
| --- | --- |
| Before deploying (environments that use Access) | 2-1, and the Access applications in 6 |
| After deploying (every environment) | Section 3, and 1-5 if the `www` redirect changed |

## Send improvements back to the template

If an improvement in a derived app would help other apps too, put it in the template.

- **If you have your own template, such as a fork**: Ask for the [`absorb-from-apps`](https://github.com/lefmarna/harnavel/blob/main/.agents/skills/absorb-from-apps/SKILL.md) skill in the template repository. It compares the template with your derived apps and picks candidates. Then run `merge-template` in each app.
- **If you want to propose it to Harnavel**: Open an [issue](https://github.com/lefmarna/harnavel/issues) or a pull request. This is the author's personal development base, so it may not be accepted.

## Update Laravel and the tools

Major updates to Laravel, PHP, Composer, Node, and pnpm happen in the template. Derived apps receive them through the steps above.

Each derived app handles its own routine dependency updates and vulnerability fixes. Updates arrive as pull requests once you [install Mend Renovate](https://github.com/lefmarna/harnavel/wiki/Deployment-and-Operations#4-set-up-github). The `security` workflow handles vulnerability fixes.

---

← [[Verification Checklist|Verification-Checklist]] · [[Troubleshooting]] →
