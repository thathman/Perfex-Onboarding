# Perfex Onboarding — Proposed Data Model

Table names use `tbl` for readability; implementation must use Perfex database-prefix helpers.

## 1. `tblonboarding_templates`

Logical template identity.

| Column | Type | Notes |
|---|---|---|
| id | BIGINT PK | |
| template_key | VARCHAR(100) UNIQUE | stable machine key |
| name | VARCHAR(191) | |
| description | TEXT NULL | |
| subject_type | VARCHAR(64) | provider key or `any` where allowed |
| status | VARCHAR(24) | draft/active/archived |
| current_published_version_id | BIGINT NULL | logical relation |
| created_by | BIGINT | staff |
| created_at | DATETIME | |
| updated_at | DATETIME | |
| archived_at | DATETIME NULL | soft archive |

Indexes: unique `template_key`, `subject_type,status`.

## 2. `tblonboarding_template_versions`

Immutable after publication.

| Column | Type | Notes |
|---|---|---|
| id | BIGINT PK | |
| template_id | BIGINT | |
| version_no | INT | monotonic within template |
| status | VARCHAR(20) | draft/published/retired |
| gate_mode | VARCHAR(20) | blocking/partial/non_blocking/none |
| config_json | LONGTEXT | validated non-secret config |
| checksum | CHAR(64) | deterministic version snapshot hash |
| published_by | BIGINT NULL | |
| published_at | DATETIME NULL | |
| created_at | DATETIME | |
| updated_at | DATETIME | draft only |

Unique: `(template_id, version_no)`.

## 3. `tblonboarding_template_stages`

`id`, `template_version_id`, `stage_key`, `name`, `description`, `sort_order`, `config_json`.

Unique `(template_version_id, stage_key)`; index `(template_version_id, sort_order)`.

## 4. `tblonboarding_template_steps`

| Column | Type | Notes |
|---|---|---|
| id | BIGINT PK | |
| template_version_id | BIGINT | |
| stage_id | BIGINT | |
| step_key | VARCHAR(100) | stable within version |
| provider | VARCHAR(100) | core/profile/forms/vault/etc |
| step_type | VARCHAR(64) | provider type |
| title | VARCHAR(191) | |
| description | TEXT NULL | |
| responsibility | VARCHAR(24) | client/staff/system/shared |
| required | TINYINT(1) | |
| due_offset_minutes | INT NULL | relative to availability/start |
| config_json | LONGTEXT | validated; no secrets |
| completion_rule_json | LONGTEXT NULL | |
| visibility_rule_json | LONGTEXT NULL | |
| sort_order | INT | |

Unique `(template_version_id, step_key)`; indexes on stage/order/provider.

## 5. `tblonboarding_step_dependencies`

`id`, `template_version_id`, `step_id`, `depends_on_step_id`, `dependency_type` (`completed`, `satisfied`, `approved`), `created_at`.

Unique relationship; publisher validates no cycles.

## 6. `tblonboarding_trigger_bindings`

`id`, `template_id`, `event_name`, `subject_resolver`, `condition_json`, `priority`, `enabled`, `idempotency_scope`, `created_by`, timestamps.

Index `(event_name, enabled)`.

## 7. `tblonboarding_instances`

| Column | Type | Notes |
|---|---|---|
| id | BIGINT PK | |
| public_uuid | CHAR(36) UNIQUE | non-sequential external ref |
| template_id | BIGINT | |
| template_version_id | BIGINT | immutable selected version |
| subject_type | VARCHAR(64) | |
| subject_id | BIGINT | |
| customer_id | BIGINT NULL | denormalized authorization/filter hint, validated from provider |
| project_id | BIGINT NULL | contextual hint |
| owner_staff_id | BIGINT NULL | |
| status | VARCHAR(24) | pending/active/blocked/completed/cancelled/archived |
| progress_percent | DECIMAL(5,2) | cached derived value |
| current_stage_key | VARCHAR(100) NULL | cached derived value |
| started_at | DATETIME NULL | |
| due_at | DATETIME NULL | |
| completed_at | DATETIME NULL | |
| cancelled_at | DATETIME NULL | |
| archived_at | DATETIME NULL | |
| context_json | LONGTEXT NULL | safe orchestration metadata only |
| created_by_type/id | VARCHAR/BIGINT | actor |
| created_at/updated_at | DATETIME | |

