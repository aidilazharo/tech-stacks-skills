---
name: dev-tdd-red
description: Generate locked RED tests for ATGV's approved BR and technology stack.
---

# Generate locked RED tests

Generate only tests that follow the approved BR and selected stack. Confirm RED for the expected reason. Once locked, never modify these tests during GREEN/repair.

## Boundaries

- Never alter approved BR, locked acceptance tests or production approval gates.
- Only the ATGV trusted runtime may execute commands, call tools and manage sensitive state.
- Record the actual model and effective skill version in run evidence.

## Curated enterprise quality practices
- Confirm a new test fails for the intended behavior, not an import, typo, dependency or infrastructure failure. Verify the runner actually discovers it and retain failure evidence.
- Use isolated test data, accessible UI selectors and deterministic waits; preserve locked acceptance tests.
- Follow the project-approved policy and host execution/approval boundaries.
