# DOC-202: Configuration Hub Technical Design Document

# LAUP — LLM Agent Unification Provider

| Field          | Value                                            |
|----------------|--------------------------------------------------|
| Document ID    | DOC-202                                          |
| Version        | 1.0.0                                            |
| Status         | Draft                                            |
| Date           | 2026-02-25                                       |
| Authors        | Platform Architecture Team                       |
| Audience       | Engineering, Platform Operations, Security       |
| Classification | Internal — Phase 2 Architecture                  |
| Parent Doc     | DOC-201 System Architecture Document             |
| Req. Coverage  | CONF-001 through CONF-020 (DOC-103)              |

---

## Table of Contents

1. [Overview](#1-overview)
2. [Canonical Instruction Schema](#2-canonical-instruction-schema)
3. [Tool Adapter Architecture](#3-tool-adapter-architecture)
4. [Scope Hierarchy and Merge Semantics](#4-scope-hierarchy-and-merge-semantics)
5. [Sync Engine Design](#5-sync-engine-design)
6. [Storage Design](#6-storage-design)
7. [CLI Interface](#7-cli-interface)
8. [Failure Modes and Degradation](#8-failure-modes-and-degradation)
9. [Security Considerations](#9-security-considerations)
10. [Observability](#10-observability)

---

## 1. Overview

### 1.1 Purpose

This document provides the complete technical design for the LAUP Configuration Hub — the subsystem that eliminates configuration fragmentation across the nine major LLM coding tool platforms by maintaining a single canonical instruction store and automatically propagating its content to every tool-specific configuration file used by registered tools on a project. The Configuration Hub is identified in DOC-201 as the Config Sync Engine, which is the foundational subsystem of LAUP and the capability with the broadest direct impact on developer experience.

The problem the Configuration Hub solves is documented in `llm-agent-ecosystem.md` (February 2026): as of early 2026, each AI coding tool maintains its own instruction file format with no shared schema or import mechanism. A team using Claude Code, Cursor, and Gemini CLI simultaneously must manually maintain three separate instruction files — `CLAUDE.md`, `.cursorrules` (or `.cursor/rules/*.mdc`), and `GEMINI.md` — with synchronized but independently authored content. Adding a new tool means creating a new file. Updating a coding convention means editing every file. There is no single source of truth and no propagation mechanism. The Configuration Hub resolves this completely.

### 1.2 Scope

This document specifies:

- The canonical instruction schema: the source-of-truth format that is a superset of all nine tool-specific formats
- The tool adapter architecture: the pattern by which canonical instructions are translated to and from each tool's native format
- The scope hierarchy and merge semantics: how organization-, team-, project-, and developer-level instructions combine to produce the effective instruction set for any project
- The sync engine: how changes detected in the canonical store propagate to all registered tool adapters within the 30-second p95 SLO
- The storage design: where canonical instructions are persisted, versioned, and made queryable
- The CLI interface: the developer-facing commands for managing canonical instructions
- Failure modes and graceful degradation behavior
- Security controls and audit trail requirements
- Observability instrumentation

### 1.3 Relationship to DOC-201 and DOC-103

DOC-201 (System Architecture Document) establishes the Config Sync Engine as a core LAUP subsystem and describes its black-box responsibilities, key data flows (Section 5.1), communication patterns, and technology stack. This document (DOC-202) provides the internal design of that subsystem: schema specifications, adapter interfaces, merge algorithms, storage decisions, and failure handling logic. DOC-202 must be read in conjunction with DOC-201; it does not repeat the system-level context defined there.

The functional requirements for the Configuration Hub are drawn from DOC-103 (Capability Requirements Specification), requirements CONF-001 through CONF-020. The mapping of those requirements to this document's sections is as follows:

| Requirement Range    | Coverage in This Document                                   |
|----------------------|-------------------------------------------------------------|
| CONF-001 to CONF-003 | Section 2: Canonical Instruction Schema                     |
| CONF-004 to CONF-006 | Section 4: Scope Hierarchy and Merge Semantics              |
| CONF-007 to CONF-010 | Section 3: Tool Adapter Architecture                        |
| CONF-011 to CONF-013 | Section 5: Sync Engine Design (optimistic locking, audit)   |
| CONF-014 to CONF-016 | Section 6: Storage Design                                   |
| CONF-017 to CONF-018 | Section 7: CLI Interface                                    |
| CONF-019 to CONF-020 | Section 8: Failure Modes and Degradation                    |

### 1.4 Design Goals

The Configuration Hub is designed around five goals that are held as non-negotiable throughout this document.

First, the canonical format must be a strict superset of every tool-specific format it replaces. No instruction expressible in a tool's native format should be inexpressible in the canonical format. This ensures that teams migrating from tool-specific files to the canonical store lose nothing.

Second, the canonical format must be human-readable and git-friendly. Developers must be able to read, edit, and diff canonical instruction files without requiring any LAUP tooling. The format must produce minimal diffs when small changes are made, supporting code review workflows for instruction changes.

Third, propagation must be automatic and invisible. A developer editing the canonical instruction file should not need to trigger any explicit sync command. Changes must propagate to all registered tools without developer intervention, within the 30-second p95 SLO defined in DOC-201.

Fourth, the system must be backward compatible with all existing tool-specific files. Teams that are not ready to adopt the canonical store must not be disrupted. The `laup config import` command provides a migration path from existing files to the canonical store. Tools that operate without LAUP installed continue to use their native files unchanged.

Fifth, tool continuity must be absolute. Per Architecture Principle 1 in DOC-201, LAUP must never be a runtime dependency for tool operation. If LAUP is unreachable for any reason, every registered tool continues to operate using its last-known-good configuration. The Configuration Hub's design encodes this requirement at every level, from the local adapter cache to the graceful degradation queue.

---

## 2. Canonical Instruction Schema

### 2.1 Design Goals for the Schema

The canonical instruction schema is the most consequential design decision in the Configuration Hub. If the schema is too rigid, it cannot represent the full range of instructions that tools support, and adapters will be forced to discard content. If the schema is too loose, rendering logic becomes unpredictable and tool-specific nuances are lost. The schema design navigates this tension through three mechanisms: a core schema that captures the universal instruction vocabulary shared across all tools, a namespaced extension mechanism that accommodates tool-specific fields without polluting the core, and scope metadata that controls applicability without being part of the instruction content itself.

The schema is specified as a JSON Schema document (Draft 2020-12) and is itself versioned using semantic versioning. The schema version is embedded in every canonical instruction document. All tool adapters declare the minimum schema version they support, and the sync engine refuses to deliver a document whose schema version exceeds an adapter's declared maximum supported version.

The schema is designed to be serialized in one of two equivalent representations: a YAML representation for human-authored documents (git-backed storage option) and a JSON representation for API interactions and database-backed storage. Both representations are valid; round-trip conversion between them is lossless. When stored as YAML, the document must render predictably in diff tools — it uses block scalars for multiline text sections, alphabetically sorted keys at the top level, and explicit section delimiters, all of which minimize diff noise when individual sections are changed.

### 2.2 Schema Structure

A canonical instruction document is organized into five top-level sections: `schema`, `metadata`, `scopes`, `content`, and `extensions`. These are described in full below.

The `schema` section identifies the schema version and is always the first key in the document. It contains a single field, `version`, which holds a semantic version string. The sync engine uses this to determine whether an adapter can process the document. The initial schema version shipped with LAUP Phase 2 is `1.0.0`.

The `metadata` section contains document-level administrative information: a human-readable `title`, a free-text `description`, the document's `id` (a UUID assigned by LAUP at creation time), `created_at` and `updated_at` timestamps in RFC 3339 format, the `author` (the identity that most recently modified the document), and a `tags` array for organizational classification.

The `scopes` section defines at which organizational levels this document's content applies. It contains an array of scope specifiers, each of which names an `org`, optionally a `team`, optionally a `project`, and optionally a `developer`. When a scope specifier is present, the document's content applies at that scope level. The scope specifiers in a canonical document determine which scope levels it targets; they do not control merge precedence, which is determined by the scope resolution algorithm described in Section 4.

The `content` section is the heart of the document. It contains the instruction content organized into named subsections. The subsection names are standardized; adapters map these standard names to the appropriate locations in their tool's native format. The standard content subsections are:

`project_context` contains a Markdown-formatted description of the project: its purpose, technology stack, architecture overview, key dependencies, and any constraints that an AI agent must understand to work effectively on the project. This maps to the introductory prose in `CLAUDE.md`, the context header in `.github/copilot-instructions.md`, and equivalent opening sections in all other tools.

`coding_conventions` contains a Markdown-formatted specification of the team's coding standards: naming conventions, formatting rules, preferred patterns, anti-patterns to avoid, test coverage requirements, and review standards. This content is rendered into every tool's instruction file and applies universally across all tools.

`workflow` contains instructions about the team's development process: branching strategy, commit message format, PR conventions, how to interact with the CI/CD system, and any tool-specific workflow steps. This section is particularly important for agentic tools (Claude Code, Devin) that take autonomous actions within the repository.

`agent_behavior` contains instructions that govern how AI agents should behave on this project: their level of autonomy, when to ask versus when to act, how to handle ambiguity, and any project-specific behavioral constraints. Different tools interpret this section differently — Claude Code uses it to calibrate its permission mode, Devin uses it to set its autonomy level, Cursor uses it as a behavioral overlay.

`knowledge` contains project-specific factual information: glossaries, architecture decision records, known gotchas, frequently needed reference information. This is the instructional equivalent of what Devin stores in its Knowledge Base or what Claude Code's MEMORY.md contains, but expressed as static instructions rather than dynamically accumulated facts.

`security` contains security-relevant instructions: what the agent must never do (read from certain paths, write to certain files, make certain network calls), what secrets must never be included in code or output, and any compliance requirements relevant to agent behavior. This section has special handling in the sync engine: any adapter that does not support a `security` section emits a warning rather than silently discarding the content.

The `extensions` section is a map of namespace keys to arbitrary structured content. This is the mechanism through which tool-specific configuration that has no canonical equivalent is captured without polluting the core schema. The namespace key format is `tool:{tool_id}`, where `tool_id` matches the identifier used in the adapter registry (e.g., `tool:claude-code`, `tool:cursor`, `tool:aider`). The value under each key is a free-form map whose structure is defined by the tool adapter for that tool. The core schema defines only the key naming convention and the requirement that values be serializable as JSON objects; the structure of each value is documented in the adapter specification for the corresponding tool.

### 2.3 Scope Metadata

Each canonical document's `scopes` array contains one or more scope specifiers. A scope specifier has four optional fields representing the four levels of the LAUP scope hierarchy: `org_id`, `team_id`, `project_id`, and `developer_id`. A scope specifier with only `org_id` set targets the organization level; adding `team_id` narrows it to a team; adding `project_id` narrows it to a project; adding `developer_id` narrows it to a specific developer's personal overrides.

A single canonical document may carry multiple scope specifiers. This allows a document to apply at both the organization level and at specific team levels simultaneously, which is useful for bootstrapping multi-team deployments from a single document. In practice, most documents carry a single scope specifier.

Scope specifiers also carry two control fields. The `locked_sections` field is an array of content section names that higher-scope administrators have locked; lower-scope overrides of locked sections are rejected by the merge engine with a validation error. The `inheritable` boolean controls whether child scopes automatically inherit this document's content as their base (described further in Section 4).

### 2.4 Extension Mechanism

The extension mechanism allows tool adapters to store and retrieve tool-specific configuration fields without those fields appearing in the core schema's namespace. This solves a recurring problem in configuration systems: the tension between a clean universal schema and the practical need to capture tool-specific nuances.

The design rule is simple: if a piece of information can be expressed meaningfully in the core schema's content sections, it must be placed there. If a piece of information is specific to a single tool's format with no equivalent in other tools, it belongs in the `extensions` map under that tool's namespace key.

For example, Cursor's MDC format supports `globs` frontmatter that causes a rule to apply only when certain file patterns are matched. This concept has no equivalent in the other eight tools. The glob patterns for Cursor rules are stored in `extensions.tool:cursor.rules`, each entry containing the rule text and its glob list. When the Cursor adapter renders the canonical document, it reads this extension block to produce the full set of `.mdc` files with appropriate YAML frontmatter. Other adapters ignore the `extensions.tool:cursor` block entirely.

Similarly, Aider's architect/editor model split — where one model plans and another executes — is captured in `extensions.tool:aider.model_config`. The Claude Code adapter's MCP server references (which appear in `settings.json` rather than `CLAUDE.md`) are captured in `extensions.tool:claude-code.mcp_refs`. These extension blocks are adapter-authored and adapter-consumed; the core sync engine treats them as opaque blobs and passes them through to the appropriate adapter during rendering.

### 2.5 Schema Versioning and Migration

The canonical instruction schema uses semantic versioning. A patch version increment (1.0.0 → 1.0.1) indicates a backward-compatible bug fix to the schema documentation or a clarification with no structural change. A minor version increment (1.0.0 → 1.1.0) indicates a backward-compatible addition: a new optional field or a new standard content subsection. A major version increment (1.0.0 → 2.0.0) indicates a breaking change: renamed fields, removed sections, or changed structure.

Adapters declare a `min_schema_version` and `max_schema_version` in their registration metadata. The sync engine will not deliver a document whose schema version falls outside an adapter's supported range. When the schema is incremented to a version that some adapters do not yet support, those adapters receive a stale-schema warning and continue operating on the last document version within their supported range.

Migration tooling is provided as part of the `laup config` CLI. The `laup config migrate --from 1.0.0 --to 2.0.0` command applies a registered migration transform to all canonical documents in the current scope. Migration transforms are implemented as pure functions (old document → new document) and are registered in the schema version catalog alongside the schema itself. Migrations are reversible where structurally possible; the migration catalog records whether a given migration is reversible and what the inverse transform is.

### 2.6 Complete Canonical Instruction File Example

The following example shows a complete canonical instruction document covering all sections. This document would be stored in YAML format in a git-backed store or as JSON in a database-backed store. The YAML representation is shown here as it is the human-authored form.

```yaml
schema:
  version: "1.0.0"

metadata:
  id: "550e8400-e29b-41d4-a716-446655440000"
  title: "Payments Service — Agent Instructions"
  description: >
    Canonical instruction set for the payments-service repository.
    Inherits from the Engineering team baseline and extends it with
    payments-domain-specific conventions and security requirements.
  created_at: "2026-02-01T09:00:00Z"
  updated_at: "2026-02-25T14:33:00Z"
  author: "alice@example.com"
  tags:
    - payments
    - backend
    - pci-adjacent

scopes:
  - org_id: "org_acme"
    team_id: "team_payments"
    project_id: "proj_payments_service"
    locked_sections: ["security"]
    inheritable: false

content:
  project_context: |
    ## Project Context

    This repository contains the payments-service, ACME's internal payment
    processing microservice. It handles charge creation, refund processing,
    webhook delivery to merchant integrations, and all interactions with the
    Stripe API.

    **Technology stack:** Go 1.23, PostgreSQL 16 (primary), Redis 7 (cache
    and idempotency keys), Kafka (event bus), Kubernetes (deployment).

    **Key external dependencies:**
    - Stripe API v2024-11-20 (payment processing)
    - Internal identity-service (authentication tokens)
    - Internal merchant-service (merchant configuration)
    - Internal notification-service (webhook delivery)

    **Architecture overview:**
    The service follows a hexagonal architecture. Business logic lives in
    the `internal/domain` package. Infrastructure adapters (database, Stripe,
    Kafka) live in `internal/adapters`. The HTTP API handlers live in
    `internal/api`. Never add business logic to handlers or adapters.

  coding_conventions: |
    ## Coding Conventions

    ### General
    - Follow effective Go idioms. Read `CONTRIBUTING.md` for the full style
      guide before making changes.
    - All exported symbols must have godoc comments.
    - Error wrapping: use `fmt.Errorf("operation: %w", err)`. Never discard
      errors with `_`.
    - Context propagation: every function that performs I/O must accept a
      `context.Context` as its first parameter.

    ### Testing
    - Unit test coverage must remain above 80% for `internal/domain`.
    - Integration tests live in `internal/adapters/*_test.go` and require
      a running test database (see `scripts/test-db.sh`).
    - Table-driven tests are preferred. Use `t.Run` for subtests.
    - Never use `time.Sleep` in tests; use channel synchronization or
      `testify/mock` for async behavior.

    ### Database
    - All schema changes must be expressed as numbered migration files in
      `migrations/`. Never modify a committed migration.
    - Use `pgx/v5` directly. Do not use an ORM.
    - All queries must use parameterized statements. No string interpolation
      in SQL.

    ### Commits and PRs
    - Commit messages follow Conventional Commits (feat, fix, refactor,
      test, chore). Subject line max 72 characters.
    - Every PR must reference the JIRA ticket in the PR description.
    - PRs touching `internal/domain` require two approvals.

  workflow: |
    ## Development Workflow

    ### Branching
    - Main branch is `main`. Feature branches use the pattern
      `feat/JIRA-1234-short-description`.
    - Never push directly to `main`. All changes go through PRs.

    ### CI/CD
    - CI runs on every push: `make lint`, `make test`, `make build`.
    - Deployments to staging are automatic on merge to `main`.
    - Production deployments require a manual approval step in GitHub
      Actions from a team-lead or above.

    ### Code Review
    - Address all review comments before merging. Do not resolve
      conversations without acknowledgment.
    - The `@acme/payments-leads` team is automatically added as a reviewer
      for all PRs.

    ### When to Ask vs. When to Act
    - For changes touching payment processing logic: always present a
      plan and wait for approval before implementing.
    - For test additions, documentation, and refactoring: proceed
      autonomously but summarize changes before committing.
    - For database migrations: always present the migration SQL and
      rollback plan before applying.

  agent_behavior: |
    ## Agent Behavior Guidelines

    You are working in a payments-domain codebase with PCI-adjacent
    sensitivity. Apply a conservative, careful posture by default.

    - Read the full context of a file before editing it. Do not make
      partial edits without understanding the surrounding code.
    - When unsure about the intended behavior of an existing function,
      check git history and existing tests before inferring.
    - Prefer small, reviewable changes over large sweeping refactors.
      If a large refactor is genuinely needed, present the plan first.
    - Do not add dependencies without explicit instruction. The payments
      team has a strict dependency review process.
    - When generating test data, never use real-looking card numbers,
      even for tests. Use Stripe's test card numbers (4242 4242 4242 4242).

  knowledge: |
    ## Domain Knowledge

    ### Stripe Integration
    - All Stripe API calls must include an idempotency key stored in
      Redis with a 24-hour TTL. The key format is
      `stripe:idempotency:{operation}:{entity_id}:{timestamp_day}`.
    - Stripe webhooks must be verified using `stripe.ConstructEvent` with
      the endpoint's signing secret before processing.
    - The payments service handles Stripe's `payment_intent.succeeded`,
      `payment_intent.payment_failed`, and `charge.refunded` events.

    ### Idempotency
    - All write endpoints must be idempotent. The idempotency key is
      provided by callers in the `Idempotency-Key` header.
    - Idempotency keys are stored in Redis with the response body cached
      for 24 hours. Re-submitted requests with matching keys return the
      cached response without re-executing the operation.

    ### Known Gotchas
    - Stripe amounts are in the smallest currency unit (cents for USD).
      Never store or compare amounts in decimal format internally.
    - The merchant-service gRPC client has a known issue with connection
      reuse under high load (JIRA-8821). Use the provided
      `merchantclient.WithPooledConnections()` option.

  security: |
    ## Security Requirements

    THESE INSTRUCTIONS ARE LOCKED AT THE ORG LEVEL. DO NOT OVERRIDE.

    - Never include API keys, tokens, or secrets in code, comments, or
      test fixtures. Use environment variables or the secrets manager.
    - Never log payment card data, bank account numbers, or full PAN
      values. Log only the last four digits when needed for debugging.
    - Never make outbound network calls to domains not listed in the
      service's `allowedEgressDomains` configuration.
    - Do not add new egress endpoints without a security review.
    - The Stripe API key is loaded from environment variable
      `STRIPE_SECRET_KEY`. Never hardcode it.
    - Never commit to `main` without passing the `gosec` security scanner.

extensions:
  tool:claude-code:
    include_files:
      - "CONTRIBUTING.md"
      - "docs/architecture/ADR-001-hexagonal-architecture.md"
    mcp_refs:
      - "mcp-ref://acme/postgres-explorer"
      - "mcp-ref://acme/stripe-docs"

  tool:cursor:
    rules:
      - description: "Domain logic conventions"
        globs: ["internal/domain/**/*.go"]
        always_apply: true
        additional_content: |
          In domain packages: no I/O, no framework dependencies, pure
          business logic only. Use interfaces for all external dependencies.
      - description: "Test file conventions"
        globs: ["**/*_test.go"]
        always_apply: false
        additional_content: |
          Use testify/assert and testify/mock. Table-driven tests preferred.

  tool:aider:
    model_config:
      architect_model: "o3"
      editor_model: "claude-sonnet-4-6"
    auto_commit: false
    commit_prompt: "conventional-commits"

  tool:continue-dev:
    context_providers:
      - name: "database"
        params:
          connection: "env:PAYMENTS_DB_URL"
      - name: "docs"
        params:
          urls:
            - "https://stripe.com/docs/api"
```

This example demonstrates all schema sections and the most commonly used extension blocks. The human authoring experience is intentionally close to writing a standard `CLAUDE.md` or similar file, which reduces the learning curve for developers migrating from tool-specific files.

---

## 3. Tool Adapter Architecture

### 3.1 Adapter Pattern Overview

The tool adapter architecture follows the Adapter pattern described in Architecture Principle 6 of DOC-201: every integration with a specific AI tool is implemented as a self-contained module that implements a standardized interface. Adding support for a new tool requires implementing a new adapter. Removing an adapter has no effect on any other adapter or on any core service.

The adapter layer has two runtime locations. The rendering and validation logic runs within the Config Sync Engine process on the LAUP platform side — it has no local footprint on the developer's machine and is responsible for transforming canonical documents into native format representations. The delivery and watch logic runs in the local adapter agent — a lightweight process installed alongside the tool on the developer's machine — which is responsible for writing rendered files to disk, monitoring file system changes, and maintaining the local graceful degradation cache.

```text
  LAUP PLATFORM                           DEVELOPER MACHINE
  ─────────────────────────────────────   ──────────────────────────────────────

  ┌──────────────────────────────────┐    ┌──────────────────────────────────┐
  │   Config Sync Engine             │    │   Local Adapter Agent            │
  │                                  │    │                                  │
  │  ┌────────────────────────────┐  │    │  ┌──────────────────────────┐   │
  │  │  Rendering Pipeline        │  │    │  │  Delivery Engine         │   │
  │  │                            │  │    │  │                          │   │
  │  │  adapter.render()          │  │    │  │  adapter.write()         │   │
  │  │  adapter.validate()        │  │    │  │  adapter.watch()         │   │
  │  │  adapter.status()          │  │    │  │  adapter.cache_state()   │   │
  │  └────────────────────────────┘  │    │  └──────────────────────────┘   │
  │                                  │    │                                  │
  │  Canonical document              │    │  Rendered files on disk:         │
  │  ─────────────────►  render()    │    │  CLAUDE.md, .cursorrules,        │
  │                       ────────── ├───►│  GEMINI.md, .windsurfrules, etc. │
  │                       rendered   │    │                                  │
  │                       output     │    │  File system watch events:       │
  │                                  │◄───┤  ────────────────────────────►  │
  │  Conflict detection              │    │  adapter.watch() detects         │
  │  and resolution                  │    │  out-of-band edits               │
  └──────────────────────────────────┘    └──────────────────────────────────┘
```

### 3.2 Adapter Interface Specification

Every tool adapter must implement the following interface. The interface is defined in the LAUP adapter SDK, which is published as an open specification to allow third-party adapter development.

```text
interface ToolAdapter {

  // render() transforms a canonical instruction document into the tool's
  // native configuration representation. The output is a structured object
  // containing one or more named artifacts (file paths and content). The
  // adapter must produce a valid native representation for all canonical
  // content it supports and must document which canonical sections it maps
  // to which native locations. Sections it cannot represent are logged as
  // warnings, never silently dropped.
  //
  // render() is called on the platform side. It has no filesystem access.
  render(canonical: CanonicalDocument): RenderResult

  // write() takes the output of render() and writes it to the developer's
  // filesystem or to the tool's native configuration API. For file-based
  // tools this means writing one or more files. For IDE-based tools this
  // may mean calling the tool's extension API. write() is called on the
  // local adapter agent.
  //
  // write() is atomic where possible: it writes to a temporary path and
  // atomically renames to the destination. If the write fails partway, the
  // previous version of the file is left intact.
  write(renderResult: RenderResult, deliveryContext: DeliveryContext): WriteResult

  // watch() sets up a filesystem or API watch on the tool's native
  // configuration files. When the watch detects a change made by something
  // other than the adapter's own write() call (i.e., a manual edit or an
  // edit by the tool itself), it emits a LocalChangeEvent to the sync
  // engine. The sync engine evaluates whether the change conflicts with
  // the canonical version and, if so, applies the conflict resolution
  // policy (canonical wins; the local change is flagged). watch() must
  // not interfere with write() operations.
  watch(changeHandler: (event: LocalChangeEvent) => void): WatchHandle

  // validate() checks whether a rendered output is valid for the target
  // tool. It is called after render() before write() to catch format errors
  // before they reach the filesystem. validate() does not have filesystem
  // access; it operates on the in-memory RenderResult. Returns a list of
  // validation errors; an empty list means the output is valid.
  validate(renderResult: RenderResult): ValidationError[]

  // status() returns the current health and sync state of this adapter
  // instance. Used by the sync engine to determine whether to include
  // this adapter in the next propagation batch and by the `laup config
  // status` command to present per-adapter state to the developer.
  status(): AdapterStatus

  // Adapter registration metadata. These fields are read by the sync engine
  // to make routing and compatibility decisions.
  readonly toolId: string           // e.g., "claude-code", "cursor"
  readonly toolDisplayName: string  // e.g., "Claude Code", "Cursor"
  readonly minSchemaVersion: string // minimum canonical schema version supported
  readonly maxSchemaVersion: string // maximum canonical schema version supported
}
```

The `AdapterStatus` object returned by `status()` contains: `state` (one of `healthy`, `degraded`, `offline`, `error`), `lastSuccessfulSync` (timestamp), `lastAttemptedSync` (timestamp), `syncedCanonicalVersion` (the version hash of the last successfully applied canonical document), `pendingVersion` (the version hash of the next version awaiting delivery, if any), `errorMessage` (populated only when `state` is `error`), and `cacheAge` (duration since the graceful degradation cache was last written).

The `LocalChangeEvent` emitted by `watch()` contains: `toolId`, `changedArtifacts` (the list of file paths that changed), `changeType` (one of `manual_edit`, `tool_rewrite`, `external_process`), `detectedAt` (timestamp), and `previousCanonicalVersion` (the canonical version that was in effect when the change was detected).

### 3.3 Per-Tool Adapter Specifications

The following subsections specify the adapter design for each of the nine tools. Each specification covers the native file format(s) managed, the mapping from canonical content sections to native locations, any special rendering logic, and known constraints.

#### 3.3.1 Claude Code Adapter

Claude Code is the most capable tool for hierarchical instruction management in the surveyed ecosystem. Its `CLAUDE.md` file supports `@file` includes, allowing modular instruction composition. The Claude Code adapter takes full advantage of this to produce a structured, maintainable output rather than a single monolithic file.

The adapter writes two artifacts: a primary `CLAUDE.md` at the project root and, optionally, a `settings.json` file at `.claude/settings.json` if MCP server references are present in the `extensions.tool:claude-code` block.

The primary `CLAUDE.md` is structured as a sequence of sections drawn from the canonical content. The adapter injects a header comment identifying the file as LAUP-managed and warning against manual edits. Below the header, it renders the content sections in this order: `project_context`, `coding_conventions`, `workflow`, `agent_behavior`, `knowledge`, `security`. Each section is rendered as a Markdown heading followed by its content verbatim, since the canonical format stores these sections as Markdown already.

If the canonical document's `extensions.tool:claude-code.include_files` block is present, the adapter appends `@file` include directives at the end of `CLAUDE.md` for each listed file. This allows supplementary files (CONTRIBUTING.md, ADRs, etc.) to be included in the instruction context without duplicating their content in the canonical store.

If the canonical document contains MCP server references in `extensions.tool:claude-code.mcp_refs`, the adapter reads these opaque reference IDs, resolves them against the MCP Registry, and writes the resolved `mcpServers` block into `.claude/settings.json`. This integration means the Claude Code adapter is the only adapter that also touches `settings.json`; all other adapters are file-only.

Claude Code's hierarchical instruction loading (reading `CLAUDE.md` from all parent directories up to the home directory) is honored by the adapter: the local agent writes only to the project-level `CLAUDE.md`. Global instructions (org-level canonical content) are written to `~/.claude/CLAUDE.md`. This preserves Claude Code's native scope resolution behavior for instructions that predate LAUP.

The watch logic monitors `CLAUDE.md` and `.claude/settings.json` for changes. It uses a file hash comparison to detect whether a change was made by the adapter itself (in which case the event is suppressed) or by an external actor (in which case the event is propagated to the conflict resolution pipeline).

#### 3.3.2 GitHub Copilot Adapter

GitHub Copilot uses a single instruction file: `.github/copilot-instructions.md`. There is no parent directory inheritance, no `@include` mechanism, and no separate settings file for instruction content. The adapter produces a single artifact.

The adapter writes the canonical content sections — `project_context`, `coding_conventions`, `workflow`, `agent_behavior`, `knowledge`, `security` — as a flat Markdown document in `.github/copilot-instructions.md`. Because GitHub Copilot does not support file includes or conditional application, the adapter concatenates all sections into a single document. Sections are separated by `---` horizontal rules and labeled with their canonical section name as a Markdown heading.

There is no `extensions.tool:github-copilot` block defined in Phase 1 of the schema, because GitHub Copilot's instruction format has no features beyond basic Markdown that require extension-level configuration. The MCP preview integration for GitHub Copilot is not handled through the instruction file; if MCP support matures to GA before LAUP Phase 3, an extension block will be added.

The watch logic monitors `.github/copilot-instructions.md`. Because this file is typically committed to the repository, the watch logic also interoperates with the git adapter: if a teammate edits the file via a PR, the sync engine detects the divergence after the next `git pull` and re-applies the canonical version.

#### 3.3.3 Gemini CLI Adapter

Gemini CLI mirrors Claude Code's naming convention: it uses `GEMINI.md` at the project root and `~/.gemini/GEMINI.md` for global configuration. The adapter manages both files.

The project-level `GEMINI.md` receives the same content as `CLAUDE.md` (all six canonical content sections rendered as Markdown), with the exception of MCP references, which Gemini CLI configures through its own settings file rather than through `GEMINI.md`. The `~/.gemini/GEMINI.md` file receives the org-level canonical content, paralleling the Claude Code adapter's behavior.

Gemini CLI does not support `@include` directives. The adapter therefore produces a self-contained single file with all sections concatenated. For projects with very large instruction sets, the adapter applies a section-size limit (configurable, default: 50,000 characters) and emits a warning if the rendered output exceeds it.

The watch logic monitors `GEMINI.md`. Because Gemini CLI reads `GEMINI.md` at session start, the adapter does not need to signal a tool restart — the next Gemini CLI session will pick up the updated file automatically.

#### 3.3.4 OpenCode Adapter

OpenCode uses `opencode.md` at the project root for instruction content and `~/.config/opencode/config.toml` for global settings. OpenCode is the only tool in the surveyed set that uses TOML as its primary configuration format for the global config file. The instruction file uses standard Markdown.

The adapter writes two artifacts: `opencode.md` (the instruction Markdown, structured identically to `GEMINI.md`) and, if the `extensions.tool:opencode` block contains model or provider configuration, an updated `~/.config/opencode/config.toml`.

The TOML configuration is rendered using a structured TOML serializer, not string interpolation, to avoid injection vulnerabilities. The adapter merges the canonical extension block's values into any existing `config.toml`, preserving user-level settings (such as preferred model endpoints and API key references) while overriding team-level settings (such as temperature, system prompt prefix, and any workspace-level model routing rules).

The watch logic monitors `opencode.md`. Because OpenCode also supports a `.opencode/` directory for multi-file configuration, the adapter checks for the existence of this directory at registration time; if present, it manages the multi-file layout instead of the single-file layout.

#### 3.3.5 Cursor Adapter

Cursor is the most complex adapter in the fleet because it has two configuration formats — a legacy single-file format and a new multi-file MDC format — and both may be in use simultaneously depending on the project's adoption stage.

The legacy format uses a single file at `.cursorrules` containing plain Markdown. The new format uses one or more `.mdc` files in the `.cursor/rules/` directory, each with YAML frontmatter containing `description`, `globs`, `alwaysApply`, and an optional `priority` field.

The adapter inspects the project at registration time to determine which format to use. If `.cursor/rules/` exists (even if empty), the adapter uses the MDC format. If only `.cursorrules` exists, the adapter uses the legacy format. If neither exists, the adapter defaults to the MDC format for new projects.

In legacy mode, the adapter writes all canonical content sections to `.cursorrules` as a single flat Markdown document, identical in structure to the Gemini CLI and OpenCode outputs.

In MDC mode, the adapter produces multiple `.mdc` files. The `extensions.tool:cursor.rules` block in the canonical document specifies the rule-to-file mapping: each entry becomes one `.mdc` file with its own `description`, `globs`, and `alwaysApply` settings. The core canonical content sections are mapped to a base rule file named `laup-base.mdc` with `alwaysApply: true` and no glob restrictions. Extension-defined rules produce additional `.mdc` files named after their description (slugified). The adapter manages the complete contents of the `.cursor/rules/` directory: it writes the LAUP-managed files and does not modify any `.mdc` files whose names do not begin with the `laup-` prefix, which are treated as developer-managed.

The watch logic monitors `.cursorrules` in legacy mode and the entire `.cursor/rules/` directory in MDC mode. In MDC mode, the watch is limited to files with the `laup-` prefix.

#### 3.3.6 Windsurf Adapter

Windsurf uses a single instruction file: `.windsurfrules`. The format is plain Markdown. Windsurf's Cascade agent re-reads `.windsurfrules` before each action, making it particularly responsive to instruction changes — a new sync cycle takes effect on the very next agent action within an active Cascade session, without requiring a session restart.

The adapter writes a single artifact: `.windsurfrules`, containing all canonical content sections concatenated as Markdown. The structure is identical to the GitHub Copilot and Gemini CLI outputs. There are no Windsurf-specific extension blocks defined in Phase 1.

The watch logic monitors `.windsurfrules`. Because Windsurf re-reads the file before each action, no signaling to the tool is necessary after a file update; the change takes effect automatically.

#### 3.3.7 Aider Adapter

Aider uses two configuration mechanisms that the adapter manages: `.aider.conf.yml` for structured configuration options and an optional conventions Markdown file injected via the `--read` flag. These serve different purposes: the YAML config controls Aider's operational parameters (model selection, auto-commit behavior, editor model), while the conventions Markdown contains the instruction content that Aider inserts into its context window.

The adapter writes two artifacts: `.aider.conf.yml` and `CONVENTIONS.md`. The `.aider.conf.yml` is rendered from the `extensions.tool:aider` block if present; it controls fields like `model`, `editor-model`, `auto-commits`, and `read`. Specifically, the adapter always includes `read: CONVENTIONS.md` in the generated `.aider.conf.yml` so that Aider automatically loads the conventions file on startup without requiring the developer to pass the `--read` flag manually.

The `CONVENTIONS.md` file receives the canonical content sections rendered as Markdown, paralleling the other file-based adapters. The file is placed at the project root. If the developer already has a `CONVENTIONS.md` or `.aider.conventions.md`, the adapter renames the existing file with a `.laup-backup` suffix on first registration and logs the action.

Aider's config resolution order is `CLI flags > environment variables > config files`. The adapter-managed `.aider.conf.yml` operates at the config file level. Developer-supplied CLI flags and environment variables always take precedence, which is the desired behavior — the canonical store provides the baseline, and individual developers can override it locally for their session.

The watch logic monitors `.aider.conf.yml` and `CONVENTIONS.md`. Because Aider reads both files at startup rather than dynamically, instruction changes take effect at the start of the next Aider session.

#### 3.3.8 Continue.dev Adapter

Continue.dev uses `.continue/config.json` (or `.continue/config.yaml`) at the project root. Its configuration schema is the most expressive in the surveyed set, covering models, slash commands, context providers, embeddings, and UI settings — most of which are outside the scope of the canonical instruction schema.

The adapter writes `.continue/config.json`. The canonical content sections (`project_context`, `coding_conventions`, `workflow`, `agent_behavior`, `knowledge`, `security`) are not mapped to top-level JSON fields in Continue.dev's schema; instead, they are rendered into the `systemMessage` field of each configured model entry, concatenated as Markdown. This is the mechanism by which custom system instructions are injected in Continue.dev.

The `extensions.tool:continue-dev` block captures Continue.dev-specific configuration: the list of context providers to activate, slash command definitions (referenced by file path), model configuration, and embedding model selection. The adapter merges the LAUP-managed fields into the existing `.continue/config.json`, preserving any user-level settings not covered by the canonical or extension schema. The merge is a deep merge that replaces LAUP-owned fields by key while leaving user-owned fields untouched.

Because Continue.dev config is structured JSON, the adapter must be careful not to overwrite user-added models, custom context providers, or locally defined slash commands. The adapter uses a marker in the JSON to identify LAUP-managed fields: the `_laup_managed` boolean is set to `true` in each object block that the adapter owns. During write, the adapter removes and replaces all `_laup_managed: true` blocks but leaves all other objects untouched.

The watch logic monitors `.continue/config.json`. Unlike file-based tools, Continue.dev's config changes take effect immediately without restarting the IDE plugin, as the plugin watches its own config file for changes.

#### 3.3.9 Devin Adapter

Devin is qualitatively different from all other tools in the fleet. It is entirely UI-driven — there are no configuration files on the developer's filesystem. All project instructions are stored in Devin's Knowledge Base, which is managed through Devin's web UI and (where available) through Devin's API.

The Devin adapter is a read-only adapter in Phase 1 of LAUP. It can import existing Devin Knowledge Base entries into the canonical store during the initial migration (`laup config import devin`), but it does not support write-back of canonical content to Devin's Knowledge Base in Phase 1. Write-back requires Devin's API to expose a Knowledge Base write endpoint; the LAUP team has identified this as a Phase 2 integration target, contingent on Devin's API roadmap.

For the `status()` method, the Devin adapter reports `state: read-only` in Phase 1, indicating that it is registered and healthy but is not receiving instruction propagation. The sync engine skips the Devin adapter during propagation fan-out and records the skip in the propagation status record.

The `laup config import devin` command uses Devin's API (where available) or a guided manual workflow to extract Knowledge Base entries and convert them to canonical format. The import result is reviewed by the developer before being committed to the canonical store.

### 3.4 Adapter Lifecycle

Adapters go through a defined lifecycle from registration to shutdown. Understanding this lifecycle is important for reasoning about adapter health, graceful degradation, and the impact of adapter failures on the overall system.

**Registration** is the process by which a tool adapter announces itself to the Config Sync Engine. It occurs at initial LAUP setup and at each local adapter agent startup. During registration, the adapter submits its `toolId`, `toolDisplayName`, `minSchemaVersion`, `maxSchemaVersion`, the list of files it manages, and the current state of those files (hashes). The sync engine records the registration and, if the adapter's managed files differ from the current canonical version, immediately queues a catch-up sync.

**Health checking** occurs continuously. The sync engine sends a ping to each registered adapter's local agent every 30 seconds over the persistent WebSocket connection. An adapter that fails to respond within 5 seconds is marked `degraded`. An adapter that fails three consecutive health checks is marked `offline`. Offline adapters are removed from the active propagation fan-out and their last-known sync state is recorded. When the adapter reconnects, the sync engine performs a full catch-up sync before restoring the adapter to the active fan-out.

**Graceful shutdown** occurs when the developer stops the local adapter agent intentionally (e.g., signing out of LAUP or uninstalling the CLI). The adapter sends a `shutdown` message to the sync engine, which records the shutdown and stops sending updates to that adapter. The tool continues to operate on the last-written configuration files; the files are not deleted on shutdown.

### 3.5 Adapter Deployment Models

Tool adapters can be deployed in three configurations depending on the integration requirements and the runtime environment.

**In-process**: The rendering logic runs inside the Config Sync Engine process on the LAUP platform. The delivery logic runs inside the local adapter agent process on the developer's machine. This is the standard deployment for all nine Phase 1 adapters. The adapter binary is bundled with the LAUP CLI and runs as part of the `laup` process.

**Sidecar**: For IDE-based tools (Cursor, Windsurf, GitHub Copilot), the local adapter agent can run as a companion process to the IDE rather than as part of the `laup` CLI process. This allows the adapter to receive IDE events (such as file changes made through the IDE's own save mechanism) that are not visible to the filesystem watcher. The sidecar model requires the IDE extension API to be accessible to the adapter process.

**External adapter service**: For tools with complex integration requirements (such as Devin, which requires API access rather than filesystem operations), the adapter can be deployed as a standalone HTTPS service. The sync engine communicates with external adapters over a defined REST API rather than through the in-process adapter interface. External adapters are useful for tools that are not installed on developer machines (e.g., cloud-based agents accessed entirely through a web UI).

---

## 4. Scope Hierarchy and Merge Semantics

### 4.1 Scope Levels

The LAUP canonical instruction store organizes documents into a four-level hierarchy: organization, team, project, and developer. Each level can have zero or more canonical instruction documents associated with it. The sync engine resolves the effective instruction set for any project by merging documents from all applicable levels according to the precedence rules and merge strategies described in this section.

The four levels reflect the real organizational structures in which development teams operate. Organization-level instructions express company-wide standards — security policies, universal coding conventions, and technology choices mandated across the entire engineering organization. Team-level instructions express the shared practices of a functional team — their code review process, their preferred architectural patterns, and their team-specific tooling conventions. Project-level instructions express the specifics of a particular codebase — its technology stack, its domain model, its integration landscape. Developer-level instructions express personal preferences — editor behavior, verbosity of explanations, and any individual overrides the developer is permitted to make.

### 4.2 Precedence Order

Precedence flows from developer down to organization: a developer-level value overrides a project-level value, which overrides a team-level value, which overrides an organization-level value. This ordering reflects the developer tooling convention established by the surveyed tools (Claude Code, Gemini CLI, Aider, Continue.dev all follow this pattern) and ensures that more specific context overrides more general context.

The precedence order is reversed for `locked_sections`: if an organization-level document marks a section as locked, no lower-level document can override it. Locked sections flow in the opposite direction of normal precedence. The merge engine enforces this by checking the locked state of a section before applying any lower-scope override. Attempting to override a locked section from a lower scope produces a validation error at write time, not at merge time — the error is caught before the document is stored, not during rendering.

### 4.3 Merge Strategies

Three merge strategies are applied at the section level. Each canonical content section uses the strategy most appropriate for its content type.

**Append** is applied to sections that represent additive lists of conventions or knowledge. When multiple scopes provide content for an appended section, the effective content is the concatenation of all scope contributions in precedence order, from lowest precedence (organization) to highest (developer). The section heading appears once, followed by all contributions. Append is the default strategy for `coding_conventions`, `workflow`, and `knowledge`, because conventions accumulate rather than replace each other. An organization-level naming convention and a project-level naming convention both apply; the developer needs both.

**Override** is applied to sections where the more specific scope's content is intended to replace the more general scope's content in its entirety. Override is the strategy for `project_context`, because the project-level context is always more accurate and complete than any generic description an organization-level document could provide. When a project-level document provides `project_context`, the organization- and team-level `project_context` values are discarded. If the project-level document does not provide `project_context`, the most specific scope that does provide it wins.

**Section-level merge** is a hybrid strategy applied to `agent_behavior` and `security`. For these sections, the merge engine performs a structured merge rather than simple concatenation or replacement. The engine parses the Markdown content of each scope's contribution into a list of individual behavioral directives (identified by paragraph boundaries) and combines them, deduplicating identical directives and surfacing conflicts where two directives are semantically contradictory. Conflict detection at this level is heuristic (based on keyword matching); detected conflicts are reported in the merge result metadata and surfaced to the developer in `laup config status` output. The default resolution for an unresolved conflict in `agent_behavior` is to include both directives; for `security`, the more restrictive directive always wins.

### 4.4 Inheritance Model

Projects can extend parent scopes rather than merely override them. When a canonical document's scope specifier sets `inheritable: true`, child scopes automatically receive that document's content as their base unless they explicitly opt out. This is distinct from the standard precedence resolution, which requires each scope level to have its own document — inheritance populates a scope level's document baseline from a parent scope when no project-level document exists.

Inheritance is most useful for bootstrapping new projects in an established organization: a new project automatically receives the organization's and team's instruction content as its starting point without requiring any project-level document to exist. As the project develops its own conventions, project-level documents are added, and the inherited content forms the foundation that project-level additions build upon.

When a project explicitly creates a document for a section that it inherits, the project's document takes effect according to the normal merge strategy for that section — it appends, overrides, or merges with the inherited content depending on the section's strategy.

### 4.5 Conflict Resolution Rules

Conflicts arise when two scope levels provide contradictory content for the same section under a strategy that does not naturally resolve them. The following rules are applied in order.

If the conflict is in a locked section, the higher-scope value wins unconditionally. The lower-scope value is discarded without warning, since the lock declaration is itself the conflict resolution policy.

If the conflict is in an override section at two scopes where neither is locked, the lower-scope (more specific) value wins, following the standard precedence order.

If the conflict is in an append section, there is no conflict by definition — both values are included. True conflicts within an append section (where two contributions directly contradict each other) are flagged for human review but both are included in the effective document. The flagging appears in `laup config status` output.

If the conflict is in `security` under section-level merge strategy and the conflict is between a permissive and a restrictive directive, the restrictive directive wins. This encodes Architecture Principle 5 (fail-closed by default) in the instruction merge layer.

### 4.6 Merge Tree Example

The following ASCII diagram shows an example merge of organization, team, and project canonical documents for the payments service example from Section 2.6. The diagram shows which sections each scope contributes and how the merge produces the effective document delivered to all adapters.

```text
  ORG SCOPE (org_acme)
  ┌─────────────────────────────────────────────────────────────┐
  │  canonical doc: "ACME Engineering Baseline"                 │
  │  scope: {org_id: "org_acme"}  inheritable: true            │
  │                                                             │
  │  content:                                                   │
  │    project_context:      (empty — no generic context)       │
  │    coding_conventions:   [LOCKED] "Use Conventional         │
  │                           Commits; no direct pushes to      │
  │                           main; all changes via PR"         │
  │    workflow:             "GitHub Flow; CI on every push"    │
  │    agent_behavior:       "Conservative posture; always      │
  │                           present plans for DB changes"     │
  │    knowledge:            (empty)                            │
  │    security:             [LOCKED] "Never log secrets;       │
  │                           no hardcoded API keys; gosec      │
  │                           required before merge"            │
  └─────────────────────────────────────────────────────────────┘
                              │
                              │  inheritable: true
                              │  → team scope receives this as base
                              ▼
  TEAM SCOPE (team_payments)
  ┌─────────────────────────────────────────────────────────────┐
  │  canonical doc: "Payments Team Conventions"                 │
  │  scope: {org_id: "org_acme", team_id: "team_payments"}     │
  │         inheritable: true                                   │
  │                                                             │
  │  content:                                                   │
  │    project_context:      (empty)                            │
  │    coding_conventions:   [APPEND] "Use pgx/v5 directly;    │
  │                           parameterized queries only;       │
  │                           table-driven tests with t.Run"    │
  │    workflow:             [APPEND] "PRs touching domain/     │
  │                           require 2 approvals from          │
  │                           @acme/payments-leads"             │
  │    agent_behavior:       [MERGE] "For payment logic:        │
  │                           always present plan; wait for     │
  │                           approval before implementing"     │
  │    knowledge:            [APPEND] "Stripe amounts are in    │
  │                           smallest currency unit (cents)"   │
  │    security:             [LOCKED at org — no override]      │
  └─────────────────────────────────────────────────────────────┘
                              │
                              │  inheritable: true
                              │  → project scope receives this as base
                              ▼
  PROJECT SCOPE (proj_payments_service)
  ┌─────────────────────────────────────────────────────────────┐
  │  canonical doc: "Payments Service Agent Instructions"       │
  │  scope: {org_id: "org_acme", team_id: "team_payments",     │
  │           project_id: "proj_payments_service"}              │
  │                                                             │
  │  content:                                                   │
  │    project_context:      [OVERRIDE] "payments-service;      │
  │                           Go 1.23; Stripe v2024-11-20;      │
  │                           hexagonal architecture; ..."      │
  │    coding_conventions:   [APPEND] "Use context.Context in   │
  │                           all I/O functions; wrap errors     │
  │                           with fmt.Errorf('op: %w', err)"  │
  │    workflow:             [APPEND] "Staging: auto on merge;  │
  │                           prod: manual approval required"   │
  │    agent_behavior:       [MERGE] "Do not add dependencies   │
  │                           without explicit instruction"     │
  │    knowledge:            [APPEND] "Idempotency key format;  │
  │                           Stripe webhook verification;      │
  │                           merchant client pool issue"       │
  │    security:             [LOCKED at org — no override]      │
  └─────────────────────────────────────────────────────────────┘
                              │
                              │  merge engine resolves effective document
                              ▼
  EFFECTIVE DOCUMENT (delivered to all adapters)
  ┌─────────────────────────────────────────────────────────────┐
  │                                                             │
  │  project_context:  [PROJECT wins — OVERRIDE strategy]       │
  │    "payments-service; Go 1.23; Stripe v2024-11-20; ..."    │
  │                                                             │
  │  coding_conventions:  [APPEND: org + team + project]        │
  │    "Use Conventional Commits; no direct pushes to main;     │
  │     all changes via PR                                      │
  │     [team] Use pgx/v5; parameterized queries; t.Run tests  │
  │     [project] Use context.Context; wrap errors with %w"    │
  │                                                             │
  │  workflow:  [APPEND: org + team + project]                  │
  │    "GitHub Flow; CI on every push                           │
  │     [team] PRs touching domain/ need 2 approvals            │
  │     [project] Staging: auto; prod: manual approval"        │
  │                                                             │
  │  agent_behavior:  [MERGE: org + team + project combined]    │
  │    "Conservative posture; present plans for DB changes      │
  │     For payment logic: present plan; wait for approval      │
  │     Do not add dependencies without explicit instruction"   │
  │                                                             │
  │  knowledge:  [APPEND: team + project]                       │
  │    "Stripe amounts in cents                                 │
  │     [project] Idempotency key format; webhook verification; │
  │     merchant client pool issue"                             │
  │                                                             │
  │  security:  [LOCKED at ORG — org value only, immutable]     │
  │    "Never log secrets; no hardcoded API keys; gosec         │
  │     required before merge"                                  │
  │                                                             │
  └─────────────────────────────────────────────────────────────┘
```

---

## 5. Sync Engine Design

### 5.1 Architectural Role

The sync engine is the operational core of the Configuration Hub. It is responsible for detecting changes to canonical documents, resolving the effective merged document for affected projects, rendering the effective document to tool-native formats via the adapter fleet, and delivering those rendered formats to the developer's machine — all within the 30-second p95 propagation SLO.

The sync engine runs on the LAUP platform and is described at the black-box level in DOC-201, Section 4.1. This section provides the internal design: the change detection mechanism, the propagation pipeline, the SLO design, optimistic locking, conflict resolution, failure handling, and the dry-run/preview mode.

### 5.2 Change Detection

The sync engine detects canonical document changes through two complementary mechanisms: filesystem watch on the canonical store and a webhook endpoint for remote updates.

For git-backed storage (the project-level storage option, described in Section 6), the sync engine runs a filesystem watcher on the git repository that backs the canonical store. When a commit lands on the canonical branch (via `git push` or a PR merge), the watcher detects the new commit and triggers the propagation pipeline. The watcher uses inotify (Linux) or FSEvents (macOS) for low-latency detection and falls back to a 5-second polling interval when filesystem events are unavailable (e.g., on network filesystems). The polling fallback is logged as a degraded watch mode and surfaced in observability metrics.

For database-backed storage (the org/team scope option), change detection uses PostgreSQL's logical replication stream or a LISTEN/NOTIFY channel. When a new version row is inserted into the canonical document version table, the change propagates to the sync engine within 1 second via the notification channel. This is faster and more reliable than filesystem watching because it operates within the database transaction boundary — a notification is never sent for a write that rolls back.

The webhook endpoint (`POST /v1/internal/sync/trigger`) accepts signed trigger requests from CI/CD systems, git hosting platforms, and administrative tooling. When a trigger is received, the sync engine re-reads the canonical documents for the specified scope, resolves the effective document, and initiates a propagation cycle. The webhook endpoint validates an HMAC-SHA256 signature using a per-organization webhook secret; unsigned or invalidly signed requests are rejected with HTTP 401.

### 5.3 Propagation Pipeline

When a canonical document change is detected, the sync engine executes the following pipeline. Each step is designed to minimize latency while preserving correctness.

The first step is scope resolution. The engine reads the changed document and all documents in ancestor scopes (org and team for a project-level change; org for a team-level change). It applies the merge algorithm described in Section 4 to produce the effective document for every project affected by the change. A team-level change can affect many projects; the engine resolves all affected project effective documents concurrently.

The second step is rendering. The engine fans out to all registered adapters for each affected project and calls `adapter.render()` on each adapter in parallel. Rendering is entirely in-process on the platform side and is expected to complete in under 100 milliseconds per adapter for documents of typical size. Adapter render failures are recorded with the adapter's current error state and do not block other adapters.

The third step is delivery dispatch. The engine sends the rendered output to each adapter's local agent via the persistent WebSocket connection. The delivery message includes the rendered content, the canonical document version hash (for the local cache), the render timestamp, and a delivery sequence number for ordering. The engine records the dispatch time for each adapter.

The fourth step is acknowledgment and status update. When the local adapter agent receives the delivery, it calls `adapter.write()`, updates the local cache, and sends an acknowledgment back to the engine over the WebSocket connection. The acknowledgment includes the timestamp at which the write was completed on the developer's machine. The engine records the end-to-end propagation latency for this adapter and this delivery as a histogram metric.

The fifth step is failure handling. Any adapter that does not acknowledge within 30 seconds is marked as pending delivery and added to the retry queue. Any adapter that reports a write failure is added to the retry queue with the error details. The retry policy is described in Section 5.6.

### 5.4 30-Second p95 Propagation SLO Design

The 30-second p95 propagation SLO (defined in DOC-201, Section 4.1) means that 95% of propagation cycles, from the time a canonical document write is acknowledged by the storage layer to the time the last registered adapter has acknowledged delivery, must complete within 30 seconds.

The budget for this SLO is allocated as follows across pipeline stages. Change detection consumes at most 1 second in the common case (near-instant for database NOTIFY, up to 5 seconds for filesystem polling fallback — the polling fallback takes the SLO from 30 to 35 seconds, which means the polling fallback mode technically misses the SLO and is logged accordingly). Scope resolution and merge consume at most 2 seconds for a project with all three scope levels and large documents. Rendering consumes at most 3 seconds for all adapters in parallel, allowing for the Cursor adapter's multi-file MDC rendering which is the most complex. Network round-trip from the platform to the developer's machine consumes at most 5 seconds for the WebSocket push and acknowledgment, assuming a p95 network latency of 200ms and reasonable internet conditions. Local write consumes at most 2 seconds, allowing for disk I/O and the atomic rename operation. The remaining 17 seconds of the 30-second budget serve as headroom for variability.

The SLO is measured per-adapter, not as a fleet-wide average. An adapter that is offline is not included in SLO calculations for that delivery cycle; its delivery is queued separately and measured when it eventually completes (no SLO applies to catch-up deliveries for offline adapters, as the delivery depends on the developer's machine being reachable).

### 5.5 Optimistic Locking

The canonical document store uses optimistic locking to handle concurrent edits. Every canonical document has a `version` field that is a monotonically increasing integer (for database-backed storage) or a git commit hash (for git-backed storage).

When a client submits a write to the API, the request must include the `version` value of the document it is updating. The API validates that the submitted `version` matches the current stored version. If it matches, the write proceeds and the new version is stored with an incremented version number. If it does not match (because another client wrote between the time this client read the document and submitted its write), the write is rejected with HTTP 409 Conflict and a response body that includes the current version and the diff between the submitted content and the current content. The client is responsible for merging and resubmitting.

For CLI-driven edits via `laup config set`, the CLI retrieves the current version, applies the requested change, and submits with the retrieved version. If a conflict is returned, the CLI presents the conflict to the developer with a diff and prompts for resolution before resubmitting.

For CI/CD pipeline writes (where the version field may be unknown), a special `--force` flag bypasses the optimistic lock check and overwrites the current version unconditionally. The use of `--force` is logged in the audit trail and produces an alert if the overwritten version differs substantially from the submitted content (diff size above a configurable threshold).

### 5.6 Conflict Resolution for Local Changes

The local adapter agent's `watch()` function monitors tool-native files for changes made by actors other than the adapter itself. When such a change is detected, the sync engine must decide how to handle it.

The canonical wins policy applies in all cases: the canonical document is authoritative, and any local change that contradicts the canonical version is treated as a divergence. The local change is not propagated back to the canonical store automatically.

When a local change is detected, the sync engine takes the following steps. It retrieves the content of the changed file and diffs it against the last rendered canonical version that the adapter delivered. If the diff is empty (the file was reverted to canonical state by some external process), no action is taken. If the diff is non-empty, the engine generates a LocalChangeEvent and records it in the conflict log. The event is surfaced to the developer via `laup config status` and, if configured, via a desktop notification. The engine schedules a re-delivery of the canonical version to that adapter, which will overwrite the locally changed file with the canonical content.

The time delay before re-delivery is configurable, defaulting to 5 minutes. This window allows developers to intentionally make temporary local changes (for debugging, for example) without having them immediately overwritten. If the developer wants to promote a local change to the canonical store, they use `laup config import [tool]` to read the local file and propose its content as a canonical update, which goes through the normal write-and-review flow.

A conflict suppression mode is available for developers who need to make persistent local changes that differ from canonical. Setting `laup config suppress-sync --tool=cursor --duration=4h` tells the sync engine to skip re-delivery for the specified tool for the specified duration. Suppressed syncs are recorded in the audit log.

### 5.7 Failure Handling

The sync engine implements three failure handling mechanisms: retry with exponential backoff for transient failures, a dead-letter queue for persistently failing deliveries, and stale-config alerts for adapters that have not received a successful sync within a threshold duration.

**Retry with exponential backoff**: When a delivery to an adapter's local agent fails (network error, adapter write failure, or acknowledgment timeout), the engine queues the delivery for retry. The retry schedule is: initial retry after 5 seconds, then 15 seconds, 45 seconds, 2 minutes, 5 minutes, 15 minutes, 30 minutes, 1 hour. The maximum retry window is 24 hours from the initial delivery attempt. Each retry attempt is logged with the failure reason and the retry count.

**Dead-letter queue**: After the maximum retry window expires without a successful delivery, the delivery record moves to the dead-letter queue. The dead-letter queue is a persistent store (backed by the same infrastructure as the canonical store) that records all failed deliveries with their full history. An operator alert is emitted when a delivery enters the dead-letter queue. Operators can inspect the dead-letter queue via `laup config status --show-failed` and can manually re-trigger delivery with `laup config sync --force --scope [scope]`.

**Stale-config alerts**: For each registered adapter, the sync engine tracks the age of the most recently successfully delivered canonical version. If an adapter has not received a successful sync within a configurable threshold (default: 1 hour), the engine emits a stale-config alert. The alert is surfaced in the observability system as a gauge metric (`laup_adapter_stale_config_age_seconds`) and optionally delivered to the developer via the configured notification channel. Stale-config conditions are self-healing when the adapter reconnects; no manual intervention is required unless the adapter remains offline beyond the 72-hour graceful degradation window defined in Architecture Principle 1.

### 5.8 Dry-Run and Preview Mode

Before a canonical document change is applied and propagated, developers can preview the effect using the dry-run mode. The dry-run mode executes the full scope resolution, merge, and rendering pipeline but does not write any files or update any adapter state. It returns a structured diff showing what would change in each tool's native configuration if the proposed change were applied.

The dry-run is invoked via `laup config sync --dry-run` or as part of the `laup config diff` command. The output shows, for each registered adapter: the before state (current rendered content), the after state (proposed rendered content), and a unified diff between them. For adapters that manage multiple files (Cursor in MDC mode), the diff covers all managed files.

The dry-run mode can also be invoked via the API for CI/CD pipeline integration. A CI/CD system can call `POST /v1/orgs/{org}/projects/{proj}/instructions/diff` with a proposed canonical document to receive the full rendering diff before deciding whether to apply the change. This enables instruction-change review as part of the PR review process: a GitHub Actions workflow, for example, can post the rendered diff as a PR comment automatically.

---

## 6. Storage Design

### 6.1 The Two Storage Options

The Configuration Hub requires a storage system for canonical instruction documents that satisfies five requirements: version history with complete audit trail, optimistic locking for concurrent edits, efficient query by scope, human readability for developer inspection and troubleshooting, and alignment with existing developer workflows (particularly git-based workflows).

Two storage options have been evaluated for production deployment. Rather than choosing one universally, LAUP applies each option to the scope level for which it is best suited.

### 6.2 Option A: Git-Backed Storage

In the git-backed option, canonical instruction documents are stored as YAML files in a LAUP-managed git repository. The repository layout mirrors the scope hierarchy: organization-level documents are stored at the root, team-level documents in `teams/{team_id}/` directories, and project-level documents in `projects/{project_id}/` directories. Each document is a single YAML file named `instructions.yaml`.

The benefits of git-backed storage are significant for project-level instructions. Version history is native and requires no additional infrastructure — every change is a git commit with an author, timestamp, and optional PR-based review workflow. Diffing between versions uses standard git diff, which all developers know. Branching allows teams to stage instruction changes and preview them before applying to the main configuration. Rollback is `git revert`. Integration with existing GitOps pipelines is natural: CI/CD systems can validate canonical documents against the schema, run dry-run previews, and apply changes via PR merge.

The constraints of git-backed storage are equally significant. Access control is at the repository level, not the document level — fine-grained per-section access requires branch protection rules rather than document-level ACLs. Concurrent edits require merge conflict resolution using git's merge tooling, which may be unfamiliar to non-developer stakeholders (such as security administrators writing organization-level security instructions). Querying across documents (e.g., "show all projects with a specific security directive") requires reading multiple files, which does not scale efficiently for large organizations.

### 6.3 Option B: Database-Backed Storage

In the database-backed option, canonical instruction documents are stored in a PostgreSQL database with a full version history table. The schema is designed around immutable version records: a `canonical_documents` table holds the current version of each document, and a `canonical_document_versions` table stores every historical version with the full document content and an audit record. Updates produce new rows in the version table; no rows are ever modified in place.

The benefits of database-backed storage are access control flexibility and queryability. Document-level access control can be enforced at the database layer (row-level security) and at the API layer (RBAC via the Identity and Auth Service). Large organizations with hundreds of teams can query across all instruction documents efficiently using standard SQL. Locking semantics are native to PostgreSQL and do not require client-side git merge tooling.

The constraints are the loss of git-native workflows. Developers accustomed to reviewing instruction changes as PRs must use LAUP's Admin Web UI or API instead of their existing review tooling. Diffing requires LAUP-specific tooling (`laup config diff`) rather than standard git diff. Integration with CI/CD systems requires the LAUP API rather than git hooks.

### 6.4 Decision: Hybrid Storage Strategy

LAUP applies each storage option to the scope level where its strengths are most valuable.

**Project-level canonical instructions use git-backed storage.** Project-level instructions are the most frequently edited and the most closely aligned with existing git workflows. Developers naturally think of instruction changes in the same terms as code changes: they should be reviewed, tested (via dry-run), and merged. The git-backed option provides this workflow natively. The sync engine's change detection uses the git commit stream as its trigger; the `laup config sync` command is the equivalent of a git push.

**Organization-level and team-level canonical instructions use database-backed storage.** These scopes are managed by platform administrators and team leads, not individual developers. Changes at these levels are infrequent (weekly or monthly rather than daily), require more structured access control (only security administrators may write to the `security` section), and often originate from security or policy review processes that are not git-native. The database-backed option provides the access control granularity and audit trail features that these use cases require without imposing git workflow requirements on non-developer stakeholders.

The sync engine is agnostic to the storage backend: it receives change events from both backends via their respective notification mechanisms (git commit stream for project-level, PostgreSQL NOTIFY for org/team level) and applies the same propagation pipeline regardless of the storage backend.

### 6.5 Database Schema for Database-Backed Storage

The following schema captures the essential structure for database-backed canonical instruction storage. All tables include standard audit columns (`created_at`, `updated_at`, `created_by_identity_id`).

```sql
-- Canonical documents: one row per document, holds current version reference.
CREATE TABLE canonical_documents (
    id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    scope_org_id     TEXT NOT NULL,
    scope_team_id    TEXT,          -- NULL for org-level documents
    scope_project_id TEXT,          -- NULL for org/team-level documents
    current_version  BIGINT NOT NULL DEFAULT 1,
    created_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by       TEXT NOT NULL,
    UNIQUE (scope_org_id, scope_team_id, scope_project_id)
);

-- Version history: append-only. One row per version per document.
CREATE TABLE canonical_document_versions (
    id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    document_id      UUID NOT NULL REFERENCES canonical_documents(id),
    version          BIGINT NOT NULL,
    schema_version   TEXT NOT NULL,          -- e.g., "1.0.0"
    content          JSONB NOT NULL,         -- full canonical document content
    diff_from_prev   JSONB,                  -- structured diff vs. previous version
    author_identity  TEXT NOT NULL,          -- identity that authored this version
    commit_message   TEXT,                   -- optional human-readable description
    created_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (document_id, version)
);

-- Section locks: which sections are locked at which scope.
CREATE TABLE section_locks (
    id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    document_id      UUID NOT NULL REFERENCES canonical_documents(id),
    section_name     TEXT NOT NULL,          -- e.g., "security", "coding_conventions"
    locked_by        TEXT NOT NULL,          -- identity that set the lock
    locked_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    reason           TEXT,
    UNIQUE (document_id, section_name)
);

-- Sync state: per-adapter delivery tracking.
CREATE TABLE adapter_sync_state (
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    document_id                 UUID NOT NULL REFERENCES canonical_documents(id),
    adapter_tool_id             TEXT NOT NULL,
    last_delivered_version      BIGINT,
    last_delivery_attempt_at    TIMESTAMPTZ,
    last_successful_delivery_at TIMESTAMPTZ,
    delivery_state              TEXT NOT NULL DEFAULT 'pending',
                                    -- 'pending', 'delivered', 'failed', 'offline'
    failure_reason              TEXT,
    retry_count                 INT NOT NULL DEFAULT 0,
    next_retry_at               TIMESTAMPTZ,
    UNIQUE (document_id, adapter_tool_id)
);

-- Dead-letter queue: deliveries that exhausted all retries.
CREATE TABLE sync_dead_letter (
    id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    document_id      UUID NOT NULL REFERENCES canonical_documents(id),
    adapter_tool_id  TEXT NOT NULL,
    failed_version   BIGINT NOT NULL,
    first_attempt_at TIMESTAMPTZ NOT NULL,
    last_attempt_at  TIMESTAMPTZ NOT NULL,
    attempt_count    INT NOT NULL,
    final_error      TEXT NOT NULL,
    resolved         BOOLEAN NOT NULL DEFAULT false,
    resolved_at      TIMESTAMPTZ,
    resolved_by      TEXT
);
```

---

## 7. CLI Interface

### 7.1 Design Philosophy

The `laup config` command group provides the primary developer-facing interface for canonical instruction management. The CLI is designed to feel familiar to developers who already use git command-line workflows: commands are explicit and composable, output is human-readable by default and machine-readable with `--output=json`, and destructive operations require confirmation or explicit flags. All `laup config` commands communicate with the LAUP API using the developer's authenticated session token; they are thin clients over the API and do not implement any business logic locally.

### 7.2 Command Reference

The following commands constitute the `laup config` command group. Each description covers the command's purpose, its flags, its output, and its error conditions.

---

**`laup config set [section] [content]`**

Sets the content of a named section in the canonical instruction document for the current scope. The section must be one of the standard content section names defined in the canonical schema (`project_context`, `coding_conventions`, `workflow`, `agent_behavior`, `knowledge`, `security`) or an extension key in the form `extensions.tool:{tool_id}.{field}`.

The `content` argument is a string. If the string begins with `@`, the remainder is treated as a file path and the content is read from that file. If the `content` argument is omitted entirely, the CLI opens the system editor (`$EDITOR`) with the current section content pre-populated and saves the result on editor exit.

The command applies optimistic locking automatically: it reads the current document version, applies the change, and submits. If a 409 Conflict response is returned, the CLI displays the conflict diff and prompts the developer to resolve it.

Flags: `--scope [org|team|project|developer]` (defaults to project), `--org-id`, `--team-id`, `--project-id`, `--dry-run` (show what the document would look like after the change without submitting), `--message` (a commit message for the version history record), `--force` (bypass optimistic lock check — audited).

Example:

```text
$ laup config set coding_conventions @./conventions-update.md \
    --message "Add error wrapping convention" --dry-run
[dry-run] Would update section 'coding_conventions' in project scope:
+ Use fmt.Errorf("operation: %w", err) for all error wrapping.
+ Never use errors.New() where context can be added via wrapping.

No files would be changed (dry-run mode). Run without --dry-run to apply.
```

---

**`laup config get [scope]`**

Retrieves and displays the effective canonical instruction document for the specified scope, after applying all merge semantics. When called without arguments, displays the effective document for the current project (all scope levels merged). When called with `--scope org`, `--scope team`, or `--scope project`, displays the document at that specific scope level before merging.

Flags: `--scope [org|team|project|developer|effective]` (defaults to `effective`), `--section [section_name]` (display only the specified section), `--format [yaml|json|rendered]` (defaults to `yaml`; `rendered` produces the Markdown output as it would appear in the tool's native file), `--tool [tool_id]` (when `--format=rendered`, renders for the specified tool).

Example:

```text
$ laup config get --scope effective --section security
security: |
  THESE INSTRUCTIONS ARE LOCKED AT THE ORG LEVEL. DO NOT OVERRIDE.

  - Never include API keys, tokens, or secrets in code, comments, or
    test fixtures. Use environment variables or the secrets manager.
  - Never log payment card data...
  [LOCKED — source: org scope, locked by: platform-admin@acme.com]
```

---

**`laup config sync [--dry-run]`**

Triggers an immediate propagation cycle for the current project's canonical instruction document, pushing the current effective document to all registered tool adapters. Normally, propagation is automatic and this command is not needed. It is useful after a network partition (to trigger catch-up sync immediately rather than waiting for the next scheduled sync), after registering a new adapter (to populate it from the canonical store), or for verifying that the sync system is functioning correctly.

With `--dry-run`, the command executes the full rendering pipeline but does not deliver to any adapter. It prints the rendered output for each adapter alongside whether the rendered output differs from the adapter's current on-disk state.

Flags: `--dry-run`, `--adapter [tool_id]` (sync only the specified adapter rather than all adapters), `--scope [project|team|org]` (trigger sync at the specified scope, affecting all projects in that scope — requires elevated permissions for team/org scope).

Example:

```text
$ laup config sync --dry-run
Resolving effective document for project 'payments-service'...
Running rendering pipeline for 6 adapters...

  claude-code     No changes (on-disk matches canonical v47)
  github-copilot  CHANGES (on-disk is v45, canonical is v47)
                    diff: +12 lines in coding_conventions section
  gemini-cli      No changes (on-disk matches canonical v47)
  cursor          CHANGES (.cursor/rules/laup-base.mdc is v45)
                    diff: +8 lines in laup-base.mdc
  windsurf        No changes (on-disk matches canonical v47)
  aider           No changes (on-disk matches canonical v47)

Run without --dry-run to deliver changes to 2 adapters.
```

---

**`laup config status`**

Displays the synchronization status for each registered tool adapter for the current project. For each adapter, the command shows whether the adapter is healthy and what version of the canonical document it is operating on, along with any errors, pending retries, or active conflict flags.

Flags: `--show-failed` (include dead-letter queue entries), `--watch` (refresh the status display every 5 seconds, useful for monitoring a sync cycle in progress), `--output [table|json]` (defaults to `table`).

Example:

```text
$ laup config status
Project: payments-service (proj_payments_service)
Canonical version: v47 (updated 2 minutes ago by alice@example.com)

ADAPTER          STATE    SYNCED VERSION  LAST SYNC               NOTES
─────────────────────────────────────────────────────────────────────────────
claude-code      healthy  v47             2m ago
github-copilot   stale    v45             18 hours ago            CONFLICT: local
                                                                  change at 16:22
gemini-cli       healthy  v47             2m ago
cursor           stale    v45             18 hours ago
windsurf         healthy  v47             2m ago
opencode         offline  v44             2 days ago              Adapter offline
aider            healthy  v47             2m ago
continue-dev     healthy  v47             2m ago
devin            read-only  n/a           n/a                     Phase 1: import only

1 conflict flagged. Run 'laup config diff --adapter github-copilot' to inspect.
1 adapter offline. Changes will be delivered on reconnect.
```

---

**`laup config import [tool]`**

Reads an existing tool-specific configuration file and proposes its content as the initial canonical instruction document (or as a merge into an existing canonical document) for the current project. This is the migration path from tool-specific files to the canonical store.

The command reads the specified tool's native configuration file, applies the tool's adapter in reverse (parse native format → produce canonical sections), and presents the result to the developer for review and editing before saving. If a canonical document already exists for the current project, the command presents a merge diff and allows the developer to select which sections to accept from the imported content and which to keep from the existing canonical content.

Flags: `--tool [tool_id]` (required; specifies which tool's file to import), `--file [path]` (override the default file path for the import), `--overwrite` (replace the existing canonical document entirely with the imported content, rather than presenting a merge), `--dry-run` (display the parsed canonical content without saving).

Example:

```text
$ laup config import claude-code
Reading CLAUDE.md from current directory...
Parsing into canonical sections...

Parsed sections:
  project_context:      312 characters
  coding_conventions:   1,847 characters
  workflow:             624 characters
  agent_behavior:       445 characters
  knowledge:            2,103 characters
  security:             288 characters
  extensions.tool:claude-code.include_files:  2 entries

No existing canonical document found for project 'payments-service'.
Creating new canonical document from import.

Review the parsed content? [y/N]: y
[opens $EDITOR with the proposed canonical YAML]

Save as canonical document? [y/N]: y
Created canonical document v1 for project 'payments-service'.
Triggering initial sync to all registered adapters...
```

---

**`laup config diff`**

Shows the pending changes between the current on-disk state of all tool-specific files and the state that would result from applying the current canonical document. Equivalent to `laup config sync --dry-run` but with additional context including the source of each difference (which canonical scope contributed the changed content).

Flags: `--adapter [tool_id]` (show diff for only the specified adapter), `--section [section_name]` (show diff for only the specified content section across all adapters), `--format [unified|side-by-side]` (defaults to `unified`).

---

## 8. Failure Modes and Degradation

### 8.1 LAUP Platform Unavailable

When the LAUP platform is entirely unreachable — due to planned maintenance, a regional cloud outage, or a network partition — all registered tools continue to operate without interruption using the last canonical configuration that was successfully delivered to each local adapter agent. This is the fundamental guarantee of Architecture Principle 1 (Tool Continuity Under Platform Unavailability) and is enforced through the local graceful degradation cache maintained by every adapter.

The graceful degradation cache stores the last rendered output for each managed file, encrypted on disk using a key derived from the developer's LAUP credentials. The cache is consulted at tool startup before any network connection is attempted. If the LAUP platform is unreachable at startup, the adapter writes the cached content to disk (if the on-disk files have drifted from the cache) and operates normally. There is no degradation in tool operation — the tool sees exactly the same configuration it was using before the outage.

The minimum guaranteed operation window on cached configuration is 72 hours, as specified in NFR-AVAIL-003. After 72 hours without platform connectivity, the adapter emits a stale-cache warning to the developer's notification channel (if reachable) and in the adapter's own log output, but it does not change behavior or stop serving cached configuration. The warning is informational; tool operation continues indefinitely on the cached state.

When the platform becomes reachable again, the adapter reconnects, requests a full state sync, and delivers any changes that accumulated during the outage. The developer sees a brief notification that the sync has resumed. No manual intervention is required.

### 8.2 Individual Tool Adapter Crash

If a single tool adapter's local agent process crashes, the other tool adapters are completely unaffected. Adapter processes are isolated — they run as separate processes or goroutines with separate state and no shared memory. The crash of the Cursor adapter does not affect Claude Code, Gemini CLI, or any other adapter.

The crashed adapter's local agent is automatically restarted by the local process supervisor (launchd on macOS, systemd on Linux, or the LAUP CLI's embedded supervisor). On restart, the adapter re-reads its local graceful degradation cache to restore the last known state and re-establishes its WebSocket connection to the platform. If the platform has any pending deliveries for the adapter (changes that arrived during the crash window), they are delivered as part of the reconnect state sync.

If an adapter crashes repeatedly (three crashes within 10 minutes), the supervisor marks it as degraded and applies a 5-minute backoff before the next restart attempt. The developer is notified of the degraded adapter status via `laup config status`. Tool operation continues on the last cached state during the crash and backoff period.

### 8.3 Canonical Store Unavailable

If the canonical store is unavailable (database unreachable, git remote unavailable), the sync engine enters a read-from-cache mode: it continues to serve the last resolved effective document from its in-memory document cache to any adapters that reconnect and request a state sync. Write requests to the API are rejected with HTTP 503 (Service Unavailable) and an informative error message. The write client (CLI or CI/CD pipeline) is expected to retry after a configurable interval.

While the canonical store is unavailable, no new changes can be made and no new propagation cycles can be initiated. The platform is effectively in a read-only mode for instruction management. This is an acceptable degradation: all tools continue to operate on their current configuration, and no tool sees inconsistent or partially applied changes.

Write requests are not queued on the client side in Phase 1 (a future phase may add an offline queue in the CLI). Developers who need to make urgent instruction changes during a store outage can edit tool-native files directly as a stopgap; the changes will be flagged as local conflicts when the store recovers and the sync resumes.

When the canonical store recovers, the sync engine clears its read-from-cache mode, triggers a full scope resolution for all active projects, and initiates propagation cycles for any projects whose effective document has changed since the outage began. Recovery is automatic and requires no manual intervention.

### 8.4 Schema Version Mismatch

A schema version mismatch occurs when the canonical document's schema version is higher than the maximum schema version supported by a registered adapter. This can happen when the platform schema is upgraded to a version that includes new fields and an adapter has not yet been updated to understand those fields.

When the sync engine detects that a document's schema version exceeds an adapter's `maxSchemaVersion`, it does not deliver the document to that adapter. Instead, it records the schema mismatch in the adapter's sync state and emits a warning to the observability system. The adapter continues to operate on the last successfully delivered document (which was within its supported schema version range).

The adapter is not marked as unhealthy due to a schema mismatch — the mismatch is an expected transitional state during platform upgrades. The adapter is marked as `schema_outdated` in `laup config status` output, with the current schema version and the adapter's maximum supported version displayed.

The resolution path is to update the adapter to a version that supports the new schema. When the adapter is updated and re-registered, the sync engine delivers the most recent canonical document (including any accumulated changes during the mismatch window) using the new schema version. No data is lost during the mismatch window.

For cases where a new canonical document contains fields in the new schema that the adapter could partially render using its existing logic, the adapter is permitted to attempt best-effort rendering: it renders all fields it understands and logs a list of fields it skipped. Best-effort rendering is opt-in and must be declared in the adapter's registration metadata (`allowsBestEffortRendering: true`). Adapters that declare best-effort rendering are marked as `schema_degraded` (rather than `schema_outdated`) in status output when operating in this mode.

---

## 9. Security Considerations

### 9.1 Access Control for Canonical Instructions

Canonical instruction documents are access-controlled at three granularities: document-level, section-level, and scope-level.

Document-level access control determines who can read and who can write a canonical document at each scope. The RBAC model from DOC-201 (Section 4.8) defines the base roles: `developer` may read all documents in their projects and write project-level documents; `team-lead` may additionally write team-level documents for their team; `security-admin` may write the `security` section of any document at any scope; `platform-admin` may write any document at any scope. Role assignments are enforced by the Identity and Auth Service at the API layer.

Section-level access control is enforced by the section lock mechanism. When a higher-scope administrator locks a section (using `locked_sections` in the scope specifier), no principal below that scope can write to that section, regardless of their RBAC role. Section locks are enforced at write time — the API rejects any write that attempts to modify a locked section, even if the principal has the RBAC role that would normally permit the write.

Scope-level access control ensures that a developer can only read and write instructions for organizations, teams, and projects to which they are explicitly provisioned. Cross-scope access is not permitted by default. A developer provisioned to `org_acme/team_payments/proj_payments_service` may not read or write instructions for `org_acme/team_platform/proj_api_gateway`, even if both projects are within the same organization, unless they are also provisioned to the `team_platform` scope.

### 9.2 Preventing Instruction Injection

The canonical instruction store is a high-value attack target for prompt injection: a malicious actor who can write to the canonical store could inject instructions designed to manipulate AI agent behavior across an entire organization's developer tooling. The Configuration Hub implements several controls to mitigate this risk.

Instruction content is treated as untrusted structured text throughout the rendering pipeline, not as executable code. Adapters render canonical content to tool-native formats using explicit, type-safe serialization rather than string interpolation or template expansion. No rendering step evaluates, executes, or interprets instruction content.

Content validation is applied at write time. The schema validator checks that instruction content does not contain patterns associated with known prompt injection techniques. The validator maintains a configurable blocklist of injection patterns and rejects content that matches them. The blocklist is maintained as a platform configuration item and can be updated without redeploying the sync engine. Content that fails the blocklist check is rejected with a structured error that identifies the offending pattern without revealing the full blocklist content.

All writes to canonical documents produce audit log entries that include the full diff of the change. Anomalous write patterns (a single write that substantially changes a large percentage of the document content, or a write that specifically targets the `security` or `agent_behavior` sections from an identity that has not previously written to those sections) trigger security alerts to the organization's configured security notification channel.

### 9.3 Audit Trail

Every mutating operation on a canonical instruction document is recorded in the LAUP audit log as a write-ahead operation: the audit record is written before the canonical store is updated, and the canonical store update proceeds only after the audit record is confirmed written. This ensures that no mutation can occur without an audit record, even if the mutation is immediately followed by a system failure.

Audit records for canonical instruction operations include: the operation type (`create`, `update`, `delete`, `lock_section`, `unlock_section`, `force_overwrite`, `suppress_sync`), the actor's identity (user ID, name, email, authentication method), the canonical document ID and scope, the version number before and after the operation, the diff between the before and after states (stored as a structured JSON diff, not a free-text diff), the timestamp (RFC 3339 with millisecond precision), the source IP address, the client identifier (CLI version, API client identifier), and the trace ID of the request for correlation with distributed traces.

Audit records are immutable once written. The audit log is stored in an append-only log sink with WORM (Write Once, Read Many) settings where the deployment environment supports it (AWS S3 Object Lock, Azure Immutable Blob Storage, GCP Object Retention). Retention is configurable with an organization minimum of 90 days and a compliance tier minimum of 7 years.

Audit log access is itself access-controlled: reading audit records requires the `audit-reader` role, which is separate from all instruction management roles. This ensures that the principals who manage instructions cannot erase or modify their own audit trail.

---

## 10. Observability

### 10.1 Observability Design Principles

The Configuration Hub emits all telemetry using the OpenTelemetry SDK, consistent with the platform-wide observability standard defined in DOC-201, Section 7.4. Traces propagate W3C Trace Context headers across all internal service boundaries, allowing a single instruction sync cycle to be traced end-to-end from the canonical store write through the adapter fleet acknowledgments. All metrics use the `laup_config_` namespace prefix.

### 10.2 Distributed Traces

Every propagation cycle is wrapped in a root span named `config.sync.propagation_cycle`. The root span carries: the canonical document ID, the scope (org/team/project), the version number, the number of adapters in the fan-out, and the trigger source (`api_write`, `filesystem_watch`, `webhook`, `cli_trigger`). Child spans are created for each pipeline stage:

`config.sync.scope_resolution` covers the scope merge algorithm. Its attributes include the number of scope levels resolved, the merge strategies applied per section, and any conflicts detected.

`config.sync.render.{tool_id}` covers the rendering for each adapter. Its attributes include the adapter version, the schema version of the input document, the number of output artifacts produced, and the render duration in milliseconds. Failed renders produce a span with `error: true` and the error message.

`config.sync.deliver.{tool_id}` covers the delivery from the platform to the local adapter agent. Its attributes include the WebSocket message size, the round-trip time to acknowledgment, and the write duration reported by the adapter.

These traces are queryable in the configured trace backend (Jaeger, Tempo, or equivalent) by document ID, adapter tool ID, or trace ID. A trace for a full propagation cycle provides a complete timeline of which adapters rendered successfully, which delivered successfully, and where in the pipeline any failure occurred.

### 10.3 Metrics

The following metrics are emitted by the Configuration Hub. All are exported to the configured Prometheus or OTEL metrics backend.

`laup_config_sync_propagation_latency_seconds` is a histogram measuring the end-to-end propagation latency for each adapter: the time from canonical document write to adapter acknowledgment. Labels: `tool_id`, `scope` (org/team/project), `trigger_source`. The p95 of this histogram must remain below 30 seconds (the propagation SLO). Alerting rules should fire when p95 exceeds 25 seconds (warning) or 30 seconds (critical).

`laup_config_adapter_state` is a gauge per registered adapter reporting its current state as a numeric encoding: 1 for `healthy`, 0.5 for `degraded`, 0.25 for `schema_degraded`, 0 for `offline`, -1 for `error`. Labels: `tool_id`, `org_id`, `project_id`. An alert fires when this gauge drops below 0.5 for any adapter for more than 5 minutes.

`laup_config_sync_conflict_total` is a counter of local change conflicts detected per adapter. Labels: `tool_id`, `project_id`, `section_name`. A sustained rate above 1 conflict per hour for a single adapter is anomalous and warrants investigation; it may indicate a developer workflow that is consistently working around the canonical store.

`laup_config_sync_failure_total` is a counter of propagation delivery failures. Labels: `tool_id`, `project_id`, `failure_reason` (network_error, write_failure, timeout, schema_mismatch, validation_error). This counter is the primary signal for adapter health degradation.

`laup_config_sync_retry_total` is a counter of retry attempts. Labels: `tool_id`, `project_id`, `retry_number` (1 through 8, for the eight retry intervals). A high rate of retry number 7 or 8 entries indicates deliveries that are approaching the dead-letter threshold.

`laup_config_dead_letter_queue_depth` is a gauge of the current number of deliveries in the dead-letter queue. Labels: `org_id`. Any value above zero should trigger an operator alert, as dead-letter entries represent deliveries that have completely failed and require manual intervention.

`laup_config_adapter_cache_age_seconds` is a gauge reporting the age of each adapter's local graceful degradation cache. Labels: `tool_id`, `project_id`. An alert fires when this gauge exceeds 3,600 seconds (1 hour) for any adapter, indicating that a developer's tooling may be operating on stale configuration.

`laup_config_canonical_document_version` is a gauge reporting the current version number of each canonical document. Labels: `org_id`, `team_id`, `project_id`, `scope`. This metric is useful for dashboards that display the velocity of instruction changes across projects.

`laup_config_render_duration_seconds` is a histogram measuring rendering time per adapter. Labels: `tool_id`. Sustained rendering times above 500 milliseconds for any adapter indicate that the adapter's rendering logic may need optimization.

### 10.4 Alerts

The following alert rules are defined for the Configuration Hub. Alert thresholds are expressed relative to the SLO targets and the expected operational bounds of a healthy system. These rules are configured in the platform's alerting backend (Prometheus Alertmanager, Grafana OnCall, or equivalent) and are delivered to the platform operations team's primary on-call channel.

A `ConfigHubPropagationSLOBreach` alert fires when the p95 of `laup_config_sync_propagation_latency_seconds` exceeds 30 seconds, measured over a 10-minute window. This alert indicates that the Configuration Hub is failing to meet its primary SLO and requires immediate investigation.

A `ConfigHubAdapterFleetDegraded` alert fires when more than 20% of registered adapters across any organization report a state below `healthy` for more than 10 minutes. This alert indicates a systemic issue affecting multiple adapters simultaneously, which is more likely a platform problem than individual adapter crashes.

A `ConfigHubDeadLetterQueueNonEmpty` alert fires whenever `laup_config_dead_letter_queue_depth` is above zero. Dead-letter entries require operator attention to determine the root cause and manually re-trigger delivery.

A `ConfigHubStaleAdapterCache` alert fires when `laup_config_adapter_cache_age_seconds` exceeds 72 hours for any adapter. This alert indicates that a developer's tools are operating beyond the guaranteed graceful degradation window and the situation warrants outreach to the developer.

---

*End of DOC-202: Configuration Hub Technical Design Document*

| Field          | Value                                            |
|----------------|--------------------------------------------------|
| Document ID    | DOC-202                                          |
| Version        | 1.0.0                                            |
| Status         | Draft                                            |
| Review status  | Pending architecture review                      |
| Next review    | 2026-03-11                                       |
| Supersedes     | None (first version)                             |
