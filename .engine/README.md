# .engine

Settings and goal contracts for the coding harness (Camwyn-Co/coding-harness),
which works this repo unattended and lands approved changes on the
`engine/main` branch on the harness's Mac. Nothing here runs in CI or
production, and the harness never pushes or deploys: a push to `main` that
touches the site deploys camwyn.com over FTP, so merging `engine/main` stays
a person's step.

This folder never reaches the server: Eleventy builds only `src/` into
`_site/`, and the FTP deploy uploads only `_site/`.

- `gates.toml`: the checks every candidate must pass before review, and the
  `smoke` checks run after each landing. The harness reads it from the
  landing branch, never from a candidate.
- `review.toml`: files whose changes always go to a person.
- `goals/*.md`: one contract per piece of work. Upkeep first (tests, small
  fixes, cleanups).

Run notes go to the harness's own vault folder (`Runs/camwyn-and-co/`), since
this repo has no project folder in the vault yet. Add a `notes.toml` with a
`runs = "..."` folder to send them elsewhere.

The harness never lets a run edit this folder.
