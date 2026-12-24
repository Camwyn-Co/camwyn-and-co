---
id: deps-security-lockfile
type: deps
priority: 90
kind: earn
evidence: upkeep
budget:
  wall_clock: 30m
  attempts: 2
scope:
  allow: ["package-lock.json"]
  deny: ["package.json", "src/**", "scripts/**", ".github/**", "docs/**", ".agents/**"]
gates: [site]
---
# Move the locked packages from the Dependabot alerts to fixed versions

## Done when
- `package.json` is unchanged; only `package-lock.json` changes.
- `package-lock.json` is the lockfile `npm audit fix` writes from the current
  one (no `--force`), and `npm ci` works from it.
- The lockfile has these packages at or above these versions, everywhere they
  appear:
  - `undici` 6.29.1 on the 6.x line (through cheerio) and 7.30.1 on the 7.x
    line (through jsdom)
  - `markdown-it` 14.3.3, `brace-expansion` 1.1.21 (both through Eleventy)
  - `source-map-js` 1.2.2 (through jsdom)
  - `axios` 1.22.0, `follow-redirects` 1.16.2, `ip-address` 10.7.1,
    `adm-zip` 0.6.1 (all through chromedriver, from `@axe-core/cli`)
  - `domutils` 4.1.0 where Eleventy pulls it in (posthtml); Eleventy itself
    may move within `^3.1.6`, for example to 3.2.0
- No package moves to a new major version as a direct dependency.
- `npm audit` lists nothing that doesn't come through `pa11y-ci` or
  `@axe-core/cli`.
- `npm test` passes (build, site integrity, accessibility and contrast audit).

## How
Run this at the repo root:

    PUPPETEER_SKIP_DOWNLOAD=1 CHROMEDRIVER_SKIP_DOWNLOAD=true npm audit fix --no-fund

Don't pass `--force`: it would drop `pa11y-ci` back to 3.x, which is a breaking
change. If npm can't reach the registry, change nothing and end the run saying
so.

## Context
On Dec 23 the repo had 41 open Dependabot alerts, all in development packages
pulled in indirectly (nothing here reaches the built site, which is only
`_site/`). On Dec 24 the command above, with npm 10 on Node 22, cleared 33 of
them, left `package.json` alone, and `npm test` passed afterwards.

The 8 it can't clear all come through `pa11y-ci` and `@axe-core/cli`:
`extract-zip` (2 alerts, no fixed version exists), `adm-zip`'s symlink advisory
(no fixed version exists), `basic-ftp` 5.x and `css-what` 6.x and `domutils`
3.x pinned by puppeteer's proxy agent and cheerio 1.0. The goal
`drop-unused-a11y-clis` handles those.

## Out of scope
- `package.json`, and adding `overrides` to it.
- Any source, script, workflow or docs change.
- The advisories that come through `pa11y-ci` or `@axe-core/cli`.
