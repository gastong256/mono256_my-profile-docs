# mono256_my-profile-docs

Central documentation hub for `mono256_my-profile`.

This repository defines product direction, MVP scope, architecture decisions, delivery plan, and operational runbooks for the multi-repository system.

## Purpose

`mono256_my-profile-docs` is the single source of truth for:

- product intent and constraints
- architectural boundaries across repositories
- implementation conventions and deployment model
- execution roadmap and phase-level delivery criteria
- runbooks for accounts, domains, and secrets
- post-generation user guidance

## Documentation Structure

- `docs/00-overview`: project foundation, architecture, domain model, conventions, deployment
- `docs/01-roadmap`: execution phases, Phase 1 backlog, and definition of done
- `docs/02-product`: MVP user journey, template strategy, and one-shot product model
- `docs/03-runbooks`: setup checklists, DNS notes, and secrets management
- `docs/04-future-guides`: user-facing continuity guides after generation

## Read First

For new contributors and future maintainers, read in this order:

1. `docs/00-overview/PROJECT_FOUNDATION.md`
2. `docs/00-overview/MVP_SCOPE.md`
3. `docs/00-overview/ARCHITECTURE_OVERVIEW.md`
4. `docs/00-overview/REPOSITORY_STRATEGY.md`
5. `docs/00-overview/TECHNICAL_CONVENTIONS.md`
6. `docs/01-roadmap/DEVELOPMENT_PLAN.md`

## How This Supports Development Workflow

The documentation is organized to reduce ambiguity during implementation:

- Scope control: `MVP_SCOPE.md` prevents feature creep.
- Architecture alignment: `ARCHITECTURE_OVERVIEW.md` and `REPOSITORY_STRATEGY.md` define system boundaries.
- Data consistency: `DOMAIN_MODEL_V0.md` aligns API, worker, and persistence terminology.
- Engineering consistency: `TECHNICAL_CONVENTIONS.md` standardizes tooling and repository scripts.
- Execution clarity: roadmap and backlog documents turn strategy into deliverable steps.
- Operational readiness: runbooks make environment setup and secret handling repeatable.

## Related Repositories

- `mono256_my-profile-front`
- `mono256_my-profile-api`
- `mono256_my-profile-worker`
- `mono256_my-profile-template`
- `mono256_my-profile-contracts`
- `mono256_my-profile-docs`

## Maintenance Guideline

When a technical or product decision changes, update:

1. The relevant document.
2. `docs/00-overview/DECISION_LOG.md` with date, decision, and reason.
3. Any roadmap artifact impacted by the change.
