# Perfex Onboarding — Product Specification

## 1. Product vision

Perfex Onboarding is the orchestration layer between a business event and a subject becoming ready for the next lifecycle stage. It is not a checklist plugin. It is a reusable journey engine that makes onboarding feel like native first-party Perfex functionality across admin and client experiences.

The engine must support account/contact onboarding, customer/company onboarding, lead onboarding, staff onboarding, project onboarding, service onboarding, property onboarding, feature onboarding and future registered subject types without redesigning the core domain.

## 2. Problem statement

Perfex can create contacts, customers, projects, invoices, contracts and tasks, but it does not provide one coherent guided process that answers:

- what must happen next;
- who owns each action;
- what data is missing;
- which Perfex object should receive collected data;
- whether portal access should be restricted until requirements are satisfied;
- what external modules need to do;
- whether the journey is blocked, overdue or complete.

Without an orchestration layer, onboarding becomes duplicated forms, manual reminders, disconnected tasks and weak client experiences.

## 3. Users and personas

- **Client contact** — completes account, project, service or property requirements.
- **Customer administrator** — coordinates organisation-level requirements for their company.
- **Account/project manager** — owns a journey, reviews blockers and escalates missing actions.
- **Operations staff** — completes staff-owned steps and verifies requirements.
- **System administrator** — creates templates, permissions, triggers, API scopes and integration settings.
- **Integration/automation service** — starts journeys, satisfies requirements or consumes events using scoped APIs.
- **AI/MCP layer** — reads and acts on onboarding through permission-aware services.

## 4. Goals

1. Provide a generic, versioned journey engine.
2. Make first-login account onboarding a first-class server-enforced gate.
3. Use progressive profiling so users are only asked for missing information.
4. Map collected information into the correct system of record.
5. Provide polished client and admin UX rather than exposing generic Perfex tables.
6. Be API- and event-capable from the first production version.
7. Allow optional modules to register step types, requirements, completion checks and actions without circular dependencies.
8. Make important activity fully auditable.
9. Preserve a hardened update/release path from the first release.

## 5. Non-goals

- Replacing Perfex as the CRM/business source of truth.
- Replacing the native Perfex client portal.
- Rebuilding Forms, Vault, Appointment, Chatwoot, Documenso or Property Monitor inside this module.
- Storing plaintext credentials or machine secrets.
- Implementing a new support conversation engine.
- Hard-coding AI directly into onboarding controllers.
- Supporting nonexistent legacy Onboarding data or backward compatibility for this greenfield repository.

## 6. Design principles

- **Orchestrate, do not duplicate.** Data belongs to its authoritative module.
- **Subject-agnostic core.** Instances use `subject_type` + `subject_id` and registered subject providers.
- **Published templates are immutable.** Active instances keep the version/snapshot they started with.
- **Server-side gates.** First-login restrictions cannot be bypassed by typing another client URL.
- **Progressive profiling.** Existing valid Perfex data satisfies requirements automatically.
- **Optional integration adapters.** Missing optional modules degrade predictably instead of breaking installation.
- **Events over table coupling.** Cross-module communication uses services/contracts/events.
- **Secrets never leak.** Vault references may be stored; secret values may not.
- **Client experience first.** The user must always understand progress, required action and next step.

## 7. Terminology

- **Template** — logical onboarding definition.
- **Template Version** — immutable published revision.
- **Stage** — ordered group of steps.
- **Step** — user/system action or requirement.
- **Requirement** — condition that can be evaluated as satisfied/unsatisfied.
- **Instance** — one running journey for one subject.
- **Subject** — contact, customer, project, service, property, staff member or registered external entity.
- **Binding** — rule that starts a template from a business/domain event.
- **Gate** — access policy evaluated before protected client routes.
- **Action Provider** — adapter that performs or opens work owned by Perfex/another module.
- **Completion Provider** — adapter that evaluates whether a step is complete.

## 8. Supported onboarding instances / use cases

The generic engine must be capable of modelling the following without separate engines:

- client account onboarding;
- first-login onboarding;
- contact onboarding;
- customer/company onboarding;
- lead onboarding;
- staff/new employee onboarding;
- project onboarding;
- service and product/package onboarding;
- website development, website maintenance and ecommerce onboarding;
- OJS/journal onboarding;
- hosting, domain and SSL onboarding;
- property and Property Monitor onboarding;
- Vault/credential onboarding;
- support and Chatwoot channel onboarding;
- appointment/kickoff onboarding;
- contract onboarding;
- billing/payment onboarding;
- subscription and retainer onboarding;
- vendor/supplier, partner and freelancer/contractor onboarding;
- client portal onboarding and portal feature tour;
- security/2FA onboarding;
- compliance/consent onboarding;
- document collection onboarding;
- profile and company-information completion;
- communication-preference onboarding;
- integration and API/integration-client onboarding;
- migration onboarding;
- renewal, service upgrade and additional-service onboarding;
- re-onboarding after material account changes;
- project-phase onboarding;
- handoff/transition onboarding;
- offboarding, client exit/termination and staff offboarding.

