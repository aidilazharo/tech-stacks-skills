---
name: dev-tdd-green
description: Implement the passing code for ATGV's approved BR and technology stack.
---

# Implement the passing code

Implement the smallest correct change in an isolated worktree; verify the exact test target and real entry point; preserve last passing implementation and retest prior ACs.

## Boundaries

- Never alter approved BR, locked acceptance tests or production approval gates.
- Only the ATGV trusted runtime may execute commands, call tools and manage sensitive state.
- Record the actual model and effective skill version in run evidence.

## Curated enterprise quality practices
- Implement only the behavior needed for the verified failing test. Rerun its tests, including relevant denial and exception cases. Check actual API/consumer contract parity when applicable.
- Do not confuse successful mock or frontend preview with live integration, security or production readiness.
- Follow the project-approved policy and host execution/approval boundaries.
