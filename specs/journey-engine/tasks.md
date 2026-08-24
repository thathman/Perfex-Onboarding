# Journey Engine — Tasks

1. Define aggregate/service interfaces and error codes.
2. Implement migrations/repositories for templates and versions.
3. Implement stage/step/dependency persistence.
4. Implement provider registries and contact/customer/project providers.
5. Implement publisher validation and immutable checksum.
6. Implement instance materialization.
7. Implement state machine and transition guards.
8. Implement requirement evaluator.
9. Implement progress/next-action calculator.
10. Implement idempotency service.
11. Implement audit service and outbox.
12. Add unit/integration tests for every transition and provider failure case.

Completion criterion: all engine acceptance criteria in `spec.md` and product `TEST_PLAN.md` pass without UI controllers directly mutating domain tables.
