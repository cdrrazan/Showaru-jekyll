# Contributing to Showaru

Thanks for wanting to make Showaru better. Bug reports, new brand buttons, docs fixes and small improvements are all welcome.

## Getting set up

You need Ruby (the version in [`.ruby-version`](.ruby-version)) and Bundler.

```bash
git clone https://github.com/cdrrazan/Showaru-jekyll.git
cd Showaru-jekyll
bundle install
bundle exec jekyll serve      # http://localhost:4000
```

Before opening a PR, make sure the site still builds:

```bash
bundle exec jekyll build
```

CI runs the same build on every push and pull request.

## Branches

Branch off `main` and name the branch `type/short-description`, for example `feat/add-bluesky-button` or `fix/dark-theme-links`. `type` is one of the Conventional Commit types below.

## Commit messages

Use [Conventional Commits](https://www.conventionalcommits.org/):

| Type | Use it for |
|---|---|
| `feat` | a new button, option or feature |
| `fix` | a bug fix |
| `docs` | README, docs or comments |
| `style` | formatting only, no behaviour change |
| `refactor` | code changes that don't change behaviour |
| `chore` | repo housekeeping and config |
| `build` / `ci` | dependencies, tooling, GitHub Actions |

Keep each commit to one concern.

## Code style

- **Indentation:** 2 spaces everywhere ([`.editorconfig`](.editorconfig) sets this up in most editors).
- **Liquid / HTML:** each layout and page starts with a comment explaining what it does and which `site.*` values it reads. Quote attribute values.
- **CSS:** plain CSS in `assets/css/`. Reuse the custom properties in `:root` (`--scale-*`, `--spacing-*`) instead of hard-coded sizes.
- **Naming:** brand button classes are `button-<brand>` in kebab-case; icon files are `<brand>.svg` in lowercase kebab-case.
- **Config keys:** don't rename existing `_config.yml` keys. People's sites depend on them.

## Adding a brand button

1. Add the SVG icon to `assets/images/icons/<brand>.svg`.
2. Add a `.button-<brand>` rule to `assets/css/brands.css` (or `brands-extended.css`) with the brand colours and a readable contrast ratio.
3. Add an example entry to `links` in `_config.yml` if it's a common platform.
4. Run `bundle exec jekyll serve` and check the button in light and dark mode.

## Pull requests

1. Fill in the PR template.
2. Make sure `bundle exec jekyll build` passes.
3. Add a line under `Unreleased` in [`CHANGELOG.md`](CHANGELOG.md) for anything users will notice.
4. Include a screenshot for visual changes.

## Supporting the project

If Showaru saves you time, you can support its development on [Ko-fi](https://ko-fi.com/digitonX).

## Code of Conduct

This project follows the [Contributor Covenant](CODE_OF_CONDUCT.md). By taking part you agree to uphold it.
