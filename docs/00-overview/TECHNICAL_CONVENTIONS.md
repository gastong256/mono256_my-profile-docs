# Technical Conventions

## Node Version Philosophy

- Use one active LTS Node.js version across all repositories.
- Pin with `.nvmrc` (or equivalent) in each repository.
- Upgrade intentionally, not continuously; treat major upgrades as planned work.

## Package Management with pnpm

- Use `pnpm` as the standard package manager in all repositories.
- Commit lockfiles.
- Keep dependency installation deterministic in CI and local development.

## ORM Standard: Prisma

- Use Prisma for schema definition, migrations, and typed database access.
- All schema changes must include migration files.
- Domain changes must be reflected in contracts and documented in docs.

## Validation Standard: Zod

- Validate all external input at API boundaries with Zod.
- Reuse shared schemas from `mono256_my-profile-contracts` whenever possible.
- Avoid duplicated ad-hoc validation logic in frontend/backend.

## Logging Standard: pino

- Use `pino` for structured logging in API and worker.
- Include request and correlation identifiers in log context.
- Log state transitions for generation requests and worker jobs.

## Branch Naming Convention

Use descriptive, scope-oriented branch names:

- `feat/<area>-<short-description>`
- `fix/<area>-<short-description>`
- `chore/<area>-<short-description>`
- `docs/<area>-<short-description>`

Examples:

- `feat/api-github-oauth-callback`
- `fix/worker-retry-classification`
- `docs/roadmap-phase-2-update`

## Environment Variable Conventions

- `UPPER_SNAKE_CASE` naming.
- Prefix by concern when useful (`GITHUB_`, `VERCEL_`, `DATABASE_`, `REDIS_`).
- Keep `.env.example` committed without secrets.
- Never commit real credentials or tokens.

## Expected Scripts Per Repository

Each code repository should expose at least:

- `pnpm dev`
- `pnpm build`
- `pnpm test`
- `pnpm lint`
- `pnpm typecheck`

For repositories where a script is not applicable, document the reason in that repository README.
