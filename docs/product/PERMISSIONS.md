# Perfex Onboarding — Permissions and Security Matrix

## Staff permissions

| Permission | Purpose |
|---|---|
| `onboarding_view` | View permitted instances/dashboard |
| `onboarding_create` | Start/create instances |
| `onboarding_edit` | Edit non-terminal instance metadata/assignments |
| `onboarding_delete` | Administrative delete only where retention policy allows; normal path is archive |
| `onboarding_complete_steps` | Complete staff-owned/manual steps |
| `onboarding_override` | Skip/force/override with mandatory reason |
| `onboarding_manage_templates` | Create/edit draft templates |
| `onboarding_publish_templates` | Publish immutable versions |
| `onboarding_manage_bindings` | Configure triggers/automation bindings |
| `onboarding_manage_integrations` | Provider/webhook settings excluding raw secrets |
| `onboarding_manage_api` | API client/scope configuration where platform permits |
| `onboarding_view_audit` | View onboarding audit history |
| `onboarding_export` | Export permitted non-secret onboarding data |

No permission grants secret reveal; Vault controls secret access separately.

## Client/contact permissions

A client contact may:
- view only journeys authorized for that contact/customer and portal capability;
- complete client-owned steps assigned/applicable to them;
- update only field requirements allowed by Perfex contact/customer permissions and onboarding policy;
- access signed/deep-linked provider actions only when the provider independently authorizes the contact.

A contact must never gain visibility merely because they know an instance ID.

## Ownership boundaries

1. Resolve authenticated contact.
2. Resolve subject through registered provider.
3. Resolve canonical customer/account boundary.
4. Check contact permissions + journey-specific assignment.
5. Check gate policy/action capability.
6. Re-authorize provider action in the owning module.

## API authorization

Scopes are additive constraints, not authorization replacements. API caller requires appropriate scope plus resource/subject access. External clients get least-privilege scopes.

## Sensitive operations

The following require elevated permission and audit:
- skip/force-complete required step;
- migrate active instance to another template version;
- change gate mode for an active mandatory account journey;
- revoke/reissue public links;
- publish template;
- configure external webhooks/integrations;
- bulk cancel/archive.

## Security requirements

- CSRF protection on browser mutations.
- Contextual XSS escaping and sanitized rich content.
- Parameterized/query-builder DB access.
- Strict file extension/MIME/size/storage validation.
- Signed, expiring, scoped public links stored as hashes.
- Replay protection for one-time links/webhooks.
- Rate-limit hooks for login-adjacent/public endpoints.
- No plaintext client credentials or service secrets.
- No secrets in logs, merge tags, event payloads or email templates.
- Audit all privileged and integration mutations with correlation IDs.
- Permission tests must include cross-customer horizontal escalation attempts.
