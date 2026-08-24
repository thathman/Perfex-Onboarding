# Feature Spec — Automation and Integrations

## Purpose

Connect journey lifecycle to Perfex and optional ecosystem modules without tight coupling or fragile duplicate webhook logic.

## Trigger bindings

A binding contains template, event name, subject resolver, validated condition tree, priority, enabled state and idempotency scope.

Initial trigger sources: manual/API, contact/customer/project created and first-login evaluation. Later sources include proposal accepted, contract signed, invoice/payment completed and provider events.

## Actions

Automation actions may:
- create/start instance;
- make/re-evaluate steps;
- assign staff;
- schedule/send reminder;
- call a registered provider action;
- emit domain event;
- mark a system step complete after verified completion provider result.

Automation cannot reveal secrets or bypass owning-module permissions.

## External runtime

Use shared integration runtime for verified webhooks, retries, exponential backoff, DLQ, replay, duplicate detection, delivery logs and observability. Onboarding owns domain outbox events but should not create a second generic delivery platform.

## Optional provider behavior

- provider installed + healthy: normal action/check.
- provider absent: required step blocked; optional step follows explicit template fallback.
- transient failure: keep state and retry according to provider/runtime policy.
- permanent failure: stable error and visible remediation.
- duplicate event: deduplicate using provider + external ID/idempotency key.
- invalid signature/identity: reject and audit without state change.

## Reminder/escalation

Cron evaluates due/overdue state idempotently. Notifications use native Perfex templates and dedupe keys. Escalation targets client contact, assigned staff, owner, webhook or optional Chatwoot message according to policy.

## AI/MCP

Later MCP tools expose safe status, blockers, missing requirements, next actions, start and reminder commands through standard services. Human handoff routes through Chatwoot.

## Acceptance

1. Duplicate trigger event creates at most one intended instance.
2. Provider outage cannot silently complete a requirement.
3. Webhook delivery has signed/retry/replay behavior through shared runtime.
4. Automation action produces same permissions/audit/event trail as UI/API action.
5. No secret values enter event payloads or logs.
