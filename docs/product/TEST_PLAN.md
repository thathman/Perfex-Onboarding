# Perfex Onboarding — Test Plan

## Unit tests

- Template publication validation.
- Immutable published-version behavior.
- Dependency graph cycle detection.
- Requirement evaluation and progressive-profile rules.
- State-machine valid/invalid transitions.
- Progress/status calculations.
- Gate policy evaluation.
- Idempotency key fingerprint behavior.
- Event envelope/outbox creation.
- Safe snapshot redaction.

## Integration tests

- Contact/customer/project subject providers against target Perfex version.
- Native field writes and permission checks.
- Email template + notification dispatch/deduplication.
- Cron due/overdue processing.
- Activity/audit correlation.
- Optional provider registration/unregistration.

## Migration tests

- Fresh install from zero.
- Every sequential migration path.
- Code-only no-op migration target behavior.
- Failed migration recovery boundary.
- Upgrade with realistic active/completed journey data.
- No unexpected data loss on archive/retention changes.

## API tests

- authentication and scope matrix;
- pagination/filtering validation;
- idempotent create/start/complete;
- same idempotency key + different body conflict;
- stable error codes;
- correlation ID propagation;
- horizontal/vertical authorization failures;
- rate-limit integration hooks;
- no unsafe PII/secret fields.

## Permissions/security tests

- client A cannot access client B journey;
- staff lacking view/override/publish cannot perform action by direct request;
- signed link expiry, revocation, tamper and replay;
- CSRF rejected;
- XSS payload escaped/sanitized;
- SQL injection attempts parameterized;
- file spoof/MIME/path traversal rejected;
- secret-like provider data redacted from logs/events/audit.

## First-login gate tests

- blocking mode prevents all protected routes;
- direct URL cannot bypass gate;
- partial mode allows only configured safe routes;
- non-blocking mode shows journey without restricting portal;
- logout/auth/security/onboarding routes remain usable;
- pre-existing valid fields auto-satisfy requirements;
- field completion releases gate immediately;
- disabled/archived contact cannot exploit onboarding route;
- multiple concurrent tabs do not create duplicate instances/transitions.

## Admin UI tests

- template create/edit/preview/publish/version;
- drag/order or structured reorder persists correctly;
- impossible dependency/invalid provider blocked at publish;
- dashboard filters and saved query parameters;
- instance override requires reason;
- empty/loading/error states;
- responsive layouts.

## Client portal tests

- mobile profile completion;
- progress/next action accuracy;
- provider deep links return safely;
- accessibility/keyboard/forms labels;
- optional step behavior;
- one-time portal tour behavior.

## External integration tests

For each adapter:
- provider present/healthy;
- provider absent;
- provider timeout;
- invalid callback signature;
- duplicate callback;
- identity mismatch;
- transient retry;
- permanent failure/blocking;
- audit/correlation.

Webhook runtime tests include HMAC, timestamp tolerance, replay, exponential backoff, DLQ and manual replay.

## Updater/release tests

- semantic version comparison;
- missing ZIP/checksum;
- bad checksum;
- non-HTTPS/unapproved source;
- zip-slip/traversal/null path;
- wrong top-level directory;
- version/tag/manifest mismatch;
- missing/noncontiguous migration target;
- unwritable directory;
- backup creation failure;
- file replacement failure before migration restores backup where safe;
- migration failure after DB change does not restore stale PHP automatically;
- update history records safe error state;
- release workflow builds deterministic ZIP + SHA-256.

## End-to-end scenarios

### E2E-01 — New client first login
Create customer/contact → trigger account onboarding → login → blocking gate → prefilled name/email → enter missing phone/title → accept required policy → complete → portal dashboard accessible → audit/events/notifications correct.

### E2E-02 — Project onboarding
Create project → binding creates project journey → client/staff complete mixed steps → optional provider action completes asynchronously → project readiness reaches 100% → completion event emitted.

### E2E-03 — Vault requirement
Journey requests credential via Vault → Onboarding stores reference only → Vault completion event arrives → requirement completes → no secret in DB/log/event/email.

### E2E-04 — Failure/retry
External provider times out → step remains waiting/blocked as configured → error visible to staff → retried event succeeds → single transition/audit completion.

## Release acceptance

No launch blocker from `MVP.md`; all critical E2E and security tests pass; migrations and updater package validated on a clean Perfex test instance and an upgrade fixture.
