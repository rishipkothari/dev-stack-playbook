# Project baseline

What every project gets, whatever stack it picks. Component files are choices; this file isn't. These pieces are cheap, catch whole classes of mistakes, and matter most when Claude Code writes most of the code, because they let it catch its own errors before you ever open the browser.

The baseline has three parts:

1. **Check scripts**: one command that runs every static check and test.
2. **A `CLAUDE.md`**: tells Claude Code how the project works and to run the checks before every commit.
3. **CI**: GitHub Actions runs the same checks on every push, where they can't be skipped.

`plan-stack` includes all three in every project's setup checklist, and `setup-component` sets them up when you reach that item ("set up the baseline").

## Check scripts

Define the checks once, as named scripts. Defining a script costs nothing; it only runs when something calls it. Claude Code, CI and you all call the same scripts, so there's one definition of "passing."

**TypeScript projects** (`package.json`):

```json
"scripts": {
  "dev": "…",
  "build": "…",
  "typecheck": "tsc --noEmit",
  "lint": "eslint .",
  "test": "vitest run",
  "test:watch": "vitest",
  "check": "npm run typecheck && npm run lint && npm test"
}
```

- `test` runs once and exits, so it works unattended (Claude Code, CI). `test:watch` is for you at a terminal.
- No tests yet? Leave `test` out of `check` until the first one exists, then add it back.
- `tsconfig.json` has `"strict": true`.

**Python projects** (via `uv`): the checks are `uv run ruff check .` (lint), `uv run ruff format --check .` (formatting) and `uv run pytest`. There's no `package.json`, so `CLAUDE.md` and the CI workflow list the three commands directly. Add `pyright` or `mypy` if the project uses type hints heavily.

## Where the checks run

The same checks run in several places. Each catches mistakes at a different time; earlier is cheaper.

| Where | When | On failure | Part of baseline? |
| :- | :- | :- | :- |
| Editor (VS Code with the TypeScript and ESLint extensions) | As you type | Squiggles | Automatic |
| Claude Code | Before each commit, told by `CLAUDE.md` | Claude fixes it before committing | Yes |
| GitHub Actions | Every push and PR | Red X; blocks merging if the branch rule is on | Yes |
| Host build (Vercel, Netlify, Cloudflare) | Every deploy | Deploy fails, previous version stays live | Already there |
| Pre-commit hook | Every commit | Commit refused | No |

Two deliberate choices:

- **Don't add lint to the `build` script.** The host only runs `build`, so a style nitpick would fail a deploy and slow every preview. Type checking in `build` is fine (Next.js and the Vite template already do it).
- **Skip the pre-commit hook.** It's the only check that blocks you while you wait, and with `CLAUDE.md` checking before commits and CI checking after, it adds nothing. Add one only if you commit a lot by hand outside Claude Code (see [ci-cd](components/ci-cd.md)).

## CLAUDE.md

Claude Code reads `CLAUDE.md` at the start of every session. It's the project's standing instructions: what the project is, the commands, the rules. Without it, every session starts cold and the "run the checks" rule lives only in your head.

Start from [`skills/plan-stack/claude-md-template.md`](skills/plan-stack/claude-md-template.md). Keep it short (well under a page): it's loaded into every session, so every line costs context. Put details in `docs/stack.md` and link to it. Add a rule when Claude repeats a mistake; delete rules that no longer apply.

If the project already has a `CLAUDE.md`, add the missing sections rather than replacing it.

## CI

`.github/workflows/ci.yml` runs the checks on GitHub's machines on every push and pull request. It's the one place the checks always run, whoever or whatever wrote the code.

**TypeScript:**

```yaml
name: CI
on:
  push:
  pull_request:
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version: 24
          cache: npm
      - run: npm ci
      - run: npm run check
      - run: npm run build
```

**Python:**

```yaml
name: CI
on:
  push:
  pull_request:
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: astral-sh/setup-uv@v10
      - run: uv sync
      - run: uv run ruff check .
      - run: uv run ruff format --check .
      - run: uv run pytest
```

Action versions move; when setting up, check each action's README for its current major version and update this file if it changed. If the build reads env vars at import time, give the workflow dummy values (see [ci-cd](components/ci-cd.md)).

### Branch rule (once a project goes live)

Without a branch rule, CI only reports: a red X appears, but the code is already on `main` and the host is already deploying it. With one, `main` only accepts changes through a pull request whose checks have passed, so production only ever gets checked code.

The cost is giving up pushing straight to `main`. Claude Code works on a branch and opens a PR; the host builds a preview for it; you merge when it's green. For a quick experiment that's friction, so the baseline turns the rule on when a project's status becomes **live** (in `docs/stack.md` and `projects.md`), not on day one. Setup is in [ci-cd → Branch protection](components/ci-cd.md#branch-protection--required-checks). Update the Git section of `CLAUDE.md` when you turn it on.

## Setup checklist

- [ ] Check scripts: `typecheck`, `lint`, `test`, `check` in `package.json` (or the Python equivalents); `"strict": true` in `tsconfig.json`.
- [ ] Linter installed and configured (framework-specific steps in [framework](components/framework.md); Python: `uv add --dev ruff pytest`).
- [ ] `CLAUDE.md` from the template, with the project's real commands.
- [ ] `.github/workflows/ci.yml`.
- [ ] When the project goes live: the branch rule, and the Git section of `CLAUDE.md` updated to match.

## Verify

- [ ] `npm run check` passes on a clean checkout.
- [ ] A deliberate type error makes `npm run check` fail; so does an unused variable (lint).
- [ ] Pushing shows the CI check on the commit in GitHub, and it's green.
- [ ] In a fresh Claude Code session, Claude runs `npm run check` before committing without being asked.

## Gotchas

- **Next.js 16 removed `next lint`.** ESLint isn't wired up unless the project installs it: `create-next-app` sets it up when you say yes; for an existing app, `npm i -D eslint eslint-config-next` and an `eslint.config.mjs` (steps in [framework](components/framework.md)).
- **TypeScript 7 and ESLint.** `typescript-eslint` still needs the TypeScript 6 compiler API. Installing TypeScript 7 directly as `typescript` makes ESLint's config fail to load; the Next.js ESLint docs give the `package.json` aliases that run both side by side.
- **Type check command varies by framework.** `tsc --noEmit` is right for Next.js. The Vite template splits its config into project references, so use `tsc -b` there. SvelteKit uses `svelte-check`, Astro uses `astro check`. Check that a deliberate type error actually fails it.
- **`vitest` without `run`** starts watch mode and never exits at a terminal. Use `vitest run` in any script that Claude Code or CI calls.
- **A green CI run doesn't mean the deploy worked.** The host builds separately with its own env vars; check its deploy status too.
