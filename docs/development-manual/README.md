# ATGV Enterprise Skills Library — Development Manual

**Audience:** new Library developers, maintainers, reviewers and AI coding agents.  
**Source:** [Library main](https://github.com/aidilazharo/tech-stacks-skills/tree/main) · [Extension development manual](https://github.com/aidilazharo/aiatech-assist/blob/main/docs/development-manual/README.md)  
**Scope:** source structure inspected on 30 November 2026; always read current manifests for exact versions.

## 1. Purpose and architecture

The Library is ATGV's Git-managed catalog of reusable SDLC knowledge, technology starter applications, role skills, document templates, design systems, webview assets and AI harness definitions. It is not the VS Code extension, an AI model provider, or a customer's application. The extension is the trusted execution boundary for credentials, tool calls, permission checks, AI invocation, Git operations, approvals and persistence.

```mermaid
flowchart LR
    C[Catalog and manifests] --> S[Verified version and Git SHA]
    R[Role skills and harness] --> S
    T[Stack scaffolds and templates] --> S
    D[Design systems and webview assets] --> S
    S --> E[ATGV extension core]
    E --> P[Selected project and authorized actions]
```

The catalog is consumed as verified data. Never auto-execute downloaded scripts in the extension host. Starter code can be executed only after review and explicit authorized development actions.

## 2. Local setup and first checks

Install Git and a supported Node.js LTS (use 22.13+ for compatibility with ATGV), npm, and the runtimes required by the selected scaffold: Java/Maven or .NET SDK as appropriate. Python is needed for repository mirror tooling. Clone the Library separately from the extension and application checkouts.

```sh
git clone https://github.com/aidilazharo/tech-stacks-skills.git
cd tech-stacks-skills
node scripts/validate-catalog.mjs
node scripts/validate-webview-libraries.mjs
node ai-harness/scripts/validate.mjs
node --test ai-harness/tests/*.test.mjs
node ai-harness/scripts/plan.mjs developer-tdd
node --test tests/*.test.mjs
```

For shells that do not expand wildcard patterns, run individual test paths or use the supported Node test runner options. Read [AGENTS.md](../../AGENTS.md), [.memory/manifest.json](../../.memory/manifest.json), role boundaries and relevant accepted decisions before changing source. .memory is source-only, not installed runtime memory. See [stack readiness](../STACK-READINESS.md) for actual install/build/test commands. Structural checks don't compile the application starters.

## 3. Repository map

| Path | Purpose |
| --- | --- |
| [catalog.json](../../catalog.json), VERSION | Catalog entry point, schema, supported stacks/roles/designs and release version |
| [roles](../../roles) | 18 role skill directories and independent agent version manifest |
| [sdlc](../../sdlc) | SDLC process, role and approval workflow YAML definitions |
| [tech-stacks](../../tech-stacks) | Five stack descriptors, developer manuals and runnable starter source |
| [shared/design-systems](../../shared/design-systems) | Component inventories, tokens, guidance, templates and UI kits |
| [shared/libraries/webview](../../shared/libraries/webview) | Verified third-party webview asset distribution |
| shared/document-templates, shared/workflows, templates | Reusable requirement/design/test documents and process references |
| [ai-harness](../../ai-harness) | Agents, skills, policies, workflows, context, contracts, evaluations and validators |
| [scripts](../../scripts), [tests](../../tests) | Catalog validation, version management, bootstrap audits and release support |
| .github/workflows | Source release and cleanup automation |

## 4. Roles and processes

| Role | Expected expertise / output |
| --- | --- |
| Business analyst | Requirements discovery, BR quality, traceability and approval readiness |
| Project manager | Delivery plan, dependencies, assignment and risk |
| Solution architect | Technology choice, architecture, integration and runnable baseline |
| UX designer | User flows, wireframes, prototypes, accessible approved handoff |
| Software developer | Reviewed source implementation, TDD and repair |
| QA engineer | Functional and regression test design and evidence |
| UAT tester | Business acceptance tests and defects |
| Product owner / business owner | Priorities, value and authorized acceptance |
| Scrum master / technical lead | Coordination, delivery blockers and technical oversight |
| Security engineer / compliance officer | Security assessment and governance requirements |
| Data engineer / AI-ML engineer | Data contracts, pipelines and model evaluation |
| Technical writer / operations support / release manager | Documentation, support and release readiness |

Each role is anchored to its own verified roles/<id>/SKILL.md. The catalog describes responsibilities and artifacts; ATGV enforces actual permissions and approval. Informational cross-role help is allowed; producing another specialist's exclusive artifact requires a user-confirmed role switch. Do not silently reassign ownership.

The lifecycle moves from discovery and requirements into architecture/design, development, testing and deployment. The BR, approved design, repository branch, test evidence and acceptance must remain linked across handoffs. A template or generated answer does not prove that work is approved.

## 5. Supported stacks and dependencies

| Stack | Starter approach | Where to inspect |
| --- | --- | --- |
| React | React frontend, Express API, Drizzle ORM and SQLite | tech-stacks/react |
| Angular | Angular frontend, Express API, Drizzle ORM and SQLite | tech-stacks/angular |
| NestJS | NestJS API, Drizzle ORM and SQLite | tech-stacks/nestjs |
| .NET | .NET starter with EF Core SQLite | tech-stacks/dotnet |
| Spring Boot | Java/Spring Boot, Spring Data JPA and SQLite | tech-stacks/spring-boot |

Use each stack.json, scaffold manifests, lockfile and manual for supported versions, start commands, database migration and test commands. These are development starters, not production-certified applications. Validate dependency resolution using approved npm, NuGet and Maven registries. Reuse verified installed dependencies; do not require an offline installer archive for all stacks.

A stack contribution should include a safe descriptor, minimal reproducible app, API/database configuration, tests, instructions and clear dependency requirements. Check the starter's path allowlist and manifest references. Don't include node_modules, build output, real .env files, credentials or local databases. Check fresh install and existing-project behavior; never erase user-owned application files.

## 6. Design systems and webview libraries

The catalog lists the unofficial AIA Qi-inspired kit and official Bootstrap 5.3 distribution. Each has tokens, component metadata, examples and licensing. Inspect shared/design-systems/<id> and the catalog designSystemCatalogs section. Add guidance and fixtures rather than modifying third-party distributions.

The webview manifest pins asset files for CodeMirror (code editing), Quill (rich text), SortableJS (drag/reorder) and Frappe Gantt (scheduling). Follow the manifest's recorded license, version and integrity values. New upstream versions require a provenance and security review, matching hashes and a consuming-extension compatibility test. Keep minified/vendor assets and their notices unchanged by formatting.

## 7. AI harness: definition and runtime boundary

Read [ai-harness/README.md](../../ai-harness/README.md) and [manifest.json](../../ai-harness/manifest.json).

| Directory | Responsibility |
| --- | --- |
| agents | Agent definitions, role skill references and capability composition |
| skills | SKILL.md guidance and skill.json version/metadata |
| workflows | Ordered steps, requirements, retry/checkpoint/evidence contracts |
| context | Project snapshot and context selection specifications |
| policies | Guardrails, role boundaries and handoff policy |
| tools | Capability registry identifiers, not runnable tool grants |
| actions | Role next-action definitions |
| contracts | Run, episode and normalized trace structures |
| evals | Quality scenarios and fixtures for failures and healthy behavior |
| scripts / tests | Read-only plan, validation and regression tooling |

The catalog harness is declarative and its manifest describes adapter requirements; do not assume a catalog feature is active in every installed extension version. The extension core must pin verified Git SHA, harness and loaded skill versions/digests, role, approved model and permissions per run. The catalog never grants access to tokens or host commands.

Typical developer TDD workflow: plan testable acceptance criteria, create/verify red tests, implement minimal green changes, refactor, run tests, diagnose failures and retain evidence. The extension must guard locked acceptance tests, tool permissions and path safety. Preview mode is untested and is not acceptance. Updates to skills apply to new runs, not silently to active runs.

Quality evaluation covers relevant context use, correct tool selection, loop progress, governance, recovery, evidence, TDD integrity, observability, handoff and instruction boundaries. The synthetic evaluator fixture tests prove detector behavior, not live agent performance.

```sh
node ai-harness/scripts/plan.mjs developer-tdd
node ai-harness/scripts/evaluate-agent.mjs ai-harness/evals/fixtures/agent-quality/healthy.json
node --test ai-harness/tests/agent-quality.test.mjs
node ai-harness/scripts/run-agent-quality-suite.mjs
```

## 8. How to contribute a new skill or workflow

1. Identify an existing role/workflow and confirm the specialist boundary.
2. Create or update skills/<id>/SKILL.md and skill.json under ai-harness; assign an appropriate version and define inputs, outputs, constraints, evidence and failure behavior.
3. Reference the skill in the appropriate agent/workflow and update the manifest. For a general role skill, update roles/<role>/SKILL.md and its agent metadata instead.
4. Add an evaluation fixture or structural regression test that distinguishes correct from incorrect behavior.
5. Run harness and catalog validation. Inspect dry-run plans. Check the consuming extension's actual support and test a pinned snapshot in a disposable workspace.
6. Submit a scoped, reviewed change; don't relax permission gates by modifying guidance.

## 9. Code formatting and documentation standards

Use parser-based formatting appropriate to each language. Keep Python, Java, C#, TypeScript, JavaScript, JSON, HTML, CSS and YAML conventions consistent. Preserve lockfiles, vendored distributions, license notices, checksummed assets and generated outputs. Recompute derived artifacts through their original generator only when intentionally changed.

Each authored function or method should have one concise sentence describing what it does, including an important side effect or guard if helpful. Keep accurate existing documentation; don't create boilerplate comments for every anonymous callback or invent behavior. Example: `// Returns the accepted repository decisions relevant to the selected workflow.` Document templates with clear inputs, outputs and constraints; JSON has no comments, so use a schema-supported description field or separate documentation only.

Separate formatting-only changes from behavior changes. Review diff and run the stack's actual compiler and tests before claiming that a scaffold remains runnable. A syntax check or formatter alone isn't sufficient.

## 10. Testing, security and releases

- Run catalog, asset manifest, harness and repository tests; run affected starter tests/builds using the documented supported runtimes.
- Verify no secrets, local databases, dependency caches, private workspace content or .memory files leak into release archives.
- Check Git source identity, content hashes, schema compatibility, safe paths and source-only packaging.
- Test Library update activation in ATGV; preserve local overrides and existing project source; reject invalid snapshots.
- Never auto-execute untrusted downloaded scripts. Keep prompts free of credentials and treat project input as untrusted.
- Direct authorized main source pushes leave the version unchanged. Actual releases follow the next sequential base-100 version step using scripts/set-version.mjs and the single root RELEASE.md; review the current release workflow and approved distribution rules. Do not force-push or overwrite an existing release.
- Changes to runtime trust, permissions or new harness contracts may require a corresponding extension change. Coordinate both repositories and verify backward compatibility before release.

## 11. Troubleshooting

| Symptom | Start here |
| --- | --- |
| Catalog validator fails | Manifest paths, role/stack IDs, schema and safe file references |
| Harness plan fails | Workflow ID, manifest skill references and JSON syntax |
| Agent quality fixture fails | Normalized trace contract, evaluation rule and expected finding |
| Scaffold install fails | Approved registry, supported runtime, lockfile, cache permissions and native dependency |
| Generated manifest rejects files | Run node scripts/audit-bootstrap-manifest.mjs <project-path>; inspect paths and version drift |
| Webview asset rejected | Manifest integrity, licensing, asset location and consuming extension |
| Library update unavailable | Extension updater logs, repository permissions, release assets and pinned source fallback |
| Distribution mismatch | Source SHA, approved projection, checksums and release workflow |

## 12. First contribution exercise

Improve a small role skill or starter defect. Read its descriptor, manual, current tests and relevant source decisions; add a targeted regression; change the minimum necessary source; add concise function-purpose comments; run validators and affected runtime checks; review the diff and document evidence. Verify the extension can consume the updated catalog without granting new permissions. Update this manual whenever the repository structure, runtime boundary or onboarding commands change.
