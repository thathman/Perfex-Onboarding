# Feature Spec — Template Builder

## Purpose

Let non-technical admins create production-safe journeys without editing JSON or database rows while preserving immutable versioning and provider contracts.

## Admin workflow

Template list → create/open draft → edit stages/steps → configure requirements/responsibility/deadlines/conditions/gate → validate → preview client experience → publish version.

Editing a published template creates a new draft derived from the chosen published version.

## UI requirements

- staged editor, not one giant form;
- reorder stages/steps;
- provider-specific configuration panel;
- inline validation with clear remediation;
- dependency selector that prevents obvious cycles;
- preview of client-facing text and progress;
- explicit draft vs published/version labels;
- unsaved change warning;
- responsive admin layout;
- empty/error states.

A full graphical DAG is deferred; structured reorder/dependency editing is MVP.

## Publish validation

Reject publication for duplicate keys, missing provider/capability, invalid condition schema, cycle, impossible dependency, invalid gate policy, unsafe merge field or missing required notification template.

Optional provider can be marked as optional only when fallback behavior is explicit.

## Acceptance

An admin can create the standard first-login profile template, publish v1, derive a v2 draft, change v2, and prove an existing v1 instance remains unchanged.
