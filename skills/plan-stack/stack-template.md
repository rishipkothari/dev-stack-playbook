# <Project name>: stack

<One or two sentences: what the project does and who uses it.>

- **Repo:** <owner/repo>
- **Planned:** <YYYY-MM-DD> · **Last updated:** <YYYY-MM-DD>
- **Status:** planned | in progress | live | archived
- **Budget:** <e.g. $0/month>
- **Learning goals:** <what this project should teach>
- **New for me (★):** <options new in this project>

## Big-picture decisions

Every project also gets the baseline (check scripts, `CLAUDE.md`, CI) from the playbook's `baseline.md`; it isn't a decision, so it isn't listed here unless something is an exception.

| Decision | Choice | Why |
| :- | :- | :- |
| Application shape | | |
| Runtime model | | |
| Language | | |
| All-in-one vs. best-of-breed | | |
| Users and accounts | | |
| Data shape | | |
| Budget, scale, lock-in | | |

## Components

| Component | Choice | New? | Runbook |
| :- | :- | :- | :- |
| Hosting | | | components/hosting.md |
| Frontend framework | | | components/framework.md |
| Backend / API | | | components/backend.md |
| Database | | | components/database.md |
| Schema and migrations | | | components/migrations.md |
| Auth | | | components/auth.md |
| Secrets and env vars | | | components/secrets.md |
| Environments | | | components/environments.md |
| Third-party APIs | | | components/apis.md |
| Payments | | | components/payments.md |
| File storage | | | components/storage.md |
| Email | | | components/email.md |
| Scheduled and background jobs | | | components/jobs.md |
| Testing | | | components/testing.md |
| CI/CD | | | components/ci-cd.md |
| Monitoring and logging | | | components/monitoring.md |
| Domains and DNS | | | components/domains.md |
| Costs | | | components/costs.md |

Use "Not needed (<reason>)" for components that don't apply. Runbook paths are in the `rishipkothari/dev-stack-playbook` repo.

## Decision notes

One short section per component that was actually decided (skip "Not needed" ones).

### <Component>

- **Chose:** <option>
- **Considered:** <main alternative(s)>
- **Why:** <the deciding reasons>
- **Trade-off accepted:** <what we gave up>

## Environment variables

| Name | Purpose | Secret? | Source | Local | Preview | Production |
| :- | :- | :- | :- | :- | :- | :- |
| | | | | | | |

## Setup checklist

Work through these with the `setup-component` skill, in this order. Tick them off as they're done.

- [ ] Frontend framework: <option> (scaffold the project)
- [ ] Baseline: check scripts, `CLAUDE.md`, CI workflow (see `baseline.md` in the playbook)
- [ ] <Component>: <option>
- [ ] …
- [ ] When the project goes live: branch rule on `main`, and the Git section of `CLAUDE.md` updated

## Costs

| Service | Plan | Monthly cost | Limits / alerts | Notes |
| :- | :- | :- | :- | :- |
| | | | | |

## Open questions

- …

## Log

- <YYYY-MM-DD>: Stack planned.