Dedicated templates/UI packs may arrive later; the core domain must support them from v1.

## 9. Core capabilities

### 9.1 Template lifecycle

Admins can create a draft template, define stages/steps, configure requirements, responsibilities, relative deadlines, conditions and gate behavior, preview it, validate it and publish an immutable version. Editing a published template creates a new draft/version. Existing instances never mutate silently.

### 9.2 Journey instances

Instances have owner, subject, template version, status, progress, dates and activity. Stages/steps are materialized from the published version so later template changes cannot corrupt active journeys.

Statuses: `draft`, `pending`, `active`, `blocked`, `completed`, `cancelled`, `archived`.

### 9.3 Step types

Core step contracts must support:

- profile/native-field requirement;
- acknowledgement/consent;
- client task and staff task;
- native file/document request;
- external link/action;
- system/completion check;
- manual approval/rejection;
- knowledge/article acknowledgement;
- project/service/property selection;
- generic integration action.

Optional providers add Forms collection, Vault access request, Appointment booking, Contract/Documenso signature, invoice/payment requirement, Property Monitor checks and other ecosystem actions.

### 9.4 Progressive profiling

A requirement references a registered field provider, e.g. `contact.phonenumber`, `contact.title`, `customer.address`. The engine checks current values before rendering. Valid pre-existing values auto-satisfy requirements. Client edits update the authoritative Perfex record and an immutable audit/submission snapshot stores only safe metadata.

### 9.5 First-login gate

Account onboarding belongs to the contact who logs in. Gate modes:

- **blocking** — protected client routes are unavailable until mandatory requirements are complete;
- **partial** — only configured routes/capabilities remain available;
- **non-blocking** — onboarding is prominent but portal access is allowed.

Gate checks must run server-side on protected client requests, not only after login redirect. Logout, onboarding, necessary authentication/security and configured safety/privacy routes are exempt.

### 9.6 Portal tour

After mandatory account onboarding, an optional one-time portal welcome/tour may explain Projects, Billing, Support, Vault and other installed features. It must not repeatedly interrupt users and may be re-opened from Help.

### 9.7 Conditions and dependencies

Steps can depend on prior steps/requirements and can be conditionally visible. Condition evaluation uses registered, non-secret facts and must be deterministic/auditable. Example: show WooCommerce setup only when the selected service requires ecommerce.

### 9.8 Automation

Bindings can start onboarding on meaningful events such as contact/customer/project creation, first login, proposal acceptance, contract signature, invoice payment or API request. Automations can make steps available, complete system steps, assign staff, schedule reminders, emit events and invoke registered actions.

### 9.9 Notifications

Use native Perfex email templates and notifications. No hard-coded email bodies. Notifications must be deduplicated and logged. Supported audiences include client contacts, assigned staff, account/project owner and integration webhooks.

### 9.10 Reporting and dashboard

Admin dashboard must surface active count, completion rate, waiting-on-client, waiting-on-staff, blocked, overdue, recently completed and template performance. Filters include template, status, subject type, owner, customer, project and due state.

## 10. Admin experience

### Main navigation

- Onboarding Dashboard
- Journeys / Instances
- Templates
- Automation / Bindings
- Integrations
- Settings

### Dashboard

Use cards for operational state, not vanity metrics. Primary queues: waiting on client, waiting on staff, overdue and blocked.

### Instance detail

Show subject context, progress, current stage, next required action, owner, due dates and a chronological audit/activity timeline. Staff can perform permitted overrides with a mandatory reason.

### Contextual Perfex surfaces

- customer tab: company and related contact journeys;
- contact panel: account onboarding state;
- project tab/widget: project readiness and journey progress;
- task/contract/invoice context where a step references those records.

## 11. Client experience

The client journey page is a purpose-built responsive experience. The top area shows journey name, progress, current stage, what is required now and what happens next. Steps open as focused cards/pages and should deep-link to authoritative module experiences when appropriate.

Do not present an admin table in the client portal.

For first login, the contact sees account onboarding before the normal dashboard when blocking policy applies. Existing values are pre-filled/accepted, optional fields remain optional, and completion releases the correct portal permissions immediately.

## 12. Data ownership

