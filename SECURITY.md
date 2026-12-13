# Security Policy

## Supported versions

Showaru is a static Jekyll theme without tagged releases yet. Security fixes land on the `main` branch, so only the latest `main` is supported.

| Version | Supported |
|---|---|
| `main` (latest) | ✅ |
| older forks / snapshots | ❌ (pull the latest `main`) |

## Reporting a vulnerability

Please **don't** open a public issue for security problems.

Report it privately in either of these ways:

- GitHub's [private vulnerability reporting](https://github.com/cdrrazan/Showaru-jekyll/security/advisories/new) for this repo, or
- email **github@rajan.dev** with "Showaru security" in the subject.

Include what you found, how to reproduce it, and the impact you expect. You'll get an acknowledgement within a few days, and a fix or a plan once the report is confirmed. You'll be credited in the changelog unless you'd rather not be.

## Scope

Showaru builds a static site, so the main risks are in its dependencies (Jekyll, Sass and their gems) and in the HTML it renders (for example unsafe link handling). Dependency updates are tracked automatically with Dependabot.
