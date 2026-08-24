# Feature Spec — First-Login Onboarding and Portal Gate

## Purpose

When a newly created client contact first signs in, required account onboarding can run before normal portal access. The user should complete only missing information and must not be able to bypass mandatory onboarding by navigating directly to another client route.

## Ownership

Account onboarding belongs to the authenticated **contact**. Company-level requirements belong to a separate customer subject journey.

## Gate modes

### Blocking
All protected portal capabilities are denied until mandatory gate requirements complete.

### Partial
Only explicitly allowed routes/capabilities are available while onboarding remains incomplete.

### Non-blocking
Portal is available; onboarding is prominently surfaced but does not restrict access.

## Request flow

1. Perfex authenticates contact.
2. Guard resolves contact and applicable mandatory account journey.
3. Requirement state is re-evaluated where needed.
4. Gate service evaluates policy + requested route/capability.
5. Allowed request continues; denied request redirects/responds to canonical onboarding route.
6. Completion releases gate immediately.

The guard must run on every protected client request, not only on initial login.

## Safe routes

At minimum: logout, onboarding routes and authentication/security functions required for safe account use. Privacy/safety routes are explicitly configured. Partial-access templates can add route/capability allows through validated policy—not arbitrary executable code.

## Progressive profile

Field requirements identify registered fields such as `contact.phonenumber`, `contact.title`, `customer.address`. Existing valid values are marked satisfied and not asked again. Writes go to Perfex-owned records after contact authorization/validation.

## UX

First page: welcome + progress. Each step is focused, responsive and accessible. Required vs optional is explicit. The client sees what is needed now and what happens next. After mandatory completion, show optional one-time portal tour and then the normal dashboard.

## Security

- no client-supplied contact/customer IDs trusted without authorization resolution;
- CSRF on mutations;
- signed scoped tokens for guest/deep-link flows;
- no route bypass;
- no cross-customer visibility;
- rate-limit login-adjacent public endpoints;
- audit gate block/release and privileged policy changes.

## Acceptance

1. Blocking, partial and non-blocking behaviors match policy.
2. Direct URL bypass fails.
3. Pre-filled fields auto-satisfy.
4. Staff entering a missing field before login means client is not asked for it.
5. Completion immediately releases access.
6. Safe routes remain accessible while blocked.
7. Multi-tab/retry behavior creates no duplicate journey or completion.
