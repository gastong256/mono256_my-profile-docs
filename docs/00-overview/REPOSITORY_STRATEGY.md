# Repository Strategy

## Overview

`mono256_my-profile` uses six repositories with explicit boundaries.

## mono256_my-profile-front

Purpose:

- Public website and generator interface.

Responsibilities:

- Render sections: home, about, projects, contact, product.
- Implement authentication initiation UX.
- Collect wizard input and call API.
- Display generation status and final result links.

## mono256_my-profile-api

Purpose:

- Core application backend and orchestration API.

Responsibilities:

- OAuth handling for GitHub and Vercel.
- Request validation using shared contracts.
- Persistence with Prisma/PostgreSQL.
- Job enqueueing for background processing.
- Status endpoints for frontend consumption.

## mono256_my-profile-worker

Purpose:

- Execute asynchronous generation pipeline.

Responsibilities:

- Consume BullMQ jobs.
- Clone/copy template into user-owned GitHub repository.
- Trigger Vercel deployment.
- Track retries and failures.
- Write status transitions and audit events.

## mono256_my-profile-template

Purpose:

- Source template for generated personal websites.

Responsibilities:

- Provide stable baseline Next.js app.
- Support style variants and content-driven customization.
- Remain easy for generated users to edit after handoff.

## mono256_my-profile-contracts

Purpose:

- Shared API contracts and schema validation.

Responsibilities:

- Define Zod request/response schemas.
- Export TypeScript types derived from schemas.
- Version contracts used by front, api, and worker.

## mono256_my-profile-docs

Purpose:

- Central project documentation hub.

Responsibilities:

- Define product scope and architecture.
- Document decisions and technical conventions.
- Maintain roadmap and phase delivery criteria.
- Provide runbooks and user continuity guides.

## Boundary Rule

Each repository should own one primary concern. Cross-repository dependencies must be explicit and minimal, primarily through `mono256_my-profile-contracts` and documented API behavior.
