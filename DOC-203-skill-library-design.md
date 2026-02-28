# DOC-203: Skill Library & Portability Technical Design Document

# LAUP — LLM Agent Unification Provider

| Field          | Value                                            |
|----------------|--------------------------------------------------|
| Document ID    | DOC-203                                          |
| Version        | 1.0.0                                            |
| Status         | Draft                                            |
| Date           | 2026-02-25                                       |
| Authors        | Platform Architecture Team                      |
| Audience       | Engineering, Platform Operations, Security       |
| Classification | Internal — Phase 2 Architecture                 |

---

## Table of Contents

1. [Overview](#1-overview)
2. [Portable Skill Schema Specification](#2-portable-skill-schema-specification)
3. [Per-Tool Skill Rendering](#3-per-tool-skill-rendering)
4. [Skill Versioning Design](#4-skill-versioning-design)
5. [Marketplace Design](#5-marketplace-design)
6. [Skill Execution Model](#6-skill-execution-model)
7. [Skill Composition](#7-skill-composition)
8. [Skill Testing Framework](#8-skill-testing-framework)
9. [Storage and APIs](#9-storage-and-apis)
10. [Security](#10-security)

---

## 1. Overview

### 1.1 The Problem: Skill and Prompt Template Lock-in

The LLM agent ecosystem as of early 2026 has converged on the slash command as the universal skill invocation primitive. Every major tool provides some form of it. But behind this surface-level convergence lies a deep fragmentation problem: the formats used to define, store, and invoke those skills are entirely incompatible with one another.

A team that invests in building a prompt library — carefully crafted templates for code review, security auditing, documentation generation, test writing, and incident response — must maintain that library in at least four separate formats simultaneously if they use multiple tools:

- **Claude Code** stores skills as Markdown files placed in `~/.claude/skills/`. Each file is a self-contained Markdown document. The filename determines the slash command: a file named `review.md` becomes `/review`. The Markdown content is injected directly into the model's context when the skill is invoked.

- **Cursor** stores reusable prompt blocks as Notepads, managed through Cursor's GUI. Notepads are referenced in chat via `@NotepadName` and do not use a slash command syntax at all. There is no file format specification; Notepads are an opaque GUI-managed construct.

- **Continue.dev** defines slash commands as TypeScript functions registered in `.continue/config.json`. Each command is a programmatic function that can perform context gathering before constructing the final prompt. The function-based model is powerful but requires TypeScript programming skill to extend.

- **Devin** stores reusable instruction templates as Playbooks, which are parameterizable documents managed entirely through Devin's web UI. Playbooks use a `{{parameter}}` substitution syntax but are not exportable to any other tool format.

The practical consequence is painful. A senior engineer on a team might spend a week crafting a high-quality code review skill with nuanced instructions for security vulnerability detection, style consistency, and performance hazard identification. Every word of that work is locked inside Claude Code's `~/.claude/skills/` directory. To use the same template in Cursor, the engineer must manually copy and reformat it as a Notepad. To share it with a colleague who uses Continue.dev as their primary tool, it must be reimplemented as a TypeScript function. Devin users cannot use it at all without recreating it from scratch in the Devin platform.

This lock-in manifests in three ways that compound each other. First, it makes prompt libraries expensive to create, because any skill worth building must immediately be rebuilt three or four times. Second, it makes them expensive to maintain, because any improvement to the skill must be propagated manually to every tool's version, with inevitable divergence over time. Third, it prevents the emergence of shared skill ecosystems. The open source community cannot build a skill marketplace analogous to npm or pip because there is no portable skill format for such a marketplace to distribute.

### 1.2 The Solution: Portable Skill Schema and Marketplace

The LAUP Skill Registry Service, introduced in DOC-201 Section 4.2, solves this problem by defining a tool-neutral portable skill schema and operating a marketplace for publishing and discovering skills authored in that schema.

The core insight is that a skill's intellectual content — the carefully crafted prompt text, the parameter definitions, the invocation semantics — is entirely tool-agnostic. The only tool-specific aspect of a skill is the syntactic container in which it must be packaged for a given tool to understand it. Claude Code needs a Markdown file; Continue.dev needs a TypeScript function stub; Cursor needs a Notepad entry. But the prompt body that does the actual work is the same in all three cases.

LAUP's portable skill schema captures the tool-agnostic content once and delegates the tool-specific packaging to per-tool renderers in the Tool Adapter Layer. When a skill is installed into a project, each registered tool adapter renders the portable skill into that tool's native format and delivers it to the appropriate location. The developer sees the skill appear as a slash command (or `@NotepadName` in Cursor) in every tool simultaneously, without any per-tool formatting work.

The marketplace extends this design by providing the infrastructure to publish, discover, and share portable skills across organizations and the broader community. Skills authored by one team can be found via search, installed with a single CLI command, and immediately rendered into every tool used by the installing team. A community skill library — analogous to a package registry but for prompt engineering artifacts — becomes technically feasible for the first time.

### 1.3 Relationship to DOC-201

This document provides the detailed design for the Skill Registry Service introduced in DOC-201 Section 4.2. It specifies the portable skill schema (which DOC-201 references but does not define), the rendering pipeline, the marketplace infrastructure, the versioning model, and the security architecture. Readers should be familiar with the Tool Adapter Layer (DOC-201 Section 4.9), the Orchestration Bus (DOC-201 Section 4.5), and the skill portability flow described in DOC-201 Section 5.2 before reading this document.

---

## 2. Portable Skill Schema Specification

### 2.1 Design Philosophy

The portable skill schema must satisfy several competing demands. It must be expressive enough to capture skills that are genuinely complex — multi-parameter templates with conditional logic, preconditions, and tool-specific rendering hints — while remaining simple enough that a new skill can be authored in under ten minutes. It must be entirely tool-neutral in its core structure while providing optional extension points for tool-specific behavior. It must be machine-parseable for automated rendering and validation while remaining human-readable and editable without special tooling.

The schema is defined in YAML as the canonical authoring format. JSON is a fully supported alternative representation; the two formats are semantically equivalent and round-trip without loss. All schema validation is performed against a JSON Schema definition (published at `schema.laup.dev/skill/v1`). The YAML format is preferred for authoring because it supports multi-line strings natively, which is important for prompt bodies that span many lines.

### 2.2 Top-Level Schema Structure

A portable skill definition file has the following top-level keys:

```text
schema_version       - (required) Identifies the LAUP skill schema version
metadata             - (required) Human-readable identity and classification
compatibility        - (required) Which tools this skill supports and how
prompt               - (required) The tool-agnostic prompt template
parameters           - (optional) Definitions of all {{variable}} substitutions
rendering_hints      - (optional) Per-tool rendering overrides
preconditions        - (optional) Context requirements for skill execution
postconditions       - (optional) Description of expected output
dependencies         - (optional) Other skills this skill depends on
tests                - (optional) Automated validation test cases
```

### 2.3 Metadata Block

The metadata block captures the human-readable identity of the skill and its administrative attributes. Every field in the metadata block except `tags`, `license`, `created_at`, and `updated_at` is required for publication.

```yaml
metadata:
  id: "laup/code-review"
  name: "Code Review"
  version: "1.4.2"
  description: >
    Performs a structured code review of the currently selected files, checking
    for security vulnerabilities, performance hazards, style consistency, and
    adherence to the project's coding standards. Produces a prioritized list of
    findings with severity ratings and specific line references.
  author: "platform-team@example.com"
  tags:
    - code-quality
    - security
    - review
    - static-analysis
  license: "MIT"
  created_at: "2025-09-14T10:00:00Z"
  updated_at: "2026-02-10T15:30:00Z"
```

**`id`** is the unique identifier for the skill within its namespace. The full qualified ID takes the form `{namespace}/{skill-name}`, where the namespace is either the LAUP-provided public namespace (e.g., `laup/code-review`), an organization's private namespace (e.g., `@acme/deploy-check`), or a team-private namespace (e.g., `@acme/backend-team/db-migration`). Skill IDs are immutable once published; updating a skill creates a new version, not a new skill.

**`name`** is the human-readable display name shown in marketplace listings and tool-native skill invocation menus. It should be short (under 40 characters) and clearly communicate the skill's purpose.

**`version`** follows semantic versioning strictly: `MAJOR.MINOR.PATCH`. The version field is required and must be incremented on every publication. The rules governing what constitutes a breaking change (MAJOR increment), a backward-compatible addition (MINOR increment), and a backward-compatible bug fix (PATCH increment) are defined in Section 4.

**`description`** is a full prose description of what the skill does. It is displayed on the skill's marketplace page and in tool-native help menus when supported. Descriptions should be specific enough for a developer to understand whether the skill is relevant to their task without needing to read the prompt body.

**`author`** is the email address or username of the skill's author. For organization-published skills, this is typically a team alias or service account identifier.

**`tags`** is an array of strings used for marketplace discovery and filtering. Tags should reflect the skill's domain (e.g., `security`, `testing`, `documentation`), the operations it performs (e.g., `refactoring`, `review`, `generation`), and any relevant technology stacks it is specialized for (e.g., `python`, `typescript`, `kubernetes`).

**`license`** is an SPDX license identifier for the skill's prompt content. Public marketplace skills are required to declare a license. Organization-private skills may omit this field, defaulting to the organization's configured default license policy.

**`created_at`** and **`updated_at`** are ISO 8601 timestamps managed by the registry. Authors may provide them in skill files but they are overwritten by the registry on publication.

### 2.4 Compatibility Matrix

The compatibility block declares which tools the skill supports and, for each supported tool, the invocation details that tell the renderer how to package the skill for that tool.

```yaml
compatibility:
  supported_tools:
    - tool: "claude-code"
      invocation: "/code-review"
      requires_version: ">=1.8.0"
    - tool: "cursor"
      invocation: "@CodeReview"
      requires_version: null
    - tool: "continue-dev"
      invocation: "/code-review"
      requires_version: ">=0.9.0"
    - tool: "github-copilot"
      invocation: "context-injection"
      requires_version: null
    - tool: "gemini-cli"
      invocation: "/code-review"
      requires_version: null
    - tool: "opencode"
      invocation: "/code-review"
      requires_version: null
```

The `supported_tools` array lists each tool for which this skill provides a rendering. A skill is not required to support all tools; a skill may be published with support for only one or two tools if the others are not relevant. The Tool Compatibility Matrix in Section 3.6 describes which categories of skills are typically compatible with which tools.

The `tool` field uses the canonical LAUP tool identifier: `claude-code`, `cursor`, `continue-dev`, `github-copilot`, `gemini-cli`, `opencode`, `windsurf`, `aider`, or `devin`. These identifiers are lowercase hyphenated strings maintained in the LAUP tool registry.

The `invocation` field specifies how the skill is invoked in that tool. For slash-command tools this is the command string including the leading slash. For Cursor it is the `@NotepadName` reference. For GitHub Copilot, which does not support user-defined slash commands, the invocation mode is `context-injection` — the skill is injected as a custom instruction context rather than a callable command.

The `requires_version` field declares the minimum tool version required for the skill to render correctly. This is used during install-time compatibility checking to warn or block installation if the developer's tool version does not meet the requirement. A `null` value indicates no version constraint.

### 2.5 Prompt Template Block

The prompt block contains the tool-agnostic prompt body. This is the intellectual core of the skill — the carefully crafted instructions that the LLM will receive when the skill is invoked. The prompt body is a plain-text string (YAML multi-line syntax is idiomatic) that may contain `{{variable}}` placeholders corresponding to entries in the `parameters` block.

```yaml
prompt:
  body: |
    You are performing a structured code review of the files provided in the
    current context. Your review must address all four dimensions below. For
    each finding, include the file path, line number(s), severity rating
    (Critical / High / Medium / Low / Informational), and a specific, actionable
    recommendation.

    ## Review Dimensions

    ### 1. Security Vulnerabilities
    Examine the code for injection vulnerabilities (SQL, command, path traversal),
    authentication and authorization flaws, insecure deserialization, hard-coded
    secrets or credentials, and any use of deprecated cryptographic primitives.
    Focus particularly on {{focus_area}} if specified.

    ### 2. Performance Hazards
    Identify N+1 query patterns, unbounded loops over large data sets, missing
    indexes implied by query patterns, unnecessary blocking I/O in async contexts,
    and memory allocation patterns that may cause GC pressure under load.

    ### 3. Style and Readability
    Apply the project's coding standards as described in the CLAUDE.md or
    equivalent project context file. Flag violations of naming conventions,
    excessive function complexity (cyclomatic complexity > {{complexity_threshold}}),
    missing error handling, and inadequate test coverage for new logic paths.

    ### 4. Architectural Concerns
    Note any deviations from the project's established patterns (as described in
    project context), inappropriate dependency directions, or abstractions that
    will be difficult to test or extend.

    ## Output Format
    Produce your findings as a Markdown table with columns: Severity, File,
    Line(s), Dimension, Finding, Recommendation. Sort by Severity descending.
    After the table, write a one-paragraph executive summary of the overall
    code health and the most important finding.

    Language: {{language}}
  invocation_trigger: "slash-command"
```

The `body` field is the complete prompt text. Multi-line YAML block scalars (`|`) preserve newlines, which is the idiomatic format for prompt bodies of any length.

The `invocation_trigger` field classifies how the skill is activated. The supported values are:

- `slash-command`: The skill is invoked explicitly by typing a slash command. This is the most common trigger and is supported by all tools that support user-defined commands.
- `context-injection`: The skill is injected into the model's context automatically, without explicit invocation. Used for GitHub Copilot and any tool that does not support user-defined slash commands.
- `file-trigger`: The skill is automatically invoked when a file matching a glob pattern is opened or modified. This trigger requires a `trigger_glob` sibling field and is rendered as a glob-conditional rule in tools that support it (e.g., Cursor's MDC rules with `globs` frontmatter).

### 2.6 Parameters Block

The parameters block declares all `{{variable}}` placeholders used in the prompt body. Each parameter has a name, a type, a description, an optional default value, and a required flag.

```yaml
parameters:
  - name: "language"
    type: "string"
    description: >
      The primary programming language of the files being reviewed. Used to
      apply language-specific review heuristics and style guidelines.
    default: "auto-detect"
    required: false
    enum:
      - "auto-detect"
      - "Python"
      - "TypeScript"
      - "JavaScript"
      - "Go"
      - "Rust"
      - "Java"
      - "C++"

  - name: "focus_area"
    type: "string"
    description: >
      An optional focus area for the security dimension of the review. When
      specified, the reviewer will pay particular attention to this vulnerability
      class in addition to the standard checks.
    default: null
    required: false

  - name: "complexity_threshold"
    type: "integer"
    description: >
      The cyclomatic complexity value above which a function is flagged for
      refactoring in the style dimension of the review.
    default: 10
    required: false
    minimum: 5
    maximum: 30
```

The supported `type` values are `string`, `integer`, `number`, `boolean`, and `array`. The `enum` field restricts a string parameter to a fixed set of allowed values. The `minimum` and `maximum` fields constrain numeric parameters. The `default` field is the value substituted when the parameter is not provided by the invoking developer. Required parameters (where `required: true` and `default` is null) cause skill invocation to fail with a structured error if the value is not provided.

Parameter values are substituted into the prompt body using a simple string replacement: every occurrence of `{{parameter_name}}` in the prompt body is replaced with the resolved value. No template expression evaluation, conditional logic, or loops are supported within the prompt body itself. This constraint is deliberate: it keeps skill rendering predictable and auditable, prevents injection attacks through parameter values, and ensures that skills remain meaningful to tools that do not perform template evaluation themselves.

### 2.7 Tool-Specific Rendering Hints

The rendering hints block provides optional per-tool overrides for the default rendering behavior. In most cases, the default rendering is correct and no hints are needed. Rendering hints are used when a specific tool requires minor adjustments to the prompt body, different frontmatter, or special formatting that would be awkward or incorrect in the canonical prompt body.

```yaml
rendering_hints:
  claude-code:
    frontmatter: |
      # Code Review Skill
      Performs structured code review across security, performance, style, and
      architecture dimensions.
    footer: |
      ---
      *Skill: laup/code-review v1.4.2*
  cursor:
    notepad_title: "Code Review (LAUP)"
    notepad_description: >
      Structured code review covering security, performance, style, and
      architectural concerns. Reference with @CodeReview in chat.
  continue-dev:
    slash_command_description: >
      Run a structured code review on the current file selection. Parameters:
      --language, --focus-area, --complexity-threshold
  github-copilot:
    injection_scope: "workspace"
    injection_condition: "user requests a code review"
```

Rendering hints are shallow and syntactic. They adjust how the skill appears in a tool's UI — the title of a Claude Code skill file, the description of a Continue.dev slash command, the injection condition for GitHub Copilot — but they do not modify the prompt body. A rendering hint that attempts to override the prompt body is rejected by schema validation. The prompt body is the canonical truth; hints are cosmetic packaging only.

### 2.8 Preconditions

The preconditions block declares what context the skill assumes is present when it is invoked. Preconditions are not enforced at runtime by default — they are informational, used to populate the skill's marketplace description and to generate warnings in tool UIs when a precondition is not met. Organizations can optionally configure LAUP to enforce preconditions as hard blockers.

```yaml
preconditions:
  - type: "file-selection"
    description: >
      One or more source code files must be selected or open in the tool's
      context before invoking this skill. Without file context, the review
      will have nothing to act on.
    required: true

  - type: "project-context"
    description: >
      A project instruction file (CLAUDE.md, .cursorrules, or equivalent)
      should be present and loaded to provide project-specific coding standards
      and conventions for the style dimension of the review.
    required: false

  - type: "git-repository"
    description: >
      The project should be a git repository. The diff context is used to
      focus the review on recently changed lines when available.
    required: false
```

Supported precondition `type` values include `file-selection` (files must be selected or in context), `git-repository` (must be in a git repository), `project-context` (a project instruction file must be present), `environment-variable` (a named environment variable must be set), `mcp-server` (a specific MCP server must be registered and available), and `skill-dependency` (another LAUP skill must be installed, which is automatically enforced by the dependency resolver described in Section 7).

### 2.9 Postconditions

The postconditions block describes what the skill produces. Like preconditions, postconditions are informational and primarily serve to populate marketplace descriptions and to set developer expectations.

```yaml
postconditions:
  - description: >
      A Markdown table of code review findings, sorted by severity, with
      file path, line numbers, review dimension, finding text, and specific
      remediation recommendations for each entry.
  - description: >
      A one-paragraph executive summary of overall code health and the most
      critical finding requiring immediate attention.
```

### 2.10 Dependencies

The dependencies block lists other LAUP skills that this skill requires to be installed in the same project. The dependency mechanism and resolution algorithm are described in detail in Section 7.

```yaml
dependencies:
  - skill_id: "laup/project-context-loader"
    version: "^1.0.0"
    required: true
  - skill_id: "laup/severity-rubric"
    version: ">=2.1.0 <3.0.0"
    required: false
```

### 2.11 Complete Worked Example

The following is a complete, self-contained portable skill definition for a database migration review skill, illustrating all schema blocks working together.

```yaml
schema_version: "1"

metadata:
  id: "laup/db-migration-review"
  name: "Database Migration Review"
  version: "2.0.1"
  description: >
    Reviews a SQL migration file for correctness, safety, and reversibility.
    Checks for missing rollback scripts, dangerous DDL operations (table drops,
    column removals), lock-heavy operations that may cause production downtime,
    missing indexes on foreign keys, and violations of the project's migration
    conventions.
  author: "platform-team@example.com"
  tags:
    - database
    - migrations
    - sql
    - safety
    - review
  license: "MIT"
  created_at: "2025-11-01T09:00:00Z"
  updated_at: "2026-01-15T12:00:00Z"

compatibility:
  supported_tools:
    - tool: "claude-code"
      invocation: "/db-migration-review"
      requires_version: ">=1.8.0"
    - tool: "cursor"
      invocation: "@DBMigrationReview"
      requires_version: null
    - tool: "continue-dev"
      invocation: "/db-migration-review"
      requires_version: ">=0.9.0"
    - tool: "gemini-cli"
      invocation: "/db-migration-review"
      requires_version: null
    - tool: "opencode"
      invocation: "/db-migration-review"
      requires_version: null

prompt:
  body: |
    You are reviewing a database migration file. Your review must be thorough
    and safety-focused. Assume this migration will run against a production
    database with {{estimated_row_count}} rows in the affected tables.

    Database system: {{db_system}}

    Evaluate the migration on each dimension below and produce a structured
    report. For each issue, rate it as: BLOCKER (do not deploy), WARNING
    (review with DBA), or SUGGESTION (best practice improvement).

    ## Dimension 1: Reversibility
    - Is a down-migration script present?
    - Can every operation in the up-migration be reversed without data loss?
    - For destructive operations (DROP COLUMN, DROP TABLE, TRUNCATE), is
      there a confirmed data archival step?

    ## Dimension 2: Lock Safety
    - Identify all DDL operations that acquire table-level locks.
    - For {{db_system}}, note the lock modes and expected duration at
      {{estimated_row_count}} rows.
    - Flag any operation likely to cause >5 seconds of table unavailability
      as a BLOCKER unless the operation is wrapped in an online DDL approach.

    ## Dimension 3: Data Integrity
    - Are all new NOT NULL columns given a safe default for the backfill?
    - Are foreign key constraints added concurrently (not inline with ALTER)?
    - Are index creations using CONCURRENTLY (PostgreSQL) or equivalent?

    ## Dimension 4: Convention Compliance
    - Does the filename match the project's migration naming convention
      (YYYYMMDDHHMMSS_description)?
    - Are all table and column names snake_case?
    - Is the migration idempotent (safe to run multiple times)?

    ## Output Format
    Produce a report with:
    1. A summary line: PASS / REVIEW REQUIRED / BLOCKED
    2. A findings table: Rating | Dimension | Line | Issue | Recommendation
    3. A "How to fix blockers" section if any BLOCKERs are present.
  invocation_trigger: "slash-command"

parameters:
  - name: "db_system"
    type: "string"
    description: >
      The target database system. Used to tailor lock safety analysis and
      suggest system-specific online DDL approaches.
    default: "postgresql"
    required: false
    enum:
      - "postgresql"
      - "mysql"
      - "mariadb"
      - "sqlite"
      - "mssql"

  - name: "estimated_row_count"
    type: "string"
    description: >
      An estimate of the number of rows in the largest affected table.
      Used to calibrate lock duration risk assessments.
    default: "unknown"
    required: false

rendering_hints:
  claude-code:
    frontmatter: |
      # Database Migration Review
      Reviews SQL migration files for correctness, safety, and reversibility.
    footer: |
      ---
      *Skill: laup/db-migration-review v2.0.1 | Run after opening migration file*
  cursor:
    notepad_title: "DB Migration Review (LAUP)"
    notepad_description: >
      Reviews a SQL migration for lock safety, reversibility, data integrity,
      and convention compliance. Use @DBMigrationReview before merging migrations.
  continue-dev:
    slash_command_description: >
      Review the current migration file for production safety.
      Options: --db-system [postgresql|mysql|mariadb|sqlite|mssql],
               --estimated-row-count [value]

preconditions:
  - type: "file-selection"
    description: >
      A SQL migration file must be open in the current context. The skill
      is specifically designed for files following standard migration
      naming conventions (e.g., 20260110120000_add_user_preferences.sql).
    required: true
  - type: "git-repository"
    description: >
      The project should be a git repository so that the migration file
      can be examined in diff context to understand what changed.
    required: false

postconditions:
  - description: >
      A structured migration review report with an overall pass/review/blocked
      rating, a findings table with severity ratings and line references, and
      specific remediation instructions for any blocking issues.

dependencies:
  - skill_id: "laup/sql-formatter"
    version: "^1.0.0"
    required: false

tests:
  - name: "postgresql-with-drop-column"
    description: "Should flag DROP COLUMN as requiring down-migration validation"
    input:
      parameters:
        db_system: "postgresql"
        estimated_row_count: "10000000"
      context_stub: |
        ALTER TABLE users DROP COLUMN legacy_token;
    expected_behavior: "prompt_contains_lock_safety_section"

  - name: "missing-required-parameter-stub"
    description: "Skill renders with defaults when no parameters provided"
    input:
      parameters: {}
    expected_behavior: "renders_without_error"
```

---

## 3. Per-Tool Skill Rendering

### 3.1 Rendering Architecture

Skill rendering is performed by per-tool renderer modules that are part of the Tool Adapter Layer (DOC-201 Section 4.9). Each renderer implements the `render_skill(portable_skill) -> native_invocation` method of the standard adapter interface. Renderers are stateless pure functions: given the same portable skill definition and the same parameter values, they always produce the same rendered output.

Rendering happens at two distinct points in the skill lifecycle. The first is at install time: when a developer installs a skill into their project, the Skill Registry Service triggers skill rendering for all of that developer's registered tools, and each rendered artifact is delivered to the appropriate location on their machine. The second is at invocation time, when dynamic parameter substitution occurs and the final prompt is assembled.

### 3.2 Claude Code Rendering

Claude Code stores skills as Markdown files in `~/.claude/skills/`. Each file becomes a slash command whose name matches the filename without the `.md` extension. The Claude Code renderer generates a Markdown file by combining the rendering hint frontmatter (if present), the parameter-substituted prompt body, and the optional footer.

The generated file for the `laup/db-migration-review` skill, after rendering for Claude Code, would be:

**File path:** `~/.claude/skills/db-migration-review.md`

```markdown
# Database Migration Review
Reviews SQL migration files for correctness, safety, and reversibility.

You are reviewing a database migration file. Your review must be thorough
and safety-focused. Assume this migration will run against a production
database with {{estimated_row_count}} rows in the affected tables.

Database system: {{db_system}}

Evaluate the migration on each dimension below and produce a structured
report. For each issue, rate it as: BLOCKER (do not deploy), WARNING
(review with DBA), or SUGGESTION (best practice improvement).

## Dimension 1: Reversibility
- Is a down-migration script present?
- Can every operation in the up-migration be reversed without data loss?
- For destructive operations (DROP COLUMN, DROP TABLE, TRUNCATE), is
  there a confirmed data archival step?

## Dimension 2: Lock Safety
- Identify all DDL operations that acquire table-level locks.
- For {{db_system}}, note the lock modes and expected duration at
  {{estimated_row_count}} rows.
- Flag any operation likely to cause >5 seconds of table unavailability
  as a BLOCKER unless the operation is wrapped in an online DDL approach.

## Dimension 3: Data Integrity
- Are all new NOT NULL columns given a safe default for the backfill?
- Are foreign key constraints added concurrently (not inline with ALTER)?
- Are index creations using CONCURRENTLY (PostgreSQL) or equivalent?

## Dimension 4: Convention Compliance
- Does the filename match the project's migration naming convention
  (YYYYMMDDHHMMSS_description)?
- Are all table and column names snake_case?
- Is the migration idempotent (safe to run multiple times)?

## Output Format
Produce a report with:
1. A summary line: PASS / REVIEW REQUIRED / BLOCKED
2. A findings table: Rating | Dimension | Line | Issue | Recommendation
3. A "How to fix blockers" section if any BLOCKERs are present.

---
*Skill: laup/db-migration-review v2.0.1 | Run after opening migration file*
```

When the developer types `/db-migration-review --db-system=postgresql --estimated-row-count=10000000` in a Claude Code session, the Claude Code adapter intercepts the invocation, substitutes the parameter values into the `{{db_system}}` and `{{estimated_row_count}}` placeholders, and submits the resolved prompt to the current session. Parameters not provided by the developer are resolved to their declared defaults from the skill schema before substitution.

Claude Code's native skill system does not perform parameter substitution natively; it injects the Markdown file content verbatim. Therefore, the Claude Code adapter performs parameter substitution itself before delivering the content to the Claude Code session, rather than relying on Claude Code's rendering. The `{{variable}}` syntax in the rendered Markdown file serves as a visual cue to the LLM that a value was expected there if the adapter's substitution did not resolve it.

### 3.3 Cursor Rendering

Cursor does not have a file-based skill format. Skills are stored as Notepads, which are managed through Cursor's extension API. The Cursor renderer generates a structured Notepad entry and delivers it to Cursor via its extension API, creating or updating the Notepad with the skill's content.

The Notepad entry for `laup/db-migration-review` would be created with:

- **Title:** `DB Migration Review (LAUP)` (from `rendering_hints.cursor.notepad_title`)
- **Description:** `Reviews a SQL migration for lock safety...` (from `rendering_hints.cursor.notepad_description`)
- **Content:** The full prompt body, with parameter placeholders preserved in `{{variable}}` syntax

In Cursor, the developer references this skill by typing `@DBMigrationReview` in chat. Since Cursor does not support parameter passing in the `@NotepadName` syntax, the Cursor adapter substitutes all parameters to their default values before creating the Notepad content. For skills with parameters that have no meaningful default, the adapter generates a Notepad content that instructs the developer to specify those values inline in their chat message.

Because Cursor does not support slash-command parameter passing, skills with many required parameters have reduced functionality in Cursor compared to Claude Code or Continue.dev. The skill's compatibility matrix should reflect this by omitting the `cursor` entry for skills that are only useful with dynamic parameters. The Tool Compatibility Matrix in Section 3.6 provides guidance on which skill types work well in Cursor.

### 3.4 Continue.dev Rendering

Continue.dev defines slash commands as entries in `.continue/config.json` or `.continue/config.yaml`. Each slash command is either a static string command or a TypeScript function that can perform context gathering. The Continue.dev renderer generates a slash command configuration entry and appends it to the project's Continue.dev configuration.

The generated configuration entry for `laup/db-migration-review` in `.continue/config.json`:

```json
{
  "slashCommands": [
    {
      "name": "db-migration-review",
      "description": "Review the current migration file for production safety. Options: --db-system [postgresql|mysql|mariadb|sqlite|mssql], --estimated-row-count [value]",
      "run": "laup-skill-runner",
      "args": {
        "skill_id": "laup/db-migration-review",
        "skill_version": "2.0.1"
      }
    }
  ]
}
```

The `run` field references the LAUP skill runner, which is a Continue.dev context provider installed by the LAUP Continue.dev adapter. When the slash command is invoked, the skill runner retrieves the skill schema from the local adapter cache, performs parameter resolution from any arguments passed with the command, substitutes parameters into the prompt body, and submits the result to the current Continue.dev session.

For developers who prefer the native Continue.dev TypeScript function approach, the LAUP CLI provides a `laup skill export --format=continue-dev-ts` command that generates a standalone TypeScript slash command function from the portable skill definition. This export path is intended for teams that have existing Continue.dev TypeScript command infrastructure and want to import LAUP skills into it directly.

### 3.5 GitHub Copilot, Gemini CLI, and OpenCode Rendering

**GitHub Copilot** does not support user-defined slash commands. Skills with `invocation: "context-injection"` in the Copilot compatibility entry are rendered as custom instruction content that is injected into the Copilot workspace context. The GitHub Copilot adapter creates or updates a custom instruction section in the project's `.github/copilot-instructions.md` file, adding a structured section that describes the skill's behavior and when it should be applied. The skill is not explicitly invocable; instead, it conditions Copilot's behavior when the developer's request matches the injection condition specified in the rendering hint.

**Gemini CLI** supports slash commands through its plugin architecture. The Gemini CLI adapter renders a portable skill as a Gemini CLI plugin command definition and registers it in `~/.gemini/` as a plugin configuration file. The invocation matches the slash command declared in the skill's compatibility matrix entry for `gemini-cli`. Parameter passing follows Gemini CLI's argument syntax.

**OpenCode** uses a similar slash command model. The OpenCode adapter renders skills as OpenCode command extensions, registering them in `~/.config/opencode/` or in the project's `.opencode/` directory for project-scoped skills. OpenCode's TOML-based configuration is generated by the renderer and delivered by the adapter.

### 3.6 Tool Compatibility Matrix

Not all skill types work well in all tools. The following matrix describes the compatibility of skill capability categories with each supported tool:

| Skill Capability | Claude Code | Cursor | Continue.dev | GitHub Copilot | Gemini CLI | OpenCode |
|---|---|---|---|---|---|---|
| Simple prompt injection (no params) | Full | Full | Full | Full | Full | Full |
| Parameter passing at invocation | Full | Limited | Full | None | Full | Full |
| File selection context | Full | Full | Full | Full | Full | Partial |
| Git diff context | Full | Partial | Full | Partial | Full | Partial |
| MCP tool access in prompt | Full | Partial | None | None | Partial | Partial |
| Sub-agent delegation | Full | None | None | None | None | None |
| Multi-step workflows | Full | None | Partial | None | Partial | None |

**Full** means the skill capability is supported natively and renders with complete fidelity. **Partial** means the capability is supported but with limitations (for example, Cursor has access to the open file but not necessarily to the git diff without explicit `@` referencing). **Limited** means the capability works but requires workarounds (Cursor's lack of slash-command parameter syntax means parameters must be embedded in Notepad content at install time). **None** means the capability is not available in that tool.

Skills that depend on sub-agent delegation or multi-step agentic workflows can only achieve full fidelity in Claude Code, which has a native sub-agent Task tool. The compatibility matrix in the skill's schema should accurately reflect these limitations, and the marketplace listing will display these compatibility badges prominently so developers know what to expect before installing.

---

## 4. Skill Versioning Design

### 4.1 Semantic Versioning

All LAUP portable skills use semantic versioning (semver) with the format `MAJOR.MINOR.PATCH`. The version is declared in the metadata block and is validated during the publication pipeline. The registry rejects a publication attempt if the submitted version is not strictly greater than the current latest version of the same skill in the same namespace.

The MAJOR version indicates backward-incompatible changes. A MAJOR increment signals to all consumers of the skill that their invocations may behave differently. The MINOR version indicates backward-compatible additions. A MINOR increment adds new optional parameters or extends the prompt in ways that do not change existing behavior. The PATCH version indicates backward-compatible bug fixes — corrections to typos, clarifications to existing instructions, or fixes to parameter validation rules that do not change the prompt's semantic content.

### 4.2 Breaking Changes

A change to a skill constitutes a breaking change — requiring a MAJOR version increment — if any of the following conditions hold:

**Prompt signature change.** Any modification to the prompt body that materially alters the instructions given to the LLM constitutes a breaking change. This includes rewording that changes the scope of a review, adding or removing review dimensions, changing output format requirements, or altering the severity classification rubric. The rationale is that teams building CI pipelines or automated workflows that parse skill output depend on the output format remaining stable.

**Parameter removal.** Removing a parameter from the parameters block is always a breaking change. A team whose CI pipeline passes `--focus-area=injection` to a code review skill will experience a hard failure if that parameter is removed in a new version they have updated to.

**Parameter rename.** Renaming a parameter is equivalent to removing the old parameter and adding a new one, and is therefore a breaking change.

**Required parameter addition.** Adding a new parameter with `required: true` and no `default` is a breaking change, because existing invocations that do not pass the new parameter will fail.

**Tool support removal.** Removing a tool from the `supported_tools` array is a breaking change for any developer using the skill on that tool.

**Invocation trigger change.** Changing the `invocation_trigger` from `slash-command` to `context-injection` or any other value is a breaking change.

The following changes do NOT constitute breaking changes and require only a MINOR or PATCH version increment:

- Adding a new optional parameter with a non-null default value (MINOR)
- Adding a new tool to the `supported_tools` array (MINOR)
- Updating rendering hints without changing the prompt body (PATCH)
- Fixing a typo in the prompt body that does not change meaning (PATCH)
- Adding or updating test cases (PATCH)
- Updating the description, tags, or other metadata fields (PATCH)

### 4.3 Deprecation Policy

A skill version is deprecated when the author wants to discourage its use in favor of a newer version or an alternative skill, without immediately removing it. Deprecation follows a structured policy:

**Minimum notice period.** A skill version must remain available for at least 90 days after it is marked deprecated. The 90-day window gives teams time to discover the deprecation notice, test the replacement, update their pinned version references, and coordinate upgrades across their toolchain. Deleting a skill version during the 90-day deprecation window is prohibited by the registry; the registry enforces this at the API level.

**Deprecation metadata.** When a skill version is deprecated, the author must provide a deprecation reason and a recommended replacement in the deprecation notice:

```yaml
# Sent via: laup skill deprecate laup/code-review@1.x
deprecation:
  deprecated_at: "2026-02-25T00:00:00Z"
  reason: >
    Version 1.x uses an older review rubric that does not include the
    architectural concerns dimension added in 2.0.0. All new installations
    should use version 2.x.
  replacement: "laup/code-review@>=2.0.0"
  minimum_retention_until: "2026-05-26T00:00:00Z"
```

**Deprecation warnings in rendering.** When a tool adapter renders a deprecated skill version, it injects a deprecation warning comment or notice into the rendered output appropriate for that tool. For Claude Code Markdown skills, a warning block is prepended to the file:

```markdown
> **DEPRECATION WARNING**: This skill (laup/code-review v1.4.2) is deprecated
> as of 2026-02-25. Please upgrade to laup/code-review >=2.0.0.
> Reason: Version 1.x uses an older review rubric...
> Run: laup skill upgrade laup/code-review
```

For Continue.dev, a warning is prepended to the slash command description. For Cursor Notepads, the deprecation notice is prepended to the Notepad title.

**Post-deprecation deletion.** After the 90-day minimum retention period, the skill version may be deleted by the author or by LAUP platform administrators if the author has vacated the namespace. Deletion is logged in the audit trail and triggers removal of the rendered artifacts from all tool adapters that have the deprecated version installed.

### 4.4 Version Pinning

A project can pin its installed skills to a specific version, a version range, or the latest version. Pinning is recorded in the project's LAUP project configuration file (`.laup/project.yaml`):

```yaml
skills:
  - id: "laup/code-review"
    version: "1.4.2"           # pinned to exact version
  - id: "laup/db-migration-review"
    version: "^2.0.0"          # compatible with 2.x.x, auto-upgrades to latest 2.x
  - id: "@acme/deploy-check"
    version: ">=1.5.0 <2.0.0"  # range specification
  - id: "laup/security-audit"
    version: "latest"           # always use the latest published version
```

The version resolution semantics follow the npm semver conventions:

- An exact version (e.g., `1.4.2`) resolves to that specific version only. The skill is never automatically upgraded.
- A caret range (e.g., `^2.0.0`) resolves to the latest version that is compatible with 2.x.x (i.e., `>=2.0.0 <3.0.0`). MINOR and PATCH updates are automatically applied; MAJOR updates require explicit version specification.
- A tilde range (e.g., `~2.1.0`) resolves to the latest PATCH version within 2.1.x (i.e., `>=2.1.0 <2.2.0`). Only PATCH updates are automatically applied.
- A comparison range (e.g., `>=1.5.0 <2.0.0`) resolves to the latest version satisfying both constraints.
- `latest` resolves to the latest published, non-deprecated version of the skill at every sync.

### 4.5 Version Resolution

When the Skill Registry Service resolves a version specification for a project, it performs the following steps:

1. Query the registry for all published versions of the specified skill ID that satisfy the version specification.
2. Filter out deprecated versions unless the specification is an exact pin to a deprecated version (in which case a deprecation warning is returned alongside the resolved version).
3. Sort the remaining versions by semver descending.
4. Return the first version in the sorted list as the resolved version.

If no versions satisfy the specification (for example, if a range like `>=3.0.0` is specified but the latest version is 2.1.0), the resolution returns an error and the install operation fails with a clear diagnostic message.

---

## 5. Marketplace Design

### 5.1 Overview

The LAUP Skill Marketplace is a public, searchable catalog of portable skill definitions. It serves the same structural role as npm for JavaScript packages or PyPI for Python packages, but its artifacts are portable prompt engineering templates rather than code libraries. The marketplace is the primary discovery mechanism for the broader skill-sharing ecosystem that LAUP enables.

The marketplace is accessible through three interfaces: the LAUP Admin Web UI, the `laup` CLI, and a public API that third parties can integrate with. All three interfaces expose the same underlying catalog data; the Web UI and CLI are client implementations of the public API.

### 5.2 Publication Workflow

Publishing a skill to the marketplace is a five-step pipeline:

**Step 1: Schema Validation.** The author runs `laup skill validate ./my-skill.yaml` locally before submitting. The validator checks the skill file against the JSON Schema at `schema.laup.dev/skill/v1`, verifies that all `{{variable}}` references in the prompt body have corresponding parameter definitions, checks that the invocation trigger is declared for all tools in the compatibility matrix, and validates the semver format. Local validation produces a detailed error report for any violations. Submission to the marketplace requires a clean validation pass.

**Step 2: Upload and Server-Side Validation.** The author runs `laup skill publish ./my-skill.yaml`. The CLI sends the skill file to the Skill Registry Service's publish endpoint. The server repeats the schema validation (client-side validation is a convenience, not a trust boundary) and additionally performs: namespace ownership verification (the author must have write access to the skill's namespace), version collision check (the submitted version must not already exist), invocation trigger collision check (no built-in tool command may be shadowed), and content safety scanning (described in Section 10).

**Step 3: Optional Human Review.** For skills published to the public `laup/` namespace (the curated official namespace), a human review step is required before the skill becomes publicly visible. During review, the skill is in `pending-review` status and is not discoverable in the marketplace catalog. Review is performed by the LAUP curation team and focuses on skill quality, safety, and the accuracy of the compatibility matrix. Skills that pass review are promoted to `published` status. Skills published to organization namespaces (`@org/`) do not require human review.

**Step 4: Indexing.** Upon reaching `published` status, the skill is indexed in the marketplace search engine. The search index includes: skill name, description, tags, author namespace, parameter names, tool compatibility, version history, and install count. Full-text search is powered by Elasticsearch or OpenSearch; semantic similarity search over skill descriptions is supported as an additional retrieval mode to enable "find skills similar to this one" queries.

**Step 5: Propagation Notification.** The Skill Registry Service emits a `skill.published` event to the Orchestration Bus. Tool adapters subscribed to the bus for projects that have auto-update configured for this skill will receive the event and initiate a skill update cycle. Projects with pinned versions do not receive automatic updates.

### 5.3 Namespace Design

The LAUP skill namespace design provides three visibility tiers:

**Public namespace** (`laup/{skill-name}`): Skills in this namespace are published by the LAUP platform team or by community contributors who have gone through the curator-approval process. They are discoverable by all users of the marketplace without authentication. They represent the highest quality bar in the catalog and are the starting point for most new LAUP users.

**Organization-private namespace** (`@{org-slug}/{skill-name}`): Skills in this namespace are owned by a specific organization and are only discoverable and installable by authenticated members of that organization. They do not appear in public marketplace searches. Organizations use this namespace for proprietary skill libraries — specialized code review skills tailored to their internal standards, deployment skills that encode their specific release process, and incident response playbooks.

**Team-private namespace** (`@{org-slug}/{team-slug}/{skill-name}`): Skills in this namespace are owned by a specific team within an organization. They are only discoverable and installable by authenticated members of that team. They do not appear in organization-wide searches unless explicitly shared up to the organization namespace. This namespace tier supports the common pattern where a platform team or backend team maintains skills specific to their domain without exposing them to the whole organization.

Namespace ownership is managed through the LAUP Identity and Auth Service (DOC-201 Section 4.8). Organization namespace write access is provisioned to all users with the `platform-admin` or `team-lead` roles by default. Team namespace write access is provisioned to all members of the team. Individual contributors can publish skills to their personal namespace (`@{username}/{skill-name}`) without any special roles.

### 5.4 Skill Marketplace Page

Each skill in the marketplace has a dedicated listing page accessible via the Admin Web UI and as a JSON API response. The listing includes:

**Header section**: Skill name, current version, author namespace, publish date, install count, and average rating. A set of tool compatibility badges visually indicates which tools the skill supports with icons for each supported tool.

**Description**: The full prose description from the metadata block.

**Parameters table**: A formatted table listing all parameters with their names, types, required/optional status, default values, and descriptions.

**Compatibility details**: An expanded view of the compatibility matrix showing, for each supported tool, the invocation syntax and any tool-specific limitations noted in the compatibility matrix.

**Install command**: A prominently displayed copy-paste CLI command for installing the skill: `laup skill install laup/db-migration-review`.

**Version history**: A table of all published versions in descending order, with publish dates, changelogs, and deprecation status indicators. Each version links to its specific schema file for inspection.

**Ratings and reviews**: A star rating (1–5) and free-text review system, described in Section 5.5.

**Related skills**: Skills with overlapping tags or from the same author namespace.

### 5.5 Rating and Reviews

After installing and using a skill, developers can submit a rating and a review through the `laup skill rate laup/db-migration-review --stars=5 --review="..."` CLI command or through the Web UI. Reviews are tied to the specific skill version used.

Ratings are aggregated as a weighted average, with ratings on more recent versions weighted more heavily than ratings on old versions. The displayed rating reflects the weighted average across all versions, with the version-specific rating displayed separately on version history entries. Reviews are moderated for spam and abuse but are otherwise published without curation.

Authors can respond to reviews through the Web UI. Review responses are displayed inline below the review they respond to.

### 5.6 Featured and Curated Collections

The marketplace homepage and discovery interface surface skills through curated collections:

**Featured skills**: A manually curated set of 6–12 high-quality skills highlighted on the marketplace homepage. Updated weekly by the LAUP curation team. Selection criteria: high install count, high rating, broad tool compatibility, and practical utility for common developer workflows.

**Starter kit collection**: A curated collection of 8–12 essential skills recommended for all new LAUP users. Includes general-purpose code review, documentation generation, test writing, commit message generation, and refactoring skills. This collection is designed to demonstrate the value of the skill library to developers who have just onboarded.

**Domain collections**: Curated collections organized by domain: Security Skills, Database Skills, Frontend Skills, Backend Skills, DevOps Skills, and Documentation Skills. Each collection is maintained by a domain curator and updated monthly.

**Community trending**: Algorithmically generated collection of skills with the highest install velocity over the trailing 7 days. Provides discovery for newly published skills that are gaining traction.

---

## 6. Skill Execution Model

### 6.1 Two Execution Paths

When a developer invokes a skill in a registered tool, the skill can execute through one of two paths: direct (native) execution or mediated execution. The choice of path is determined by the tool and the nature of the skill, and is transparent to the developer. Both paths produce the same result: the resolved, parameter-substituted prompt is submitted to the tool's LLM session.

### 6.2 Direct (Native) Execution

In direct execution, the tool renders and invokes the skill entirely from its local state, with no round-trip to the LAUP platform at invocation time. This path is used by all tools as the default execution model and is the mode of operation when the LAUP platform is unreachable (offline/degraded mode).

The direct execution path relies on the local adapter cache. When a skill is installed, the Skill Registry Service pushes the full portable skill schema to the local adapter agent. The adapter stores the schema in its local cache (an encrypted file store on the developer's machine) and renders the skill into the tool's native format. The rendered artifact (a Markdown file for Claude Code, a Notepad entry for Cursor, a config entry for Continue.dev) contains the parameter-unsubstituted prompt body.

At invocation time, the tool activates the rendered artifact (e.g., Claude Code reads the Markdown file) and the adapter intercepts the activation to perform parameter substitution. The adapter:

1. Parses the invocation command to extract parameter values from the command arguments
2. Retrieves the skill schema from the local cache
3. Resolves unspecified parameters to their declared defaults
4. Validates that all required parameters have values
5. Substitutes parameter values into the prompt body
6. Submits the resolved prompt to the tool's active session

This entire sequence runs locally, within the adapter process, with no network calls. The latency from invocation to prompt submission is under 50 milliseconds in normal conditions.

**Why most tools use direct execution**: The Tool Continuity Principle (DOC-201 Principle 1) requires that tools operate correctly without a live connection to the LAUP platform. Direct execution satisfies this requirement by design. It also minimizes latency, since there is no network round-trip for the common case of skill invocation with simple parameter substitution.

### 6.3 Mediated Execution

In mediated execution, the tool adapter calls the LAUP Skill Registry Service's render endpoint at invocation time, passing the skill ID, the parameter values, and optional context information. The service returns the fully resolved, parameter-substituted prompt body, which the adapter then submits to the tool's session.

Mediated execution is used in three specific cases:

**Context-enriched rendering**: When a skill declares a dependency on platform-managed context (for example, a skill that retrieves relevant memory entries from the Memory/Context Store before building the final prompt), the parameter substitution cannot be performed locally because it requires data from the platform. The adapter calls the render endpoint, which internally calls the Memory/Context Store to retrieve relevant entries and incorporates them into the prompt before returning it.

**Skills requiring dynamic resolution**: Some skills are designed with prompts that change based on server-side state — for example, a skill that retrieves the latest version of a company-wide coding standard document from the Config Sync Engine and injects it into the prompt. These skills are explicitly marked as requiring mediated execution in their schema (`execution_model: "mediated"`).

**Audit-required skills**: Organizations can configure certain skills as requiring platform-mediated execution for audit purposes. When a skill is executed through the mediated path, the full invocation record — including the resolved prompt with substituted parameter values and the identity of the invoking developer — is written to the audit log. This provides a complete record of what prompt was actually used, which is valuable for compliance and security review. Direct execution provides only the parameter values in the invocation event; mediated execution logs the full resolved prompt.

**Fallback behavior**: If a skill is configured for mediated execution and the LAUP platform is unreachable, the adapter falls back to direct execution using the cached skill schema. This fallback is logged as a degraded-mode event in the observability system and a warning is surfaced to the developer. The fallback is disabled for skills where the organization has configured `mediated_required: true` — in that case, the skill invocation fails with a clear error message if the platform is unreachable.

### 6.4 Tool Execution Model Assignment

| Tool | Default Execution Model | Notes |
|---|---|---|
| Claude Code | Direct | Full adapter integration; parameter substitution in adapter |
| Cursor | Direct | Limited parameter support; Notepad content pre-rendered at install |
| Continue.dev | Direct via skill runner context provider | LAUP skill runner provides local parameter resolution |
| GitHub Copilot | Direct (context injection mode) | Skill content written to copilot-instructions.md at install |
| Gemini CLI | Direct | Plugin command definition cached locally |
| OpenCode | Direct | Command extension cached in local config |
| Devin | Mediated | Devin's UI-driven nature requires platform-mediated prompt delivery |

---

## 7. Skill Composition

### 7.1 Why Composition Matters

As the skill library matures, patterns emerge. Multiple skills find themselves embedding the same sub-prompt — a standard output formatting rubric, a severity classification scale, a shared set of security vulnerability definitions. Without a composition mechanism, this shared content is duplicated across every skill that needs it, creating the same maintenance problem at the skill level that LAUP solves at the tool configuration level.

Skill composition allows a skill to declare a dependency on another skill, with the dependency resolved at install time and the dependent skill's prompt content made available to the parent skill. Composition enables the development of foundational "library skills" — small, focused skills that establish standards and rubrics — which more specific "application skills" can build on.

### 7.2 Dependency Declaration

Dependencies are declared in the skill schema's `dependencies` block, as shown in Section 2.10. Each dependency entry specifies the skill ID, a version specification (following the same semver range syntax as project-level pinning in Section 4.4), and a `required` flag.

A `required: true` dependency is a hard requirement: the parent skill cannot be installed if the dependency cannot be resolved to a compatible version. The install operation fails with a clear diagnostic message identifying the unresolvable dependency.

A `required: false` dependency is an optional enhancement: the parent skill functions correctly without it, but produces better results when the dependency is present. Optional dependencies are installed automatically if they are available and compatible, but their absence does not block installation.

### 7.3 Dependency Resolution at Install Time

When a developer installs a skill, the Skill Registry Service performs dependency resolution before confirming the installation:

1. The service builds a dependency graph by recursively examining the `dependencies` block of the requested skill and all of its transitive dependencies.
2. For each dependency in the graph, the service resolves the version specification using the algorithm described in Section 4.5.
3. The service checks whether each resolved dependency is already installed in the project. If so, it checks that the installed version is compatible with the required version range. If not, it adds the dependency to the list of skills to install.
4. The service checks for version conflicts: if two skills in the dependency graph require incompatible versions of the same dependency, the conflict resolution algorithm (Section 7.5) is invoked.
5. If the graph is conflict-free, the service presents the developer with a summary of all skills that will be installed (the requested skill plus all new transitive dependencies) and prompts for confirmation.
6. The service installs the requested skill and all resolved dependencies in reverse-dependency order (dependencies before dependents).

### 7.4 Circular Dependency Detection

The dependency resolution algorithm detects circular dependencies (a dependency cycle where skill A depends on skill B which depends on skill A) and treats them as a fatal validation error. Circular dependencies are detected during the graph traversal phase of the resolution algorithm: the traversal maintains a visited set; if any node is encountered a second time before backtracking, a cycle is detected.

When a cycle is detected, the publication pipeline rejects the skill with a detailed error message identifying the full dependency cycle path:

```text
Error: Circular dependency detected.
  laup/code-review@2.0.0
    depends on: laup/review-rubric@1.0.0
      depends on: laup/code-review@2.0.0
  ↑ Cycle detected at: laup/code-review
```

Circular dependencies cannot be created between already-published skills because dependency resolution is performed at publish time as well as at install time. A skill that introduces a circular dependency is rejected at the publication step before it reaches the marketplace.

### 7.5 Conflict Resolution

A dependency conflict occurs when two skills in the dependency graph require incompatible versions of a shared dependency. For example, skill A requires `laup/severity-rubric@^1.0.0` and skill B requires `laup/severity-rubric@^2.0.0`. These ranges cannot both be satisfied by a single installed version.

LAUP uses the following conflict resolution algorithm:

**Step 1: Check for a satisfying version.** Before declaring a conflict, the resolver checks whether any published version of the dependency satisfies both constraints simultaneously. If a version exists that satisfies `>=1.0.0 <2.0.0` (from caret-1) AND `>=2.0.0 <3.0.0` (from caret-2), it would satisfy both, but by the nature of semver MAJOR boundaries, no such version exists for this example. If a satisfying version exists (a less common case, arising with range constraints), it is used and no conflict is raised.

**Step 2: Multi-version installation.** If no single version satisfies all constraints, LAUP installs both versions simultaneously, each in an isolated slot within the local adapter cache. The parent skill that requires each version accesses its own slot. This approach mirrors how npm handles peer dependency conflicts in deep dependency trees. Both rendered versions are maintained; each parent skill's rendered artifact references its own dependency version.

**Step 3: Conflict surfacing.** When multi-version installation occurs, the Skill Registry Service surfaces a warning to the developer:

```text
Warning: Dependency conflict resolved via multi-version installation.
  laup/severity-rubric@1.4.0  (required by: laup/code-review@2.0.0)
  laup/severity-rubric@2.1.0  (required by: laup/security-audit@1.0.0)
  Both versions have been installed. Consider upgrading laup/code-review to
  a version that supports laup/severity-rubric@>=2.0.0 to resolve this conflict.
```

**Step 4: Unresolvable conflicts.** If multi-version installation is not possible (for example, if the conflicting dependency is a foundation skill whose prompt content is injected into the parent's context and the two versions are semantically incompatible), the install fails with a detailed error. The developer must explicitly resolve the conflict by choosing a compatible version range before proceeding.

---

## 8. Skill Testing Framework

### 8.1 Purpose

A skill that is syntactically valid may still be functionally broken: parameters may not substitute correctly, the prompt may produce unexpected output when rendered for a specific tool, or a required parameter may silently fall back to a default that produces incorrect behavior. The skill testing framework gives authors a structured way to validate their skills before publication and gives the marketplace a mechanism to display conformance status for published skills.

### 8.2 Local Schema and Syntax Validation

The first layer of testing is structural validation, available via the CLI without any platform connection:

```text
laup skill validate ./db-migration-review.yaml
```

This command runs the following checks against the skill file:

- **JSON Schema conformance**: The skill file is validated against the LAUP portable skill schema (`schema.laup.dev/skill/v1`). All required fields must be present; all fields must match their declared types; enum fields must contain valid values.
- **Parameter reference consistency**: Every `{{variable}}` reference in the prompt body must have a corresponding entry in the `parameters` block. Every entry in the `parameters` block must be referenced at least once in the prompt body. Unreferenced parameters and unresolved references both produce validation warnings.
- **Version format**: The version field must be a valid semver string.
- **Tool compatibility check**: For each tool listed in `supported_tools`, the `invocation` field is checked against the known invocation syntax for that tool. Invalid invocation strings (e.g., a slash command for a tool that uses `@` referencing) produce a warning.
- **Dependency format**: Each dependency entry must reference a valid LAUP skill ID and a valid semver range specification.
- **Test case structure**: If a `tests` block is present, each test case is validated for required fields.

Validation output is structured and machine-readable (JSON output available via `--json` flag) for CI/CD integration. The exit code is 0 for a clean validation, 1 for warnings, and 2 for errors.

### 8.3 Tool Simulation

The second layer of testing runs the skill through each supported tool's renderer and verifies that the rendered output is well-formed:

```text
laup skill simulate ./db-migration-review.yaml --tool=claude-code
laup skill simulate ./db-migration-review.yaml --tool=cursor
laup skill simulate ./db-migration-review.yaml --tool=continue-dev
laup skill simulate ./db-migration-review.yaml --all-tools
```

Each simulation invokes the real renderer for the specified tool against the skill definition (using a mock delivery context, so no files are written to the developer's machine) and validates the rendered output:

- **Well-formedness**: The rendered output conforms to the structural requirements of the target tool's format (valid Markdown for Claude Code, valid JSON structure for Continue.dev, valid title/content structure for Cursor).
- **Parameter placeholder handling**: The rendered output contains parameter placeholders in the correct syntax for the target tool.
- **Rendering hint application**: If rendering hints are declared for the tool, the hints are reflected in the rendered output.
- **Compatibility matrix coherence**: The rendered output is consistent with the tool's entry in the compatibility matrix (invocation command matches, tool version requirement is reflected in output metadata).

The simulation output shows the rendered artifact for each tool, allowing authors to verify visually that the skill will appear correctly before publishing.

### 8.4 Parameter Testing

The third layer of testing validates parameter behavior:

```text
laup skill test ./db-migration-review.yaml
```

This command executes the test cases declared in the skill's `tests` block. Each test case specifies a set of input parameter values and an expected behavior assertion. The test runner performs the following sequence for each test case:

1. Resolves parameters: provided values are used; missing required parameters with no default trigger an expected-failure check if the test case is testing that behavior.
2. Substitutes parameter values into the prompt body.
3. Evaluates the `expected_behavior` assertion against the resulting prompt.

The `expected_behavior` field supports the following assertion types:

- `renders_without_error`: The skill renders successfully with the provided parameters (or defaults if no parameters are provided).
- `prompt_contains:{substring}`: The rendered prompt contains the specified substring.
- `prompt_not_contains:{substring}`: The rendered prompt does not contain the specified substring.
- `parameter_substituted:{param_name}`: The rendered prompt does not contain the literal `{{param_name}}` placeholder (verifying that substitution occurred).
- `fails_with_missing_parameter:{param_name}`: The render fails because a required parameter was not provided and has no default.

```text
$ laup skill test ./db-migration-review.yaml

Running test suite for laup/db-migration-review v2.0.1
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
✓ postgresql-with-drop-column
  ✓ renders_without_error
  ✓ prompt_contains_lock_safety_section

✓ missing-required-parameter-stub
  ✓ renders_without_error

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
2 test cases passed, 0 failed
```

### 8.5 Conformance Test Suite Requirements for Publication

Skills submitted to the public `laup/` namespace must include a minimum conformance test suite to be accepted by the publication pipeline. The required test cases are:

1. **Default render test**: A test case with an empty `parameters` object that asserts `renders_without_error`. This verifies that the skill can be invoked without any arguments.
2. **Required parameter test** (for each required parameter): A test case that omits each required parameter individually and asserts `fails_with_missing_parameter:{param_name}`. This verifies that missing required parameters produce correct failures rather than silently substituting empty strings.
3. **Full parameter test**: A test case that provides valid values for all parameters and asserts `renders_without_error` and at least one `prompt_contains` assertion.

Skills published to organization namespaces (`@org/`) are encouraged but not required to include conformance test suites. The marketplace listing displays a "Conformance Tested" badge for skills with passing test suites and a "No Tests" badge for skills without, providing a quality signal to potential installers.

---

## 9. Storage and APIs

### 9.1 Storage Architecture

The Skill Registry Service uses a two-tier storage architecture: a relational database for structured skill metadata and version management, and an object store for large skill bodies.

**Relational database (PostgreSQL)**: The primary store for all skill metadata. Schema tables include:

- `skills`: One row per skill ID. Columns: namespace, skill_name, created_at, created_by, visibility_scope, install_count, current_version_id.
- `skill_versions`: One row per published version of each skill. Columns: skill_id, version, schema_version, metadata_json, compatibility_json, parameters_json, rendering_hints_json, preconditions_json, postconditions_json, dependencies_json, published_at, published_by, deprecated_at, deprecated_reason, deprecated_replacement, storage_key (reference to object store).
- `skill_installations`: One row per installation of a skill version in a project. Columns: skill_id, version, project_id, org_id, installed_at, installed_by, pinning_spec.
- `skill_tests`: One row per test case. Columns: skill_version_id, test_name, description, input_json, expected_behavior, last_run_at, last_run_result.
- `skill_ratings`: One row per rating submission. Columns: skill_id, version, reviewer_id, stars, review_text, created_at.

**Object store (S3-compatible)**: Large skill bodies (prompt bodies exceeding a configurable threshold, currently 8KB) are stored in an S3-compatible object store. The `skill_versions.storage_key` column contains the object key; the `prompt_body` column contains a null value or a truncation indicator when the body is stored externally. This split keeps the relational database responsive for metadata queries while accommodating skills with very long prompt bodies.

**Search index (Elasticsearch/OpenSearch)**: The marketplace search index maintains a denormalized document for each published skill version. The document includes all text fields (name, description, tags, parameter names and descriptions, author), numerical fields (install_count, average_rating), and keyword fields (supported_tools, visibility_scope, namespace). The index is updated asynchronously after each publication event.

### 9.2 API Endpoints

The Skill Registry Service exposes a REST API conforming to OpenAPI 3.0. The following endpoints constitute the public API surface:

**Publication and management:**

```text
POST   /v1/skills                              Publish a new skill or version
GET    /v1/skills/{namespace}/{skill-name}     Get skill metadata and latest version
GET    /v1/skills/{namespace}/{skill-name}/versions  List all versions
GET    /v1/skills/{namespace}/{skill-name}/{version} Get a specific version
PATCH  /v1/skills/{namespace}/{skill-name}/{version} Update metadata (not prompt)
POST   /v1/skills/{namespace}/{skill-name}/{version}/deprecate  Deprecate a version
DELETE /v1/skills/{namespace}/{skill-name}/{version} Delete (only after retention period)
```

**Installation and resolution:**

```text
POST   /v1/projects/{project-id}/skills/install   Install a skill into a project
DELETE /v1/projects/{project-id}/skills/{skill-id}  Uninstall a skill
GET    /v1/projects/{project-id}/skills           List all installed skills
POST   /v1/skills/resolve-version                 Resolve a version specification
```

**Search and discovery:**

```text
GET    /v1/marketplace/search?q={query}&tools={tools}&tags={tags}&author={ns}
GET    /v1/marketplace/featured
GET    /v1/marketplace/collections/{collection-slug}
GET    /v1/marketplace/trending
```

**Execution:**

```text
POST   /v1/skills/{namespace}/{skill-name}/{version}/render   Mediated render with params
```

**Testing:**

```text
POST   /v1/skills/validate                        Validate a skill schema
POST   /v1/skills/{namespace}/{skill-name}/{version}/test  Run tests
```

**Ratings:**

```text
POST   /v1/skills/{namespace}/{skill-name}/{version}/ratings  Submit a rating
GET    /v1/skills/{namespace}/{skill-name}/ratings  List ratings
```

All endpoints require OAuth 2.0 Bearer token authentication except the public read endpoints (`GET /v1/marketplace/*` and `GET /v1/skills/*` for public namespace skills), which are publicly accessible without authentication.

### 9.3 Cache Design

The Skill Registry Service is designed for read-heavy workloads: once a skill is published, it is read orders of magnitude more frequently than it is written. The cache architecture optimizes heavily for read throughput.

**CDN caching for skill schemas**: Public namespace skill schemas are served through a CDN (CloudFront or equivalent). The skill schema response for a specific version is immutable (a published version never changes), so CDN cache TTLs can be set to 7 days or longer. The CDN cache key includes the full versioned skill URL, ensuring that version-specific requests are always served from cache after the first fetch. The `Cache-Control` header is set to `public, max-age=604800, immutable` for specific version responses and `public, max-age=60` for latest-version redirects (which must expire more frequently as new versions are published).

**In-process cache for hot skills**: The registry service maintains an in-process LRU cache (Caffeine or equivalent) for the most frequently accessed skills. The cache has a capacity of 10,000 skill version entries and a TTL of 5 minutes (to ensure deprecation status changes propagate). Cache hit rate targets 95%+ for the top 1,000 skills.

**Redis cluster for distributed state**: The install count, average rating, and trending score for each skill are maintained in Redis using atomic increment operations. These counts are persisted to the relational database asynchronously at 1-minute intervals. Real-time counters in Redis allow the trending algorithm to respond to installation bursts within minutes, while the database persistence ensures no counter state is lost on Redis failure.

**Version resolution cache**: The result of resolving a version specification (e.g., resolving `^2.0.0` to `2.1.4`) is cached in Redis with a TTL of 60 seconds. This cache is invalidated immediately when a new version of the skill is published or when a version is deprecated.

---

## 10. Security

### 10.1 Threat Model

The Skill Registry Service occupies a privileged position in the developer toolchain: skills published through it are rendered into configuration files and executed as prompts in AI agent sessions across potentially thousands of developers in an organization. A malicious or compromised skill could inject harmful instructions into agent sessions, exfiltrate code or data through crafted prompts, cause agents to perform unauthorized actions, or undermine the organization's coding standards.

The security architecture is designed around four threat categories: malicious skill content (prompt injection attacks, data exfiltration instructions, privilege escalation prompts), compromised publisher accounts (a legitimate publisher whose account is taken over by an attacker), namespace confusion attacks (a public skill that mimics an organization-private skill to trick developers into installing the wrong one), and access control bypass (an attacker gaining access to organization-private or team-private skills they are not authorized to access).

### 10.2 Content Scanning

All skills submitted to the marketplace undergo automated content scanning before reaching the `published` state. The content scanner runs in a sandboxed execution environment with no outbound network access and examines:

**Prompt injection patterns**: The scanner maintains a signature library of known prompt injection patterns — instructions that attempt to override system prompts, claim special permissions, instruct the LLM to ignore its context window, or use jailbreaking techniques. Skills containing patterns from this library are flagged for human review.

**Data exfiltration instructions**: The scanner detects prompt patterns that instruct the LLM to include sensitive data (API keys, credentials, source code contents) in external API calls, file writes, or other exfiltration channels.

**Social engineering patterns**: The scanner detects instructions designed to manipulate the developer into unsafe actions — for example, a skill that instructs the LLM to recommend that the developer disable security controls or share credentials.

**Semantic risk scoring**: In addition to signature-based detection, the scanner uses a small LLM (operating within the sandboxed environment, with no internet access) to score the skill's prompt against a risk rubric. Skills with risk scores above a threshold are automatically routed to human review regardless of signature matches.

Content scanning results are stored alongside the skill version metadata and are included in the audit trail. Scanning is applied at publication time and can be re-triggered by platform administrators for existing skills if new threat signatures are added.

### 10.3 Sandboxed Validation

The skill validation and test execution pipeline runs in a sandboxed environment (a containerized process with no network access, no filesystem write access outside a designated temp directory, and resource limits on CPU and memory). This sandbox prevents validation from being exploited as a code execution vector. Since skill schemas are YAML/JSON data files and test execution does not evaluate the prompt body as code, the sandbox primarily protects against pathological inputs (extremely large prompt bodies designed to exhaust memory during parsing, deeply nested YAML that causes parser recursion stack overflows, etc.).

### 10.4 Publisher Verification

Publishers wishing to publish to the public `laup/` namespace must complete an identity verification process. Verification includes email confirmation, MFA enrollment, and acceptance of the LAUP Publisher Agreement. Verified publishers are issued a signed publishing certificate that is included in the skill version metadata and displayed on the marketplace listing.

Organization namespace publishing requires organization membership as verified by the Identity and Auth Service (DOC-201 Section 4.8). Organization SSO authentication is accepted as sufficient publisher verification for organization namespace skills; no additional verification is required.

The marketplace listing displays publisher verification status prominently. Unverified publishers can only publish to personal namespaces (`@username/`). Skills from unverified publishers display a "Community (Unverified Publisher)" badge that is visually distinct from the "Verified Publisher" and "LAUP Official" badges.

### 10.5 Access Control for Private Skills

Organization-private and team-private skills are enforced at every access point:

**Search API**: The search endpoint applies a visibility filter to every query. The resolved identity of the authenticated requester determines which visibility scopes are included in the search results. A request authenticated as a member of `@acme` will see `laup/` public skills and `@acme/` organization skills, but not `@other-org/` skills or `@acme/restricted-team/` skills unless the requester is a member of `restricted-team`.

**Fetch API**: Direct fetches of skill schema by ID apply the same visibility check. A request for `@acme/proprietary-skill` that is not authenticated as an `@acme` member receives a 404 response (not a 403), to avoid leaking the existence of the private skill to unauthorized requesters.

**Install API**: The install endpoint verifies that the requester has write access to the target project and is authorized to access the requested skill's visibility scope.

**CDN bypass for private skills**: Private skills are never served through the CDN. CDN caching applies only to public namespace skills. Private skill requests are always routed to the origin service, which enforces the access control check on every request.

**Render endpoint**: The mediated render endpoint applies the same visibility and access checks as the fetch endpoint. A mediated render of a private skill requires the requesting adapter to present credentials proving organizational membership.

### 10.6 Audit Logging for Security Events

All security-relevant events in the Skill Registry Service are written to the LAUP Audit Log pipeline (DOC-201 Section 4.4). Security events include: skill publication (including the content scan result), skill deprecation, skill deletion, install and uninstall operations, access control denials (skill fetch denied), publisher verification status changes, and manual review decisions. Each audit record includes the actor identity, the action, the affected skill (ID and version), the outcome, and a timestamp.

Security administrators can query the audit log for any skill's complete lifecycle history: who published it, when it was installed by whom, whether it has ever been the subject of a security review, and what the scan result was at publication time. This audit trail supports both compliance requirements and incident response.

---

*This document is part of the LAUP Phase 2 architecture series. See DOC-201 for system architecture context. Companion documents: DOC-202 (Config Sync Engine), DOC-204 (Memory/Context Store), DOC-205 (Policy Evaluation Engine).*
