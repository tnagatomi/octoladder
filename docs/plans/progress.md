# Octoladder — Progress & Remaining Work

Snapshot of where the project stands, so a fresh session (or a fresh
contributor) can pick up without re-reading the full git log.

`initial-plan.md` (Rails app) and `github-actions-plan.md` (Ruby toolchain
run inside the operator's repo) are kept for history. Both describe
architectures that have since been replaced; the product goals and
acceptance criteria in them still apply.

## Current architecture

- **Distribution:** a JavaScript GitHub Action (`action.yml`,
  `runs.using: node20`, `main: dist/index.js`). Operators reference it with
  `uses: tnagatomi/octoladder@<tag>` from a workflow in their own
  repository; see `README.md` for the operator workflow.
- **Language / toolchain:** TypeScript, bundled with `@vercel/ncc` into
  `dist/index.js`, which is committed. `npm run build:dist` rebuilds it from
  the locked dependency tree (see `CLAUDE.md` / `AGENTS.md`).
- **State:** `data/state.json` in the operator's repository, committed back
  by the operator's workflow after each run.
- **Output:** a static site in `site/`, which the operator's workflow
  publishes to GitHub Pages. Private (access-controlled) Pages need GitHub
  Enterprise Cloud; on other plans the site, including the tracked member
  list, is public.

## Source layout

```
src/
├── index.ts          # action entry point: reads inputs, runs sync + build
├── config.ts         # config/octoladder.yml (time_zone, min_stars)
├── teams-config.ts   # config/teams.yml
├── github-client.ts  # Octokit wrapper: team members, merged-PR search,
│                     # stargazer lookups, rate-limit handling
├── sync.ts           # membership reconcile + incremental PR fetch
├── state.ts          # load/save data/state.json (schema_version 1)
├── period.ts         # weekly / monthly / yearly periods in the config TZ
├── ranking.ts        # per-period ranking
├── ranking-delta.ts  # rank movement vs. the previous period
├── site.ts           # renders site/ (period pages + per-contributor pages)
├── site-style.ts     # embedded CSS
└── util.ts
test/                 # vitest suites, one per module, plus smoke.test.ts
```

## Behavior notes

- **PR search:** `is:pr is:merged is:public archived:false author:<login>
  merged:<from>..<to>` against `GET /search/issues`.
- **Star floor:** issue search has no `stars:` qualifier, so `min_stars` is
  applied after search via cached `GET /repos/{owner}/{repo}` lookups.
  `min_stars: 0` skips the lookups.
- **Fetch window:** one day before each user's latest recorded `merged_at`;
  first sync backfills to Jan 1 of the previous calendar year in the
  configured TZ (not configurable, to stay under search limits).
- **Per-user skips:** a user whose window has more than 1000 results
  (`ResultsTruncated`) or whom the search index doesn't recognize
  (`UserNotSearchable`) is skipped with a warning; the sync continues.
- **Departed members:** marked inactive; their PRs stay in past rankings.

## CI

- `.github/workflows/test.yml` — vitest + type check on PR and push to main.
- `.github/workflows/check-dist.yml` — rebuilds `dist/` and fails if it
  differs from what was committed.
- `.github/dependabot.yml` — dependency update PRs.
- `.github/workflows/release.yml` — on a `vX.Y.Z` tag push, creates the
  GitHub Release and moves the major tag (`v1`).

## Known gaps / ideas

- Action runtime is `node20`.
- Users with more than 1000 merged PRs in the fetch window are skipped
  instead of the window being split.
- PRs are keyed to users by `author_login`, so a GitHub rename splits a
  user's history.
- The state-commit step lives in the operator's workflow and assumes the
  default branch is `main`.
