# Perfex Onboarding — Build Phases

## Phase 0 — Foundation and compatibility spike

**Objective:** establish module skeleton and technical boundaries before domain code.

Features/work:
- Pin supported Perfex/PHP/database versions.
- Create module bootstrap, install/uninstall policy and semantic version constants.
- Confirm client-area hooks suitable for server-side gate enforcement without core hacks.
- Define service container/registry pattern used for subject, action and completion providers.
- Create migration convention and release/update manifest.
- Add lint/test workflow and release packaging checks.

Database: updater history only if needed in Phase 0; domain tables begin Phase 1.

Exit criteria: module installs/uninstalls cleanly in test Perfex; gate hook approach proven; release workflow can package a dummy validated ZIP.

## Phase 1 — Core journey domain

**Objective:** build stable domain and persistence.

Features:
- templates and immutable versions;
- stages/steps;
- subject-provider registry;
- instances/materialized stages/materialized steps;
- requirement evaluator;
- dependencies/visibility;
- progress/status engine;
- activity/audit service;
- domain event outbox;
- idempotency service.

Database: all core template, instance, requirement, binding, outbox and audit tables.

API: internal service contracts only initially; public controller stubs may be added but not exposed until Phase 4.

Tests: unit tests for state transitions, version immutability, progress, conditions, idempotency and subject boundaries.

Exit criteria: core journey lifecycle works without UI and supports contact/customer/project subjects.

## Phase 2 — Native Perfex admin integration

**Objective:** make the domain operable by staff.

Features:
- dashboard and operational queues;
- instance list/detail/timeline;
- customer/contact/project contextual surfaces;
- template builder, validation, preview and publish/version flow;
- trigger/binding management;
- native permissions and audit views;
- email template registration.

UI: responsive admin pages with progressive disclosure; no giant all-fields form.

Tests: controller authorization, filters, builder validation, publish/version flow and contextual access.

Exit criteria: staff can configure and run journeys without database/API access.

## Phase 3 — Client portal and first-login gating

**Objective:** deliver the defining client experience.

Features:
- account onboarding assignment;
- first-login detection/evaluation;
- blocking/partial/non-blocking server-side gate;
- progressive profile completion;
- polished client journey page;
- dashboard onboarding card;
- portal welcome/tour;
- client notifications and secure signed deep links where appropriate.

Database: gate policy/config tables and safe public-token metadata.

Tests: route bypass attempts, cross-customer isolation, expired/replayed token behavior, mobile/responsive flows and accessibility checks.

Exit criteria: a new contact can complete gated onboarding and enter the normal portal safely.

## Phase 4 — Public API, events and ecosystem adapters

**Objective:** make onboarding a platform capability.

Features:
- versioned REST API;
- scopes, rate-limit hooks, filtering/pagination and error envelopes;
- idempotent mutations;
- webhook/event delivery via shared integration runtime;
- adapters for Forms, Vault, Appointment and native contract/invoice/payment completion;
- provider health/failure visibility.

Tests: API contract, webhook signatures/replay, adapter presence/absence, retry/DLQ behavior and audit correlation.

Exit criteria: external consumers can safely observe/start/advance journeys and optional modules integrate without direct table coupling.

## Phase 5 — Automation and AI/MCP ecosystem

**Objective:** make the engine actively orchestrate work.

Features:
- richer event bindings and conditions;
- reminder/escalation scheduler;
- assignment actions;
- Property Monitor / Domain & Hosting / Handoff adapters;
- Chatwoot context and handoff actions through shared support integration;
- permission-aware MCP resources/tools such as status, blockers, next actions and reminder actions.

AI must call stable services; it must not bypass permissions or write tables directly.

Exit criteria: automations are resumable/idempotent and AI/tool calls produce the same audit trail as human/API actions.

## Phase 6 — Advanced journeys

**Objective:** expand product breadth without changing the core model.

Features:
- richer conditional branching;
- bulk operations;
- template import/export;
- dedicated template packs for hosting, OJS, ecommerce, staff, vendors, renewals and offboarding;
- explicit template-version migration tooling;
- advanced analytics/SLA forecasting;
- localisation improvements.

Exit criteria: advanced features reuse existing contracts and require no fundamental subject/step schema rewrite.

## Phase 7 — Hardening and production release

**Objective:** production readiness.

Features/work:
- performance profiling and indexes;
- penetration/security review;
- migration upgrade/downgrade recovery testing;
- updater failure-phase tests;
- browser/mobile regression;
- docs and runbooks;
- release candidate packaging and checksum verification;
- backup/restore rehearsal;
- supportability/observability review.

Exit criteria: release checklist passes, version/tag/manifest/migration target match, artifacts are reproducible and no known launch blocker remains.
