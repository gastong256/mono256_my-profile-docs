# mono256_my-profile-docs

Central documentation hub for `mono256_my-profile`.

This repository is the single source of truth for product scope, architecture, implementation conventions, roadmap, and operational runbooks across the multi-repository system.

## Repository Purpose

`mono256_my-profile-docs` documents:

- product intent and MVP constraints
- architecture boundaries and repository responsibilities
- data/domain modeling and technical conventions
- roadmap phases and delivery criteria
- setup runbooks for accounts, DNS, and secrets
- post-generation user continuity guides

## Documentation Map

- [Overview (`docs/00-overview`)](docs/00-overview)
- [Roadmap (`docs/01-roadmap`)](docs/01-roadmap)
- [Product (`docs/02-product`)](docs/02-product)
- [Runbooks (`docs/03-runbooks`)](docs/03-runbooks)
- [Future Guides (`docs/04-future-guides`)](docs/04-future-guides)
- [Full Documentation Index](docs/README.md)

## Read First (Recommended Order)

1. [Project Foundation](docs/00-overview/PROJECT_FOUNDATION.md)
2. [MVP Scope](docs/00-overview/MVP_SCOPE.md)
3. [Architecture Overview](docs/00-overview/ARCHITECTURE_OVERVIEW.md)
4. [Repository Strategy](docs/00-overview/REPOSITORY_STRATEGY.md)
5. [Technical Conventions](docs/00-overview/TECHNICAL_CONVENTIONS.md)
6. [Environment and Deployment](docs/00-overview/ENVIRONMENT_AND_DEPLOYMENT.md)
7. [Development Plan](docs/01-roadmap/DEVELOPMENT_PLAN.md)

## Core Documents

### Product and Scope

- [Project Foundation](docs/00-overview/PROJECT_FOUNDATION.md)
- [MVP Scope](docs/00-overview/MVP_SCOPE.md)
- [One-Shot Operational Model](docs/02-product/ONE_SHOT_OPERATIONAL_MODEL.md)

### Architecture and Engineering

- [Architecture Overview](docs/00-overview/ARCHITECTURE_OVERVIEW.md)
- [Repository Strategy](docs/00-overview/REPOSITORY_STRATEGY.md)
- [Domain Model v0](docs/00-overview/DOMAIN_MODEL_V0.md)
- [Technical Conventions](docs/00-overview/TECHNICAL_CONVENTIONS.md)
- [Environment and Deployment](docs/00-overview/ENVIRONMENT_AND_DEPLOYMENT.md)

### Execution and Delivery

- [Development Plan (Phase 0-14)](docs/01-roadmap/DEVELOPMENT_PLAN.md)
- [Phase 1 Backlog](docs/01-roadmap/PHASE_1_BACKLOG.md)
- [Phase 1 Definition of Done](docs/01-roadmap/PHASE_1_DEFINITION_OF_DONE.md)
- [Decision Log](docs/00-overview/DECISION_LOG.md)

## Workflow Support

This documentation structure supports development flow by design:

- scope decisions are centralized in [MVP Scope](docs/00-overview/MVP_SCOPE.md)
- system boundaries are explicit in [Architecture Overview](docs/00-overview/ARCHITECTURE_OVERVIEW.md)
- implementation consistency is defined in [Technical Conventions](docs/00-overview/TECHNICAL_CONVENTIONS.md)
- execution planning is tracked in [Roadmap docs](docs/01-roadmap)
- operational readiness is covered by [Runbooks](docs/03-runbooks)

## Related Repositories

- `mono256_my-profile-front`
- `mono256_my-profile-api`
- `mono256_my-profile-worker`
- `mono256_my-profile-template`
- `mono256_my-profile-contracts`
- `mono256_my-profile-docs`

## Documentation Maintenance Rule

When a product or technical decision changes:

1. update the relevant document
2. add or update an entry in [Decision Log](docs/00-overview/DECISION_LOG.md)
3. update impacted roadmap/backlog documents
