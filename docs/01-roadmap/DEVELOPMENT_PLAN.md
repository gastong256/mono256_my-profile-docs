# Development Plan

## Phase Roadmap (0-14)

### Phase 0 - Foundation and Documentation

Establish architecture boundaries, MVP scope, conventions, and initial project documentation.

### Phase 1 - Personal Website in Production

Deliver personal website sections (`home`, `about`, `projects`, `contact`, `product`) with production deployment.

### Phase 2 - Contracts and Shared Schemas

Create initial contracts package with Zod schemas and TypeScript types shared by frontend and API.

### Phase 3 - API Core and Persistence

Implement Fastify API baseline, Prisma setup, and initial domain entities.

### Phase 4 - GitHub OAuth Integration

Enable GitHub authentication, account linking, and secure token persistence.

### Phase 5 - Vercel OAuth Integration

Enable Vercel account connection and required scopes for project/deployment orchestration.

### Phase 6 - Generation Request API

Build endpoints to create generation requests, validate payloads, and expose request status.

### Phase 7 - Worker and Queue Pipeline

Implement BullMQ worker processing with retries, failure handling, and status updates.

### Phase 8 - Template Packaging and Style Variants

Finalize generator template and style variant system for one template with multiple themes.

### Phase 9 - End-to-End Generation Flow

Connect wizard -> API -> worker -> GitHub repo creation -> Vercel deployment.

### Phase 10 - Final Result and Handoff Experience

Deliver result page with generation status, repository URL, deployment URL, and next-step docs.

### Phase 11 - Observability and Auditability

Add operational logging, audit events, and actionable error surfaces.

### Phase 12 - Hardening and Security Review

Improve input validation, secret handling, token lifecycle, and failure-path resilience.

### Phase 13 - MVP Launch Readiness

Complete release checklist, verify constraints, and prepare launch communication.

### Phase 14 - Post-MVP Evaluation

Analyze adoption and operational insights, then define next-scope roadmap.
