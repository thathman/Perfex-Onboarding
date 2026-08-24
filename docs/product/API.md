# Perfex Onboarding — API Design Contract

## Principles

The public API is versioned and distinct from internal PHP/service contracts. All mutations pass through the same domain services used by admin/client UI.

Base path: `/api/v1/onboarding`

## Authentication and scopes

Use the shared Perfex/API authentication mechanism selected for the wider ecosystem. Planned scopes:

- `onboarding:read`
- `onboarding:write`
- `onboarding:start`
- `onboarding:steps:complete`
- `onboarding:override`
- `onboarding:templates:read`
- `onboarding:templates:manage`
- `onboarding:webhooks:manage`
- `onboarding:self` for contact-scoped client operations where supported.

Scope is necessary but not sufficient: resource/subject authorization still applies.

## Common behavior

- JSON request/response.
- Pagination with `page`/`per_page` or shared cursor convention if platform standard is established before implementation.
- Filtering by status, template, subject type/id, customer/project context, owner and due state.
- `Idempotency-Key` required for create/start/transition operations intended for external retry.
- `X-Correlation-Id` accepted/generated and returned.
- Rate-limit hooks at API gateway/shared layer.
- UTC/ISO-8601 timestamps in API payloads.
- Stable error envelope.

Example error:

```json
{
  "error": {
    "code": "ONBOARDING_STEP_BLOCKED",
    "message": "The step cannot be completed because a dependency is unsatisfied.",
    "details": {"step_key": "kickoff"},
    "correlation_id": "..."
  }
}
```

## Planned endpoints

### Instances

`GET /instances`

`POST /instances`

```json
{
  "template_key": "client-first-login",
  "subject": {"type": "contact", "id": 123},
  "owner_staff_id": 7,
  "start": true,
  "context": {}
}
```

`GET /instances/{id}`

`POST /instances/{id}/start`

`POST /instances/{id}/cancel`

`POST /instances/{id}/archive`

`GET /instances/{id}/timeline`

### Steps and requirements

`GET /instances/{id}/steps`

`GET /instances/{id}/steps/{step_key}`

`POST /instances/{id}/steps/{step_key}/begin`

`POST /instances/{id}/steps/{step_key}/complete`

`POST /instances/{id}/steps/{step_key}/skip` — requires explicit skip permission/reason.

`POST /instances/{id}/steps/{step_key}/override` — elevated permission; mandatory reason.

`GET /instances/{id}/requirements`

`POST /instances/{id}/requirements/recheck`

### Subjects

`GET /subjects/{subject_type}/{subject_id}/onboarding`

Returns applicable/current journeys caller may see.

### Templates

`GET /templates`

`GET /templates/{key}/versions`

Template mutation APIs are admin-only and may remain internal until after MVP UI is stable:

`POST /templates`

`POST /templates/{key}/drafts`

`POST /templates/{key}/publish`

### Actions

`GET /instances/{id}/steps/{step_key}/actions`

Returns only safe, permission-filtered actions/deep links from the registered provider.

## Signed client/guest links

Guest flows are not general API tokens. A signed link includes opaque token ID, scope, journey/step binding and expiry. Server stores only token hash and metadata. Replay rules depend on action; one-time actions become consumed after success. Revocation must be immediate.

## Event/webhook contract

Canonical events:

- `onboarding.template.published`
- `onboarding.instance.created`
- `onboarding.instance.started`
- `onboarding.instance.blocked`
- `onboarding.instance.completed`
- `onboarding.instance.cancelled`
- `onboarding.stage.started`
- `onboarding.stage.completed`
- `onboarding.step.available`
- `onboarding.step.started`
- `onboarding.step.completed`
- `onboarding.step.skipped`
- `onboarding.step.failed`
- `onboarding.step.overdue`
- `onboarding.requirement.satisfied`
- `onboarding.requirement.unsatisfied`
- `onboarding.gate.blocked`
- `onboarding.gate.released`
- `onboarding.instance.template_migrated`

Event envelope:

```json
{
  "id": "evt_...",
  "type": "onboarding.step.completed",
  "occurred_at": "2026-08-24T12:00:00Z",
  "correlation_id": "...",
  "subject": {"type": "contact", "id": 123},
  "resource": {"type": "onboarding_instance", "id": 456},
  "data": {},
  "schema_version": 1
}
```

Payloads contain safe metadata only.

## Webhook security

Delivery uses shared integration runtime where available:
- HMAC signature over timestamp + body;
- timestamp tolerance/replay rejection;
- unique event ID;
- exponential backoff;
- delivery attempt logging;
- DLQ/failure visibility;
- manual replay preserving original event ID plus replay metadata.

## Idempotency

Persist caller/route/key/request fingerprint/result status. Reusing a key with a different fingerprint returns conflict. Duplicate external event IDs do not create duplicate instances or transitions.

## Provider contracts

Internal providers must expose typed equivalents of:
- `supports(stepConfig)`
- `getActions(context)`
- `checkCompletion(context)`
- `execute(action, context, actor)`
- `getSafeFacts(context)` where applicable.

Exact PHP interfaces are finalized after the Phase 0 Perfex compatibility spike.
