# Architecture Overview

## High-Level System Design

The system is split across specialized repositories and runtimes:

- Frontend handles public pages and generator wizard.
- API handles authentication, orchestration, persistence, and job dispatch.
- Worker executes asynchronous generation and deployment tasks.
- Template provides the generated website baseline.
- Contracts repository provides shared schema and type definitions.
- Docs repository provides product and technical alignment.

## Runtime Interaction Model

1. User interacts with `mono256_my-profile-front`.
2. Frontend calls `mono256_my-profile-api` for auth and generation request creation.
3. API stores request state in PostgreSQL and enqueues jobs in Redis/BullMQ.
4. `mono256_my-profile-worker` consumes jobs, performs GitHub and Vercel operations, and updates status.
5. Frontend polls or fetches final state from API and displays repository/deployment links.

## Repository Responsibilities

- Frontend: UX, routing, wizard flow, final status page.
- API: OAuth flows, request validation, orchestration endpoints, persistence layer.
- Worker: idempotent background job execution, retries, integration side effects.
- Template: production-ready Next.js starter users receive.
- Contracts: shared Zod schemas and TypeScript contracts.
- Docs: architecture, roadmap, decisions, and runbooks.

## Why Multi-Repo Architecture

Multi-repo was selected to preserve clear boundaries:

- Different deployment targets and runtime constraints.
- Independent release cadence per component.
- Reduced accidental coupling between frontend, backend, and worker.
- Cleaner contributor onboarding through repository-specific responsibility.

## Why One-Shot Product Model

The product is intentionally one-shot to maximize delivery focus:

- The platform’s job is generation, not continuous website management.
- Ongoing CMS-like features would introduce major operational and support overhead.
- Ownership transfers to user immediately after generation.

## Why Generated User Repository Must Stay Simple

Generated output must be maintainable by any developer without platform dependency:

- Standard Next.js project structure.
- Minimal hidden conventions.
- Clear README and environment instructions.
- No hard runtime dependency on generator backend after handoff.

This keeps trust high and lock-in low, consistent with the product promise.
