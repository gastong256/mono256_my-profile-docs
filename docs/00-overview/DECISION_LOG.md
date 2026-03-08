# Decision Log

Tracks key decisions with rationale. Dates use `YYYY-MM-DD` placeholders and should be replaced when finalized.

## Decision Records

| Date | Decision | Reason |
|---|---|---|
| YYYY-MM-DD | Use multi-repository architecture (`front`, `api`, `worker`, `template`, `contracts`, `docs`). | Separate concerns, independent deployments, and clearer ownership per runtime. |
| YYYY-MM-DD | Build personal website in production before generator feature expansion. | Validate real content model and UX before abstracting for users. |
| YYYY-MM-DD | Keep MVP as one-shot generation, not ongoing SaaS management. | Reduce operational complexity and deliver faster core value. |
| YYYY-MM-DD | Enforce one generated website per GitHub account in MVP. | Prevent scope explosion and simplify support and data model. |
| YYYY-MM-DD | Store initial wizard payload as JSON in `generation_requests.payload_json`. | Accelerate iteration before schema normalization is justified. |
| YYYY-MM-DD | Use shared Zod contracts in `mono256_my-profile-contracts`. | Keep API and frontend validation aligned and reduce drift. |
| YYYY-MM-DD | Deploy frontend to Vercel; API and worker to Fly.io. | Align runtime needs: edge-friendly frontend and long-running backend/queue workers. |
| YYYY-MM-DD | Use PostgreSQL (Neon) and Redis (Upstash). | Managed services with low operational overhead for MVP. |
| YYYY-MM-DD | Canonical domain is apex `gastong256.dev`, with `www` redirect to apex. | Clear brand entrypoint and simple canonical URL strategy. |