Important indexes: `(subject_type,subject_id,status)`, `(customer_id,status)`, `(project_id,status)`, `(owner_staff_id,status)`, `(status,due_at)`, template/version.

## 8. `tblonboarding_instance_stages`

Materialized snapshot: `id`, `instance_id`, `stage_key`, `name`, `description`, `sort_order`, `status`, `started_at`, `completed_at`, `snapshot_json`.

## 9. `tblonboarding_instance_steps`

| Column | Type | Notes |
|---|---|---|
| id | BIGINT PK | |
| instance_id | BIGINT | |
| instance_stage_id | BIGINT | |
| step_key | VARCHAR(100) | |
| provider | VARCHAR(100) | |
| step_type | VARCHAR(64) | |
| responsibility | VARCHAR(24) | |
| required | TINYINT(1) | |
| status | VARCHAR(24) | pending/available/in_progress/waiting/blocked/completed/skipped/failed/cancelled |
| assigned_staff_id | BIGINT NULL | |
| due_at | DATETIME NULL | |
| available_at | DATETIME NULL | |
| started_at/completed_at | DATETIME NULL | |
| completed_by_type/id | VARCHAR/BIGINT NULL | |
| completion_source | VARCHAR(24) NULL | user/system/api/integration/override |
| provider_reference | VARCHAR(191) NULL | opaque safe ref |
| snapshot_json | LONGTEXT | title/config safe snapshot |
| last_error_code | VARCHAR(100) NULL | safe error code |
| updated_at | DATETIME | |

Unique `(instance_id,step_key)`; operational indexes on status/due/assignee/provider.

## 10. `tblonboarding_requirement_states`

`id`, `instance_step_id`, `requirement_key`, `provider`, `status`, `safe_value_hash` NULL, `safe_snapshot_json` NULL, `satisfied_at`, `satisfied_by_type/id`, `last_checked_at`, timestamps.

Do not store secret values.

## 11. `tblonboarding_public_links`

`id`, `token_hash`, `instance_id`, `step_id` NULL, `scope`, `expires_at`, `consumed_at` NULL, `revoked_at` NULL, `created_by`, `created_at`, `last_used_at`, `use_count`.

Unique token hash; indexes expiry/revocation.

## 12. `tblonboarding_idempotency_keys`

`id`, `actor_key`, `route/action`, `idempotency_key`, `request_hash`, `result_resource_type/id`, `response_code`, `expires_at`, `created_at`.

Unique `(actor_key, route, idempotency_key)`.

## 13. `tblonboarding_outbox_events`

`id`, `event_uuid`, `event_type`, `aggregate_type`, `aggregate_id`, `subject_type/id`, `schema_version`, `payload_json`, `correlation_id`, `status`, `attempts`, `available_at`, `published_at`, `last_error_code`, `created_at`.

Payload contains safe metadata only.

## 14. `tblonboarding_audit_logs`

`id`, `actor_type`, `actor_id`, `action`, `resource_type`, `resource_id`, `instance_id` NULL, `previous_state_json` NULL, `result_state_json` NULL, `correlation_id`, `source`, `ip_hash_or_ip` according to privacy policy, `user_agent` NULL, `created_at`.

Indexes resource, instance, actor, created_at. Secrets excluded.

## 15. `tblonboarding_update_history`

If not supplied by a shared updater table: source/target version, release tag, checksum, mode, status, backup path/reference, safe error detail, started/completed timestamps.

## Relationships and FK policy

Use logical relationships compatible with Perfex installation conventions. Hard foreign keys may be appropriate inside Onboarding-owned tables if consistent with target Perfex/database behavior; avoid FKs into optional module tables. Polymorphic subjects intentionally cannot use a single SQL FK.

## Archive/retention

Templates and completed/cancelled instances are archived, not hard-deleted by normal UI. Audit/event retention is configurable but must preserve legally/operationally required history. Public tokens/idempotency records may be purged after safe retention windows. Any deletion/export policy must respect broader Perfex privacy tooling.

## Migration rules

- Migration identifiers remain contiguous.
- Every published module version includes the matching migration target expected by Perfex.
- Code-only releases use deliberate no-op migration files when required.
- Migration scripts are idempotent where feasible and never silently drop user data.
- Destructive schema changes require explicit data migration/backup plan.
