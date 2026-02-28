# DOC-103: Capability Requirements Specification

## LLM Agent Unification Provider (LAUP)

**Document ID:** DOC-103
**Version:** 1.0.0
**Status:** Draft
**Date:** 2026-02-25
**Classification:** Internal — Phase 1 Requirements

---

## Table of Contents

1. [Overview](#1-overview)
   - 1.1 [Purpose](#11-purpose)
   - 1.2 [Scope](#12-scope)
   - 1.3 [How to Read This Document](#13-how-to-read-this-document)
   - 1.4 [Requirement Status Definitions](#14-requirement-status-definitions)
   - 1.5 [Relationship to Other Documents](#15-relationship-to-other-documents)
2. [Configuration Hub Requirements](#2-configuration-hub-requirements) (CONF-001 – CONF-020)
3. [Skill Library Requirements](#3-skill-library-requirements) (SKILL-001 – SKILL-015)
4. [Context and Memory Layer Requirements](#4-context-and-memory-layer-requirements) (MEM-001 – MEM-015)
5. [Permission and Safety Framework Requirements](#5-permission-and-safety-framework-requirements) (PERM-001 – PERM-020)
6. [Agent Orchestration and Handoff Requirements](#6-agent-orchestration-and-handoff-requirements) (HAND-001 – HAND-012)
7. [MCP Registry Requirements](#7-mcp-registry-requirements) (MCP-001 – MCP-010)
8. [Cost and Observability Requirements](#8-cost-and-observability-requirements) (COST-001 – COST-012)
9. [Requirements Traceability Matrix](#9-requirements-traceability-matrix)

---

## 1. Overview

### 1.1 Purpose

This Capability Requirements Specification (CRS) defines the enumerated, testable functional requirements for the LLM Agent Unification Provider (LAUP). LAUP is a middleware infrastructure layer designed to eliminate the configuration, context, skill, permission, and cost fragmentation that arises when development teams operate multiple LLM coding agents simultaneously.

As of early 2026, the nine major LLM coding tools in widespread use — Claude Code, GitHub Copilot, Gemini CLI, OpenCode, Cursor, Windsurf, Aider, Continue.dev, and Devin — each implement their own proprietary formats and models for project instructions, memory, skill extension, MCP registration, permission enforcement, and cost reporting. Developers running three or more of these tools in combination face a compounding maintenance burden: instruction files must be duplicated and manually synchronized, MCP servers must be registered once per tool, prompt libraries cannot be shared across tool boundaries, and no unified permission policy can be applied across the agent stack.

LAUP addresses these problems by operating as a trusted intermediary between development teams and their agent tooling. It provides a canonical data layer for configuration, skills, memory, permissions, MCP registrations, agent handoff packets, and observability data, and it propagates that canonical data to all registered downstream tools in their native formats.

This document provides the complete set of functional requirements for each of LAUP's seven capability areas. These requirements form the basis for acceptance testing, architecture design, and implementation planning.

### 1.2 Scope

This specification covers:

- **Configuration Hub** — canonical instruction management and multi-tool propagation
- **Skill Library** — portable prompt templates and slash command definitions
- **Context and Memory Layer** — persistent, scoped, cross-tool memory
- **Permission and Safety Framework** — unified allow/deny policy, audit logging, and emergency controls
- **Agent Orchestration and Handoff** — standardized context packet format and handoff protocol
- **MCP Registry** — single-registration MCP server management with credential security
- **Cost and Observability** — unified usage collection, cost attribution, and budget enforcement

This specification does not cover:

- Internal implementation architecture (addressed in phase-2-architecture documents)
- Deployment topology or infrastructure configuration (addressed in phase-4-operations documents)
- Governance policies for organizational use of LAUP (addressed in phase-5-governance documents)
- Model quality, evaluation, or benchmarking
- End-user interface design

### 1.3 How to Read This Document

Each capability area is introduced with a prose description of the problem domain, the current state of the ecosystem, and the design intent behind the requirements. Individual requirements follow in numbered sequence within the section.

Each requirement entry is structured as follows:

```text
**[ID]** [MUST/SHOULD/MAY] [normative statement]

**Rationale:** [explanation of why this requirement exists]

**Acceptance Criteria:** [specific, testable conditions that demonstrate the requirement is satisfied]
```

Requirements within a section are ordered from foundational (structural prerequisites) to derivative (behaviors that depend on earlier requirements). Readers implementing a subset of LAUP capabilities should begin with MUST requirements and treat SHOULD and MAY requirements as future-phase candidates.

Cross-references between requirements use the format `[ID]` inline. Where a requirement depends on another, the dependency is noted in the rationale or acceptance criteria.

### 1.4 Requirement Status Definitions

Requirements in this document use the following normative keywords, consistent with RFC 2119:

| Keyword | Definition |
|---------|-----------|
| **MUST** | The requirement is mandatory. The system cannot be considered compliant without satisfying this requirement. MUST requirements are the basis for Phase 1 acceptance testing. |
| **SHOULD** | The requirement is strongly recommended. Non-compliance must be accompanied by documented justification and a remediation timeline. SHOULD requirements are expected to be satisfied in Phase 1 unless blocked by dependency or resource constraints. |
| **MAY** | The requirement is optional. Implementing it is encouraged and may be deferred to a subsequent phase without justification. MAY requirements represent forward compatibility and extensibility provisions. |

All MUST requirements defined in this document must be satisfied before LAUP Phase 1 is declared production-ready. SHOULD requirements that are not satisfied at launch must appear in the Phase 1 open issues register with assigned owners.

### 1.5 Relationship to Other Documents

This document should be read in conjunction with:

- **DOC-100: Product Requirements Document** — defines business goals and high-level feature scope for LAUP
- **DOC-101: Stakeholder Requirements Specification** — defines the needs of developer, team lead, security, and platform operator personas
- **DOC-102: System Context and Boundary Definition** — defines the external interfaces and integration points LAUP must support
- **Phase 2 architecture documents** — translate these requirements into component designs and interface contracts

The source analysis document `llm-agent-ecosystem.md` (February 2026) provides the ecosystem context from which these requirements are derived. Structural hurdles and unsolved gaps identified in that analysis are mapped to requirements in the Requirements Traceability Matrix in Section 9.

---

## 2. Configuration Hub Requirements

### Background

The Configuration Hub is the foundational capability of LAUP. It solves the most immediately visible fragmentation problem: each LLM coding tool requires its own proprietary instruction file format, and there is currently no mechanism to maintain a single source of truth that automatically propagates to all tools in a team's stack.

As of early 2026, a developer using Claude Code, Cursor, and Gemini CLI simultaneously must maintain at minimum three separate instruction files — `CLAUDE.md`, `.cursorrules` or `.cursor/rules/*.mdc`, and `GEMINI.md` — with no shared schema, no import mechanism, and no synchronization. Adding Windsurf, Aider, GitHub Copilot, and OpenCode to the stack adds four more files. Any change to project conventions must be propagated manually across all seven, with no guarantee of consistency.

The Configuration Hub solves this by defining a **canonical instruction schema** — a structured, tool-agnostic representation of project instructions, behavioral rules, and contextual metadata — that serves as the single source of truth. LAUP translates this canonical representation into each tool's native format and propagates updates to all registered tool instances.

The canonical schema must be expressive enough to capture the semantics used by all supported tools, including Claude Code's hierarchical inheritance and `@file` includes, Cursor's MDC frontmatter fields (`description`, `globs`, `alwaysApply`), and Aider's YAML configuration keys. Where tool-specific semantics cannot be represented in a portable way, the schema must provide an escape hatch for tool-specific override sections.

The Configuration Hub also introduces scoping: instructions may be defined at the project, team, or organization level, with documented merge and override semantics. This enables platform operators to enforce organizational policies while allowing individual developers to customize their local behavior within permitted bounds.

---

**CONF-001** MUST define and maintain a canonical instruction schema that is tool-agnostic and version-controlled, capable of representing all instruction types and behavioral rules supported by the initially integrated tools.

**Rationale:** Without a canonical schema, LAUP cannot serve as a single source of truth. The schema is the data contract between LAUP's internal representation and its per-tool output renderers.

**Acceptance Criteria:**

- A published schema specification (JSON Schema or equivalent) exists for the canonical instruction format.
- The schema is assigned a semantic version number and that version is recorded in every document that conforms to it.
- The schema can represent, without loss of semantics, all instruction types present in a reference set of tool-specific files: a `CLAUDE.md` with `@file` includes, a `.cursor/rules/*.mdc` file with glob and `alwaysApply` frontmatter, a `.windsurfrules` file, a `GEMINI.md`, a `.github/copilot-instructions.md`, an `opencode.md`, and an `.aider.conf.yml`.
- A schema validation API endpoint accepts a candidate document and returns pass/fail with structured error messages.

---

**CONF-002** MUST implement a renderer for each supported tool that translates the canonical instruction schema into that tool's native format without loss of behavioral intent.

**Rationale:** Downstream tools cannot consume the canonical schema directly; they require their own native formats. LAUP must own the translation logic so that developers do not.

**Acceptance Criteria:**

- Renderers exist at Phase 1 launch for: Claude Code (`CLAUDE.md`), Cursor (`.cursorrules` and `.cursor/rules/*.mdc`), Windsurf (`.windsurfrules`), Gemini CLI (`GEMINI.md`), GitHub Copilot (`.github/copilot-instructions.md`), OpenCode (`opencode.md`), and Aider (`.aider.conf.yml`).
- Each renderer produces output that is accepted and correctly interpreted by the corresponding tool in integration tests.
- Round-trip testing demonstrates that a canonical document rendered to a tool-specific format and back-converted produces a semantically equivalent canonical document (no instruction loss).
- Renderer failures are logged with the canonical document ID, target tool, and structured error detail.

---

**CONF-003** MUST propagate updates to canonical instructions to all registered tool instances within 30 seconds of the update being committed.

**Rationale:** A synchronization lag greater than 30 seconds creates a window during which a developer's active tool is operating on stale instructions. This is particularly important for safety-relevant rules and after hotfix deployments of instruction changes.

**Acceptance Criteria:**

- Automated integration tests measure propagation latency from the moment a canonical instruction update is committed (write acknowledged) to the moment the rendered output file is written or API response is updated on all registered tool instances.
- The 95th-percentile propagation latency is 30 seconds or less in a test environment with up to 50 registered tools per project.
- If propagation to any tool exceeds 30 seconds, an event is emitted to the observability system with tool ID, document ID, and measured latency.
- The propagation latency SLO is displayed on the LAUP operator dashboard.

---

**CONF-004** MUST support three configuration scopes — project, team, and organization — with explicitly documented merge and override semantics.

**Rationale:** Organizations need to enforce baseline policies (org scope) while teams need project-specific customization (team scope) and individuals need local overrides (project scope). Without documented merge semantics, conflicts produce unpredictable behavior.

**Acceptance Criteria:**

- The scope hierarchy is: organization overrides are applied first, then team overrides, then project overrides, with project-scope values winning on conflict unless the higher scope marks a value as `locked`.
- A `locked` flag on any org-scope or team-scope field prevents lower-scope documents from overriding that field; attempts to override a locked field are rejected with a structured error.
- The merge algorithm is documented in the LAUP developer guide with worked examples covering: additive merge (non-conflicting keys from all scopes), conflict resolution (lower scope wins unless locked), and array handling (union vs. replacement configurable per field).
- An API endpoint accepts a project ID and returns the fully merged effective instruction document, with each field annotated by the scope from which it originated.

---

**CONF-005** MUST support hierarchical instruction inheritance within the project scope, consistent with Claude Code's parent-directory loading behavior, allowing instructions defined in parent directories to be inherited and overridden by child directories.

**Rationale:** Many codebases use monorepo layouts where subdirectories have different conventions than the root. Claude Code supports parent-directory `CLAUDE.md` loading; LAUP must preserve this behavior for teams migrating from Claude Code.

**Acceptance Criteria:**

- LAUP resolves instructions for a given working directory by traversing from the working directory to the project root and collecting all canonical instruction documents found.
- Closer-to-leaf instructions override farther-from-root instructions on conflict, following the same merge semantics as [CONF-004].
- Integration tests validate correct resolution for a monorepo with at minimum three levels of directory nesting.
- The resolved effective instruction document is reproducible: given the same directory and the same canonical documents, the output is identical.

---

**CONF-006** MUST support modular instruction composition using a canonical include or reference mechanism, equivalent in function to Claude Code's `@file` include syntax.

**Rationale:** Large instruction sets benefit from decomposition into reusable modules (e.g., a shared security rules module, a per-language style guide module). Without a composition mechanism, canonical documents become monolithic and difficult to maintain.

**Acceptance Criteria:**

- The canonical schema includes an `includes` field that accepts a list of references to other canonical instruction documents by their LAUP document ID or relative path.
- Circular include chains are detected and rejected with a structured error at document validation time.
- When a document is rendered to a tool's native format, all included content is inlined in the output (tools do not need to resolve includes themselves).
- Include depth is limited to a configurable maximum (default: 10 levels) to prevent runaway recursion.

---

**CONF-007** MUST support tool-specific override sections within the canonical schema that allow tool-specific configuration keys to be specified for tools whose semantics cannot be fully captured in the portable schema.

**Rationale:** Some tools have capabilities with no cross-tool equivalent (e.g., Cursor's MDC `alwaysApply` field, Aider's `--architect` model configuration). Rather than forcing lossy generalization, LAUP should allow targeted escape hatches.

**Acceptance Criteria:**

- The canonical schema includes a `toolOverrides` map keyed by tool identifier (e.g., `cursor`, `aider`, `claude-code`).
- Content in a tool's override section is merged into the rendered output for that tool only, without affecting other tools' rendered outputs.
- Override section content is validated against a per-tool override schema to catch malformed keys before propagation.
- An API endpoint reports all tool-specific override sections present in a given canonical document.

---

**CONF-008** MUST support Cursor's MDC format, including YAML frontmatter fields (`description`, `globs`, `alwaysApply`) and glob-based conditional application of rules.

**Rationale:** Cursor's MDC format is the most structurally distinct format in the supported tool set. Correct rendering requires preserving the conditional application semantics: rules with `globs` should only activate for files matching those patterns.

**Acceptance Criteria:**

- The Cursor renderer produces valid `.mdc` files with correct YAML frontmatter for all canonical rule documents.
- Rules marked with file-glob conditions in the canonical schema are rendered with the corresponding `globs` frontmatter field.
- Rules marked as always-active are rendered with `alwaysApply: true`.
- Integration tests confirm that a Cursor instance correctly applies glob-conditional rules only to matching files.

---

**CONF-009** MUST provide a CLI and API interface for creating, reading, updating, and deleting canonical instruction documents at all three scopes.

**Rationale:** LAUP must be operable both programmatically (for CI/CD integration) and interactively (for developers and administrators managing instructions directly).

**Acceptance Criteria:**

- A REST API provides endpoints for CRUD operations on canonical instruction documents, with scope specified as a path parameter or request body field.
- A LAUP CLI (command-line interface) wraps the REST API and is available as a standalone binary for macOS, Linux, and Windows.
- All API operations require authentication [see PERM-001]; all CLI operations support both interactive credential prompting and non-interactive token-based authentication.
- API responses for create and update operations include the resulting document ID, version number, scope, and propagation status.

---

**CONF-010** MUST support offline and graceful degradation mode, such that registered tools continue to operate with the last successfully propagated instructions if LAUP becomes unreachable.

**Rationale:** LAUP is a critical path dependency for all registered tools. An outage must not halt developer productivity. The last known-good instruction state should persist locally and remain in effect until connectivity is restored.

**Acceptance Criteria:**

- Each LAUP-managed tool integration caches the most recently propagated rendered instruction file locally on the developer's machine.
- When LAUP is unreachable for more than a configurable timeout (default: 60 seconds), the integration enters degraded mode and logs a warning.
- In degraded mode, the tool continues to operate using the cached instruction file; no instruction updates are applied until connectivity is restored.
- When connectivity is restored, the integration fetches the current canonical document, re-renders, and applies any updates that occurred during the outage.
- The developer is notified (via tool notification or terminal output) when entering and exiting degraded mode.

---

**CONF-011** MUST implement optimistic locking on canonical instruction documents to prevent lost-update conflicts when multiple actors edit the same document concurrently.

**Rationale:** In a team environment, multiple developers or automated systems may attempt to update the same canonical document simultaneously. Without concurrency control, later writes silently discard earlier writes.

**Acceptance Criteria:**

- Every canonical instruction document carries a monotonically increasing version number.
- Update API requests must include the current version number; if the version does not match the server's current version, the update is rejected with HTTP 409 Conflict and the current server version is returned.
- The LAUP CLI displays a human-readable conflict message and provides a `--force` flag for intentional overwrites (with confirmation prompt).
- Automated conflict resolution for additive changes (changes to non-overlapping fields) is SHOULD-level (see [CONF-019]).

---

**CONF-012** MUST maintain a full audit history of all changes to canonical instruction documents, recording the actor, timestamp, scope, document ID, and diff of each change.

**Rationale:** Teams need to understand when and why instructions changed, particularly when instruction changes affect agent behavior in production systems. Audit history is also required for compliance scenarios.

**Acceptance Criteria:**

- Every create, update, and delete operation on a canonical instruction document produces an immutable audit log entry.
- Each audit entry records: document ID, scope, actor identity (user or service account), timestamp (UTC, millisecond precision), operation type, and a structured diff of the changed fields.
- Audit history is queryable by document ID, actor, scope, and time range via the LAUP API.
- Audit log entries cannot be modified or deleted via any user-facing API; deletion requires a privileged administrative operation with its own audit entry.

---

**CONF-013** MUST support import of existing tool-specific instruction files to produce an initial canonical instruction document, enabling migration without requiring teams to rewrite their instructions from scratch.

**Rationale:** Teams adopting LAUP already have existing instruction files in each tool's native format. Requiring manual reentry of all instructions creates a prohibitive migration barrier.

**Acceptance Criteria:**

- The LAUP CLI provides an `import` command that accepts a tool identifier and a path to a tool-specific file and produces a canonical instruction document.
- Import is supported for all seven tool formats listed in [CONF-002].
- The importer preserves all instruction content that can be represented in the canonical schema; content in tool-specific override sections that has no canonical equivalent is placed in the `toolOverrides` section for that tool.
- Import produces a validation report listing: successfully mapped fields, fields placed in tool overrides, and fields that could not be mapped with an explanation.

---

**CONF-014** MUST propagate canonical instructions to tools via the tool's native integration mechanism, which may be file-system writes (for file-based tools), API calls (for tools with configuration APIs), or plugin/extension communication (for IDE-based tools).

**Rationale:** Different tools expect configuration updates via different channels. Claude Code reads files from disk; IDE-based tools may require extension APIs. LAUP must adapt to each tool's update mechanism rather than requiring tools to adapt to LAUP.

**Acceptance Criteria:**

- For file-based tools (Claude Code, Gemini CLI, Aider, OpenCode), LAUP writes the rendered instruction file to the correct location in the project directory.
- For IDE-based tools (Cursor, Windsurf, GitHub Copilot), LAUP communicates updates via the tool's extension API or by writing to the tool's expected file location.
- Each integration method is documented, including the required LAUP agent permissions on the developer's machine.
- Propagation failures (e.g., file write permission denied, API call rejected) are reported to the LAUP operator dashboard and the developer notification channel.

---

**CONF-015** MUST support selective propagation, allowing a canonical instruction update to be propagated to a subset of registered tools (e.g., only IDE tools, only CLI tools, or a named list).

**Rationale:** Some instruction updates are relevant only to certain tools (e.g., Cursor-specific UI behavior rules should not be propagated to Aider). Selective propagation reduces unnecessary churn and prevents tool-irrelevant content from appearing in rendered outputs.

**Acceptance Criteria:**

- Canonical instruction documents and individual rules within them may be tagged with a `targetTools` list specifying which tool identifiers should receive that content.
- Rules without a `targetTools` tag are propagated to all registered tools (universal rules).
- The propagation API accepts an optional `targetTools` parameter to override the document-level targeting for a specific propagation operation.
- Integration tests verify that a rule tagged `targetTools: [cursor]` appears in the Cursor rendered output and does not appear in the Claude Code or Aider rendered output.

---

**CONF-016** MUST support a preview mode that renders and displays the tool-specific output for any canonical document without writing it to disk or propagating it to registered tools.

**Rationale:** Before committing a change to canonical instructions, developers need to verify that the rendered output for each tool is correct. Preview mode enables safe review without side effects.

**Acceptance Criteria:**

- The LAUP CLI and API provide a preview operation that accepts a canonical document (draft or committed) and a tool identifier and returns the rendered tool-specific output as a string.
- Preview mode explicitly does not write files, call tool APIs, or create audit log entries.
- The CLI preview command supports a `--all-tools` flag that renders and displays the output for all registered tools in a paginated or file-output format.

---

**CONF-017** MUST support webhook or event subscription notifications to external systems when canonical instruction documents are created, updated, or deleted.

**Rationale:** CI/CD pipelines, change management systems, and automated testing frameworks need to react to instruction changes. Event notifications enable automation without polling.

**Acceptance Criteria:**

- LAUP supports webhook registration for document lifecycle events: `document.created`, `document.updated`, `document.deleted`, and `document.propagated`.
- Webhook payloads include: event type, document ID, scope, actor, timestamp, and (for update events) a summary diff.
- Failed webhook deliveries are retried with exponential backoff for up to 24 hours; persistent failures are logged and surfaced on the operator dashboard.
- Webhook endpoints must be HTTPS; HTTP endpoints are rejected.

---

**CONF-018** MUST validate canonical instruction documents against the canonical schema before accepting them and before propagating them to tools, and must reject documents that fail validation.

**Rationale:** Invalid canonical documents produce malformed tool-specific outputs that may break tool behavior. Validation at ingestion prevents invalid state from entering the system.

**Acceptance Criteria:**

- All create and update API requests undergo schema validation before the document is persisted.
- Validation errors are returned as structured error responses (not plain-text) with a list of failing fields, the validation rule violated, and a suggested correction where applicable.
- Schema validation is also performed at propagation time; if the stored document has become invalid due to a schema version upgrade, propagation is blocked and an alert is raised.
- Validation is executed in under 500 milliseconds for documents up to 100 KB in size.

---

**CONF-019** SHOULD support automatic merge of additive changes to canonical instruction documents, allowing concurrent non-conflicting edits by multiple actors to be merged without requiring manual conflict resolution.

**Rationale:** In active teams, multiple developers may update different sections of the same canonical document simultaneously. Requiring sequential writes creates a bottleneck; automatic merge of non-conflicting edits reduces friction.

**Acceptance Criteria:**

- When two concurrent updates affect non-overlapping fields, LAUP automatically merges them and produces a single result document.
- When two concurrent updates affect the same field with different values, the conflict is surfaced to the initiating actors for manual resolution (no silent overwrites).
- Merge history is recorded in the audit log, including both contributing update operations and the resulting merged document version.

---

**CONF-020** MAY support a dry-run propagation mode that simulates propagating a canonical document to all registered tools and reports what would change in each tool's rendered output, without actually writing any files or calling any APIs.

**Rationale:** For large teams with many registered tools, understanding the full impact of a canonical instruction change before applying it reduces the risk of unintended behavioral changes across the agent stack.

**Acceptance Criteria:**

- The LAUP API and CLI provide a `propagate --dry-run` operation that returns a per-tool diff of current rendered output versus new rendered output for a given canonical document.
- Dry-run results include: tool identifier, current rendered content hash, new rendered content hash, and a human-readable diff.
- Dry-run operations do not write files, call tool APIs, create audit log entries, or trigger webhooks.

---

## 3. Skill Library Requirements

### Background

Every major LLM coding tool provides some mechanism for reusable prompt templates — Claude Code's Markdown skill files invoked as slash commands, Cursor's Notepads referenced via `@NotepadName`, Devin's parameterizable Playbooks, Continue.dev's TypeScript slash command functions. These mechanisms are entirely proprietary; a skill crafted for Claude Code cannot be invoked in Cursor, and a Continue.dev Playbook cannot be imported into Aider.

Teams that invest in building a shared prompt library — templates for writing tests, generating commit messages, performing code review, setting up new services — must maintain separate, manually synchronized versions for each tool. This is not merely inconvenient; it creates divergence over time as tool-specific versions are updated independently.

The LAUP Skill Library solves this by defining a **portable skill schema** — a tool-agnostic representation of a reusable prompt template that can be compiled into the native invocation format of any supported tool. A skill defined once in the LAUP library becomes a slash command in Claude Code, a Notepad entry in Cursor, and a slash command function in Continue.dev, all from the same source.

The Skill Library also introduces a marketplace model: skills can be published, discovered, installed, and version-managed, enabling teams to share skills across projects and the broader community to publish open-source skill libraries.

---

**SKILL-001** MUST define a portable skill schema that represents a reusable prompt template in a tool-agnostic format, including at minimum: skill name, description, parameter definitions, prompt body, invocation trigger, and version.

**Rationale:** The portable schema is the foundation of the Skill Library. Without a common schema, skills cannot be rendered to tool-specific formats or versioned consistently.

**Acceptance Criteria:**

- A published schema specification exists for the portable skill format, with a semantic version number.
- The schema includes fields for: `id` (globally unique), `name` (human-readable), `description`, `version` (semver), `parameters` (list of typed, named parameters with optional defaults), `promptBody` (the template text with parameter placeholders), `invocationTrigger` (the slash command name or equivalent), and `targetTools` (optional list of tool identifiers).
- A schema validation API endpoint accepts a candidate skill document and returns pass/fail with structured error messages.
- Reference skill documents are provided in the LAUP documentation covering at minimum: a parameterized code-review skill, a commit-message generation skill, and a test-generation skill.

---

**SKILL-002** MUST implement skill renderers that compile a portable skill into the native invocation format of each supported tool at Phase 1 launch.

**Rationale:** Skills must actually be invocable in each tool; rendering to native format is what makes the portable schema practically useful.

**Acceptance Criteria:**

- Skill renderers exist at Phase 1 launch for: Claude Code (Markdown file in `~/.claude/skills/` named for the invocation trigger), Cursor (Notepad entry), and Continue.dev (slash command definition in `.continue/config.json`).
- Each renderer produces output that is accepted and correctly interpreted by the corresponding tool in integration tests.
- Skills rendered to Claude Code produce a working `/skill-name` invocation; skills rendered to Cursor produce a working `@NotepadName` reference; skills rendered to Continue.dev produce a working `/slash-command` invocation.
- Renderer failures are logged with the skill ID, target tool, and structured error detail.

---

**SKILL-003** MUST support semantic versioning (semver) for all skills, with independent version tracking for each skill in the library.

**Rationale:** Teams depend on specific skill behaviors. Version management allows teams to pin to a known-good version, review changelogs before upgrading, and roll back if an update introduces regressions.

**Acceptance Criteria:**

- Each skill has a version field conforming to the semver 2.0.0 specification (MAJOR.MINOR.PATCH).
- The Skill Library stores all published versions of a skill; no version is deleted from storage (deprecation is a metadata flag, not deletion).
- Projects and teams can pin to a specific version, a minor version range (e.g., `~1.2`), or the latest version of a skill.
- When a new skill version is published, LAUP notifies all projects pinned to a version range that includes the new version.

---

**SKILL-004** MUST support parameterized skill templates, allowing skills to define typed parameters with names, types, descriptions, and optional default values, and to reference those parameters in the prompt body using a documented placeholder syntax.

**Rationale:** Parameterized templates are what make skills reusable across contexts. A code-review skill, for example, might be parameterized on the programming language, the review focus area, or the output format.

**Acceptance Criteria:**

- The portable skill schema supports a `parameters` array where each entry specifies: `name`, `type` (string, integer, boolean, enum), `description`, `required` (boolean), and `defaultValue` (optional, must match type).
- The prompt body uses `{{parameterName}}` placeholder syntax (or an equivalent documented syntax) to reference parameters.
- At skill invocation time, LAUP substitutes parameter values into the prompt body before dispatching to the tool; unresolved required parameters produce a structured error.
- Skill renderers for tools that support native parameterization (e.g., Continue.dev Playbooks) use the tool's native parameter mechanism; for tools without native parameterization, parameters are collected before invocation and inlined into the prompt.

---

**SKILL-005** MUST provide a marketplace interface — accessible via the LAUP web UI and API — for publishing, discovering, browsing, and installing skills.

**Rationale:** The value of a shared skill format is amplified by a marketplace where teams and the community can share skills. Discovery is as important as portability.

**Acceptance Criteria:**

- The LAUP marketplace UI provides search by name, description, tag, author, and tool compatibility.
- Each marketplace listing displays: skill name, description, version history, author/publisher, installation count, tool compatibility badges, parameter documentation, and a preview of the prompt body.
- A `laup skill install <skill-id>[@version]` CLI command installs a skill from the marketplace to the specified project or team scope.
- A `laup skill publish` CLI command publishes a skill from the local filesystem to the marketplace, requiring authentication as the publisher.
- The marketplace API is publicly readable (discovery without authentication) and write-authenticated (publishing requires a LAUP account).

---

**SKILL-006** MUST make all installed skills invocable via slash command syntax in all supported tools that have a slash command UX primitive.

**Rationale:** The slash command is the universal skill invocation mechanism across the tool ecosystem. Making LAUP-installed skills available as slash commands ensures parity with the native skill experience in each tool.

**Acceptance Criteria:**

- After a skill is installed in a project, the skill's invocation trigger is available as a slash command (prefixed with `/`) in Claude Code and Continue.dev, and as an `@NotepadName` reference in Cursor.
- Invocation triggers do not conflict with built-in tool commands; LAUP detects and rejects skill names that would conflict with a tool's built-in commands for that tool.
- Slash commands are available without requiring the developer to manually edit any tool configuration file; LAUP handles propagation [see CONF-002, CONF-003].

---

**SKILL-007** MUST enforce skill namespace isolation between organizations to prevent skill ID collisions across tenants.

**Rationale:** In a multi-tenant platform, two organizations may independently create skills with the same name. Namespace isolation prevents cross-tenant conflicts and unintended skill shadowing.

**Acceptance Criteria:**

- All skill IDs in the marketplace are namespaced by organization identifier in the format `org-id/skill-name` or equivalent.
- Within a project, installed skills from different organizations can coexist without ID collision.
- When invoked, the skill resolver searches local project scope first, then team scope, then organization scope, then the marketplace, in that order.
- Namespace conflicts within a scope produce a structured error at install time, not at invocation time.

---

**SKILL-008** MUST support skill composition, allowing a skill to invoke or include other skills as sub-steps, building compound workflows from atomic skill units.

**Rationale:** Complex workflows (e.g., "review code, generate tests, write a PR description") are naturally decomposed into multiple skills. Composition avoids duplication and enables reuse of atomic skills within compound skills.

**Acceptance Criteria:**

- The portable skill schema supports an `includes` field listing other skill IDs whose prompt bodies are inlined or sequenced within the parent skill.
- The skill renderer resolves all included skills before rendering to a tool-specific format.
- Circular inclusion is detected and rejected at skill validation time.
- Composition depth is limited to a configurable maximum (default: 5 levels) to prevent runaway resolution.

---

**SKILL-009** MUST provide a testing framework that allows skill authors to define test cases with expected outputs and run those tests against a real tool backend before publishing to the marketplace.

**Rationale:** Skills that produce incorrect or harmful outputs should not be published. A testing framework raises the quality floor and gives authors confidence before publishing.

**Acceptance Criteria:**

- The portable skill schema supports a `tests` array where each entry specifies: a set of parameter values, an optional expected output regex or semantic assertion, and an optional expected tool invocation sequence.
- The `laup skill test` CLI command runs skill tests against a configured tool backend and reports pass/fail with actual vs. expected output.
- At publish time, LAUP reports whether the skill has associated tests and whether those tests passed; marketplace listings display a "tested" badge for skills with passing tests.

---

**SKILL-010** MUST support access control on skills, allowing skills to be scoped as public (marketplace-visible), organization-private (visible only within the publishing org), team-private, or project-private.

**Rationale:** Organizations may develop skills that encode proprietary workflows or sensitive context that should not be shared publicly. Access control enables safe internal skill development alongside public marketplace participation.

**Acceptance Criteria:**

- Each skill has a `visibility` field with values: `public`, `org-private`, `team-private`, `project-private`.
- The marketplace returns only skills with `visibility: public` to unauthenticated API calls and cross-organization authenticated calls.
- Org-private skills are visible and installable only by authenticated members of the publishing organization.
- Changing a skill's visibility from a more restrictive to a less restrictive value (e.g., `org-private` to `public`) requires confirmation and generates an audit log entry [CONF-012].

---

**SKILL-011** MUST record an immutable installation and usage history for each skill, tracking which projects installed which version, when, and by whom.

**Rationale:** Installation history supports impact analysis (understanding which projects would be affected by a skill deprecation), license compliance, and security response (identifying which projects used a skill that was later found to be harmful).

**Acceptance Criteria:**

- Every `laup skill install` operation creates an immutable installation record with: skill ID, version, project/team/org scope, actor, and timestamp.
- The LAUP API provides an endpoint that returns all projects where a given skill is installed, filterable by version.
- Installation records are retained for at least 24 months.

---

**SKILL-012** MUST support skill deprecation, allowing skill authors to mark a version or an entire skill as deprecated with a deprecation message and an optional replacement skill ID.

**Rationale:** Skills evolve; older versions need to be retired without breaking existing users immediately. Deprecation provides a graceful sunset path.

**Acceptance Criteria:**

- Skill authors can mark a specific version or all versions of a skill as deprecated via the LAUP API or CLI.
- Projects using a deprecated skill receive a deprecation notice on the LAUP developer dashboard and via the notification channel.
- Deprecated skills continue to function until explicitly uninstalled; deprecation does not automatically remove the skill.
- If a `replacementSkillId` is provided in the deprecation metadata, the deprecation notice includes an upgrade path.

---

**SKILL-013** SHOULD support skill analytics for marketplace-published skills, providing authors with aggregate data on installation counts, invocation frequency, and parameter usage patterns.

**Rationale:** Analytics help skill authors understand which skills are valuable, which parameters are commonly used (suggesting they should have better defaults), and which skills are underperforming.

**Acceptance Criteria:**

- The marketplace author dashboard displays aggregate (non-identifying) metrics per skill: total installations, active installations by version, invocation count over rolling 30/90-day windows, and most-used parameter combinations.
- Analytics data is aggregated and anonymized; individual developer or project data is not exposed to skill authors.
- Analytics are updated with at most 24-hour lag.

---

**SKILL-014** SHOULD support a skill pipeline mode that allows a sequence of skills to be chained and executed in order, with the output of each skill available as input to the next.

**Rationale:** Many development workflows are naturally sequential: analyze code, then generate a fix, then write a test, then write a PR description. A pipeline mode makes this orchestration declarative.

**Acceptance Criteria:**

- The portable skill schema supports a `pipeline` field that defines an ordered list of skill invocation steps with parameter bindings.
- Output from step N can be bound to a parameter of step N+1 using a documented binding expression.
- Pipeline execution is atomic in the sense that failure at any step halts the pipeline and reports which step failed and why.

---

**SKILL-015** MAY support a visual skill builder UI that allows non-technical team members to create parameterized skill templates through a form-based interface without writing the portable skill schema directly.

**Rationale:** Skill authorship should not require knowledge of the portable skill schema format. A visual builder lowers the barrier to skill creation for prompt engineers and domain experts.

**Acceptance Criteria:**

- The visual builder UI provides form fields for all required and optional skill schema fields, with input validation and inline help text.
- Skills created in the visual builder are stored as standard portable skill schema documents and are interoperable with CLI-created skills.
- The visual builder allows preview of the rendered prompt body with sample parameter values substituted.

---

## 4. Context and Memory Layer Requirements

### Background

Memory is among the most consequential capability gaps in the current LLM coding tool ecosystem. Most tools treat every new chat session as a blank slate: architectural decisions made in yesterday's session, debugging discoveries from last week, and team conventions accumulated over months are lost unless the developer manually reloads context at the start of each session.

The tools that do offer memory — Devin's Knowledge Base, Windsurf's Memories feature, Claude Code's auto-memory hooks — are entirely siloed. Knowledge accumulated in Devin is not available to Claude Code; facts stored in Claude Code's `MEMORY.md` files are invisible to Cursor.

Beyond within-tool silos, there is no mechanism to share a memory store across tools. A developer who uses Claude Code for complex refactoring and Cursor for quick edits accumulates separate, inconsistent knowledge bases in each tool. When the team onboards a new developer, there is no unified source from which to bootstrap their context.

The LAUP Context and Memory Layer solves this by providing a centralized, scoped, semantically queryable memory store that all registered tools can read from and write to. It supports three memory scopes — session (ephemeral, for within-session context), project (persists for the life of a project), and organizational (persists across projects, encoding company-wide conventions and knowledge) — and it integrates with established memory patterns from Mem0 and Zep.

---

**MEM-001** MUST support three memory scopes with clearly defined persistence and visibility semantics: session scope (ephemeral, visible only within the current agent session), project scope (persists for the life of the project, visible to all agents working on the project), and organizational scope (persists indefinitely, visible to all agents across all projects within the organization).

**Rationale:** Not all memory is equally persistent or broadly applicable. A debugging observation from one session should not pollute the org-wide knowledge base; a critical architectural decision should be available to all tools working on the project.

**Acceptance Criteria:**

- Session-scope memories are automatically deleted at the end of the agent session that created them, or after a configurable TTL (default: 24 hours), whichever comes first.
- Project-scope memories persist until explicitly deleted or the project is archived.
- Org-scope memories persist until explicitly deleted by an authorized administrator.
- When an agent queries for memories, results are returned from all scopes that the agent has access to, with the scope of each result indicated in the response.
- An agent writing a memory must specify the target scope; the default scope is project.

---

**MEM-002** MUST support semantic retrieval of memories, enabling agents to query the memory store using natural language queries and receive the most relevant stored memories ranked by semantic similarity.

**Rationale:** Agents need to retrieve memories that are conceptually relevant to the current task, not just memories that match exact keywords. Semantic retrieval is the mechanism by which accumulated knowledge is surfaced at the right moment.

**Acceptance Criteria:**

- The memory API provides a `search` endpoint that accepts a natural language query string and returns a ranked list of memories with similarity scores.
- Semantic search uses vector embedding over stored memory text; the embedding model is configurable.
- Search results can be filtered by scope, tag, source tool, and date range.
- Search latency is under 500 milliseconds at the 95th percentile for memory stores containing up to 100,000 entries.
- The top-K parameter (number of results returned) is configurable by the caller, with a default of 10 and a maximum of 100.

---

**MEM-003** MUST support exact key lookup of memories, enabling agents and users to retrieve a specific memory by its unique ID or by an explicit key defined at write time.

**Rationale:** Some memory entries represent structured facts (API keys stored in project memory, architectural decisions with canonical identifiers) that should be retrievable deterministically, without semantic approximation.

**Acceptance Criteria:**

- Each memory entry has a system-generated unique ID assigned at write time.
- Memory entries may optionally be assigned a human-readable key at write time; keys must be unique within their scope.
- The memory API provides a `get` endpoint that accepts either an ID or a key and returns the exact matching entry.
- Exact key lookup latency is under 50 milliseconds at the 99th percentile.

---

**MEM-004** MUST support cross-tool context sharing, such that a memory written by one registered tool (e.g., Claude Code) is immediately available for retrieval by any other registered tool (e.g., Cursor) with access to the same scope.

**Rationale:** Cross-tool memory sharing is the primary mechanism by which context accumulated in one tool benefits other tools. Without this, the memory layer merely replicates existing within-tool silos.

**Acceptance Criteria:**

- A memory written by Tool A is available for retrieval by Tool B within 5 seconds of the write being acknowledged.
- Integration tests confirm that a memory written during a Claude Code session is retrievable from a Cursor session on the same project within the propagation window.
- The memory store does not require tool-specific adapters; all tools access the same API.
- The source tool identifier is recorded for each memory entry and is included in retrieval responses.

---

**MEM-005** MUST be compatible with Mem0 integration patterns, supporting at minimum the Mem0 Python SDK and REST API call signatures for memory add, search, and delete operations.

**Rationale:** Mem0 is an established memory layer used by many LLM application developers. Compatibility allows teams already using Mem0 to migrate to or integrate with LAUP without rewriting their memory access code.

**Acceptance Criteria:**

- The LAUP memory API provides endpoints that accept the same request shapes as Mem0's `add`, `search`, `get`, `update`, and `delete` operations.
- A Mem0-compatible adapter is provided in the LAUP Python SDK.
- Teams using Mem0 SDK calls can point to the LAUP memory endpoint with a configuration change and no code changes.
- LAUP memory behavior for edge cases (e.g., duplicate adds, empty queries) matches documented Mem0 behavior or the divergence is explicitly documented.

---

**MEM-006** MUST be compatible with Zep integration patterns, supporting at minimum Zep's memory session model and its `add_memory`, `search_memory`, and `get_memory` API patterns.

**Rationale:** Zep is widely used for long-term memory in enterprise LLM applications. Zep compatibility broadens LAUP's addressable integrations and eases enterprise adoption.

**Acceptance Criteria:**

- The LAUP memory API maps Zep's session-based memory model to LAUP's session scope.
- A Zep-compatible adapter is provided in the LAUP Python SDK.
- Teams using Zep SDK calls can point to the LAUP memory endpoint with a configuration change and no code changes.
- LAUP memory behavior for Zep-equivalent operations is documented, with divergences from Zep's behavior called out explicitly.

---

**MEM-007** MUST support automatic memory extraction, where LAUP agents analyze session transcripts or tool outputs to identify facts worth persisting and write them to the appropriate scope without requiring explicit developer action.

**Rationale:** Requiring developers to manually write memories defeats the purpose of automated context accumulation. Automatic extraction is what enables the memory layer to grow passively as developers work.

**Acceptance Criteria:**

- LAUP provides a configurable extraction pipeline that processes session transcripts at session end (or at configurable intervals during long sessions).
- The extraction pipeline identifies candidate facts for persistence based on configurable heuristics (e.g., architectural decisions, discovered constraints, team conventions, debugging outcomes).
- Extracted memories are classified with a confidence score; only memories above a configurable confidence threshold are automatically written.
- Developers can review, approve, edit, or reject automatically extracted memories via the LAUP developer dashboard before they are persisted (this review step is configurable — off by default for speed, optional for caution).

---

**MEM-008** MUST support memory tagging and categorization, allowing memories to be labeled with structured tags (e.g., `type:architectural-decision`, `language:python`, `component:auth-service`) that enable filtered retrieval.

**Rationale:** As memory stores grow, unfiltered semantic search becomes noisy. Tags allow agents to narrow retrieval to memories relevant to the current context dimension.

**Acceptance Criteria:**

- Memory write operations accept an optional `tags` array with string values.
- Memory search and list operations accept an optional `tags` filter that restricts results to entries with all specified tags (AND semantics by default, configurable to OR).
- Tags are indexed for efficient filtering; tag-filtered search latency meets the same SLO as [MEM-002].
- A `laup memory tags list` CLI command returns all tags in use within a given scope with occurrence counts.

---

**MEM-009** MUST enforce access control on memory entries, ensuring that project-scope memories are accessible only to agents with access to that project, org-scope memories are accessible only to authenticated members of the organization, and session-scope memories are accessible only within the originating session.

**Rationale:** Memory entries may contain sensitive information (architectural constraints, discovered credentials, proprietary design decisions). Without access control, the memory layer becomes a data exfiltration vector.

**Acceptance Criteria:**

- All memory API requests require authentication [see PERM-001].
- Project-scope memory reads and writes require the requesting identity to have at minimum read or write access to the project [see PERM-003].
- Org-scope memory reads require organization membership; writes require a configurable minimum role (default: team-lead or higher).
- Session-scope memories created by one session are not readable by any other session, even sessions from the same developer on the same project.
- Unauthorized memory access attempts are logged as permission denial events [PERM-005].

---

**MEM-010** MUST support bulk export of memory entries in a portable, machine-readable format (JSON and CSV), including all metadata fields (ID, key, scope, tags, source tool, creation timestamp, last-accessed timestamp).

**Rationale:** Teams need to export memory data for backup, auditing, migration to other systems, or compliance reporting.

**Acceptance Criteria:**

- The LAUP API provides a bulk export endpoint that returns all memories in a specified scope in JSON format.
- The LAUP CLI provides a `laup memory export` command that writes the export to a local file.
- Export supports filtering by scope, tags, source tool, and date range.
- Exports include all metadata fields listed in the requirement statement.
- Large exports (>10,000 entries) are returned as paginated responses or streamed to a file rather than returned in a single response body.

---

**MEM-011** MUST support memory conflict resolution when two tools attempt to write memories with the same key simultaneously, with configurable resolution strategies: last-write-wins, first-write-wins, or manual review queue.

**Rationale:** Concurrent writes to the same memory key from different tools can produce inconsistent state. Explicit resolution strategies prevent silent data loss.

**Acceptance Criteria:**

- The conflict resolution strategy is configurable per scope (organization sets the strategy for org-scope; project admins set the strategy for project-scope).
- For last-write-wins: the most recent write by timestamp overwrites the previous value; the overwritten value is preserved in audit history.
- For first-write-wins: subsequent writes to an existing key are rejected with a structured error until the existing entry is explicitly deleted.
- For manual review queue: conflicting writes are held in a pending queue and surfaced to authorized reviewers via the LAUP dashboard before either is committed.

---

**MEM-012** MUST record an audit trail for memory write, update, and delete operations, including the actor, tool, scope, key/ID, timestamp, and (for updates) the previous and new values.

**Rationale:** Memory is an active part of agent behavior; changes to the memory store can affect how agents respond to future queries. An audit trail enables investigation of unexpected agent behavior.

**Acceptance Criteria:**

- Every memory write, update, and delete operation produces an immutable audit log entry with the fields listed in the requirement statement.
- Audit entries for memory operations are queryable via the same audit API as configuration audit entries [CONF-012].
- Memory audit log entries cannot be modified or deleted via user-facing APIs.

---

**MEM-013** SHOULD support memory summarization, where LAUP periodically compresses older memories within a scope into a more compact summary representation to manage storage growth and retrieval noise.

**Rationale:** Memory stores that grow without bound become expensive to store and slow to search. Periodic summarization maintains a tractable store size while preserving the semantic content of historical entries.

**Acceptance Criteria:**

- Memory summarization runs on a configurable schedule (default: weekly for project scope, monthly for org scope).
- Summarization preserves the semantic content of the summarized entries; the summary is stored as a new memory entry with a reference to the summarized entry IDs.
- The original entries are archived (not deleted) and remain accessible via exact ID lookup for auditability.
- Summarization can be triggered manually by a project administrator via the LAUP API or CLI.

---

**MEM-014** SHOULD support memory relevance scoring over time, decaying the retrieval weight of memories that have not been accessed recently, so that stale memories do not dominate search results.

**Rationale:** A memory that was relevant six months ago may be outdated today. Time-decay ensures that recent, frequently accessed memories surface ahead of stale ones.

**Acceptance Criteria:**

- The semantic search endpoint [MEM-002] applies a configurable time-decay factor to relevance scores, reducing the effective score of memories that have not been accessed within a configurable window (default: 90 days).
- Time-decay is applied multiplicatively to the base semantic similarity score, not as a hard cutoff.
- Time-decay parameters (decay function, half-life) are configurable per scope.
- Developers can disable time-decay for a search query by passing a `noDecay: true` flag.

---

**MEM-015** MAY support integration with external knowledge bases (e.g., Confluence, Notion, GitHub wikis) as read-only memory sources, allowing agents to query external organizational knowledge as part of the LAUP memory layer.

**Rationale:** Organizations accumulate knowledge in existing documentation systems. Integrating these as read-only memory sources allows agents to benefit from existing knowledge without requiring migration.

**Acceptance Criteria:**

- LAUP supports at minimum one external knowledge base integration at Phase 1 (Confluence or Notion, to be determined based on adoption data).
- External knowledge base entries are returned in memory search results alongside LAUP-native entries, with source system identified in the response.
- External knowledge base integrations are read-only; LAUP does not write back to external systems.
- External knowledge base sync runs on a configurable schedule (default: hourly) to keep the index current.

---

## 5. Permission and Safety Framework Requirements

### Background

The permission and safety landscape across the LLM coding tool ecosystem is deeply uneven. Only two of the nine major tools provide meaningful safety infrastructure: Claude Code (per-tool allow/deny lists, three permission modes, and a hook system with veto capability) and Devin (human-in-the-loop approval gates, full audit logs, and SSO). The remaining seven tools — GitHub Copilot, Gemini CLI, OpenCode, Cursor, Windsurf, Aider, and Continue.dev — provide no meaningful per-tool permission controls, relying instead on model judgment.

This creates a serious problem for organizations with security or compliance requirements. A team that wants to prevent all agents from pushing directly to the `main` branch, or from calling external APIs without explicit approval, or from reading files outside a specified directory, must configure this separately in each tool — and for most tools, no such configuration exists at all.

LAUP addresses this by providing a unified Permission and Safety Framework that operates below the level of individual tools. Permission rules are defined once in LAUP's canonical policy format and enforced at the LAUP integration layer, intercepting tool actions before they reach external systems. This means that even tools with no native permission system can be brought under a consistent safety posture.

The framework must support the full range of organizational safety needs: from simple allow/deny lists for specific tool capabilities, to complex conditional rules based on actor identity, project, and time of day, to emergency kill-switch deployment that can halt all agent activity across all tools within seconds.

---

**PERM-001** MUST require authenticated identity for all LAUP API requests, supporting at minimum: API key authentication for service-to-service calls, OAuth 2.0 / OIDC for human user sessions, and SSO integration for enterprise deployments.

**Rationale:** Every permission and safety decision depends on knowing who the requesting actor is. Unauthenticated requests cannot be attributed, audited, or policy-evaluated.

**Acceptance Criteria:**

- All LAUP REST API endpoints reject unauthenticated requests with HTTP 401.
- API key authentication is supported for non-interactive (CI/CD, service account) use cases.
- OAuth 2.0 / OIDC is supported for interactive human sessions, with support for at minimum Google, GitHub, and Microsoft identity providers.
- Enterprise SAML 2.0 SSO integration is supported; SSO configuration is per-organization.
- Token expiry, rotation, and revocation are supported; revoked tokens are rejected within 60 seconds of revocation.

---

**PERM-002** MUST support definition of allow/deny rules in a canonical policy format that applies uniformly across all registered tools, independent of each tool's native permission model.

**Rationale:** The core promise of the Permission Framework is a single policy that governs all tools. Rules defined in LAUP's policy format must be enforced by the LAUP integration layer regardless of whether the underlying tool has any native permission controls.

**Acceptance Criteria:**

- A published canonical policy schema defines allow/deny rules with fields: `effect` (allow/deny), `action` (the tool capability or operation being controlled), `resource` (the target of the action, with glob pattern support), `condition` (optional conditional expression), and `scope` (org/team/project).
- Rules are evaluated by the LAUP integration agent that intercepts tool actions; rules are not dependent on the tool's native enforcement.
- Integration tests demonstrate that a `deny` rule for `git:push` prevents any registered tool from pushing to the configured branch, even for tools with no native git permission controls.
- Policy evaluation is performed before the action is dispatched; denied actions never reach the external system.

---

**PERM-003** MUST support role-based access control (RBAC) with at minimum the following built-in roles: `developer` (standard tool usage), `team-lead` (team configuration management), `security-admin` (policy management, audit access), and `platform-admin` (full platform access).

**Rationale:** Different actors have different authority levels. RBAC enables least-privilege assignment, reducing the blast radius of compromised credentials.

**Acceptance Criteria:**

- The four built-in roles are defined in the LAUP platform with documented capability sets for each role.
- Role assignments are per-scope: a user may be a `developer` in one project and a `team-lead` in another.
- Custom roles can be defined by `platform-admin` users as composites of capability sets.
- Role assignments are recorded in the audit log [PERM-005].
- Capability sets for each built-in role are documented in the LAUP security reference guide.

---

**PERM-004** MUST evaluate permission rules in a documented priority order and must consistently apply either fail-closed (deny by default) or fail-open (allow by default) behavior based on a configurable organization-level setting.

**Rationale:** Inconsistent or ambiguous rule evaluation creates unpredictable safety behavior. The fail-closed/fail-open choice is a fundamental security posture decision that must be explicit and consistent.

**Acceptance Criteria:**

- Rule evaluation priority is: explicit deny rules take precedence over explicit allow rules within the same scope; lower-scope rules take precedence over higher-scope rules for allow decisions; higher-scope explicit deny rules take precedence over lower-scope allow rules (configurable).
- The fail-closed/fail-open default is set at the organization level; the default is fail-closed (deny if no rule matches).
- The organization's fail-closed/fail-open setting is displayed prominently in the LAUP security dashboard.
- Integration tests verify that an action with no matching rule results in the configured default (deny for fail-closed organizations).

---

**PERM-005** MUST produce an immutable audit log entry for every permission evaluation, recording: the requesting actor, the action being evaluated, the resource, the matched rule (or "no match"), the evaluation result (allow/deny), the timestamp, and the tool identifier.

**Rationale:** Audit logs are the foundation of security investigation and compliance reporting. Every permission decision must be attributable, timestamped, and immutable.

**Acceptance Criteria:**

- Every permission evaluation — whether the result is allow or deny — produces an audit log entry with all fields listed in the requirement statement.
- Audit entries are written before the action is dispatched (for allow) or blocked (for deny); the action does not proceed until the audit entry is confirmed written.
- Audit logs are stored in an append-only store; no user-facing API allows modification or deletion of audit entries.
- Audit entries are queryable by actor, action type, resource, tool, result, and time range.
- Audit log query latency is under 2 seconds for queries spanning up to 90 days of history.

---

**PERM-006** MUST support emergency kill-switch deployment that halts all agent actions across all registered tools within 30 seconds of activation.

**Rationale:** When a security incident is detected — a compromised API key, a runaway agent, an unintended destructive action — the platform must provide an immediate global halt mechanism. Thirty seconds is the maximum acceptable window for harmful actions to continue after an incident is declared.

**Acceptance Criteria:**

- A `laup kill-switch activate` CLI command and a prominent button in the LAUP security dashboard activate the emergency kill-switch.
- Within 30 seconds of activation, all agent actions across all registered tools are blocked; no new tool actions are dispatched.
- The kill-switch blocks at the LAUP integration layer; tools may continue to operate locally (e.g., displaying responses) but cannot dispatch new external actions.
- The kill-switch state is scoped: global (all tools, all projects), organization (all projects in an org), or project (a specific project).
- Kill-switch activation and deactivation are recorded in the audit log with the activating actor, scope, timestamp, and stated reason.
- Deactivation requires a `platform-admin` or `security-admin` role and produces a confirmation prompt.

---

**PERM-007** MUST support conditional permission rules that evaluate context-dependent conditions before allowing or denying an action, including at minimum: actor role, time of day/week, project identifier, target branch or resource pattern, and source tool.

**Rationale:** Static allow/deny rules are insufficient for nuanced security policies. Many real-world requirements are conditional: allow pushes to feature branches but not `main`, allow destructive operations only during business hours, deny certain actions when invoked from less-trusted tools.

**Acceptance Criteria:**

- The canonical policy schema supports a `condition` field with a documented expression language that can reference: `actor.role`, `actor.id`, `request.time` (datetime), `resource.path` (glob-matchable), `resource.branch` (for git operations), `request.tool` (tool identifier).
- Conditions are evaluated as boolean expressions; only rules where the condition evaluates to true are applied to the evaluation.
- A condition syntax validator is provided in the LAUP CLI and API.
- Integration tests demonstrate at minimum: a time-conditional deny rule that blocks actions outside business hours, and a branch-conditional deny rule that blocks pushes to `main` while allowing pushes to `feature/*`.

---

**PERM-008** MUST support human-in-the-loop approval gates for designated high-risk actions, requiring explicit human approval before the action proceeds.

**Rationale:** Some actions (e.g., merging a PR, deploying to production, deleting a database record) are consequential enough that automation without a human checkpoint is unacceptable. Approval gates provide a structured pause for human review.

**Acceptance Criteria:**

- The canonical policy schema supports an `approval` effect that places a pending action in an approval queue rather than immediately allowing or denying it.
- Approval requests are surfaced to designated approvers via the LAUP dashboard and configurable notification channels (email, Slack).
- Approvers can approve, deny, or request modification of the pending action via the dashboard or notification channel response.
- If an approval request is not acted upon within a configurable timeout (default: 4 hours), the action is automatically denied.
- Approval requests, approver decisions, and timeouts are all recorded in the audit log.

---

**PERM-009** MUST support pre-action and post-action hooks that allow custom validation logic to be executed before and after tool actions, with the ability to veto the action from a pre-action hook.

**Rationale:** Claude Code's `PreToolUse` and `PostToolUse` hook system is one of the most powerful safety mechanisms in the ecosystem. LAUP should provide an equivalent mechanism that applies across all tools, not just Claude Code.

**Acceptance Criteria:**

- LAUP supports registration of pre-action hooks that receive a structured description of the pending action and can return `allow`, `deny`, or `modify` (with a modified action payload).
- LAUP supports registration of post-action hooks that receive a structured description of the completed action and its result for logging, analysis, or compensating actions.
- Hooks are defined as HTTP webhooks or LAUP-native function definitions in the canonical policy format.
- Pre-action hook execution adds at most 500 milliseconds to the action dispatch latency at the 95th percentile.
- Hook execution failures (timeout, non-200 response) result in the action being denied (fail-closed behavior); this is configurable to fail-open per hook registration.

---

**PERM-010** MUST support policy inheritance and override across scopes, where org-scope policies apply to all projects, team-scope policies apply within the team, and project-scope policies can add but not relax org-scope or team-scope restrictions by default.

**Rationale:** Organizations need guaranteed floors for safety policy. A project-level developer should not be able to override an org-level policy that prevents pushing to main or accessing production credentials.

**Acceptance Criteria:**

- Org-scope deny rules cannot be overridden by team-scope or project-scope policies, unless the org-scope rule is explicitly marked as `overridable: true`.
- Org-scope allow rules can be narrowed (made more restrictive) but not broadened by lower-scope policies.
- The effective policy for any project is computed as the intersection of org, team, and project policies; an API endpoint returns the effective policy for a given project with each rule annotated by its origin scope.
- Attempts to create a project-scope rule that conflicts with a locked org-scope rule are rejected at policy write time with a structured error.

---

**PERM-011** MUST support policy simulation, allowing `security-admin` users to evaluate a candidate policy change against a set of historical action records without applying the change, to understand what the impact would have been.

**Rationale:** Policy changes can have unintended consequences. Simulation against historical data allows administrators to validate that a proposed change would have produced the expected results before applying it to production.

**Acceptance Criteria:**

- The LAUP security dashboard and API support a policy simulation mode that accepts a candidate policy document and a time range and returns: the number of historical actions that would have been affected, the actions that would have changed from allow to deny, and the actions that would have changed from deny to allow.
- Simulation does not modify the active policy or create audit log entries.
- Simulation results are exportable as a CSV report.

---

**PERM-012** MUST enforce rate limits on tool actions per actor, per tool, and per project, and must provide configurable rate limit policies that can be set at org, team, and project scope.

**Rationale:** Rate limits protect against runaway agents and excessive API consumption, both of which carry cost and safety implications.

**Acceptance Criteria:**

- The canonical policy schema supports rate limit rules specifying: action type, limit (count), window (time period), and scope (actor/tool/project).
- When a rate limit is exceeded, the action is denied and the actor is notified with a structured error indicating the limit, window, and retry-after time.
- Rate limit violations are recorded in the audit log.
- Rate limits are enforced using a token bucket or sliding window algorithm; the algorithm choice is documented.

---

**PERM-013** MUST support allowlist and denylist management for external resources, controlling which URLs, APIs, file paths, and system resources agent tools are permitted to access.

**Rationale:** Agents can be instructed (maliciously or accidentally) to access arbitrary external resources. Allowlists for permitted destinations reduce the attack surface.

**Acceptance Criteria:**

- The canonical policy schema supports `allowedResources` and `deniedResources` lists with glob-pattern support for URLs, file paths, and API endpoints.
- LAUP intercepts outbound requests from tool integrations and evaluates them against the resource lists before dispatch.
- Denied resource access attempts are logged with the requesting actor, tool, resource URL, and the matching deny rule.
- File path restrictions are enforced relative to the project root; attempts to access paths outside the project root via `../` traversal are detected and blocked.

---

**PERM-014** MUST provide a security dashboard that displays in real time: active kill-switch state, current rate limit status per actor and tool, recent permission denials, open approval requests, and active policy configuration.

**Rationale:** Security administrators need a single pane of glass for the safety posture of the platform. Real-time visibility enables rapid response to anomalies.

**Acceptance Criteria:**

- The LAUP security dashboard refreshes permission denial data within 30 seconds of events occurring.
- The dashboard displays: kill-switch state (active/inactive) with last-activated timestamp, the five most recent permission denial events, current rate limit utilization by actor and tool, count and list of open approval requests, and the active policy version.
- Dashboard access requires `security-admin` or `platform-admin` role.

---

**PERM-015** MUST support policy-as-code, allowing canonical policy documents to be stored in version control, reviewed via pull request, and deployed through a CI/CD pipeline with automated validation.

**Rationale:** Security policies are critical configuration that benefits from the same rigor as application code: peer review, version history, rollback capability, and automated testing.

**Acceptance Criteria:**

- Canonical policy documents are valid YAML or JSON files conformable to the published policy schema.
- A `laup policy validate` CLI command validates a policy file against the schema and reports errors; this command exits with a non-zero status code on validation failure, making it CI/CD compatible.
- A `laup policy deploy` CLI command applies a validated policy file to the specified scope, with a mandatory `--dry-run` option that reports the diff against the current active policy.
- Policy deployments via CI/CD produce audit log entries attributed to the service account used by the pipeline.

---

**PERM-016** MUST support credential and secret management, allowing credentials used by LAUP integrations (API keys, OAuth tokens) to be stored in LAUP's credential store rather than in plaintext configuration files.

**Rationale:** API key sprawl across tool-specific configuration files is both a security risk (plaintext secrets in repository files) and an operational burden (rotating keys requires updating multiple files). Centralized credential management addresses both.

**Acceptance Criteria:**

- LAUP provides a credential store that holds named credentials (API keys, tokens, connection strings) encrypted at rest using AES-256 or equivalent.
- Credentials are referenced by name in canonical configuration documents (e.g., `apiKey: "${secret:anthropic-api-key}"`) and resolved by LAUP at runtime, never stored in plaintext in rendered tool output.
- Credential access is restricted by role and scope [PERM-003].
- Credential access events (reads at runtime) are logged with the tool that accessed the credential, the credential name (not value), and the timestamp.
- LAUP supports integration with external secrets managers (HashiCorp Vault, AWS Secrets Manager) as a credential source, in addition to its own credential store.

---

**PERM-017** MUST support policy notifications, alerting designated security personnel when: a kill-switch is activated, a high-risk action is approved or denied, the permission denial rate exceeds a configurable threshold, or a policy change is deployed.

**Rationale:** Security events require timely human awareness. Automated notifications reduce the mean time to detection for security incidents.

**Acceptance Criteria:**

- Policy notifications are configurable per event type and per scope.
- Notification channels supported at Phase 1 launch: email and Slack.
- Notification delivery failures are logged and retried; persistent failures surface on the operator dashboard.
- Notifications include sufficient context for the recipient to understand the event without additional lookup (actor, action, scope, timestamp, link to dashboard).

---

**PERM-018** SHOULD support anomaly detection, automatically identifying and alerting on unusual patterns in permission evaluation data (e.g., a sudden spike in denied actions, a new actor accessing an unusual range of resources).

**Rationale:** Manual review of audit logs is insufficient for detecting subtle security anomalies at scale. Automated anomaly detection provides a proactive safety signal.

**Acceptance Criteria:**

- LAUP applies at least one statistical anomaly detection method to the permission evaluation stream.
- Anomaly alerts are surfaced on the security dashboard and delivered via the configured notification channels.
- Anomaly detection is configurable: administrators can set sensitivity thresholds and silence specific alert types.
- False positive and false negative rates for anomaly detection are measured and reported in the LAUP operational metrics dashboard.

---

**PERM-019** SHOULD support fine-grained action taxonomy, providing a structured, hierarchical catalog of all action types that LAUP-integrated tools can perform, enabling precise policy targeting.

**Rationale:** Policy rules are only as precise as the action taxonomy they can target. A coarse taxonomy forces rules to be overbroad; a fine-grained taxonomy enables surgical policies.

**Acceptance Criteria:**

- LAUP publishes a complete action taxonomy for each integrated tool, organized hierarchically (e.g., `git:push`, `git:push:main`, `fs:write`, `fs:write:outside-project`).
- The action taxonomy is versioned and updated when new tool capabilities are integrated.
- Policy rules can target any level of the taxonomy hierarchy; a rule targeting `git:push` also covers `git:push:main`.
- The LAUP policy builder UI exposes the action taxonomy as a browsable tree for rule construction.

---

**PERM-020** MAY support compliance report generation, producing structured reports mapping the active permission policy to specific compliance framework controls (e.g., SOC 2, ISO 27001, NIST SP 800-53).

**Rationale:** Organizations subject to compliance audits need to demonstrate that their AI tooling adheres to the relevant control framework. Automated report generation reduces the manual effort of compliance evidence collection.

**Acceptance Criteria:**

- LAUP supports at least one compliance framework mapping at Phase 1 (SOC 2 Type II is the recommended initial target).
- Compliance reports are generated as structured PDF or Markdown documents with each control mapped to the corresponding LAUP policy configuration.
- Reports are generated on demand via the LAUP security dashboard or API.
- Reports are timestamped and signed to verify authenticity.

---

## 6. Agent Orchestration and Handoff Requirements

### Background

As LLM coding agents grow more capable, multi-agent workflows are becoming common. A planning agent identifies the scope of work; a coding agent implements the changes; a review agent validates the output. But these agents are typically different tools — a developer might use Claude Code for complex refactoring, then hand off to Devin for autonomous execution of a long-running task, then return to Claude Code or Cursor for review.

Currently, there is no standard protocol for this handoff. Context, history, and state must be manually reformatted for each receiving tool — effectively copy-pasting between applications. This is not merely inconvenient; it means that the context accumulated during the planning phase (what was decided and why, what alternatives were considered, what constraints apply) is either lost or degraded when the execution phase begins.

LAUP's Agent Orchestration and Handoff capability defines a standard **context packet** format that encodes the state an agent has accumulated (working context, memory references, tool state, task definitions) in a tool-agnostic representation. A sending agent serializes its state into a context packet; LAUP validates and routes the packet; the receiving agent deserializes and restores the context in its own native format.

The handoff protocol supports both synchronous handoffs (the sending agent waits for the receiving agent to acknowledge) and asynchronous handoffs (the sending agent delivers the packet and continues or terminates without waiting). Both modes require security validation of the packet contents to prevent context injection attacks.

---

**HAND-001** MUST define a standard context packet format — a structured, tool-agnostic representation of agent state — that can be serialized by a sending agent and deserialized by a receiving agent.

**Rationale:** Without a standard format, every agent-to-agent handoff requires bespoke translation. The context packet format is the data contract that makes handoffs portable.

**Acceptance Criteria:**

- A published schema specification exists for the context packet format, with a semantic version number.
- The schema includes at minimum: `packetId` (unique), `schemaVersion`, `sendingTool`, `receivingTool` (optional), `task` (structured task definition), `workingContext` (the active files, recent edits, and relevant code regions), `memoryRefs` (references to LAUP memory entries relevant to the task), `conversationSummary` (a prose summary of the conversation history leading to the handoff), `constraints` (rules and constraints the receiving agent must respect), `permissionPolicy` (the applicable LAUP permission policy), and `timestamp`.
- A schema validation API endpoint accepts a candidate context packet and returns pass/fail with structured error messages.

---

**HAND-002** MUST implement context packet serializers for each supported sending tool that extract the tool's native state representation and encode it into the standard context packet format.

**Rationale:** Each tool represents agent state differently; serializers abstract this tool-specific encoding from the standard format.

**Acceptance Criteria:**

- Serializers exist at Phase 1 launch for: Claude Code (extracts Task tool context, active files, and MEMORY.md content) and Cursor (extracts Notepad references and active editor state).
- Each serializer produces a valid context packet (passes schema validation [HAND-001]) from a real tool session.
- Serialization is triggered via the LAUP CLI (`laup handoff send`) or via a slash command installed in the sending tool.

---

**HAND-003** MUST implement context packet deserializers for each supported receiving tool that decode a standard context packet and restore the encoded state in the tool's native format.

**Rationale:** The sending serializer is only useful if the receiving tool can consume the packet. Deserializers close the loop.

**Acceptance Criteria:**

- Deserializers exist at Phase 1 launch for: Claude Code (writes relevant context to MEMORY.md, prepends conversation summary to the session) and Cursor (creates a Notepad with the context summary and opens the relevant files).
- Each deserializer produces a tool-ready context state from a valid context packet.
- Deserialization is triggered via the LAUP CLI (`laup handoff receive`) or via a slash command installed in the receiving tool.

---

**HAND-004** MUST support synchronous handoff mode, where the sending agent waits for acknowledgment from the receiving agent before the handoff is considered complete.

**Rationale:** In automated pipeline scenarios, the orchestrator needs to know that the receiving agent has successfully ingested the context packet before proceeding. Synchronous acknowledgment provides this guarantee.

**Acceptance Criteria:**

- In synchronous mode, the `laup handoff send` command blocks until the receiving tool's LAUP integration acknowledges the packet (HTTP 200 from the receiving integration).
- If acknowledgment is not received within a configurable timeout (default: 60 seconds), the handoff fails with a structured error indicating the timeout.
- Synchronous handoff completions are recorded in the audit log with both send and acknowledgment timestamps.

---

**HAND-005** MUST support asynchronous handoff mode, where the sending agent delivers the context packet to the LAUP handoff queue and continues or terminates without waiting for the receiving agent.

**Rationale:** In human-in-the-loop workflows, the receiving agent may not be ready to receive context immediately. Asynchronous mode allows the sending agent to hand off and exit, with the packet waiting in the queue until the receiving agent is ready.

**Acceptance Criteria:**

- In asynchronous mode, the `laup handoff send --async` command delivers the packet to the LAUP handoff queue and returns immediately with a `packetId` for status tracking.
- The packet remains in the queue for a configurable maximum hold time (default: 7 days) before expiring.
- The developer can check the status of a queued packet via `laup handoff status <packetId>`.
- Expired packets are archived (not deleted) and the expiration event is recorded in the audit log.

---

**HAND-006** MUST perform security validation of all incoming context packets before deserialization and restoration, rejecting packets that fail validation.

**Rationale:** Context injection attacks — where a malicious actor crafts a context packet that causes the receiving agent to behave in unintended ways — are a real threat in multi-agent systems. Security validation is the primary defense.

**Acceptance Criteria:**

- All incoming context packets are validated against the context packet schema [HAND-001] before any content is processed.
- The packet's `sendingTool` and origin LAUP instance are authenticated; packets from unknown or unauthorized sources are rejected.
- The `constraints` and `permissionPolicy` fields in the packet are validated against the receiving project's active LAUP policy; any constraints or permissions that exceed the receiving project's policy are stripped from the packet and a warning is logged.
- Packets containing instruction content that matches known prompt injection patterns are flagged and held for manual review.
- All rejected packets and the rejection reason are recorded in the audit log.

---

**HAND-007** MUST support handoff routing, allowing a context packet to be addressed to a specific receiving tool or to a LAUP-managed routing policy that selects the most appropriate available tool based on configurable criteria.

**Rationale:** In automated pipeline scenarios, the appropriate receiving tool may depend on the task type, the team's tool availability, or cost considerations. Routing policy abstracts tool selection from the sending agent.

**Acceptance Criteria:**

- A context packet may specify a `receivingTool` field (direct routing) or omit it (policy-based routing).
- LAUP routing policies are defined in the canonical policy format and can select the receiving tool based on: task type, available registered tools, current load (if observable), and cost considerations.
- Direct routing fails with a structured error if the specified receiving tool is not registered or is unavailable.
- Policy-based routing falls back through the preference list until a suitable tool is found; if no tool is available, the packet is queued (asynchronous mode) or the handoff fails with a structured error (synchronous mode).

---

**HAND-008** MUST maintain a handoff history, recording all context packets sent and received within LAUP, including: packet ID, sending tool, receiving tool, task summary, send timestamp, receive/acknowledge timestamp, and status.

**Rationale:** Handoff history enables investigation of multi-agent workflow failures, provides an audit trail for compliance, and supports debugging of context loss between agents.

**Acceptance Criteria:**

- Every handoff operation (send, receive, acknowledge, expire, reject) produces an immutable history entry with the fields listed in the requirement statement.
- Handoff history is queryable by project, sending tool, receiving tool, status, and time range.
- Handoff history entries are retained for at least 90 days.

---

**HAND-009** MUST support partial context handoff, allowing a sending agent to include only a specified subset of its state in the context packet (e.g., only the task definition and constraints, without the full working context).

**Rationale:** Full context handoffs may include large volumes of code and conversation history that are irrelevant to the receiving agent's task. Partial handoffs reduce packet size and avoid context overload in the receiving agent.

**Acceptance Criteria:**

- The `laup handoff send` command and API accept a `--include` parameter specifying which context packet fields to populate.
- A minimal handoff (task + constraints only) is valid and processable by the receiving tool.
- The LAUP documentation recommends minimum field sets for common handoff scenarios (e.g., planning-to-execution handoff, execution-to-review handoff).

---

**HAND-010** MUST support context packet compression for large handoffs, transparently compressing packets above a configurable size threshold before transmission and decompressing before deserialization.

**Rationale:** Working context for large codebases can produce context packets in the megabyte range. Compression reduces transmission latency and storage costs.

**Acceptance Criteria:**

- Context packets above a configurable size threshold (default: 256 KB) are automatically compressed using gzip or equivalent before transmission.
- Decompression is transparent to the receiving deserializer.
- Compression and decompression are performed by LAUP, not by the tool integrations.
- The `Content-Encoding` header (or equivalent) in the handoff API response indicates whether the packet is compressed.

---

**HAND-011** SHOULD support handoff templating, allowing teams to define reusable handoff configuration templates that specify the standard fields, routing policy, and permission scope for common multi-agent workflow transitions.

**Rationale:** Teams running repeated multi-agent workflows (e.g., a daily planning-to-execution pipeline) should not need to configure the handoff from scratch each time. Templates encode the standard configuration for each workflow transition.

**Acceptance Criteria:**

- Handoff templates are defined in the canonical configuration format and stored at project or team scope.
- The `laup handoff send --template <template-name>` command uses the named template's configuration as defaults, overridable by command-line arguments.
- Templates include: default `receivingTool` or routing policy, default included context fields, default permission scope, and default synchronous/asynchronous mode.

---

**HAND-012** MAY support real-time handoff streaming, where the sending agent streams context to the receiving agent incrementally rather than waiting for the full context packet to be assembled, reducing the time to first useful context at the receiving end.

**Rationale:** For very large context handoffs, streaming reduces the latency before the receiving agent can begin working. This is most valuable in interactive (human-observed) multi-agent workflows.

**Acceptance Criteria:**

- The handoff API supports a streaming mode (e.g., Server-Sent Events or chunked transfer encoding) for context packet delivery.
- The receiving tool integration can begin rendering context to the developer as chunks arrive, rather than waiting for the full packet.
- Streaming handoffs are subject to the same security validation [HAND-006] as non-streaming handoffs; each chunk is validated before rendering.

---

## 7. MCP Registry Requirements

### Background

Model Context Protocol (MCP) has emerged as the de-facto cross-vendor standard for extending LLM agents with external tools — databases, file systems, APIs, code execution sandboxes, and more. As of early 2026, six of the nine major coding tools support MCP: Claude Code, Gemini CLI, Cursor, Windsurf, OpenCode, and GitHub Copilot (in preview).

However, MCP support creates its own fragmentation problem. Each MCP-capable tool requires its own separate configuration entry for every MCP server. A team using three MCP-capable tools must register the same MCP server three times, in three different configuration file formats, managing credentials separately in each. When a server address or credential changes, the team must update three configuration files — and the risk of inconsistency grows with each additional tool.

LAUP's MCP Registry solves this by serving as a single registration point for MCP servers. A team registers an MCP server once in LAUP, and LAUP propagates the server configuration (with credentials securely handled) to all registered MCP-capable tools. The registry also provides health monitoring for registered servers, surfacing availability and performance issues before they affect developer productivity.

---

**MCP-001** MUST allow registration of an MCP server once in the LAUP MCP Registry, with propagation to all registered MCP-capable tools within the propagation SLO defined in [CONF-003].

**Rationale:** Single registration is the core value proposition of the MCP Registry. Without it, MCP configuration remains a per-tool burden.

**Acceptance Criteria:**

- The `laup mcp register` CLI command and the LAUP API accept an MCP server definition (name, endpoint, transport type, credential reference, scope) and register it in the MCP Registry.
- Within 30 seconds of registration, the MCP server configuration is propagated to all registered MCP-capable tools in the specified scope.
- The propagation writes the server entry to the tool's native MCP configuration format (e.g., `mcpServers` in Claude Code's `settings.json`, equivalent in Cursor and Windsurf).
- Integration tests confirm that a newly registered MCP server is accessible from at least two different registered tools after propagation.

---

**MCP-002** MUST handle MCP server credentials securely, storing all credentials in LAUP's credential store [PERM-016] and resolving them at propagation time, such that raw credential values never appear in plaintext in tool configuration files or transit payloads.

**Rationale:** MCP servers frequently require authentication (API keys, OAuth tokens). If credentials are stored in plaintext configuration files, they are at risk from repository exposure, log leakage, and unauthorized access.

**Acceptance Criteria:**

- MCP server registration accepts credential references (e.g., `apiKey: "${secret:my-mcp-key}"`) but does not accept raw credential values in the registration payload.
- Credential values are resolved by LAUP at propagation time and injected into the tool's configuration through a tool-specific secure mechanism (e.g., environment variable injection rather than plaintext in config files, where the tool supports it).
- No raw credential values appear in LAUP audit logs, API responses, or propagated tool configuration files.
- A `laup mcp credential rotate <server-name>` command updates the credential reference and triggers re-propagation to all registered tools.

---

**MCP-003** MUST provide health monitoring for all registered MCP servers, performing periodic liveness checks and surfacing server availability on the LAUP operator dashboard.

**Rationale:** MCP servers can go offline or become degraded. Developers and operators need visibility into server health without manually checking each server.

**Acceptance Criteria:**

- LAUP performs liveness checks on all registered MCP servers at a configurable interval (default: 60 seconds) using the MCP protocol's health check mechanism or a configurable health check endpoint.
- Server health status (healthy, degraded, unreachable) is displayed on the LAUP operator dashboard in real time.
- When a server transitions from healthy to unreachable, a notification is sent to the project administrator via the configured notification channels [PERM-017].
- Health check history is retained for 30 days and is queryable per server.

---

**MCP-004** MUST support MCP server scoping at project, team, and organization levels, with the same scope inheritance semantics as [CONF-004].

**Rationale:** Some MCP servers are relevant to all projects in an organization (e.g., a company-wide Jira MCP server); others are project-specific (e.g., a project's database MCP server). Scope management prevents irrelevant servers from cluttering every tool.

**Acceptance Criteria:**

- MCP server registrations carry a scope field: `project`, `team`, or `org`.
- Org-scope MCP servers are propagated to all registered tools across all projects in the organization.
- Team-scope MCP servers are propagated only to tools in projects associated with the team.
- Project-scope MCP servers are propagated only to tools in that project.
- A project-level override can exclude an inherited org-scope or team-scope MCP server (requires `team-lead` or `platform-admin` role and generates an audit log entry).

---

**MCP-005** MUST support versioning of MCP server registrations, allowing a team to pin to a specific server endpoint version and receive notifications when a newer version is registered.

**Rationale:** MCP server APIs may change between versions. Teams need version pinning to prevent unexpected breaking changes when a server is updated.

**Acceptance Criteria:**

- MCP server registrations include an optional `version` field (semver or opaque version string).
- Projects can specify a version constraint (e.g., `>=1.2.0 <2.0.0`) for each registered server; LAUP enforces the constraint and rejects propagation of server versions outside the constraint.
- When a new server version is registered that satisfies a project's version constraint, the project's tools are updated to use the new version within the propagation SLO [CONF-003].
- When a new server version is registered that does not satisfy any project's current constraint, those projects receive a notification but are not automatically updated.

---

**MCP-006** MUST maintain an audit trail of all MCP registry operations — registration, update, deregistration, and credential rotation — with actor, timestamp, scope, and operation type.

**Rationale:** MCP server registrations represent access grants to external systems. Changes to the MCP registry are security-relevant and must be auditable.

**Acceptance Criteria:**

- Every MCP registry operation produces an immutable audit log entry with the fields listed in the requirement statement.
- Audit log entries for MCP operations are queryable alongside configuration and permission audit entries via the same audit API [CONF-012].

---

**MCP-007** MUST support graceful deregistration of MCP servers, removing the server from all registered tools without leaving orphaned references in tool configuration files.

**Rationale:** When an MCP server is retired, its configuration entries must be cleaned up from all tools. Orphaned entries cause tool errors and create potential security risks if the server endpoint is later reused.

**Acceptance Criteria:**

- The `laup mcp deregister <server-name>` CLI command removes the server from the LAUP registry and triggers propagation that removes the server entry from all registered tool configuration files.
- Deregistration propagation completes within the propagation SLO [CONF-003].
- After deregistration, no registered tool configuration file contains a reference to the removed server (verified by integration tests).
- Pending health check data for the deregistered server is archived and the health check loop is stopped.

---

**MCP-008** MUST support import of existing per-tool MCP server configurations, allowing teams to migrate their current tool-specific MCP configurations into LAUP's registry in a single operation.

**Rationale:** Teams adopting LAUP already have MCP servers configured in each tool's native format. A migration import reduces the barrier to adoption.

**Acceptance Criteria:**

- The `laup mcp import` CLI command accepts a tool identifier and a path to the tool's configuration file and extracts all MCP server definitions into the LAUP registry.
- Import is supported for the MCP configuration formats of: Claude Code, Cursor, Windsurf, Gemini CLI, and OpenCode.
- The import report lists: servers successfully imported, servers with credential gaps (where credentials are in plaintext and must be migrated to the credential store), and servers that could not be parsed.
- After import, the original tool configuration file is not modified; the developer is instructed to remove or disable the direct tool configuration after verifying LAUP propagation.

---

**MCP-009** SHOULD support MCP server capability discovery, querying registered servers for their declared capabilities and surfacing that information in the LAUP developer dashboard and to registered tools.

**Rationale:** Developers and agents benefit from knowing what capabilities each registered MCP server exposes without having to read the server's documentation. Capability discovery enables agents to select the right server for a task.

**Acceptance Criteria:**

- Upon registration and on a configurable schedule, LAUP queries each MCP server's capabilities endpoint and stores the response.
- Discovered capabilities are displayed in the LAUP developer dashboard alongside the server's health status.
- The LAUP API provides a capability search endpoint that accepts a natural language description of a capability and returns the registered servers that provide it.

---

**MCP-010** MAY support MCP server federation, allowing LAUP instances in different organizations to share read-only views of their public MCP server registries, enabling cross-organization discovery of commonly useful MCP servers.

**Rationale:** MCP servers for common services (Jira, Confluence, GitHub, Slack) will be registered independently by thousands of organizations. Federation enables discovery of well-maintained community server implementations without requiring each organization to build and maintain their own.

**Acceptance Criteria:**

- LAUP supports a federation API that exposes a read-only, authenticated view of an organization's public MCP server registrations.
- A federated MCP server can be imported into a subscribing organization's registry with a single command, after which it behaves as a locally registered server.
- The source federation and source organization are recorded in the registry entry and audit log.

---

## 8. Cost and Observability Requirements

### Background

Running a multi-tool AI developer stack is expensive and operationally opaque. Developers using three or four premium AI coding tools face subscription costs of $150–$350 per month, per developer, before API usage charges. API usage is billed separately by each provider (Anthropic, OpenAI, Google, GitHub), with each provider's usage dashboard showing only that provider's charges. Cross-tool, cross-provider spend analysis requires manual data aggregation.

Beyond subscription costs, API token consumption is difficult to attribute. When an agent makes a series of LLM calls to complete a task, the resulting token charges appear in the provider's billing dashboard as raw token counts — with no linkage to the specific developer, team, project, task, or skill that triggered the calls. Teams cannot answer basic questions: Which project consumes the most tokens? Which skill is disproportionately expensive? Which developer is responsible for the most LLM spend this month?

LAUP's Cost and Observability capability addresses both problems. By acting as the integration layer through which all tool calls flow, LAUP can instrument every LLM call with attribution metadata and aggregate that data into a unified cost view. Budget alerts and policy-enforced cost caps prevent runaway spending before it hits the bill.

---

**COST-001** MUST collect usage data from all integrated tools, including at minimum: LLM API calls (provider, model, input tokens, output tokens, timestamp), MCP tool invocations, skill invocations, and memory operations.

**Rationale:** Unified cost visibility requires collecting raw usage data from all tools. Without comprehensive collection, the cost picture is incomplete and attribution is impossible.

**Acceptance Criteria:**

- LAUP instruments every LLM API call made through LAUP-managed integrations and records: provider, model ID, input token count, output token count, call timestamp, duration, and status (success/error).
- LAUP records every MCP tool invocation with: server name, tool name, timestamp, duration, and status.
- LAUP records every skill invocation and memory operation with: skill/operation ID, timestamp, and associated project/team/developer.
- All usage events are written to the LAUP usage data store within 5 seconds of the event occurring.

---

**COST-002** MUST attribute all usage and cost data to at minimum four dimensions: developer (the individual user), team, project, and skill (when the usage was triggered by a skill invocation).

**Rationale:** Multidimensional attribution enables cost reporting and accountability at every organizational level. Teams need to know project-level costs; managers need team-level costs; finance needs org-level costs.

**Acceptance Criteria:**

- Every usage event record includes: `developer_id`, `team_id`, `project_id`, and optionally `skill_id` (populated when the usage was triggered by a skill invocation).
- The LAUP cost dashboard supports cost breakdowns by each of the four attribution dimensions, independently and in combination.
- A cost report API endpoint accepts dimension filters and returns aggregated usage and cost data for the matching events.

---

**COST-003** MUST convert raw token counts to monetary cost estimates using the current per-token pricing for each provider and model, and must update pricing data when providers change their rates.

**Rationale:** Token counts are not directly actionable for budget management; cost in USD (or the organization's billing currency) is. LAUP must translate tokens to dollars using up-to-date pricing.

**Acceptance Criteria:**

- LAUP maintains a pricing table for each integrated provider and model, with input and output token prices per million tokens.
- Pricing tables are updated within 48 hours of a provider publishing a price change.
- Cost estimates are clearly labeled as estimates (not final invoiced amounts) in all dashboards and reports.
- The pricing table is accessible via the LAUP API for auditing and custom reporting.

---

**COST-004** MUST support configurable budget alerts that notify designated personnel when usage cost (actual or projected) approaches or exceeds a configurable threshold.

**Rationale:** Budget overruns are most actionable when caught early. Configurable alerts with threshold levels (e.g., at 75% and 100% of budget) give teams time to respond before the budget is fully consumed.

**Acceptance Criteria:**

- Budget alerts are configurable per dimension: developer, team, project, and org, each with independent thresholds.
- Alert thresholds can be set as absolute amounts (e.g., $500/month) or as percentages of a defined budget.
- Alerts are delivered via the configured notification channels [PERM-017] and displayed on the LAUP cost dashboard.
- Multiple threshold levels can be configured (e.g., alert at 75%, again at 90%, again at 100%).
- Alert configuration is accessible to users with `team-lead` or higher role.

---

**COST-005** MUST support policy-enforced cost caps that automatically halt new LLM API calls for a specified dimension when the cost cap is reached, until the cap is reset or the billing period rolls over.

**Rationale:** Alerts notify but do not prevent overruns. Hard caps are necessary for organizations with strict budget constraints or compliance requirements that prohibit exceeding defined spending limits.

**Acceptance Criteria:**

- Cost caps are configurable per dimension (developer, team, project, org) with a maximum spending amount and a billing period (daily, weekly, monthly).
- When a cost cap is reached, new LLM API calls for the capped dimension are blocked at the LAUP integration layer; in-flight calls are allowed to complete.
- Blocked calls return a structured error indicating the reason (cost cap exceeded) and the earliest time the cap will reset.
- Cost cap activations and deactivations are recorded in the audit log.
- Cost caps can be temporarily overridden by a `platform-admin` user with a stated justification and an override duration.

---

**COST-006** MUST provide a unified cost dashboard that displays real-time and historical usage and cost data across all integrated tools, providers, and attribution dimensions.

**Rationale:** The primary user value of the Cost and Observability capability is a single dashboard that replaces the need to manually aggregate billing data from multiple provider dashboards.

**Acceptance Criteria:**

- The LAUP cost dashboard displays: total spend for the current billing period (by day), breakdown by provider, breakdown by tool, breakdown by project, breakdown by developer, and skill-level cost when applicable.
- Dashboard data is updated with at most 5-minute lag.
- Historical data is available for at least 12 months.
- The dashboard is accessible to users with `team-lead` or higher role; developers can view their own usage but not others'.

---

**COST-007** MUST support cost export in structured formats (CSV and JSON) for integration with external financial and reporting systems.

**Rationale:** Finance teams and external reporting systems need cost data in machine-readable formats. Dashboard-only access is insufficient for programmatic integration.

**Acceptance Criteria:**

- The LAUP API provides a cost export endpoint with filters for time range, dimension, and provider.
- The LAUP CLI provides a `laup cost export` command that writes the export to a local file.
- Exported data includes all fields present in the LAUP usage data store: event type, provider, model, token counts, cost estimate, attribution dimensions, and timestamp.
- Large exports are paginated or streamed.

---

**COST-008** MUST support cost anomaly detection, automatically identifying and alerting on usage patterns that deviate significantly from historical baselines (e.g., a sudden 10x increase in token consumption by a single developer or project).

**Rationale:** Runaway agents, prompt injection attacks, and misconfigured skills can produce sudden cost spikes. Anomaly detection catches these before they result in large unexpected charges.

**Acceptance Criteria:**

- LAUP applies statistical anomaly detection to the usage event stream, comparing current usage rates to the rolling 30-day historical baseline per dimension.
- Anomaly alerts are triggered when usage deviates from the baseline by a configurable factor (default: 5x) over a configurable window (default: 1 hour).
- Anomaly alerts are delivered via the configured notification channels and displayed on the cost dashboard.
- Anomaly detection thresholds and sensitivity are configurable by `platform-admin` users.

---

**COST-009** MUST provide a per-skill cost attribution report that shows the total token consumption and estimated cost attributable to each skill, enabling teams to identify disproportionately expensive skills for optimization.

**Rationale:** Skills vary widely in token efficiency. A skill that prompts for a 5,000-token response when a 500-token response would suffice is a significant cost driver that may not be visible without attribution.

**Acceptance Criteria:**

- For every LLM API call triggered by a skill invocation, the skill ID is recorded in the usage event.
- The per-skill cost report shows: skill ID, skill name, invocation count (for the selected period), total input tokens, total output tokens, and estimated cost.
- The report is accessible via the LAUP cost dashboard and the API.
- Skills with no invocations in the selected period are excluded from the report.

---

**COST-010** MUST support model routing recommendations, analyzing usage patterns and providing suggestions for substituting expensive model calls with cheaper alternatives where quality requirements are likely to be met.

**Rationale:** Not every task requires the most capable (and expensive) model. A significant fraction of token spend is often attributable to using frontier models for tasks that a smaller, cheaper model handles adequately.

**Acceptance Criteria:**

- The LAUP cost dashboard includes a "Routing Recommendations" section that identifies the top cost drivers and suggests cheaper model alternatives for each.
- Recommendations include: the current model, the suggested alternative, the estimated cost reduction, and a confidence level.
- Recommendations are generated based on: task type (as inferred from skill metadata and prompt characteristics), model capability requirements (as inferred from output quality signals), and the available model pricing table.
- Recommendations are advisory only; applying a recommendation requires explicit action by the developer or `platform-admin`.

---

**COST-011** SHOULD support chargeback reporting, generating structured reports that allocate costs to business units, projects, or cost centers for internal financial accounting.

**Rationale:** Organizations with internal chargeback models need to attribute AI tooling costs to the teams and projects that consumed them. This is a standard enterprise finance requirement.

**Acceptance Criteria:**

- Chargeback reports are configurable with a cost allocation key (e.g., project ID maps to cost center code).
- Reports are generated on a configurable schedule (default: monthly) and delivered to configured recipients.
- Reports include: allocated dimension, usage summary, cost estimate, and the allocation key used.
- Chargeback reports are exportable in CSV format for import into financial systems.

---

**COST-012** MAY support integration with cloud provider billing APIs (AWS Cost Explorer, GCP Billing, Azure Cost Management) to import infrastructure costs associated with LAUP-hosted components and include them in the unified cost view.

**Rationale:** For organizations self-hosting LAUP components, the full cost picture includes infrastructure costs alongside API token costs. Integrating cloud billing data provides a complete total-cost-of-ownership view.

**Acceptance Criteria:**

- LAUP supports at least one cloud billing API integration at Phase 1 (AWS Cost Explorer is recommended as the initial target, given LAUP's likely initial deployment platform).
- Imported infrastructure costs are tagged and displayed separately from LLM API costs in the cost dashboard.
- Integration requires read-only billing API credentials; LAUP does not require write access to cloud billing systems.

---

## 9. Requirements Traceability Matrix

The following table maps each requirement to the structural hurdle(s) from `llm-agent-ecosystem.md` Section 2 and the unsolved gap(s) from Section 6 that it addresses. Hurdles are referenced as H-1 through H-7; gaps are referenced as G-1 through G-4.

**Structural Hurdle Reference:**

- H-1: Configuration Fragmentation
- H-2: Context and Memory Silos
- H-3: Skill and Prompt Template Lock-in
- H-4: Tool Extension and MCP Re-configuration
- H-5: Inconsistent Safety and Permission Models
- H-6: Economic and Operational Overhead
- H-7: Cognitive and Workflow Friction

**Unsolved Gap Reference:**

- G-1: Instruction File Synchronization Across Tools
- G-2: Cross-Tool Skill and Prompt Template Portability
- G-3: Unified Permission and Safety Layer
- G-4: Standard Agent Handoff Protocol

| Requirement ID | Requirement Summary | Primary Hurdle | Secondary Hurdles | Unsolved Gap |
|---------------|--------------------|-----------------|--------------------|--------------|
| CONF-001 | Canonical instruction schema | H-1 | H-7 | G-1 |
| CONF-002 | Tool-specific renderers | H-1 | H-7 | G-1 |
| CONF-003 | 30-second propagation SLO | H-1 | H-7 | G-1 |
| CONF-004 | Three-scope hierarchy with merge semantics | H-1 | H-5 | G-1 |
| CONF-005 | Hierarchical instruction inheritance | H-1 | H-7 | G-1 |
| CONF-006 | Modular instruction composition | H-1 | H-7 | G-1 |
| CONF-007 | Tool-specific override sections | H-1 | H-7 | G-1 |
| CONF-008 | Cursor MDC format support | H-1 | — | G-1 |
| CONF-009 | CLI and API CRUD interface | H-1 | H-6 | G-1 |
| CONF-010 | Offline and graceful degradation mode | H-1 | H-7 | G-1 |
| CONF-011 | Optimistic locking for concurrent edits | H-1 | — | G-1 |
| CONF-012 | Audit history for all changes | H-5 | H-1 | G-3 |
| CONF-013 | Import from tool-specific files | H-1 | H-7 | G-1 |
| CONF-014 | Native integration propagation mechanisms | H-1 | — | G-1 |
| CONF-015 | Selective propagation by tool | H-1 | H-7 | G-1 |
| CONF-016 | Preview mode | H-1 | H-7 | G-1 |
| CONF-017 | Webhook/event notifications | H-1 | H-6 | G-1 |
| CONF-018 | Schema validation before accept/propagate | H-1 | H-5 | G-1 |
| CONF-019 | Automatic merge of additive changes | H-1 | H-7 | G-1 |
| CONF-020 | Dry-run propagation mode | H-1 | H-7 | G-1 |
| SKILL-001 | Portable skill schema | H-3 | H-7 | G-2 |
| SKILL-002 | Tool-specific skill renderers | H-3 | H-7 | G-2 |
| SKILL-003 | Semantic versioning for skills | H-3 | H-6 | G-2 |
| SKILL-004 | Parameterized skill templates | H-3 | H-7 | G-2 |
| SKILL-005 | Marketplace interface | H-3 | H-6 | G-2 |
| SKILL-006 | Slash command invocation in all tools | H-3 | H-7 | G-2 |
| SKILL-007 | Skill namespace isolation | H-3 | H-5 | G-2 |
| SKILL-008 | Skill composition | H-3 | H-7 | G-2 |
| SKILL-009 | Skill testing framework | H-3 | H-5 | G-2 |
| SKILL-010 | Skill access control | H-3 | H-5 | G-2 |
| SKILL-011 | Installation and usage history | H-3 | H-5 | G-2 |
| SKILL-012 | Skill deprecation | H-3 | H-6 | G-2 |
| SKILL-013 | Skill analytics for marketplace authors | H-3 | H-6 | G-2 |
| SKILL-014 | Skill pipeline mode | H-3 | H-7 | G-2, G-4 |
| SKILL-015 | Visual skill builder UI | H-3 | H-7 | G-2 |
| MEM-001 | Three memory scopes | H-2 | H-7 | — |
| MEM-002 | Semantic retrieval | H-2 | H-7 | — |
| MEM-003 | Exact key lookup | H-2 | — | — |
| MEM-004 | Cross-tool context sharing | H-2 | H-7 | G-1 |
| MEM-005 | Mem0 compatibility | H-2 | H-6 | — |
| MEM-006 | Zep compatibility | H-2 | H-6 | — |
| MEM-007 | Automatic memory extraction | H-2 | H-7 | — |
| MEM-008 | Memory tagging and categorization | H-2 | H-7 | — |
| MEM-009 | Memory access control | H-2 | H-5 | G-3 |
| MEM-010 | Bulk memory export | H-2 | H-6 | — |
| MEM-011 | Memory conflict resolution | H-2 | — | — |
| MEM-012 | Memory audit trail | H-2 | H-5 | G-3 |
| MEM-013 | Memory summarization | H-2 | H-6 | — |
| MEM-014 | Memory relevance decay | H-2 | H-7 | — |
| MEM-015 | External knowledge base integration | H-2 | H-7 | — |
| PERM-001 | Authenticated identity for all API requests | H-5 | — | G-3 |
| PERM-002 | Cross-tool allow/deny rules | H-5 | H-7 | G-3 |
| PERM-003 | Role-based access control | H-5 | — | G-3 |
| PERM-004 | Rule evaluation order and fail-closed/open | H-5 | — | G-3 |
| PERM-005 | Audit log for every permission evaluation | H-5 | H-6 | G-3 |
| PERM-006 | Emergency kill-switch across all tools | H-5 | — | G-3 |
| PERM-007 | Conditional permission rules | H-5 | H-7 | G-3 |
| PERM-008 | Human-in-the-loop approval gates | H-5 | — | G-3 |
| PERM-009 | Pre- and post-action hooks | H-5 | H-7 | G-3 |
| PERM-010 | Policy inheritance and scope override | H-5 | H-1 | G-3 |
| PERM-011 | Policy simulation | H-5 | — | G-3 |
| PERM-012 | Rate limits on tool actions | H-5 | H-6 | G-3 |
| PERM-013 | Allowlist/denylist for external resources | H-5 | — | G-3 |
| PERM-014 | Real-time security dashboard | H-5 | H-6 | G-3 |
| PERM-015 | Policy-as-code | H-5 | — | G-3 |
| PERM-016 | Credential and secret management | H-5 | H-6 | G-3 |
| PERM-017 | Policy notifications | H-5 | — | G-3 |
| PERM-018 | Anomaly detection for permissions | H-5 | — | G-3 |
| PERM-019 | Fine-grained action taxonomy | H-5 | H-7 | G-3 |
| PERM-020 | Compliance report generation | H-5 | H-6 | G-3 |
| HAND-001 | Standard context packet format | H-7 | — | G-4 |
| HAND-002 | Context packet serializers | H-7 | — | G-4 |
| HAND-003 | Context packet deserializers | H-7 | — | G-4 |
| HAND-004 | Synchronous handoff mode | H-7 | — | G-4 |
| HAND-005 | Asynchronous handoff mode | H-7 | — | G-4 |
| HAND-006 | Security validation of handoff packets | H-5 | H-7 | G-3, G-4 |
| HAND-007 | Handoff routing | H-7 | H-6 | G-4 |
| HAND-008 | Handoff history and audit | H-7 | H-5 | G-4 |
| HAND-009 | Partial context handoff | H-7 | H-6 | G-4 |
| HAND-010 | Context packet compression | H-7 | H-6 | G-4 |
| HAND-011 | Handoff templating | H-7 | H-1 | G-4 |
| HAND-012 | Real-time handoff streaming | H-7 | — | G-4 |
| MCP-001 | Single-registration MCP propagation | H-4 | H-7 | — |
| MCP-002 | Secure credential handling for MCP | H-4 | H-5 | G-3 |
| MCP-003 | MCP server health monitoring | H-4 | H-6 | — |
| MCP-004 | MCP server scoping | H-4 | H-1 | — |
| MCP-005 | MCP server versioning | H-4 | H-6 | — |
| MCP-006 | MCP registry audit trail | H-4 | H-5 | G-3 |
| MCP-007 | Graceful MCP server deregistration | H-4 | H-7 | — |
| MCP-008 | Import from tool-specific MCP configs | H-4 | H-7 | — |
| MCP-009 | MCP capability discovery | H-4 | H-7 | — |
| MCP-010 | MCP server federation | H-4 | H-6 | — |
| COST-001 | Unified usage data collection | H-6 | — | — |
| COST-002 | Four-dimension cost attribution | H-6 | — | — |
| COST-003 | Token-to-cost conversion with live pricing | H-6 | — | — |
| COST-004 | Configurable budget alerts | H-6 | — | — |
| COST-005 | Policy-enforced cost caps | H-6 | H-5 | G-3 |
| COST-006 | Unified cost dashboard | H-6 | — | — |
| COST-007 | Cost data export | H-6 | — | — |
| COST-008 | Cost anomaly detection | H-6 | H-5 | G-3 |
| COST-009 | Per-skill cost attribution | H-6 | H-3 | G-2 |
| COST-010 | Model routing recommendations | H-6 | H-7 | — |
| COST-011 | Chargeback reporting | H-6 | — | — |
| COST-012 | Cloud billing API integration | H-6 | — | — |

---

*End of DOC-103: Capability Requirements Specification*

*Document Owner: LAUP Platform Team*
*Review Cycle: Quarterly or upon major ecosystem change*
*Next Review: 2026-05-25*