- Perfex Core owns customer/contact/project/task/billing/contract/staff values.
- Forms owns form definitions/submissions.
- Vault owns secret/access entries and requests.
- Appointment owns bookings.
- Chatwoot owns new support conversations.
- Property modules own properties and monitoring state.
- Onboarding owns templates, versions, journey state, orchestration metadata, requirement state, safe snapshots, gate policy, events and audit.

## 13. API requirements

Versioned `/api/v1/onboarding` resources must exist from MVP. Separate public API controllers from internal service contracts. Require scoped authentication, authorization, validation, pagination, filtering, idempotency for mutations, stable error envelopes, rate-limit hooks, correlation IDs and audit logs.

Minimum resources: templates, instances, stages, steps, requirements, actions and subject status.

## 14. Events and webhooks

Emit domain events through an outbox so DB state and event publication cannot diverge silently. Important events include:

- `onboarding.template.published`
- `onboarding.instance.created`
- `onboarding.instance.started`
- `onboarding.instance.blocked`
- `onboarding.instance.completed`
- `onboarding.stage.completed`
- `onboarding.step.available`
- `onboarding.step.completed`
- `onboarding.step.failed`
- `onboarding.step.overdue`
- `onboarding.gate.blocked`
- `onboarding.gate.released`
- `onboarding.requirement.satisfied`
- `onboarding.instance.template_migrated`

External delivery should use the shared integration runtime for signature verification, retries, exponential backoff, replay, duplicate detection, DLQ/failure visibility and delivery logs.

## 15. Notifications matrix

| Event | Client | Staff | Email | In-app | Webhook | Chatwoot |
|---|---|---|---|---|---|---|
| Journey started | configurable | owner | yes | yes | yes | optional |
| Client action required | yes | optional | yes | yes | yes | optional |
| Staff action required | no | assignee | configurable | yes | yes | no |
| Step overdue | yes if client-owned | owner/assignee | yes | yes | yes | optional escalation |
| Journey blocked | configurable | owner | yes | yes | yes | optional |
| Journey completed | yes | owner | yes | yes | yes | optional |
| Gate released | yes | optional | configurable | yes | yes | no |

## 16. Security and privacy

- Use Perfex authentication and CSRF controls for browser actions.
- Validate and escape all user-controlled content.
- Use query builder/parameterized SQL.
- Enforce staff and contact authorization server-side.
- Enforce customer/tenant boundaries for client contacts.
- Public onboarding links must be signed, scoped, expiring and replay-aware.
- Never store Vault/OpenBao secret values in Onboarding tables, logs, events or merge tags.
- File steps must use approved file validation/storage paths and permissions.
- Sensitive overrides and permission changes require audit events.
- API responses must minimize PII and never expose fields the caller cannot access.

## 17. Auditability

Audit records capture actor type/id, action, resource type/id, prior/resulting safe state, timestamp, correlation ID, source channel and IP/user-agent where appropriate. Integration activity includes provider, external event ID and delivery correlation. Secret values are excluded.

## 18. Non-functional requirements

- No N+1-heavy dashboard queries; indexed operational filters.
- Gate evaluation must be lightweight and cached only where revocation remains safe.
- Cron processing must be resumable/idempotent.
- Template publication validation must prevent impossible/circular dependencies.
- All date/time handling uses Perfex timezone conventions and normalized database timestamps.
- Accessibility: keyboard-usable builder/forms, semantic labels and visible progress text.
- Mobile client portal must support all mandatory client actions.

## 19. Edge cases

- Optional integration removed while a step is active: step becomes `blocked` with an actionable admin error; never auto-complete.
- Subject deleted/archived: instance is retained for audit and marked orphaned/archived according to policy.
- Contact belongs to customer with completed company onboarding: contact still receives only its own applicable account template.
- Staff pre-populates required client fields before first login: those requirements are already satisfied.
- Published template changes: existing instances remain on their version unless explicitly migrated.
- Duplicate external event: idempotency key prevents duplicate instance/step transition.
- Client loses permission mid-journey: access is re-evaluated immediately.

## 20. Acceptance criteria

The v1 product is acceptable when:

1. A contact can be created, log in for the first time, be server-side gated, complete only missing required profile fields and reach the normal portal.
2. An admin can create, validate, publish and version a reusable template with stages and steps.
3. An instance can attach to at least contact, customer and project subjects using the generic subject contract.
4. Existing Perfex fields can satisfy requirements without duplicate storage.
5. Optional providers can register actions/checks without direct table coupling.
6. Staff can see operational queues, instance progress and audit history.
7. API clients can create/read instances and act on permitted steps with idempotency and scopes.
8. Domain events are persisted to an outbox and can be delivered through the shared integration runtime.
9. Permissions prevent cross-customer access and unauthorized overrides.
10. Release packaging validates version, checksum, archive paths and migration target before install.
