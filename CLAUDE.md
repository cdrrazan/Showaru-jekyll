# CLAUDE.md

Project instructions for Claude Code. Follow everything here unless Rajan says otherwise in the session. Keep this file short and current: when a command or convention changes, update it in the same commit. Personal, uncommitted overrides go in `CLAUDE.local.md` (gitignored).

*Template source: `~/.claude/templates/CLAUDE.md`. Its rules mirror `~/.claude/rules/dev.md`; change both together.*

## Project

- **Name:** Showaru
- **What it is:** a fast, minimal, self-hosted link hub (Linktree alternative) theme for Jekyll, with about 150 branded buttons. A Jekyll port of Seth Cottle's LittleLink.
- **Repo:** `cdrrazan/Showaru-jekyll` · **Visibility:** public
- **Stack:** Ruby 3.2.11 · Jekyll 4.4.1 · Liquid + HTML · plain CSS · jekyll-sass-converter 3.0 · hosted on Cloudflare Pages
- **Live / demo:** https://showaru.theme.rsynk.com
- **Author:** Rajan Bhattarai (@cdrrazan) · github@rajan.dev

## Where planning lives

- **Tickets:** GitHub issues

Read freely, and follow links (task → card → Notion page) before acting. Creating, moving, completing or commenting needs Rajan's OK for that item.

## Commands

```bash
bundle install                                      # install gems
bundle exec jekyll serve                            # run locally at http://localhost:4000
JEKYLL_ENV=production bundle exec jekyll build      # production build to _site/ (this is the CI check)
```

There is no test suite or linter yet. `bundle exec jekyll build` passing is the minimum bar for every change.

## How to work in this repo

1. **Before finishing any task:** the build passes, the page looks right in light and dark mode, and docs are updated (README, `docs/`, CHANGELOG `Unreleased`) if behaviour, config or commands changed.
2. **Commit only when Rajan asks** ("commit", "commit this"; an approved `/rsynk-dev-ship` plan counts), then in small, atomic commits. If Rajan says "don't commit", "I'll commit" or "review only", leave changes unstaged and hand back suggested commit messages instead. One concern per commit, using Conventional Commits:
   `feat:` `fix:` `refactor:` `test:` `docs:` `style:` `chore:` `build:` `ci:` `perf:`
   Example: `feat(buttons): add Bluesky button`
3. **Branches:**
   - **Base branch:** `develop` if it exists on origin, else `main`. Flow: feature → `develop` → `main`.
     `BASE=$(git ls-remote --exit-code --heads origin develop >/dev/null 2>&1 && echo develop || echo main)`
   - **Never commit directly to `develop` or `main`.** Always: create branch → commit → push → open a PR into `$BASE`. Only exception: Rajan explicitly says "commit to main" (or "straight to main"); then commit and push to `main` that one time.
   - **Branch name:** `type/TICKET-desc`, or `type/desc` when there's no ticket. `type` is the Conventional Commit type.
   - **Push and PRs need Rajan's OK.** Never force-push, never merge a PR.
4. **Ask before:** adding a dependency, renaming `_config.yml` keys, `links` fields or `button-*` classes (users' sites depend on them), or any architectural change.
5. **Lead with one recommendation** and its reason; Rajan confirms decisions that shape scope or structure.
6. **Don't guess.** If context is missing, ask. Never invent URLs, version history or features in docs.

## Code standards

- **Keep the existing design language.** Liquid + HTML + plain CSS; no JavaScript unless there's a strong reason.
- **Liquid / HTML:** each layout and page has a header comment explaining its purpose and the `site.*` values it reads. Quote attribute values.
- **CSS:** reuse the `--scale-*` and `--spacing-*` custom properties in `style.css`. Brand buttons are `.button-<brand>` (kebab-case) and set only `--button-text`, `--button-background` and optionally `--button-border`.
- **Icons:** `assets/images/icons/<brand>.svg`, lowercase kebab-case.
- **Config:** document every `_config.yml` key in `docs/CONFIGURATION.md` and in a comment in `_config.yml`.
- **Comments explain *why*, not *what*.** No commented-out code; git history keeps it. When you change code, update its comments in the same commit.
- `bundle exec jekyll build` must pass. Hosting is Cloudflare Pages.

## Required repo files

| File | Purpose |
|---|---|
| `README.md` | Badges (real ones only), features, stack, getting started, config, customization, structure, contributing, funding, license, author |
| `LICENSE.md` | MIT (LittleLink © Seth Cottle, Showaru © Rajan Bhattarai) |
| `CONTRIBUTING.md` · `CODE_OF_CONDUCT.md` · `SECURITY.md` | Community files |
| `CHANGELOG.md` | Keep a Changelog + SemVer. Add entries under `Unreleased` as you go. |
| `.github/` | `PULL_REQUEST_TEMPLATE.md`, `ISSUE_TEMPLATE/`, `CODEOWNERS`, `FUNDING.yml`, `workflows/ci.yml`, `dependabot.yml` |
| `.editorconfig`, `.gitignore`, `.gitattributes`, `.ruby-version` | Formatting, line endings, pinned Ruby |
| `docs/` | `ARCHITECTURE.md`, `CONFIGURATION.md` |

## Definition of done

- [ ] `bundle exec jekyll build` passes; page checked in light and dark mode
- [ ] README / `docs/` / `_config.yml` comments updated if config or behaviour changed
- [ ] `CHANGELOG.md` `Unreleased` entry added for user-facing changes
- [ ] Atomic Conventional Commits, no secrets committed
- [ ] CI green

## Never

- Commit secrets or `.env` files
- Force-push, or commit directly to `develop` / `main` (unless Rajan explicitly says "commit to main")
- Mix unrelated changes in one commit
- Add dependencies without asking
- Write placeholder images, fake badges, or invented docs content
- Rename `_config.yml` keys, `links` fields or `button-*` classes without explicit approval
- Start, stop or restart the app, servers or background processes unless asked
