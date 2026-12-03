---
name: dev-tdd-plan
description: Plan approved acceptance criteria for ATGV's approved BR and technology stack.
---

# Plan approved acceptance criteria

Turn the approved BR into traceable, independently testable acceptance criteria. Preserve the original acceptance criteria and capture assumptions separately. Do not add unrelated scenarios.

## Boundaries

- Never alter approved BR, locked acceptance tests or production approval gates.
- Only the ATGV trusted runtime may execute commands, call tools and manage sensitive state.
- Record the actual model and effective skill version in run evidence.

## Curated enterprise quality practices
- Map every acceptance criterion to positive, negative, boundary, permission/scope, state-transition and recovery cases as relevant. Identify unit, integration, API and browser coverage and the project-defined coverage gate.
- Discover test runner patterns and configuration from each deployable application; verify planned test locations actually run. Separate mock evidence from live integration and identity tests.
- Follow the project-approved policy and host execution/approval boundaries.
