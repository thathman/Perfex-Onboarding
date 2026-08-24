# Perfex Onboarding — MVP

## MVP intent

The MVP is the smallest production release that proves the correct architecture and is genuinely useful. It is not basic CRUD.

## Included

### Core domain
- Generic `subject_type` / `subject_id` instance model with a subject-provider registry.
- Draft templates, immutable published versions, ordered stages and ordered steps.
- Materialized instance stages/steps so active journeys are stable.
- Required/optional steps, dependencies, visibility conditions and relative due dates.
- Status/progress calculation and explicit blocked state.
- Instance owner and staff/client responsibility.

### First-login account onboarding
- Contact-level account onboarding.
- Server-side gate middleware/hook for protected client routes.
- Gate modes: blocking, partial and non-blocking.
- Route/capability whitelist for partial access.
- Progressive profile requirements backed by Perfex contact/customer fields.
- One-time completion release into normal client portal.
- Optional portal welcome/tour acknowledgement.

### Core step providers
- Native field/profile requirement.
- Acknowledgement/consent.
- Client/staff manual task.
- Native file/document request where safe.
- External/deep-link action.
- System completion check.
- Manual approval.
- Generic registered provider interface for optional modules.

### Admin UX
- Operational dashboard.
- Instance list with filters/search.
- Instance detail with timeline and allowed overrides.
- Template list and structured builder for stages/steps.
- Publish/validate/version flow.
- Trigger/binding settings for first-login, contact-created, customer-created, project-created and manual/API start.

### Client UX
- Purpose-built onboarding page.
- Progress/current stage/next action.
- Responsive step experience.
- Portal dashboard onboarding card for non-blocking/ongoing journeys.

### API/events
- `/api/v1/onboarding` instance/read/action surface.
- Scoped auth and permission checks.
- Pagination/filtering.
- Idempotency on mutation endpoints.
- Standard error/correlation envelope.
- Event outbox and core onboarding events.
- Shared-runtime webhook adapter contract.

### Notifications/audit
- Native Perfex email templates and in-app notifications for start, action required, overdue, blocked and completion.
- Audit log for template publication, instance transitions, step completion/skip/override, gate changes and API/integration mutations.

### Optional MVP adapters
These are integrations when the corresponding module is installed, not hard install dependencies:
- Forms: launch/track form submission step.
- Vault: create/track access request using references only.
- Appointment: booking completion check.
- Perfex contracts/invoices/payments: completion checks for signed/paid state.

If an optional adapter cannot ship safely with the first release, its provider interface and blocked/failure behavior still must exist so it can be added without schema redesign.

### Release foundation
- Semantic version source of truth.
- Contiguous Perfex migrations.
- GitHub Release ZIP + `.sha256` asset contract.
- Archive traversal validation, version matching and migration-target checks.
- Pre-replacement file backup and update history.
- No unsafe automatic rollback after database migration begins.

## Deferred from MVP

- Full visual DAG/flowchart builder.
- Complex nested condition language beyond validated AND/OR groups.
- Bulk instance migration between template versions.
- Advanced SLA forecasting and completion prediction.
- Dedicated onboarding packs for every use case listed in the product spec.
- Full Chatwoot agent actions from within conversations.
- AI-generated templates or autonomous AI completion.
- Marketplace/import/export ecosystem.
- Advanced analytics warehouse/report designer.
- Multi-language template translation UI beyond Perfex locale-compatible strings/content.
- Mobile push notifications.

## MVP dependencies

### Hard
- Compatible Perfex CRM version (exact supported range to be pinned during Phase 0 technical spike).
- MySQL/MariaDB version supported by that Perfex release.
- Perfex authentication, hooks, email templates, notifications and client portal.

### Optional
- Perfex Forms
- Perfex Vault
- Perfex Appointment
- Perfex Handoff
- Perfex Property Monitor
- Chatwoot integration
- Documenso integration
- Perfex MCP / Ara

No optional module may become a circular install dependency.

## MVP launch blockers

- Gate can be bypassed by direct client URL.
- Published templates mutate active instances unexpectedly.
- Cross-customer data leakage.
- Secret values can enter onboarding storage/logs/merge tags.
- Duplicate trigger events create duplicate journeys.
- Missing migration target for published module version.
- Updater accepts unverified/corrupt/path-traversal archives.
- Optional provider failure silently completes a required step.
- Core API mutations lack authorization/idempotency/audit.

## MVP acceptance criteria

1. New contact first-login flow works end-to-end under blocking, partial and non-blocking policies.
2. Progressive profiling only asks for missing fields and writes changes to Perfex-owned records.
3. Admin can build/publish a versioned template and start it manually or by supported trigger.
4. Contact/customer/project instances work through the same engine.
5. Required dependencies and conditions correctly determine available/blocked/completed steps.
6. Client and staff notifications use templates and are deduplicated.
7. API and event tests prove scoped authorization and duplicate-event idempotency.
8. Audit trail reconstructs all critical lifecycle transitions.
9. Updater/release checks pass against a test package.
10. No production credentials/secrets are stored by Onboarding.
