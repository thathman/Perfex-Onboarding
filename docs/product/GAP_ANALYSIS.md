# Perfex Onboarding — Codebase Gap Analysis

## Repository inspected

`thathman/Perfex-Onboarding`

At planning start the repository was completely empty: no commits/branches, source, migrations, hooks, controllers, models, views, APIs, permissions, jobs, email templates, client integration, updater, README, issues or releases.

A minimal README seed commit was necessary only to initialize Git history before creating the planning branch.

## Classification

| Area | Current | Target | Classification | Reason |
|---|---|---|---|---|
| Repository identity/name | Exists | Retain | KEEP | Correct project boundary |
| Legacy production code | None | New implementation | NEW | Greenfield |
| Database schema/migrations | None | Full journey schema | NEW | No legacy to preserve |
| Hooks/bootstrap | None | Native Perfex registration/gate hooks | NEW | Required |
| Admin controllers/views | None | Dashboard, templates, instances, settings | NEW | Required |
| Client portal | None | Guided journey + server-side gate | NEW | Required |
| Services/domain layer | None | Journey/state/requirements/providers | NEW | Required |
| APIs | None | Versioned REST API | NEW | Required |
| Events/webhooks | None | Outbox + shared runtime | NEW | Required |
| Permissions | None | Staff/client matrices | NEW | Required |
| Cron/jobs | None | deadlines/reminders/outbox/update checks | NEW | Required |
| Email templates | None | Native Perfex templates/merge fields | NEW | Required |
| Integrations | None | provider registry/adapters | NEW | Required |
| Audit | None | onboarding audit/correlation | NEW | Required |
| Updater/releases | None | hardened Magic Login pattern | NEW | Required |
| README/docs | Minimal seed only | Full spec kit | REPLACE | Seed exists solely to initialize repo |
| Tests/CI | None | unit/integration/E2E/release checks | NEW | Required |

## Reuse/refactor/remove conclusions

There is no module code to reuse, refactor or remove. Therefore there are no legitimate legacy constraints to preserve. The correct action is to implement the target architecture directly.

## Main risks created by greenfield status

- Perfex hook/route compatibility must be proven early rather than assumed.
- Provider interfaces must be stable before optional integrations are implemented.
- Migration/release discipline must exist before first public version to avoid future upgrade debt.
- First-login gating must be tested against every relevant client route because there is no prior implementation to inherit.

## Recommendation

Begin with Phase 0 compatibility/release scaffold and Phase 1 core domain. Do not start by building a visual template screen before the state machine, versioning, subject-provider and gate contracts are established.
