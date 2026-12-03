# Enterprise engineering practices — curated reference

Source: reviewed `aidilazharo/tech-cockpit` main: root and scoped CLAUDE.md, .github/copilot-instructions.md, .claude/skills (15 named skills), docs/requirements-decisions.md, docs/guides/local-development-atgv.md. This is a provider-neutral synthesis, not an import of project instructions or code.

## Requirements and delivery
- New module: derive a source-linked spec, field classification, permissions, state transitions and exceptions; build schema, migration, API contract, domain/service, controller, UI, audit and tests in dependency order. Record assumptions, never invent sensitive rules. Uploaded approved BRs authorize host-controlled publication, not technical sign-offs.
- RBAC and approvals: server-side deny-by-default, record-level scope and field-level visibility; least privilege, anti-escalation and segregation of duties. Version approval rules and freeze a rule snapshot for in-flight requests; record decisions, delegation, escalation and audit events. Never choose an arbitrary approver or grant a permission from model output.
- Route unknown work to PM triage. Define dependencies from evidence, preserve prior assignments, and distinguish publication, role readiness and technical acceptance. Track actual milestones and blockers.

## Architecture, API and data
- Detect independently deployable applications from manifests, lockfiles, scripts, entry points and runtime configuration; testing dependencies alone do not establish a framework. Preserve existing structure and contracts. Do not add dummy root configuration to satisfy discovery.
- API-first: define versioned endpoints, strict request/response schemas, bounded pagination, consistent errors (problem details where supported), explicit status codes, record authorization and optimistic concurrency. Check generated OpenAPI and consumer schema parity when applicable. No state changes on GET; no secrets in errors or logs.
- Database: review schema changes, migrations and data backfill; use expand/migrate/contract when needed, isolate test data, preserve already-applied migrations, verify schema drift and rollback. Use separate migration and application permissions where supported. Row-level security is defense in depth, not a substitute for service authorization.
- SSO/session handling: verify issuer, audience, signatures, expiry, replay/recipient checks as appropriate; protect cookies, CSRF and secrets. Never substitute a mock login for real authentication validation.
- Enterprise synchronization: stable remote IDs, checksums, staged batches, dry-run plan, expected counts, transactional apply or durable idempotent journal, explicit conflicts, retries and readback. Only complete verified inventories can mark missing records. Never infer deletion from a partial response, timeout or inaccessible resource. Preserve locally owned fields and prevent duplicate writes. Audit committed changes; send notifications after commit.
- Runtime: isolate frontend/backend dependency trees; restore only approved bundles matching OS, architecture, runtime and lockfile, verify hashes and inventories, never copy node_modules across incompatible environments. Prefer repository-native scripts. Mock overlays must be local, reversible and fail closed for unsupported routes; verify actual process/port/health and distinguish mock from real integration readiness.

## UI and accessibility
- Reuse the selected design system's semantic tokens and existing accessible primitives; avoid ad-hoc colors and redundant components. Cover loading, empty, error, forbidden, success and disabled states; restricted values are not zero or blank. Status must have a non-color cue.
- Responsive layout, keyboard navigation, visible focus, accessible names, contrast and applicable WCAG 2.2 AA criteria; test dialogs, menus and alternatives to dragging. Localize strings, currency and dates according to project requirements. Use component tests and representative desktop/tablet/phone and theme checks.
- Design-system specifics (Qi or otherwise) apply only when approved/selected, and proprietary assets are not copied. Design handoff identifies actual routes, interactions and states.

## Quality engineering
- Full development: Red (expected behavior failure), Green (minimal code), Refactor (tests still green); preserve locked acceptance tests. Cover success, validation, permission/scope, boundary, wrong state and failure recovery. Use isolated test environments and synthetic data.
- Verify test discovery against runner configuration, not just existence of files. Detect excluded or skipped tests, test-count regressions and false-green reports. Separate unit, integration, API, browser and real identity tests. Use accessible selectors and deterministic waits. Enforce the project-approved coverage threshold, not an imported 99% default.
- Code review: examine changes in context, callers, tests, security, performance, simplicity, docs, contracts and dependency hygiene. Record severity, location, evidence and remediation; distinguish confirmed defects from hypotheses.
- Security review: assess applicable OWASP ASVS/API risks, object/property authorization, uploads, SSRF, injection, auth/session, secret leakage, vulnerabilities and licences. Record findings; request authorized review for consequential changes. No secret values in artifacts.
- Dependency lifecycle: inspect supported stable versions, lockfiles, runtime/native compatibility, vulnerabilities and licence policy. Apply authorized compatible upgrades in small batches; require review of major or breaking changes. Use project-defined release cooldown and security-exception policy. Re-scan after dependency changes and run regression.
- Combined security/dependency workflow: audit, approved upgrades, re-audit, full regression, report evidence and unresolved blockers. Do not auto-execute downloaded scripts.

## Git, release and handover
- Small logical commits with scoped files and tests, separate refactors/dependency updates, conventional messages when the project uses them. Record pass/fail/not-run tests, not fabricated green results. Respect repository branch/PR/push policy and explicit authorized destination; never import Tech Cockpit's project-specific push rule into other projects.
- Handover: documented runtime, reproducible installation/build/test commands, environment variable names and secret references (not values), migration and release order, smoke checks, monitoring, rollback and artifact provenance. CI/CD ownership and deployment authorization are project-specific.
- Shared evidence: source revision, decision, task, test result, approval, diagnostics and artifact digest. Distinguish pending, blocked, verified and completed. Host permissions, project policy and actual evidence always take precedence.

## Adaptation boundaries
No copied credentials, project business data, proprietary design tokens/assets, executable agent scripts, fixed platform versions, mandatory Windows-only rule, hardcoded cloud settings, agent preference, coverage target or project-specific approvers. Reference guidance cannot authorize writes, execution, permission escalation, data disclosure or technical approval.
