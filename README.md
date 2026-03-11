# nuxt-upgrade-lockfile-repro

Minimal local repro for `npx nuxt upgrade --dedupe` failing to detect a lockfile when the Nuxt app lives in a nested frontend directory inside a git repo.

## Context

- Issue: [nuxt/cli#951](https://github.com/nuxt/cli/issues/951)
- Fix PR: [nuxt/cli#1230](https://github.com/nuxt/cli/pull/1230)
- Repro command: `cd fe && npx nuxt upgrade --dedupe`

## Layout

```text
.
├── be/
│   └── README.md
└── fe/
    ├── app/
    │   └── app.vue
    ├── nuxt.config.ts
    ├── package.json
    └── package-lock.json
```

Important details:

- The repo root is a git repo.
- There is no root `package.json`.
- There is no JavaScript lockfile at the repo root.
- The Nuxt app and its `package-lock.json` live under `fe/`.

## Runtime

- Node `22.x`
- npm `10.9.4`

## Steps to reproduce

```bash
cd fe
npm install
npx nuxt upgrade --dedupe
```

## Expected

`nuxt upgrade` should detect `fe/package-lock.json` and continue.

## Actual on the released CLI

`nuxt upgrade` resolves the repo root as the workspace directory and reports:

```text
Unable to find any lock files in ...
```

even though `fe/package-lock.json` exists. The command then continues, but the error is still incorrect and misleading.

## Observed locally

Verified locally on March 11, 2026 with:

- `node v22.15.0`
- `npm 10.9.4`
- `nuxt 4.3.1`

Running `cd fe && npx nuxt upgrade --dedupe` prints:

```text
Package manager: npm 10.9.4
Current Nuxt version: 4.3.1
Unable to find any lock files in ...
```

## Why this layout reproduces the bug

`findWorkspaceDir()` resolves the git repo root from `fe/`, but the lockfile exists only in `fe/`. Older `upgrade` logic only checks the resolved workspace directory, not both the workspace root and the app directory.
