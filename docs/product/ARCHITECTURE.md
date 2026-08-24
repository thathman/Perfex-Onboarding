# Perfex Onboarding — Architecture

## 1. Boundary

Perfex Onboarding owns journey orchestration: templates, versions, stages, steps, requirements, instances, gate policy, progress, bindings, event outbox and onboarding audit. It references authoritative business objects; it does not replace them.

## 2. Component model

### Bootstrap / module registration
Registers Perfex hooks, permissions, menu entries, email templates, cron handlers, routes and provider registries.

### Domain services
- `TemplateService`
- `TemplatePublisher`
- `JourneyService`
- `JourneyStateMachine`
- `RequirementEvaluator`
- `ProgressCalculator`
- `GateService`
- `TriggerService`
- `NotificationService`
- `AuditService`
- `OutboxService`
- `IdempotencyService`

Names are conceptual; implementation may follow Perfex/CodeIgniter conventions while preserving boundaries.

### Provider registries
- `SubjectProviderRegistry`
- `StepActionProviderRegistry`
- `CompletionProviderRegistry`
- `FieldProviderRegistry`
- `IntegrationProviderRegistry`

Providers expose stable interfaces. Optional modules register themselves through hooks/services and are never queried by reaching directly into their private tables.

### Repositories/models
Persistence access is grouped by domain aggregate. Controllers do not contain state-transition SQL.

### Controllers
- Admin controllers: dashboard, templates, instances, bindings/settings.
- Client controllers: journey pages, safe client actions, portal tour.
- API controllers: versioned external contract only.
- Signed-link controller: limited guest actions with strict token scope.

### Jobs/cron
- due/overdue evaluation;
- reminders/escalations;
- outbox publication;
- failed-delivery reconciliation through shared runtime;
- stale/expired link cleanup;
- updater checks according to configured release policy.

All jobs must be idempotent and restart-safe.

## 3. Dependency direction

`controllers/hooks -> application/domain services -> repositories/providers`

Providers may call Perfex public models/services or another module's published service/API. Domain services must not depend on another module's database schema.

External delivery flows through the shared integration runtime where available.

## 4. Subject architecture

An instance stores `subject_type` and `subject_id`. A subject provider supplies:

- canonical display name;
- authorization boundary/customer context;
- deep link;
- safe field facts;
- lifecycle existence/archived state;
- optional parent/customer/project relationships.

Initial providers: `contact`, `customer`, `project`. Later providers: `staff`, `property`, `service` and extension modules.

Account onboarding is contact-owned. Company onboarding is customer-owned. Project onboarding is project-owned. Service/property journeys attach to their authoritative service/property records.

## 5. Template versioning

Logical templates have many immutable published versions. Draft editing never mutates published rows. Publication validates:

- unique stable keys;
- stage/step order;
- provider availability or declared optional dependency;
- dependency graph acyclicity;
- valid conditions;
- gate policy validity;
- safe merge fields;
- required notification templates.

Instance creation snapshots the selected version into materialized instance stages/steps. Explicit migration is a later controlled operation with audit.

## 6. State transitions

Step states: `pending`, `available`, `in_progress`, `waiting`, `blocked`, `completed`, `skipped`, `failed`, `cancelled`.

Only the state machine may perform transitions. It verifies actor, permission, dependencies, completion provider, idempotency key and resulting progress before persisting state + audit + outbox event in one transaction where possible.

## 7. Gate architecture

Gate evaluation runs after authentication and before protected client route execution. It resolves contact, active mandatory account journey(s), policy and route/capability. A redirect-only implementation is forbidden.

Gate modes:
- blocking;
- partial access using explicit allow rules;
- non-blocking.

Always-safe routes include logout, onboarding itself and required authentication/security functions. Additional privacy/safety routes can be explicitly allowlisted.

## 8. Progressive profiling

Field requirements use `provider.field_key`, not arbitrary SQL column names from templates. The field provider handles read, validate, permission check and write to the authoritative record. Onboarding stores requirement status plus a safe snapshot/hash/metadata, not duplicate authoritative values unless explicitly required for historical evidence.

## 9. Integration runtime

Outgoing external webhooks are generated from the outbox. Delivery should use the shared runtime for HMAC signatures, timestamp/replay controls, retries, exponential backoff, DLQ, replay and observability. Incoming external events require durable external event IDs and idempotency.

## 10. Identity

Never match external identities by email alone when durable mappings exist. Integration providers use canonical mapping records maintained by the relevant shared identity/integration layer for Perfex contacts/customers/projects/properties and external accounts.

## 11. Secrets

- Client-facing credentials: Perfex Vault.
- Machine/service/infrastructure secrets: OpenBao through the shared vault broker.
- Onboarding stores opaque references and safe metadata only.
- No secret values in merge tags, audit logs, event payloads or notifications.

## 12. Observability

Each mutation accepts/creates a correlation ID. Logs include journey/step IDs and provider name but exclude secrets/unsafe PII. Admin integration health surfaces blocked provider steps, last error, retry/replay reference and action guidance.

Metrics should cover active journeys, state transition failures, overdue counts, outbox backlog, provider failures and gate denials.

## 13. Update/release architecture

Follow the hardened Magic Login direction:

1. semantic version comparison;
2. GitHub Release module ZIP plus `.sha256`;
3. HTTPS/approved release source validation;
4. checksum verification;
5. ZIP path traversal/null-path protection and top-level module directory validation;
6. module version/tag/manifest match;
7. matching contiguous Perfex migration target, including deliberate no-op migrations for code-only releases;
8. writable target and pre-replacement backup;
9. record update attempt/history;
10. automatic file rollback only before DB migration begins; after migration starts, retain backup and halt for explicit recovery review instead of restoring stale PHP over partially migrated schema.

Published tags/releases are immutable.

## 14. Suggested module structure

```text
onboarding/
  onboarding.php
  install.php
  uninstall.php
  release_handler.php
  update_manifest.json
  config/
  controllers/
    admin/
    clients/
    api/v1/
  models/
  services/
  providers/
  hooks/
  libraries/
  helpers/
  migrations/
  views/
    admin/
    clients/
  language/english/
  assets/
  docs/
```

Exact Perfex conventions take precedence after Phase 0 compatibility spike.
