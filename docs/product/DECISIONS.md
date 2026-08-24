# Perfex Onboarding — Architectural Decision Log

This file records settled decisions so future implementation sessions do not reopen them without a newer explicit decision.

## D-001 — Greenfield module
**Decision:** repository is empty/unused; no legacy migration or backward-compatibility layer is required.

**Rejected:** inventing compatibility for nonexistent versions.

**Consequence:** design the correct schema/API now; future published versions must preserve normal upgrade paths.

## D-002 — Generic journey engine
**Decision:** Onboarding is a generic orchestration engine, not a client checklist plugin.

**Subjects:** contact, customer, project initially; staff/property/service/extensible providers later.

## D-003 — Perfex remains source of truth
**Decision:** native Perfex portal and business records remain authoritative.

**Rejected:** separate replacement client frontend or duplicate customer/project records.

## D-004 — Account onboarding belongs to contact
**Decision:** first-login/account onboarding is contact-level because contacts authenticate. Company onboarding is customer-level; project onboarding is project-level; service/property journeys attach to their authoritative records.

**Rejected:** tying all onboarding to `client_id`.

## D-005 — Server-side onboarding gate
**Decision:** blocking/partial/non-blocking gate is enforced on protected client requests.

**Rejected:** post-login redirect-only gating because direct URLs would bypass it.

## D-006 — Progressive profiling
**Decision:** only missing/invalid required fields are requested. Existing Perfex values satisfy requirements.

**Rejected:** static forms that ask for known information again.

## D-007 — Immutable published template versions
**Decision:** publication freezes a version; instances materialize/snapshot it. Migration to a newer version is explicit and audited.

**Rejected:** silently changing active journeys when templates are edited.

## D-008 — Correct system of record
**Decision:** collected data is written to the module that owns it. Onboarding stores orchestration state and safe evidence only.

## D-009 — Forms owns structured collection
**Decision:** use Perfex Forms for sophisticated questionnaires where available; Onboarding does not rebuild a full form builder.

## D-010 — Vault/OpenBao secret boundary
**Decision:** client-facing credentials belong in Perfex Vault; machine/service secrets belong in OpenBao through the shared vault broker.

**Rejected:** password/API-secret fields in Onboarding or secret merge tags.

## D-011 — Chatwoot support boundary
**Decision:** Chatwoot is the source of truth for new support conversations. Onboarding exposes context/actions; it does not build a competing support engine.

## D-012 — Shared AI/MCP boundary
**Decision:** Ara/MCP calls permission-aware Onboarding services/tools. No module-specific AI bypass or direct AI DB writes.

## D-013 — API-first architecture
**Decision:** public API and internal service contracts are designed with the domain, not bolted on later. Include scopes, validation, idempotency, pagination/filtering, errors, correlation and audit.

## D-014 — Event/outbox architecture
**Decision:** meaningful state changes emit domain events through an outbox; external delivery uses shared integration runtime when available.

**Rejected:** bespoke fragile webhooks embedded independently throughout controllers.

## D-015 — Optional integration adapters
**Decision:** Forms/Vault/Appointment/Handoff/Property Monitor/etc. integrate through providers/contracts/events and do not create circular hard dependencies.

## D-016 — Failure is explicit
**Decision:** missing/failed required providers block/fail affected steps visibly. They never silently auto-complete.

## D-017 — Purpose-built UX
**Decision:** admin uses dashboards/builders/contextual tabs; clients use guided responsive journeys. Do not expose generic admin tables in the client portal or dump giant forms on one page.

## D-018 — Portal tour is optional and one-time
**Decision:** after required account onboarding, show an optional welcome/tour once; allow re-opening from Help.

## D-019 — Hardened updater
**Decision:** follow the Magic Login updater direction: semantic versions, release ZIP + SHA-256, source/checksum/archive/version/migration validation, backups, update history and careful migration failure boundary.

**Rejected:** download-and-overwrite live module behavior and rewriting published tags/releases.

## D-020 — Audit privileged actions
**Decision:** skip, override, publish, template migration, gate changes and integration/API mutations are auditable with actor, resource, safe state and correlation metadata.

## D-021 — Durable identity mappings
**Decision:** integrations must not rely on email-only identity matching when canonical mappings exist.

## D-022 — Handoff is downstream, not duplicated
**Decision:** Onboarding may orchestrate readiness/transition into Handoff; it does not recreate Handoff's delivery artefact responsibilities.
