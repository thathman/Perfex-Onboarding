# Feature Spec — Journey Engine

## Purpose

Provide the reusable domain that all onboarding types share. The engine must not know business-specific table layouts beyond registered providers.

## Requirements

1. Logical templates with immutable published versions.
2. Ordered stages and steps with stable keys.
3. Generic subjects through provider registry.
4. Materialized instance snapshots.
5. Deterministic state machine.
6. Dependencies/visibility rules validated at publish time.
7. Requirement evaluator and provider completion checks.
8. Accurate progress/current stage/next action.
9. Transactionally correlated audit + outbox event.
10. Idempotent mutations.

## State model

Instance: `pending -> active <-> blocked -> completed`; terminal alternatives `cancelled`, later `archived`.

Step: `pending -> available -> in_progress/waiting -> completed`; alternate states `blocked`, `skipped`, `failed`, `cancelled` according to policy.

Only domain services may transition state.

## Extension contracts

- Subject providers describe authoritative entity, authorization boundary and safe facts.
- Field providers read/validate/write approved authoritative fields.
- Action providers create/open work in owning systems.
- Completion providers evaluate completion from owning systems/events.

A provider never receives more context than required and never returns secret values into generic onboarding payloads.

## Failure behavior

Required provider unavailable => affected step blocked with stable error code. Invalid completion result => no transition. Duplicate external event => no duplicate transition. Subject missing => preserve instance for audit and mark according to orphan policy.

## Acceptance

- Same engine successfully runs contact, customer and project journeys.
- Published version mutation is impossible through services.
- Cyclic dependency publication is rejected.
- Optional provider absence does not crash module.
- Audit/outbox exist for every critical transition.
