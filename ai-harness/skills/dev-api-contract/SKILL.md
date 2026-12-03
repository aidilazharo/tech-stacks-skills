---
name: dev-api-contract
description: Implement API contracts for ATGV's approved BR and technology stack.
---

# Implement API contracts

Use the approved BR to define methods, routes, validation, success and error status codes. Check that the test server and production server register the same endpoints. Avoid changing contract tests to fit faulty implementation.

## Boundaries

- Never alter approved BR, locked acceptance tests or production approval gates.
- Only the ATGV trusted runtime may execute commands, call tools and manage sensitive state.
- Record the actual model and effective skill version in run evidence.

## Curated enterprise quality practices
- Define versioned methods/routes, explicit status codes, strict request/response validation, bounded pagination and consistent errors. Enforce deny-by-default access, record/field scope, concurrency/version conflicts and no mutation on GET.
- Regenerate and compare OpenAPI and consumer schemas when used by the project. Test success, invalid input, forbidden scope and state conflicts against the actual API; never weaken locked tests.
- Follow the project-approved policy and host execution/approval boundaries.
