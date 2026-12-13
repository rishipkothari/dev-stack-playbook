# Project baseline

What every project gets, whatever stack it picks. Component files are choices; this file isn't. The baseline is deliberately small: two things that cost almost nothing and catch the most mistakes, especially when an AI tool writes most of the code. Everything else in this area is optional and grows with the project.

| Level | What | When |
| :- | :- | :- |
| **Baseline** | Type check in the build, plus a `CLAUDE.md` | Every project, from day one |
| **Optional** | Lint, tests for logic that matters | When the scaffolder sets lint up for free; when there's logic worth testing |
| **Later** | CI (GitHub Actions) and a branch rule on `main` | When a project has tests worth guarding or real users (see [ci-cd](components/ci-cd.md)) |

`plan-stack` puts the baseline in every project's setup checklist, and `setup-component` sets it up when you reach that item ("set up the baseline").

## Type check in the build

Type checking runs `tsc`, TypeScript's checker, over the whole project and fails if the types don't line up. It catches typos, null mistakes and wrong arguments before anyone runs the code.

**Where it belongs: the `build` script.** The host runs `build` on every deploy, whoever or whatever wrote the code: Claude Code, another AI tool, or you by hand. If the types are wrong, the deploy fails and the previous version stays live. That makes the build the one check that can't be skipped, with no extra service to set up. Most frameworks already do it; the baseline is mostly keeping it on.

| Framework | Build that type-checks |
| :- | :- |
| Next.js | `next build` checks types by default. Never set `typescript.ignoreBuildErrors: true` in `next.config`. |
| Vite (React + TS template) | The template's `build` is `tsc -b && vite build`. Keep the `tsc -b &&` part. |
| SvelteKit | `svelte-check && vite build` |
| Astro | `astro check && astro build` |

Also define two quick scripts, so a check doesn't need a full build:

```json
"scripts": {
  "typecheck": "tsc --noEmit",
  "check": "npm run typecheck"
}
```

- Vite: `"typecheck": "tsc -b"` (its root `tsconfig.json` only points to other configs, so `tsc --noEmit` there checks nothing).
- `check` is the "run everything" command. It starts as just the type check; add `&& npm run lint` and `&& npm test` if the project picks up lint or tests.
- `tsconfig.json` has `"strict": true` (the scaffolders set this).

**Python projects** have no build step that checks types, and type hints are optional in Python. The baseline there is just `CLAUDE.md`; add `pyright` for type checking if the project uses type hints heavily, and pytest for logic worth testing.

## CLAUDE.md

Claude Code reads `CLAUDE.md` at the start of every session. It's the project's standing instructions: what the project is, the commands, the rules. Without it, every session starts cold, and "run the checks before committing" lives only in your head. It's also the faster first catch: Claude runs `npm run check` before each commit, so type errors get fixed before they ever reach a build.

Start from [`skills/plan-stack/claude-md-template.md`](skills/plan-stack/claude-md-template.md). Keep it short (well under a page): it's loaded into every session, so every line costs context. Put details in `docs/stack.md` and link to it. Add a rule when Claude repeats a mistake; delete rules that no longer apply.

The template also tells Claude to keep `docs/stack.md` current in the same commit as each change (checklist ticks, stack changes, status, log) and to offer `log-project` when the status or stack changes, so the project's record and the central history don't drift.

If the project already has a `CLAUDE.md`, add the missing sections rather than replacing it.

## Where the checks run

| Where | When | On failure | Level |
| :- | :- | :- | :- |
| Editor (VS Code) | As you type | Squiggles | Automatic |
| Claude Code | Before each commit, told by `CLAUDE.md` | Claude fixes it before committing | Baseline |
| Host build (Vercel, Netlify, Cloudflare) | Every deploy, whoever wrote the code | Deploy fails, previous version stays live | Baseline |
| GitHub Actions | Every push and PR | Red X; blocks merging with a branch rule | Later |

Keep lint out of the `build` script even when a project has lint: the host only runs `build`, so a style nitpick would fail a deploy.

## Optional: lint and tests

- **Lint** catches some real bugs (wrong React hook dependencies, unused code) and a lot of style. Keep it when the scaffolder sets it up (`create-next-app` and `create-vite` both offer ESLint) and add it to `check`. Don't bolt it onto an existing project unless you want it. [Biome](components/testing.md) is the alternative when ESLint is a hassle: one fast tool that lints and formats and doesn't depend on TypeScript's internals.
- **Tests** are worth it for logic that matters (pay calculations, payouts, parsing, date math). Use Vitest (`"test": "vitest run"`) or pytest, and add them to `check`. See [testing](components/testing.md).

## Two rules that prevent most tooling trouble

1. **Let the scaffolder wire it up.** Start projects with `create-next-app`, `create-vite` and the like, with TypeScript on, and keep the tool versions they pick. Hand-assembled configs are where mismatches creep in.
2. **Upgrade major versions deliberately.** Don't let TypeScript, ESLint or the framework jump a major version on their own. Before upgrading one, check that the tools that plug into it support the new version, then run `npm run check` and `npm run build`.

## Setup checklist

- [ ] The build type-checks (table above), and nothing turns that off.
- [ ] `typecheck` and `check` scripts; `"strict": true` in `tsconfig.json`.
- [ ] `CLAUDE.md` from the template, with the project's real commands.

## Verify

- [ ] A deliberate type error makes `npm run check` fail.
- [ ] The same error makes `npm run build` fail (so a deploy would fail too). Undo it.
- [ ] In a fresh Claude Code session, Claude runs `npm run check` before committing without being asked.

## Gotchas

- **Next.js 16 removed `next lint`.** A Next app has lint only if ESLint is installed (`create-next-app` asks). That's fine at the baseline level; it just means "no lint" unless you chose it.
- **TypeScript 7 and ESLint.** TypeScript 7 rewrote the compiler, and ESLint's TypeScript support (`typescript-eslint`) still needs TypeScript 6's internals. `tsc` itself works fine on 7; only ESLint's config fails to load. Either stay on the TypeScript version the scaffolder picked, use the `package.json` aliases from the Next.js ESLint docs, or use Biome.
- **`vitest` without `run`** starts watch mode and never exits at a terminal. Use `vitest run` in any script Claude Code calls.
