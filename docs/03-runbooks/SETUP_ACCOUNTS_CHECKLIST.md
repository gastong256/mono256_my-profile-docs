# Setup Accounts Checklist

Use this checklist before implementing end-to-end generation.

## GitHub

- [ ] Personal GitHub account available and secured with 2FA.
- [ ] OAuth app registered with callback URL(s).
- [ ] Required scopes identified and documented.
- [ ] Test account available for non-destructive integration testing.

## Vercel

- [ ] Vercel account active.
- [ ] OAuth app/integration configured for deployment flow.
- [ ] Required permissions documented.
- [ ] Test deployment verified manually.

## Fly.io

- [ ] Fly.io account active.
- [ ] Organization and app naming convention defined.
- [ ] API and worker app skeletons created.
- [ ] Logging and region strategy documented.

## Neon

- [ ] Neon project created.
- [ ] PostgreSQL connection string generated.
- [ ] Database access restricted to expected environments.
- [ ] Backup/restore basics reviewed.

## Upstash

- [ ] Redis database provisioned.
- [ ] Connection URL and token generated.
- [ ] Retention and eviction expectations reviewed for queue usage.

## Cloudflare

- [ ] Domain `gastong256.dev` is managed in Cloudflare.
- [ ] DNS records for apex and `www` configured.
- [ ] Redirect strategy (`www` -> apex) configured and tested.
- [ ] SSL/TLS mode verified.

## Secret Manager

- [ ] Central secret manager chosen (recommended: Bitwarden).
- [ ] Vault/folder structure defined by environment and service.
- [ ] Access controls set for required collaborators only.
- [ ] Secret rotation policy documented.
