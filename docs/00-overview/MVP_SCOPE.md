# MVP Scope

## Scope Intent

This MVP proves end-to-end generation of a developer personal website with minimal platform surface area.

## In Scope

- Personal website for `mono256` in production.
- GitHub authentication and account linking.
- Vercel connection and project-level deployment permissions.
- Minimal generation wizard.
- Repository generation from template into user-owned GitHub account.
- Deployment trigger to Vercel.
- Final result page showing generation status and key links.

## Out of Scope

- In-platform editing interface.
- Redeploy action from the platform.
- Multi-site management.
- Traditional SaaS dashboard.
- Billing and subscription management.
- Custom domain automation.

## MVP Constraints

- One website per GitHub account.
- No redeploy from the platform after generation.
- No internal site lifecycle controls beyond status visibility.

## Acceptance Boundaries

A request is considered inside MVP only if it directly contributes to:

1. Account connection (GitHub + Vercel).
2. Site generation and deployment.
3. Final handoff to user ownership.

Anything that adds recurring platform management is deferred to post-MVP phases.
