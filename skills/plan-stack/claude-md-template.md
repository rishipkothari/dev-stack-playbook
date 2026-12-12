# <Project name>

<One or two sentences: what the project does and who uses it.> Stack, decisions and setup checklist: `docs/stack.md`.

## Commands

- `<dev command>`: local dev server
- `<check command>`: type check, lint and tests
- `<build command>`: production build (what the host runs)

## Before every commit

Run `<check command>` and fix every failure before committing. Don't commit with failing checks, and don't weaken a check (disable a lint rule, loosen `tsconfig`, skip a test) to make it pass without asking first. CI runs the same checks on every push, so a red CI run means something was skipped here.

## Git

<Pick one and delete the other:>
- Commit and push straight to `main`; the host deploys every push.
- `main` is protected. Work on a branch, push it and open a pull request; merging needs green CI.

## Conventions

- <Project-specific rules, added as they come up. Delete this section if there are none yet.>
