# Perfex Onboarding — Integrations

## Integration principles

1. Onboarding orchestrates; the authoritative module owns its data.
2. Prefer service contracts/events over direct table reads/writes.
3. Optional modules do not become hard install dependencies unless explicitly approved.
4. All external events are authenticated, idempotent and auditable.
5. Secret values never pass through Onboarding payloads.

## Dependency matrix

| System/module | Ownership | Onboarding consumes/provides | Sync/async | MVP dependency |
|---|---|---|---|---|
| Perfex Core | CRM/business objects, auth, portal, notifications | fields, subjects, lifecycle checks, contextual UI | sync + hooks | **Required** |
| Perfex Forms | form definitions/submissions | form step action + completion reference | sync launch, async/event completion | Optional |
| Perfex Vault | client credentials/access | request/access-pack action + opaque status | sync request, async completion | Optional |
| OpenBao | machine/service secrets | no direct secrets; provider credentials through shared broker | internal service | Shared platform only |
| Perfex Appointment | appointments | booking action + completion | sync launch, async event | Optional |
| Perfex Handoff | handoff workflows | start/observe handoff transition | event/API | Optional |
| Domain & Hosting Manager | domain/hosting records | subject context, renewal/service requirements | service/event | Optional |
| Property Monitor | property state/monitoring | property checks and deep links | service/event | Optional |
| Chatwoot | new support conversations | read onboarding context, send permitted reminder/handoff actions | API/event | Optional |
| Perfex MCP / Ara | AI/tool orchestration | status, blockers, next actions, safe commands | internal API/tools | Optional |
| Documenso/contracts | signature state | signature action/check | API/event | Optional |
| Notifications Inbox | notification presentation | consume onboarding notification events | event | Optional |
| Approval Workflow | approval policy | approval action/check | service/event | Optional |
| Organisation Self-Service | customer self-service | deep links, subject facts | service/event | Optional |
| Verified Receipts / Bachs | payment evidence | payment completion signals | event/API | Optional |
| OJS / WordPress / WooCommerce | external service accounts/business facts | service-specific provider actions/checks | API/event | Optional |

## Detailed contracts

### Perfex Core
**Owner:** customers, contacts, projects, tasks, contracts, proposals, estimates, invoices, payments, subscriptions, staff, custom fields, email templates and permissions.

**Onboarding consumes:** canonical subject records, configured safe fields, lifecycle hooks/events, payment/signature state and client/staff identity.

**Onboarding provides:** progress/status widgets, contextual deep links, actions and events.

**Failure:** authoritative record missing => instance becomes orphaned/blocked according to policy; never silently remap by email.

**Audit:** all field writes and state-changing checks record actor + original/resulting safe state.

### Forms
**Owner:** form schema and form submission.

**Contract:** Onboarding stores `form_id`, expected submission ownership and resulting `submission_id`/safe completion metadata. Forms emits a submission event or Onboarding queries the Forms service contract. Mapping rules may write approved answers into Perfex-owned fields.

**Failure:** missing/disabled form/provider => required step blocked with staff-visible remediation.

**Permissions:** caller must have access to the journey and form; client contact ownership enforced.

**UI:** step opens embedded/deep-linked form experience inside the onboarding journey.

### Vault
**Owner:** Access Templates, Requirements, Entries, Requests, Access Packs and secret audit.

**Contract:** Onboarding requests an access workflow using Vault's published service, storing only opaque request/entry references and safe status. Completion is driven by Vault event/check.

**Failure:** Vault unavailable => credential step blocked; never fall back to plaintext ordinary form fields.

**Permissions:** Onboarding cannot reveal secrets unless a separate Vault-authorized action is explicitly invoked outside ordinary onboarding rendering.

**Audit:** both modules retain correlated safe audit IDs; secret values absent from Onboarding.

### Appointment
**Owner:** appointment availability, booking and calendar state.

**Contract:** step creates/deep-links a booking request and stores appointment reference. `appointment.booked` or equivalent completion event satisfies step after identity/subject verification.

### Handoff
**Owner:** delivery/handoff artefacts and lifecycle.

**Contract:** Onboarding can emit `onboarding.instance.completed` or an explicit ready-for-handoff action. Handoff may expose a completion check/action for transition journeys. No file-handoff duplication.

### Domain & Hosting / Property Monitor
**Owner:** property/domain/hosting records and monitoring state.

**Contract:** providers expose safe property facts and checks such as linked property, verified DNS/monitoring state or renewal eligibility. Credentials remain in Vault.

### Chatwoot
**Owner:** new support communications/conversation history.

**Contract:** Chatwoot integration can read a compact onboarding context (`template`, `progress`, `current_stage`, `next_action`, owner, safe due state) and invoke scoped actions such as send onboarding link/reminder where permitted.

**Failure:** Chatwoot outage never changes journey completion state; communication attempt is retriable/visible.

**Human handoff:** AI experiences route human handoff to Chatwoot rather than a new Onboarding support engine.

### AI/MCP / Ara
**Owner:** shared AI/tool runtime and permission mediation.

**Onboarding tools/resources planned:**
- `onboarding.get_status`
- `onboarding.list_blockers`
- `onboarding.list_missing_requirements`
- `onboarding.get_next_actions`
- `onboarding.start_instance`
- `onboarding.send_reminder`
- `onboarding.complete_system_step` when provider policy allows

All tools call application services/API and produce normal authorization/audit events. AI never writes onboarding tables directly.

## Events consumed

Initial meaningful inputs, subject to exact Perfex hook names verified in implementation:
- contact/customer/project created;
- authenticated client first-login evaluation;
- proposal accepted;
- contract signed;
- invoice/payment completed;
- form submitted;
- Vault request completed;
- appointment booked;
- property/service status changed.

## Events emitted

See `API.md`; events include template publication, instance lifecycle, stage/step lifecycle, gate release/block, requirement satisfaction and overdue/blocker events.

## Cross-module failure policy

- Required provider missing: block affected step and notify staff.
- Optional non-required provider missing: hide/skip only when template explicitly marks that behavior.
- Remote timeout: preserve current step state, record retriable integration error.
- Duplicate callback: deduplicate by provider + external event ID/idempotency key.
- Invalid signature/identity mismatch: reject, audit, no state change.
- Permanent provider failure: move step to `blocked` or `failed` according to contract, surface remediation.
