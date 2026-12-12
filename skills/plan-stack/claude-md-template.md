# <Project name>

<One or two sentences: what the project does and who uses it.> Stack, decisions and setup checklist: `docs/stack.md`.

## Commands

- `<dev command>`: local dev server
- `<check command>`: type check (plus lint and tests, if the project has them)
- `<build command>`: production build; the host runs this on every deploy, and it fails on type errors

## Before every commit

Run `<check command>` and fix every failure before committing. Don't commit with failing checks, and don't weaken a check to make it pass (loosen `tsconfig`, add `@ts-ignore`, disable a lint rule, skip a test, or turn off type checking in the build) without asking first.

## Git

<Pick one and delete the other:>
- Commit and push straight to `main`; the host deploys every push.
- `main` is protected. Work on a branch, push it and open a pull request; merging needs green CI.

## Conventions

- <Project-specific rules, added as they come up. Delete this section if there are none yet.>
