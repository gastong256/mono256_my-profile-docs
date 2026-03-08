# Template Strategy

## Decision

Use one template with three style variants, instead of maintaining three separate templates.

## Why This Is Better

### Lower Maintenance Cost

A single codebase means:

- one dependency graph
- one upgrade path
- one set of bug fixes
- fewer synchronization failures

### Consistent Feature Evolution

When adding or fixing core behavior (SEO, layout components, content model), changes are applied once and available to all style variants.

### Better Reliability in Generator Pipeline

Generation logic remains stable because the structural template contract is constant. Only style-level configuration changes.

### Faster Iteration

Product and design updates can ship without duplicating implementation across multiple templates.

### Cleaner User Mental Model

Users pick a style, not a separate product. This reinforces that output is the same maintainable project structure with visual variation.

## Implementation Direction

- Keep structural components shared.
- Drive visual differences via theme tokens, class variants, and content presets.
- Ensure generated code stays understandable for users who continue independently.
