# Contributing to Geotia

Use [AGENTS.md](AGENTS.md) for the shared rules and [README.md](README.md)
for the game, local storage and SlowGeo candidate pool.

## First setup

```bash
git clone https://github.com/alfdalsbo/Geotia.git
cd Geotia
npm ci
```

Use Node.js 24 as in CI. If you need private values, copy `.env.example`
to `.env.local` before starting the app with `npm run dev`.

## Daily workflow

```bash
git status --short --branch
git fetch origin
git switch main
git pull --ff-only
git switch -c human/short-description
```

Preserve any local changes before switching branches. Keep each branch focused.
Use `codex/`, `claude/` or `human/` as appropriate. The old `geo-design-v2`
branch is preserved for comparison only.

## Local files and the archive

`_lokalt/` is a **tracked archive**. Files committed there are visible on
GitHub. Use the ignored `.tmp/` directory for scratch files and `.env.local`
for local secrets. Never commit private data, dependencies, build output,
test results, editor settings or application state from `.data/`.

Share the GitHub repository instead of copying a local workspace. Leave source
documents and media outside the repository untouched unless a change is requested.

## Verification and sharing

Run `npm run verify` for code changes. For visible changes also run
`npm run verify:e2e` or a focused browser check on desktop and mobile.
Push the branch to GitHub for review. Include changed files, checks, remaining
risks and any deployments in the handoff.

Only `main` can deploy automatically. A missing Preview is expected. Request
a separate Preview only when a finished change needs a browser or runtime
check that cannot be performed locally. For non-product changes, verify the
GitHub commit without waiting for deployment. See the
[build rules](AGENTS.md#geotia-vercel-transport).
