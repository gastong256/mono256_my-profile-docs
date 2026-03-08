# Domain Model v0

## Model Intent

`v0` prioritizes delivery speed and observability for the generation pipeline.

## Entities

### users

Represents platform users identified primarily through GitHub identity.

Core role:

- Anchor account-level ownership and policy constraints.

Suggested fields:

- `id`
- `github_user_id`
- `email`
- `display_name`
- `created_at`
- `updated_at`

### oauth_connections

Stores provider connection metadata and credentials needed for orchestration.

Core role:

- Track whether a user has authorized GitHub and Vercel.

Suggested fields:

- `id`
- `user_id`
- `provider` (`github` | `vercel`)
- `provider_account_id`
- `access_token_encrypted`
- `refresh_token_encrypted` (nullable)
- `scopes`
- `connected_at`
- `revoked_at` (nullable)

### generation_requests

Represents each generation attempt and its lifecycle.

Core role:

- Persist user intent and end-to-end processing state.

Suggested fields:

- `id`
- `user_id`
- `status` (`pending` | `queued` | `running` | `succeeded` | `failed`)
- `payload_json`
- `failure_code` (nullable)
- `failure_message` (nullable)
- `created_at`
- `updated_at`

### generated_sites

Stores canonical output artifacts for successful generations.

Core role:

- Persist user-owned destination links.

Suggested fields:

- `id`
- `user_id`
- `generation_request_id`
- `github_repository_url`
- `vercel_project_id`
- `deployment_url`
- `created_at`

### audit_events

Append-only event log for operational visibility and traceability.

Core role:

- Provide timeline of important actions and state transitions.

Suggested fields:

- `id`
- `entity_type`
- `entity_id`
- `event_type`
- `event_payload_json`
- `created_at`

## Why Wizard Payload Is Stored in `generation_requests.payload_json`

Early-stage wizard fields are expected to evolve quickly (content selections, style options, repository choices). Storing payload as JSON in v0 provides:

- Faster iteration without repetitive schema migrations.
- Backward compatibility for earlier requests.
- Easier auditing of full request input.

Normalization can be introduced later when field stability is proven and query patterns justify dedicated columns or related tables.
