# Environment and Deployment

## Environment Strategy

Environments for initial delivery:

- `local`: active development and integration testing.
- `production`: live deployment.

No staging environment is planned initially. This is an explicit tradeoff to reduce operational overhead during MVP.

## Local Environment

Local development should run with:

- frontend (`mono256_my-profile-front`) locally
- api (`mono256_my-profile-api`) locally
- worker (`mono256_my-profile-worker`) locally
- local or remote development instances for PostgreSQL and Redis

Recommended local requirements:

- Node.js LTS
- pnpm
- access to GitHub and Vercel OAuth app credentials
- environment variables from `.env` files

## Production Environment

Deployment topology:

- Frontend (`mono256_my-profile-front`) -> Vercel
- API (`mono256_my-profile-api`) -> Fly.io
- Worker (`mono256_my-profile-worker`) -> Fly.io
- Database -> Neon PostgreSQL
- Queue -> Upstash Redis

## Vercel + Fly.io Architecture Notes

- Vercel handles static/edge-friendly frontend concerns.
- Fly.io hosts long-running backend and queue worker workloads.
- API and worker should be independently scalable and deployable.
- Worker reliability depends on robust retry policy and idempotent job design.

## Domain Notes (`gastong256.dev`)

Recommended canonical URL strategy:

- Canonical: `https://gastong256.dev`
- Redirect: `https://www.gastong256.dev` -> `https://gastong256.dev`

This keeps one canonical host for SEO and avoids duplicate host handling in application logic.
