# Perfex Onboarding — Implementation Tasks

Tasks are dependency ordered. Each task must include tests before it is considered complete.

## Phase 0

### P0-01 — Create Perfex module skeleton
**Depends on:** none.

Create module bootstrap, metadata/version constant, install/uninstall entry points, language location and empty controller/service/test structure.

**Complete when:** module appears in Perfex Modules, installs/activates/deactivates in test environment, no core Perfex files modified.

### P0-02 — Pin compatibility matrix
**Depends on:** P0-01.

Test supported Perfex/PHP/MySQL/MariaDB versions and document exact minimum/maximum supported range.

**Complete when:** compatibility fixtures documented and CI/runtime guard fails clearly on unsupported versions.

### P0-03 — Prove client gate hook strategy
**Depends on:** P0-01.

Implement a non-production spike that intercepts authenticated client requests without editing Perfex core.

**Complete when:** direct navigation to protected client routes can be blocked while logout/onboarding/auth routes remain accessible; approach documented.

### P0-04 — Establish migration convention
**Depends on:** P0-01.

Create migration loader/convention and first schema target. Document contiguous numbering/no-op policy.

**Complete when:** fresh install and migration discovery tests pass.

### P0-05 — Establish provider interfaces/registry
**Depends on:** P0-01.

Define subject, field, action and completion provider interfaces plus registry and capability validation.

**Complete when:** core dummy providers register and unsupported providers fail with stable error codes.

### P0-06 — Establish release/updater scaffold
**Depends on:** P0-01/P0-04.

Add `update_manifest.json`, release workflow, ZIP+SHA256 packaging checks, archive validation helpers, backup/update history contract and native `release_handler.php` integration as appropriate.

**Complete when:** a test tag/package fixture passes all validation without publishing a production release.

## Phase 1

### P1-01 — Core migrations
**Depends on:** P0-04/P0-05.

Create template/version/stage/step/dependency/instance/instance-stage/instance-step/requirement/idempotency/outbox/audit tables and indexes.

**Complete when:** schema matches `DATA_MODEL.md`; fresh install and sequential migration tests pass.

### P1-02 — Template repository + draft model
**Depends on:** P1-01.

Implement draft CRUD in domain/repository layer only.

**Complete when:** drafts can be created/updated without mutating published rows.

### P1-03 — Template publisher
**Depends on:** P1-02/P0-05.

Validate stable keys, provider capability, conditions, dependency DAG and gate policy; create immutable published version + checksum.

**Complete when:** invalid/cyclic template rejected; published version cannot be edited through service.

### P1-04 — Subject providers: contact/customer/project
**Depends on:** P0-05.

Expose display, authorization boundary, deep link, lifecycle and safe facts using Perfex public models/services.

**Complete when:** subject lookup and cross-customer tests pass.

### P1-05 — Instance materialization
**Depends on:** P1-03/P1-04.

Create instance from selected published version and materialize stage/step snapshots.

**Complete when:** later template draft/version changes do not alter existing instance rows.

### P1-06 — State machine
**Depends on:** P1-05.

Implement valid step/stage/instance transitions, dependencies, blocked state and completion propagation.

**Complete when:** exhaustive transition tests pass and controllers cannot bypass service rules.

### P1-07 — Requirement evaluator + core field provider
**Depends on:** P1-04/P1-06.

Support safe Perfex contact/customer field requirements and validation/write rules.

**Complete when:** pre-existing valid values auto-satisfy; writes update Perfex-owned records; safe hash/snapshot only in Onboarding.

### P1-08 — Progress calculator
**Depends on:** P1-06.

Calculate required-step progress and current stage/next action.

**Complete when:** optional/skipped/blocked cases match documented rules.

### P1-09 — Audit + outbox transaction path
**Depends on:** P1-06.

Every important transition writes safe audit and outbox event with correlation ID.

**Complete when:** transition tests prove state/audit/event consistency and secret-redaction rules.

### P1-10 — Idempotency service
**Depends on:** P1-01.

Persist mutation keys/fingerprints/results.

**Complete when:** identical retry returns stable result and mismatched fingerprint returns conflict.

## Phase 2

### P2-01 — Register staff permissions
**Depends on:** P1 core.

Implement permission list from `PERMISSIONS.md` and helpers.

**Complete when:** authorization matrix tests pass.

### P2-02 — Admin instance list/dashboard
**Depends on:** P1-08/P2-01.

Implement operational queues, filters, search, pagination and empty/error states.

**Complete when:** large fixture remains performant and unauthorized staff cannot see restricted data.

### P2-03 — Instance detail/timeline
**Depends on:** P1-09/P2-01.

Show subject context, progress, current/next actions, assignments, due dates and audit timeline.

**Complete when:** permitted override requires reason and writes audit event.

### P2-04 — Template builder
**Depends on:** P1-03/P2-01.

Build structured stage/step editor with reorder, provider-config forms, validation preview and publish/version flow.

**Complete when:** admin can build a valid first-login template without editing JSON/DB.

### P2-05 — Trigger/binding manager
**Depends on:** P1-05/P2-01.

Configure supported event bindings with deterministic conditions and idempotency scope.

**Complete when:** duplicate source event cannot create duplicate journey.

### P2-06 — Contextual Perfex UI
**Depends on:** P2-02/P1-04.

Add customer/contact/project surfaces through hooks.

**Complete when:** journey status/deep links render without core overrides.

### P2-07 — Native notifications/email templates
**Depends on:** P1-09.

Register templates/merge fields and notification dispatch rules.

**Complete when:** no hard-coded email body remains and deduplication tests pass.

## Phase 3 first tasks

### P3-01 — Gate policy service
Implement blocking/partial/non-blocking policies and route capability resolver.

### P3-02 — Client request guard
Wire gate to the proven Phase 0 hook, with safe-route exemptions and no redirect bypass.

### P3-03 — Progressive profile UI
Render only unsatisfied requirements and write through field providers.

### P3-04 — Client journey page
Build responsive progress/stages/steps/next-action experience.

### P3-05 — Portal release/tour
Release gate immediately after completion and show optional one-time portal tour.

Each P3 task is complete only after cross-customer, direct-route, mobile and security regression tests pass.
