# Secrets Management

## Principle

Secrets must be managed centrally, never committed to source control, and propagated explicitly per environment.

## Recommended Tooling

Use a password manager with secure sharing and auditability.

Recommended baseline: **Bitwarden**.

## Secret Flow

1. Local development uses `.env` files excluded by `.gitignore`.
2. Real secrets are sourced from password manager entries.
3. Provider-level secrets are configured directly in deployment platforms:
   - Vercel (frontend environment variables)
   - Fly.io (API/worker secrets)
4. Runtime services read secrets from provider environment, not from committed files.

## Required Practices

- Store `.env.example` with variable names only.
- Use distinct values for local and production.
- Rotate OAuth client secrets and tokens when access changes.
- Remove stale secrets immediately when decommissioning integrations.
- Restrict secret access to minimal collaborators.

## Typical Secret Groups

- GitHub OAuth credentials
- Vercel OAuth credentials
- Database URL (Neon)
- Redis URL/token (Upstash)
- JWT/session secrets
- Internal API tokens (if introduced)
