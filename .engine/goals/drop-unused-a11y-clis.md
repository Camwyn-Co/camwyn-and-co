---
id: drop-unused-a11y-clis
type: deps
priority: 89
kind: earn
evidence: upkeep
depends_on: [deps-security-lockfile]
budget:
  wall_clock: 30m
  attempts: 2
scope:
  allow: ["package.json", "package-lock.json"]
  deny: ["src/**", "scripts/**", ".github/**", "docs/**", ".agents/**", ".pa11yci.json"]
gates: [site]
---
# Remove pa11y-ci and @axe-core/cli, which nothing runs

## Done when
- `package.json` no longer lists `pa11y-ci` or `@axe-core/cli`, and nothing
  else in it changes. `axe-core` and `jsdom` stay.
- `package-lock.json` is the lockfile npm writes for that, followed by
  `npm audit fix` (no `--force`), and `npm ci` works from it.
- `npm audit` reports 0 vulnerabilities.
- `npm ls` shows no `puppeteer`, `chromedriver`, `extract-zip` or `adm-zip`.
- `npm test` passes (build, site integrity, accessibility and contrast audit).

## How
Run this at the repo root:

    npm uninstall --no-fund --no-audit pa11y-ci @axe-core/cli
    npm audit fix --no-fund

If npm can't reach the registry, change nothing and end the run saying so.

## Context
No npm script, workflow or gate runs `pa11y-ci` or `@axe-core/cli`. The site's
accessibility check is `scripts/a11y-audit.js`, which uses the `axe-core`
library and `jsdom` directly, and `npm test` runs it. The two CLI packages only
pull in Chrome and ChromeDriver on install, and with them the last 8 Dependabot
alerts after `deps-security-lockfile`, three of which have no fixed version.
The newest `pa11y-ci` (5.0.0) still pins cheerio 1.2 and keeps high advisories,
so upgrading doesn't clear them.

On Dec 24, removing both and running `npm audit fix` left 0 vulnerabilities in
`npm audit`, and `npm test` passed.

## Out of scope
- `.pa11yci.json`, the README, ADR 0003 and the a11y-audit agent skill, which
  still mention Pa11y. Those are a person's to update.
- The `PUPPETEER_SKIP_DOWNLOAD` and `CHROMEDRIVER_SKIP_DOWNLOAD` settings in
  `.engine/gates.toml`, which become unneeded but do no harm.
- Any source, script or workflow change.
