# DOC-209: Architectural Decision Record

# LAUP — Canonical Instruction Schema Format

| Field          | Value                                          |
|----------------|------------------------------------------------|
| Document ID    | DOC-209                                        |
| ADR Number     | ADR-001                                        |
| Version        | 1.0.0                                          |
| Status         | Proposed                                       |
| Date           | 2026-02-25                                     |
| Authors        | Platform Architecture Team                     |
| Audience       | Engineering, Developer Experience, Tooling     |
| Classification | Internal — Phase 2 Architecture                |

---

## Table of Contents

1. [Status](#1-status)
2. [Context](#2-context)
3. [Decision Drivers](#3-decision-drivers)
4. [Options Considered](#4-options-considered)
5. [Decision](#5-decision)
6. [Consequences](#6-consequences)
7. [Implementation Notes](#7-implementation-notes)
8. [References](#8-references)

---

## 1. Status

**Proposed**

This ADR is open for review and has not been ratified by the Platform Architecture Team. Implementers must not act on the decision described herein until this status is updated to `Accepted`.

---

## 2. Context

### 2.1 The Fragmentation Problem

LAUP's core mission is to unify the fragmented landscape of LLM coding agent configuration. Central to that mission is the Config Sync Engine (DOC-202), which must read a single canonical instruction source and transform it into the native format required by each registered tool. That transformation pipeline is only tractable if the canonical source is formally specified — a well-defined schema that every LAUP adapter can depend on.

As of February 2026, nine major AI coding tools are in scope for LAUP support. Each uses an incompatible instruction format with no shared schema, no import mechanism, and no inheritance model:

| Tool           | Native Instruction Format                          | Format Family         |
|----------------|----------------------------------------------------|-----------------------|
| Claude Code    | `CLAUDE.md`                                        | Markdown              |
| GitHub Copilot | `.github/copilot-instructions.md`                  | Markdown              |
| Gemini CLI     | `GEMINI.md`                                        | Markdown              |
| Windsurf       | `.windsurfrules`                                   | Markdown              |
| OpenCode       | `opencode.md`                                      | Markdown              |
| Cursor         | `.cursorrules` / `.cursor/rules/*.mdc`             | Markdown + YAML frontmatter (MDC) |
| Aider          | `.aider.conf.yml`                                  | YAML (+ Markdown via `--read`) |
| Continue.dev   | `.continue/config.json`                            | JSON                  |
| Devin          | UI / Knowledge Base                                | UI-driven (Markdown entries) |

A developer maintaining project instructions across even three of these tools must maintain three separate files with manually synchronized content. There is no mechanism to propagate a change in one file to the others.

LAUP resolves this by introducing a single canonical instruction file — the **LAUP canonical file** — from which all tool-specific formats are derived by the Config Sync Engine's adapter layer. This ADR decides what format that canonical file uses.

### 2.2 Scope of the Decision

This ADR governs the format of the **canonical instruction file** only. It does not govern:

- The internal data model used by the Config Sync Engine (that is covered in DOC-202)
- The format of tool-specific output files produced by adapters (those must match each tool's native schema)
- The format of LAUP's own service configuration (settled separately as JSON with JSON Schema validation)
- The memory or skill sub-schemas (addressed in DOC-203 and DOC-204)

### 2.3 Why This Decision Is Foundational

The canonical schema format determines, directly or transitively:

- **Developer ergonomics** — developers write and read canonical files directly; a hostile format reduces adoption
- **Adapter complexity** — every LAUP adapter parses the canonical format; a format requiring complex parsing multiplies maintenance burden across N adapters
- **Schema evolution difficulty** — adding new fields, deprecating old ones, and versioning the schema is substantially easier in some formats than others
- **Migration ease** — teams importing existing tool configs into LAUP experience more or less friction depending on how close the canonical format is to the formats they already use
- **Industry adoption potential** — if LAUP's canonical format is to become an industry standard (a long-term platform goal), it must be widely legible and minimally proprietary

Getting this decision wrong has compounding costs: it cannot be easily reversed once adapters, documentation, and tooling have been built around it.

### 2.4 Constraints

The canonical schema must satisfy the following hard constraints, derived from the non-functional requirements in DOC-104:

1. **Human-readable** — developers must be able to read and write canonical files without a GUI or specialized toolchain
2. **Machine-parseable** — the LAUP Config Sync Engine must be able to parse canonical files deterministically with widely available libraries
3. **Git-diffable** — changes to a canonical file must produce meaningful diffs that are readable in pull request reviews
4. **Expressive** — the format must be capable of representing all features required by all nine target tool adapters, including structured metadata, prose instructions, per-tool overrides, scoping rules, and file glob patterns
5. **Not a novel format** — developers must not be required to learn a format invented by LAUP; the canonical format must be grounded in an existing, recognized convention

---

## 3. Decision Drivers

The following criteria are used to evaluate the options in Section 4. Each driver is weighted qualitatively; weightings are justified below.

| Driver | Weight | Rationale |
|--------|--------|-----------|
| **Human readability** | Critical | Canonical files are the primary developer-facing artifact of LAUP. Poor readability directly reduces adoption. |
| **Expressiveness** | Critical | The format must cover all nine tool adapter requirements without workarounds or lossy encoding. |
| **Parsability** | High | Every adapter parses the canonical format. Parsing fragility multiplies across the adapter fleet. |
| **Git-friendliness** | High | Canonical files live in version control. Opaque diffs break the code review workflow. |
| **Adoption potential** | High | A format nobody outside LAUP recognizes imposes a learning cost on every new user and reduces the probability of industry standardization. |
| **Migration ease** | Medium | Existing tool configs must be importable. Near-zero friction import accelerates initial adoption. |
| **Tool adapter complexity** | Medium | Simpler canonical parsing reduces implementation time and defect surface per adapter. |

---

## 4. Options Considered

Four candidate formats were evaluated. For each option, the analysis covers: format description, representative precedent, strengths, weaknesses, and a worked canonical file example.

---

### Option A: Extended Markdown with YAML Frontmatter (MDC Superset)

#### Description

The canonical file is a Markdown document. Structured metadata — version, scope, tool-specific overrides, file-glob rules — is encoded in a YAML frontmatter block delimited by `---` lines at the beginning of the file. The remainder of the file is a freeform Markdown body containing prose instructions, organized by conventional headings. This format is a superset of Cursor's `.mdc` format and a near-superset of `CLAUDE.md`, `GEMINI.md`, and `.windsurfrules`.

#### Precedent

Cursor's `.cursor/rules/*.mdc` format is the most direct precedent: it uses YAML frontmatter for `description`, `globs`, and `alwaysApply` fields, followed by a Markdown body for rule prose. Jekyll, Hugo, and VitePress all use the same frontmatter-plus-Markdown pattern. The format is therefore familiar to any developer who has worked with a static site generator, documentation tool, or modern JavaScript framework documentation system.

#### Strengths

- Eight of nine tools in scope already use Markdown as their native instruction format. Canonical files in this format are immediately legible to developers migrating from any of those tools.
- Existing `CLAUDE.md`, `GEMINI.md`, and `.windsurfrules` files are valid canonical files with no modification (frontmatter is optional). Migration from these tools is zero-friction.
- Markdown provides full prose expressiveness for the instruction body. Tool instructions are inherently documentation-like: lists, code blocks, headings, and emphasis are natural affordances.
- Git diffs on Markdown are highly readable. A change to a single instruction sentence produces a single-line diff that reviewers can evaluate at a glance.
- YAML frontmatter is a well-established convention with mature parsing libraries available in every major language.
- The format has the strongest industry standardization trajectory of the four options: it builds on an existing behavioral norm (Markdown-at-root) with a minimal structured extension (frontmatter).
- Formal JSON Schema validation can be applied to the YAML frontmatter block independently of the Markdown body, providing machine-enforceable schema integrity for all structured fields.

#### Weaknesses

- YAML is indentation-sensitive. Malformed frontmatter (a misindented list item, a stray tab character) silently produces an incorrect parse tree. This requires defensive parser configuration and comprehensive validation error messages.
- Markdown has no formal grammar; parsers disagree on edge cases. The LAUP specification must designate a canonical Markdown dialect (CommonMark) and document all deviations.
- Schema enforcement over the Markdown body (beyond the frontmatter) is not achievable with standard tooling. Body structure must be enforced by convention and linting rules rather than a type system.
- The split between structured frontmatter and freeform body creates a parsing seam. Extracting a structured in-memory representation requires two distinct parsing passes.

#### Canonical File Example

```markdown
---
version: "1.0"
scope: project
metadata:
  name: acme-platform
  team: backend-platform
  updated: 2026-02-25
tools:
  cursor:
    globs:
      - "src/**/*.ts"
      - "src/**/*.tsx"
    alwaysApply: false
  aider:
    model: claude-sonnet-4-6
    autoCommits: false
  continue:
    defaultModel: claude-sonnet-4-6
permissions:
  deniedTools:
    - Bash(git push*)
    - Bash(rm -rf*)
  approvalRequired:
    - deployments
    - external-api-calls
---

# Project Instructions

You are working on the Acme Platform, a distributed microservices system.
Follow the conventions in this file precisely. When in doubt, ask before
acting on an irreversible operation.

## Code Style

- Use TypeScript strict mode for all new files
- Prefer `const` over `let`; never use `var`
- All public functions must have JSDoc comments
- Imports must be organized: stdlib, third-party, internal (blank line between groups)

## Architecture

This codebase uses a hexagonal architecture pattern. Business logic lives in
`src/domain/`; adapters (HTTP handlers, database repositories) live in
`src/adapters/`. Do not import from `src/adapters/` inside `src/domain/`.

## Testing

- Unit tests live alongside the source file: `foo.ts` → `foo.test.ts`
- Integration tests live in `tests/integration/`
- Minimum 80% branch coverage is enforced in CI

## Git Workflow

- Do not push directly to `main` or `release/*` branches
- Commit messages must follow Conventional Commits: `feat:`, `fix:`, `chore:`, etc.
- Each commit should represent a single logical change
```

---

### Option B: YAML with Markdown-Embedded Sections

#### Description

The canonical file is a YAML document. All structured fields (version, scope, tool overrides, permissions) are native YAML. The prose instruction content is encoded as a multi-line YAML string value under an `instructions` key. Extended instruction blocks for specific tools are encoded as keyed subsections under a `toolInstructions` map.

#### Precedent

Aider's `.aider.conf.yml` is the direct precedent within the target tool set. YAML configuration files are universal in the cloud-native ecosystem: Kubernetes manifests, GitHub Actions workflows, Docker Compose files. The format is familiar to backend and DevOps engineers.

#### Strengths

- Strongly typed schema. YAML's type system (strings, integers, booleans, lists, maps) maps cleanly to JSON Schema, enabling rigorous validation.
- Machine parsing is unambiguous for all structured fields. YAML's block and flow scalars handle multiline strings reliably when used consistently.
- Well-understood by engineers working in cloud-native contexts, where YAML configuration files are the dominant convention.
- A single parsing pass produces a fully structured in-memory representation with no seam between structured and prose content.

#### Weaknesses

- YAML is a poor medium for prose-heavy content. Long instruction paragraphs encoded as multi-line YAML scalars (using `|` block literals) are visually noisy and lose the readability benefits of Markdown formatting. Code blocks, emphasis, and lists are unrendered strings inside a YAML value.
- YAML indentation sensitivity is a persistent source of errors, particularly for developers who are not accustomed to writing YAML manually. The indentation of the `instructions` block literal must be maintained precisely.
- Only one tool (Aider) uses YAML natively. Eight of nine tools use Markdown, meaning this format imposes a paradigm shift on the majority of the user base.
- Canonical files written in YAML would not be renderable in GitHub's Markdown preview, reducing the casual readability of the file when browsing the repository.
- Syntax highlighting and editor support for Markdown embedded inside a YAML string is absent in most editors.

#### Canonical File Example

```yaml
version: "1.0"
scope: project
metadata:
  name: acme-platform
  team: backend-platform
  updated: 2026-02-25
tools:
  cursor:
    globs:
      - "src/**/*.ts"
      - "src/**/*.tsx"
    alwaysApply: false
  aider:
    model: claude-sonnet-4-6
    autoCommits: false
  continue:
    defaultModel: claude-sonnet-4-6
permissions:
  deniedTools:
    - "Bash(git push*)"
    - "Bash(rm -rf*)"
  approvalRequired:
    - deployments
    - external-api-calls
instructions: |
  You are working on the Acme Platform, a distributed microservices system.
  Follow the conventions in this file precisely. When in doubt, ask before
  acting on an irreversible operation.

  ## Code Style

  - Use TypeScript strict mode for all new files
  - Prefer const over let; never use var
  - All public functions must have JSDoc comments

  ## Architecture

  This codebase uses a hexagonal architecture pattern. Business logic lives in
  src/domain/; adapters live in src/adapters/. Do not import from src/adapters/
  inside src/domain/.

  ## Git Workflow

  - Do not push directly to main or release/* branches
  - Commit messages must follow Conventional Commits
toolInstructions:
  aider: |
    When using aider, prefer the architect + editor two-model split.
    Always use --no-auto-commit when touching migration files.
  continue: |
    Use the @database context provider to load schema context before
    writing any query-related code.
```

---

### Option C: JSON Schema with Markdown Fields

#### Description

The canonical file is a JSON document. All fields are first-class JSON properties. Prose instruction content is encoded as a JSON string value, with Markdown formatting embedded inside the string. A published JSON Schema document provides formal type validation for all fields.

#### Precedent

Continue.dev's `.continue/config.json` is the direct precedent. JSON is the dominant format for API contracts, configuration in the JavaScript ecosystem, and schema-validated configuration generally. JSON Schema is a mature, tooling-rich specification for validating JSON documents.

#### Strengths

- The strongest schema validation story of the four options. JSON Schema tooling is extensive: validators exist for every major language, IDEs provide hover documentation and inline validation, and the LAUP JSON Schema document can be published to SchemaStore for automatic editor integration.
- Parsing is completely unambiguous. JSON has a single, formally specified grammar. There are no dialect concerns, no indentation sensitivity, and no optional features that parsers may or may not support.
- Continue.dev's `.continue/config.json` precedent means one tool's native format is already valid canonical JSON (with schema mapping).

#### Weaknesses

- JSON is a poor human-authoring format for any file that contains significant prose content. Multiline strings require explicit `\n` escaping or are represented as single unwrapped lines that produce unreadable diffs. The verbosity of JSON syntax (double-quoted keys, trailing comma rules, no comments) adds friction for daily editing.
- Git diffs on JSON are structurally noisy. A change to a single instruction sentence embedded in a JSON string value produces a diff that shows the entire string value, not just the changed sentence.
- No tool in the target set except Continue.dev uses JSON as its primary instruction format. Eight of nine tools use Markdown. This format imposes the largest paradigm shift on the user base.
- JSON does not support comments, preventing developers from annotating sections of the canonical file inline. The absence of comments is a significant ergonomic limitation for configuration files that are intended to be read and maintained by humans.
- Markdown embedded in a JSON string is not rendered by any standard viewer. The file appears as raw JSON in GitHub's file browser, repository README previews, and pull request diffs.

#### Canonical File Example

```json
{
  "version": "1.0",
  "scope": "project",
  "metadata": {
    "name": "acme-platform",
    "team": "backend-platform",
    "updated": "2026-02-25"
  },
  "tools": {
    "cursor": {
      "globs": ["src/**/*.ts", "src/**/*.tsx"],
      "alwaysApply": false
    },
    "aider": {
      "model": "claude-sonnet-4-6",
      "autoCommits": false
    },
    "continue": {
      "defaultModel": "claude-sonnet-4-6"
    }
  },
  "permissions": {
    "deniedTools": ["Bash(git push*)", "Bash(rm -rf*)"],
    "approvalRequired": ["deployments", "external-api-calls"]
  },
  "instructions": "You are working on the Acme Platform, a distributed microservices system.\nFollow the conventions in this file precisely.\n\n## Code Style\n\n- Use TypeScript strict mode for all new files\n- Prefer `const` over `let`; never use `var`\n- All public functions must have JSDoc comments\n\n## Architecture\n\nThis codebase uses a hexagonal architecture pattern. Business logic lives in\n`src/domain/`; adapters live in `src/adapters/`.",
  "toolInstructions": {
    "aider": "When using aider, prefer the architect + editor two-model split.\nAlways use --no-auto-commit when touching migration files.",
    "continue": "Use the @database context provider to load schema context before\nwriting any query-related code."
  }
}
```

---

### Option D: TOML with Markdown Sections

#### Description

The canonical file is a TOML document. Structured fields are expressed using TOML's type-safe syntax (tables, arrays, inline tables, booleans, date-time values). Prose instruction content is encoded in TOML multi-line literal strings (`'''...'''`), which do not require escaping and preserve Markdown syntax intact.

#### Precedent

OpenCode's `~/.config/opencode/config.toml` is the only tool in the target set that uses TOML. In the broader ecosystem, TOML is primarily associated with Rust tooling (`Cargo.toml`), Python packaging (`pyproject.toml`), and Hugo configuration. It is significantly less common than YAML or JSON in the cloud-native and frontend ecosystems where most LAUP users operate.

#### Strengths

- TOML has a formally specified, unambiguous grammar with no indentation sensitivity. Parsing is significantly more robust than YAML.
- TOML's type system is richer than YAML's in practice: date-time values are a first-class type, integer and float types are distinct, and the syntax is far less surprising than YAML's implicit typing.
- TOML multi-line literal strings (`'''...'''`) can contain Markdown without escaping, providing a cleaner embedding story than JSON.
- The format is human-friendly for structured configuration: key-value pairs with explicit types read naturally for settings and metadata blocks.

#### Weaknesses

- Only one tool in the target set (OpenCode) uses TOML. It is unfamiliar to the majority of the target user base. Introducing TOML as the canonical format means every developer must learn a format they have likely not encountered in a project configuration context.
- TOML is designed for structured configuration, not prose-heavy documents. The multi-line literal string embedding story, while functional, does not provide Markdown rendering, syntax highlighting, or the conventional reading experience that pure Markdown files provide.
- TOML tooling (editors, validators, linters) is considerably less mature than YAML or JSON tooling. IDE support for TOML schema validation is limited compared to JSON Schema with SchemaStore.
- Git diffs of prose content embedded in TOML multi-line strings are less clean than diffs of the same content in a pure Markdown file, because the TOML string delimiters appear in the diff context.
- TOML's limited ecosystem presence would impede adoption and industry standardization.

#### Canonical File Example

```toml
version = "1.0"
scope = "project"

[metadata]
name = "acme-platform"
team = "backend-platform"
updated = 2026-02-25

[tools.cursor]
globs = ["src/**/*.ts", "src/**/*.tsx"]
alwaysApply = false

[tools.aider]
model = "claude-sonnet-4-6"
autoCommits = false

[tools.continue]
defaultModel = "claude-sonnet-4-6"

[permissions]
deniedTools = ["Bash(git push*)", "Bash(rm -rf*)"]
approvalRequired = ["deployments", "external-api-calls"]

[instructions]
body = '''
You are working on the Acme Platform, a distributed microservices system.
Follow the conventions in this file precisely. When in doubt, ask before
acting on an irreversible operation.

## Code Style

- Use TypeScript strict mode for all new files
- Prefer `const` over `let`; never use `var`
- All public functions must have JSDoc comments

## Architecture

This codebase uses a hexagonal architecture pattern. Business logic lives in
`src/domain/`; adapters live in `src/adapters/`. Do not import from
`src/adapters/` inside `src/domain/`.
'''

[toolInstructions]
aider = '''
When using aider, prefer the architect + editor two-model split.
Always use --no-auto-commit when touching migration files.
'''
continue = '''
Use the @database context provider to load schema context before
writing any query-related code.
'''
```

---

### Option Comparison Matrix

| Driver                    | Weight   | Option A (MDC) | Option B (YAML) | Option C (JSON) | Option D (TOML) |
|---------------------------|----------|----------------|-----------------|-----------------|-----------------|
| Human readability         | Critical | Excellent       | Fair            | Poor            | Good            |
| Expressiveness            | Critical | Excellent       | Good            | Good            | Good            |
| Parsability               | High     | Good            | Fair            | Excellent       | Excellent       |
| Git-friendliness          | High     | Excellent       | Good            | Poor            | Good            |
| Adoption potential        | High     | Excellent       | Fair            | Fair            | Poor            |
| Migration ease            | Medium   | Excellent       | Fair            | Poor            | Poor            |
| Tool adapter complexity   | Medium   | Good            | Good            | Good            | Good            |
| **Overall**               |          | **Recommended** | Viable fallback | Not recommended | Not recommended |

---

## 5. Decision

**Adopt Option A: Extended Markdown with YAML Frontmatter (MDC Superset) as LAUP's canonical instruction schema format.**

### 5.1 Rationale

This decision is driven by the intersection of the two critical-weight drivers — human readability and expressiveness — combined with the three high-weight drivers.

**Readability.** Eight of nine tools in scope use Markdown as their native instruction format. This is not an accident: instruction files are documentation-like artifacts. They contain prose, lists, code examples, and structured sections. Markdown is the format in which developers naturally write that kind of content. A canonical format that is not Markdown imposes a translation cost on every developer who reads or edits a canonical file — and canonical files are edited frequently, as project conventions evolve.

**Lowest migration friction.** An existing `CLAUDE.md`, `GEMINI.md`, or `.windsurfrules` file is a valid canonical file with zero modification. It contains no frontmatter and a Markdown body — that is the minimal valid canonical file. Teams can import their existing instruction files into LAUP with a single command and begin syncing immediately. This dramatically lowers the barrier to initial adoption.

**Expressiveness.** The Markdown body handles all prose instruction content with full formatting fidelity. The YAML frontmatter handles all structured metadata, per-tool overrides, scoping rules, and file glob patterns. The combination covers the union of features required by all nine tool adapters without lossy encoding or workaround patterns.

**Git-friendliness.** Canonical files in this format produce the most meaningful git diffs of the four options. A change to a single instruction sentence shows exactly that sentence in the diff. A change to a frontmatter field shows exactly that field. This matters for code review, audit trails, and the collaborative maintenance of canonical files.

**Industry adoption potential.** LAUP's long-term goal is for the canonical format to become an industry convention. Building on Markdown — the format eight of nine tools already use — means the format is immediately recognizable to any developer who has used an AI coding tool. The YAML frontmatter extension is minimal, well-precedented (Cursor MDC, Jekyll, Hugo, VitePress), and does not require learning a new language.

**Schema integrity.** Choosing Markdown with frontmatter does not sacrifice machine-parseable schema integrity. The YAML frontmatter block is validated against a published JSON Schema document. All structured fields — version, scope, tools, permissions, metadata — are formally typed. The Markdown body is validated against a set of CommonMark lint rules. The canonical file is therefore simultaneously human-friendly and machine-validatable.

### 5.2 Why Not Option B (YAML)

YAML is rejected primarily on the human readability driver, which carries critical weight. Prose-heavy instruction content encoded as YAML multi-line strings loses the formatting, rendering, and editing experience that Markdown provides. The body of a canonical file contains more prose than structured data; the format should optimize for the dominant content type. YAML also carries the same indentation-sensitivity risk as the YAML frontmatter in Option A, without the compensating benefit of Markdown readability.

### 5.3 Why Not Option C (JSON)

JSON is rejected on both critical-weight drivers. For prose content, JSON string escaping and the absence of multi-line string support make manual authoring error-prone and produce unreadable diffs. The complete absence of comment support is an additional ergonomic disqualifier for a file intended for human maintenance. JSON's strengths — unambiguous parsing and strong schema tooling — are fully captured by applying JSON Schema validation to Option A's YAML frontmatter block.

### 5.4 Why Not Option D (TOML)

TOML is rejected primarily on adoption potential and migration ease. It is used by only one tool in the target set and is unfamiliar to the majority of LAUP's target user base. Its primary advantage over YAML (no indentation sensitivity) does not outweigh the learning cost and ecosystem immaturity relative to the other options. TOML's strengths (formal grammar, first-class date-time types) are valuable for structured configuration but are not differentiating for a format that is predominantly prose.

---

## 6. Consequences

### 6.1 What Becomes Easier

**Developer adoption.** Any developer who can write a `CLAUDE.md` can write a canonical file. The format is already familiar. Teams that already maintain Markdown instruction files experience zero learning curve.

**Migration from existing tools.** Importing an existing `CLAUDE.md`, `GEMINI.md`, `.windsurfrules`, or `opencode.md` into LAUP requires no format conversion. The LAUP import command reads the file as-is and registers it as a canonical file. Only Aider (`.aider.conf.yml`) and Continue.dev (`.continue/config.json`) require actual format translation on import — and even those translations are straightforward mappings of structured fields.

**Industry standardization path.** The canonical format is a named, versioned extension of an existing behavioral convention. It can be submitted to a standards body, documented as a community specification, or proposed as a shared format to tool vendors — none of which is feasible for a proprietary binary or novel format.

**GitHub and IDE rendering.** Canonical files render as formatted Markdown in GitHub's file browser, pull request file views, and IDE Markdown preview panels. The YAML frontmatter block is displayed as a code block by GitHub's renderer. This means canonical files are readable without any LAUP tooling installed.

**Adapter implementation.** Every adapter parses the same canonical format. The `gray-matter` or `python-frontmatter` library handles frontmatter extraction. A CommonMark parser handles the body. Adapters share a common parsing layer; tool-specific logic begins only after the canonical parse is complete.

### 6.2 What Becomes Harder

**Strict schema validation.** Schema validation for the canonical file requires two distinct validation passes: JSON Schema validation for the YAML frontmatter block, and Markdown lint rule validation for the body. A single-format document (Option C: pure JSON) could be validated in one pass. The LAUP validation pipeline must be designed to run and report errors from both passes cohesively, with error messages that clearly indicate whether an error originates in frontmatter or body.

**Frontmatter parsing edge cases.** YAML frontmatter has known parsing pitfalls: files that begin with `---` inside a code block (not a frontmatter delimiter), YAML values that contain `---` sequences, and tab characters inside frontmatter blocks. The LAUP parser must include a defensive frontmatter extraction layer that handles these cases gracefully and produces clear diagnostics rather than silent misparses.

**Body structure enforcement.** The structure of the Markdown body (which headings are required, which sections are conventional) cannot be enforced by a type system. Enforcement relies on lint rules (e.g., requiring an `# Overview` or `# Instructions` top-level heading) and documentation. Teams that deviate from body structure conventions will produce canonical files that parse successfully but generate lower-quality adapter outputs.

**YAML frontmatter authoring errors.** Developers who are unfamiliar with YAML indentation rules may introduce subtle errors in the frontmatter block (particularly in nested structures like `tools.cursor.globs`). The LAUP CLI must provide a `laup validate` command that surfaces these errors immediately with line-accurate diagnostics.

### 6.3 Neutral Consequences

**Adapter complexity.** Adapter implementation complexity is broadly similar across all four format options. The canonical-to-tool-native transformation logic is determined by the semantic distance between the canonical schema and the target tool's native schema, not by the canonical format's syntax. The adapter for Aider must translate a Markdown body into YAML keys regardless of whether the canonical file is Option A or Option C.

**Performance.** Parsing a frontmatter-plus-Markdown document is not meaningfully slower than parsing YAML or JSON documents of the same size. The Config Sync Engine's performance characteristics are dominated by file I/O and network latency in the distribution phase, not by canonical parsing.

---

## 7. Implementation Notes

### 7.1 File Structure Specification

A LAUP canonical instruction file is a UTF-8 encoded text file. It is valid if it satisfies one of the following two structural forms:

**Form 1: Frontmatter + Body** (full canonical file)

```text
---
<YAML frontmatter block>
---

<Markdown body>
```

The YAML frontmatter block is delimited by a line containing exactly `---` at the start of the file and a second line containing exactly `---`. No content may precede the opening delimiter. The Markdown body follows immediately after the closing delimiter, separated by a blank line.

**Form 2: Body Only** (minimal canonical file)

```text
<Markdown body>
```

A file with no frontmatter delimiter is valid as a body-only canonical file. All frontmatter fields take their default values (see Section 7.2). Existing `CLAUDE.md`, `GEMINI.md`, and `.windsurfrules` files are valid body-only canonical files.

### 7.2 Frontmatter Schema

The YAML frontmatter block must conform to the following JSON Schema (represented here in annotated YAML for readability; the authoritative schema is published as JSON at `laup://schemas/canonical-instruction/v1.json`):

```yaml
# LAUP Canonical Instruction Frontmatter Schema v1
type: object
required: []
additionalProperties: false
properties:

  version:
    type: string
    pattern: "^\\d+\\.\\d+$"
    default: "1.0"
    description: >
      Schema version for this canonical file. Used by the Config Sync Engine
      to select the appropriate parser and migration strategy.

  scope:
    type: string
    enum: [project, workspace, global]
    default: project
    description: >
      The scope at which this canonical file applies.
      project: applies to this repository only.
      workspace: applies to all repositories under the parent workspace directory.
      global: applies globally (home-directory canonical file).

  metadata:
    type: object
    additionalProperties: false
    properties:
      name:
        type: string
        description: Human-readable name for this project or workspace.
      team:
        type: string
        description: Owning team identifier.
      updated:
        type: string
        format: date
        description: ISO 8601 date of last update (YYYY-MM-DD).
      tags:
        type: array
        items:
          type: string
        description: Arbitrary string tags for organizational purposes.

  tools:
    type: object
    description: >
      Per-tool override configuration. Keys are tool identifiers (see
      Section 7.3). Values are tool-specific override objects.
    additionalProperties:
      type: object
      description: Tool-specific override fields (see Section 7.3 per-tool schemas).

  permissions:
    type: object
    additionalProperties: false
    properties:
      deniedTools:
        type: array
        items:
          type: string
        description: >
          Tool invocation patterns to deny. Supports glob syntax.
          Example: "Bash(git push*)" denies all Bash invocations matching
          "git push*".
      approvalRequired:
        type: array
        items:
          type: string
        description: >
          Action categories requiring human approval before execution.
          Recognized values: deployments, external-api-calls, file-deletions,
          branch-operations, database-mutations.
      allowedTools:
        type: array
        items:
          type: string
        description: >
          Explicit allow-list. If present, only tools matching these patterns
          are permitted. Overrides deniedTools for matching patterns.
```

### 7.3 Per-Tool Override Schemas

The `tools` frontmatter map accepts tool-specific override objects keyed by tool identifier. The following table defines the recognized tool identifiers and their override schemas:

| Tool Identifier | Tool | Key Override Fields |
|-----------------|------|---------------------|
| `claude-code`   | Claude Code | `allowedTools`, `deniedTools`, `hooks` |
| `copilot`       | GitHub Copilot | (no structured overrides; body-only instructions) |
| `gemini`        | Gemini CLI | `model`, `sandbox` |
| `opencode`      | OpenCode | `model`, `provider` |
| `cursor`        | Cursor | `globs`, `alwaysApply`, `description` |
| `windsurf`      | Windsurf | `alwaysApply` |
| `aider`         | Aider | `model`, `editorModel`, `autoCommits`, `read` |
| `continue`      | Continue.dev | `defaultModel`, `contextProviders` |
| `devin`         | Devin | `playbook` |

The authoritative per-tool schemas are published alongside the top-level schema at `laup://schemas/canonical-instruction/v1.json`.

### 7.4 Markdown Body Conventions

The Markdown body must conform to CommonMark 0.31.2. The following structural conventions are recommended (not required) for the body:

- The first element should be a level-1 heading (`# Project Instructions` or equivalent) providing a human-readable title.
- Thematic sections should use level-2 headings (`## Code Style`, `## Architecture`, `## Git Workflow`, etc.).
- Tool-specific instruction sections, where needed, should use the heading pattern `## [Tool Name] Instructions` (e.g., `## Aider Instructions`, `## Continue.dev Instructions`). Adapters that support body section extraction will parse these sections to supplement the structured `tools` frontmatter overrides.
- Code blocks must use fenced triple-backtick syntax with a language identifier.

### 7.5 Recommended Parsers

The following parsing libraries are recommended for implementers of the Config Sync Engine's canonical parser and for third-party tools consuming canonical files:

| Language   | Frontmatter Parser       | Markdown Parser          |
|------------|--------------------------|--------------------------|
| Node.js    | `gray-matter` ^4.0       | `unified` + `remark`     |
| Python     | `python-frontmatter` ^1.0 | `mistune` ^3.0 or `markdown-it-py` |
| Go         | `adrg/frontmatter`       | `yuin/goldmark`          |
| Rust       | `gray_matter` crate      | `pulldown-cmark`         |

All parsers must be configured to treat the frontmatter block as strict YAML (no implicit type coercion for strings that look like numbers or booleans). The `gray-matter` default configuration is acceptable; Python's `python-frontmatter` must be used with `yaml.safe_load`.

### 7.6 Validation

The LAUP CLI provides a `laup validate` command that performs the following checks on a canonical file:

1. **Structural check** — file is valid UTF-8; frontmatter delimiters (if present) are correctly placed
2. **Frontmatter YAML parse** — frontmatter block is valid YAML; parser reports line-accurate errors
3. **Frontmatter JSON Schema validation** — frontmatter object conforms to the published JSON Schema; all violations are reported with field paths and constraint descriptions
4. **Markdown lint** — body conforms to CommonMark; LAUP-specific lint rules are applied (heading hierarchy, code block language identifiers, line length warnings)
5. **Tool identifier check** — all keys in the `tools` map are recognized tool identifiers; unknown identifiers emit a warning (not an error, to allow forward compatibility)

Validation is also run automatically by the Config Sync Engine when a canonical file is pushed to the LAUP Config Hub (DOC-202). Files that fail structural or JSON Schema validation are rejected with a detailed error report. Files that fail lint rules are accepted with warnings logged to the audit trail.

### 7.7 Adapter Transformation Reference

The following table documents how each tool adapter maps the canonical file to the tool's native format:

| Adapter | Canonical Input | Native Output | Transformation Notes |
|---------|----------------|---------------|----------------------|
| **Claude Code** | Full body + `tools.claude-code` overrides | `CLAUDE.md` | Direct Markdown pass-through; frontmatter `permissions` fields mapped to `settings.json` `allowedTools`/`deniedTools` arrays |
| **GitHub Copilot** | Full body | `.github/copilot-instructions.md` | Markdown pass-through; no frontmatter fields mapped (Copilot format is body-only) |
| **Gemini CLI** | Full body + `tools.gemini` overrides | `GEMINI.md` | Direct Markdown pass-through; model override mapped to `~/.gemini/settings.json` |
| **OpenCode** | Full body + `tools.opencode` overrides | `opencode.md` | Markdown pass-through for body; `model`/`provider` overrides mapped to `config.toml` `[models]` section |
| **Cursor** | Full body + `tools.cursor` overrides | `.cursor/rules/laup.mdc` | Markdown body becomes MDC body; `globs`, `alwaysApply`, `description` fields written as MDC frontmatter |
| **Windsurf** | Full body | `.windsurfrules` | Direct Markdown pass-through; no structured fields used by Windsurf |
| **Aider** | `tools.aider` overrides + optional body | `.aider.conf.yml` | `model`, `editorModel`, `autoCommits` mapped to YAML keys; body injected as value of `read` key pointing to a generated `CONVENTIONS.md` |
| **Continue.dev** | Full body + `tools.continue` overrides | `.continue/config.json` | Body encoded as JSON string; `contextProviders` override merged with default schema; `defaultModel` mapped to `models[0]` |
| **Devin** | Full body | Knowledge Base entry (via API) | Markdown body uploaded to Devin Knowledge Base API; no structured field mapping (Devin is UI/API driven) |

---

## 8. References

| Document | Description |
|----------|-------------|
| DOC-201  | LAUP System Architecture Document — establishes the structural context for this ADR and defines the Config Sync Engine as the consuming component |
| DOC-202  | Config Hub Design — the Config Sync Engine design; this ADR determines the canonical format that DOC-202's parser must implement |
| DOC-503  | Canonical Instruction Schema Standard — the full normative specification derived from this ADR decision; contains the authoritative JSON Schema, lint rule set, and versioning policy |
| `llm-agent-ecosystem.md` | Source analysis document (February 2026) — provides the tool landscape survey and configuration comparison table that motivated this ADR |

### External References

| Resource | URL |
|----------|-----|
| Cursor MDC format documentation | https://docs.cursor.com/context/rules |
| CommonMark specification (0.31.2) | https://spec.commonmark.org/0.31.2/ |
| JSON Schema specification (2020-12) | https://json-schema.org/specification |
| `gray-matter` Node.js library | https://github.com/jonschlinkert/gray-matter |
| `python-frontmatter` library | https://github.com/eyeseast/python-frontmatter |
| SchemaStore (JSON Schema catalog) | https://schemastore.org |

---

*End of DOC-209 — ADR: Canonical Instruction Schema Format*
