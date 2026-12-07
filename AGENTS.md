# Agent guide

Source for <https://hahn3.com>: a fully static Astro 7 + TypeScript + Tailwind CSS 4 site,
deployed to GitHub Pages by `.github/workflows/deploy.yml`. `README.md` has the full detail;
this file is the short version for coding agents.

## Commands

Node 22 (see `.nvmrc`), npm.

- `npm ci` — install
- `npm run validate` — everything CI runs: Prettier check → `astro check` → build → `verify-dist`
- `npm run format` — fix formatting (CI fails on unformatted files, Markdown included)

Run `npm run validate` before pushing a change that touches the site.

## Content rules

- All copy lives in `src/data/site.ts` and `src/data/content.ts`; components hold no copy
  beyond headings.
- Don't invent facts about the owner. Anything unconfirmed stays out or is marked
  `TODO(owner)` and listed under _Open items_ in `README.md`.
- No placeholder `#` links, third-party requests, trackers or stock imagery.

## Pull requests

- Branch from and target `main`. `.github/CODEOWNERS` requests review from @whahn1983 on every
  PR, Dependabot's included.
- Merging to `main` deploys the live site.
- **Squash-merge on green:** once the _Build and validate_ check passes on the PR's latest
  commit and there is no merge conflict, squash-merge it without waiting for a review. Never
  merge with that check failing, pending or skipped.
