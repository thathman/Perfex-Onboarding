# Perfex Onboarding

Perfex Onboarding is the planned journey, activation, progressive-profile and access-gating engine for the wider Perfex ecosystem.

## Status

**Planning / implementation preparation.** The repository is greenfield. No production module code, database migrations or releases exist yet.

The current planning branch is `planning/product-spec-v1`. Roadmap functionality described in this repository is not implemented unless explicitly marked otherwise.

## Product direction

The module will orchestrate reusable onboarding journeys for contacts, customers, leads, staff, projects, services, properties and future registered entity types. It will support first-login portal gating, progressive profile completion, versioned templates, stages and steps, conditional requirements, automation, notifications, APIs, webhooks, auditability and contextual Perfex surfaces.

Perfex remains the primary business system of record. Onboarding coordinates actions; it does not duplicate data ownership already provided by Perfex or other modules.

## Ecosystem relationships

- **Perfex Core** — customers, contacts, projects, tasks, contracts, proposals, estimates, invoices, payments, subscriptions, staff, permissions, custom fields, notifications, email templates and client portal remain authoritative.
- **Perfex Forms** — structured questionnaires and non-secret information collection.
- **Perfex Vault** — client-facing credentials, access requests and secret records.
- **OpenBao** — machine/service/infrastructure secrets through the shared vault broker.
- **Perfex Appointment** — booking and appointment completion.
- **Perfex Handoff** — downstream delivery/transition workflows.
- **Domain & Hosting Manager / Property Monitor** — property/service context and requirements.
- **Chatwoot** — source of truth for new support conversations and human handoff.
- **Perfex MCP / Ara** — permission-aware AI actions via stable onboarding services and APIs.

Optional modules must integrate through contracts/events and must not create circular install dependencies.

## Documentation

- [Product specification](docs/product/PRODUCT_SPEC.md)
- [MVP](docs/product/MVP.md)
- [Build phases](docs/product/BUILD_PHASES.md)
- [Roadmap](docs/product/ROADMAP.md)
- [Architecture](docs/product/ARCHITECTURE.md)
- [Integrations](docs/product/INTEGRATIONS.md)
- [API contract](docs/product/API.md)
- [Data model](docs/product/DATA_MODEL.md)
- [Permissions](docs/product/PERMISSIONS.md)
- [Test plan](docs/product/TEST_PLAN.md)
- [Architectural decisions](docs/product/DECISIONS.md)
- [Gap analysis](docs/product/GAP_ANALYSIS.md)
- [Implementation tasks](docs/product/IMPLEMENTATION_TASKS.md)

## Installation

Not yet available. No installable release has been published.

## Release direction

Production releases will use semantic versions, GitHub Releases, a module ZIP and SHA-256 checksum, archive/version validation, contiguous Perfex migrations, safe backup behavior and the hardened updater direction established by Perfex Magic Login. Published tags/releases must never be rewritten.
