# DOC-503: Canonical Instruction Schema Standard

# LAUP — LLM Agent Unification Provider

| Field          | Value                                                         |
|----------------|---------------------------------------------------------------|
| Document ID    | DOC-503                                                       |
| Standard       | Canonical Instruction Schema Standard                         |
| Version        | 1.0.0                                                         |
| Status         | Production                                                    |
| Date           | 2026-02-25                                                    |
| Authors        | Platform Architecture Team                                    |
| Audience       | Tool Vendors, Community Implementers, Engineering             |
| Classification | Public — Phase 5 Governance                                   |

---

## Table of Contents

1. [Abstract](#1-abstract)
2. [Status of This Document](#2-status-of-this-document)
3. [Introduction](#3-introduction)
4. [Terminology](#4-terminology)
5. [File Format Specification](#5-file-format-specification)
6. [Section Definitions](#6-section-definitions)
7. [Scope Hierarchy](#7-scope-hierarchy)
8. [Tool Adapter Requirements](#8-tool-adapter-requirements)
9. [Validation](#9-validation)
10. [Versioning and Evolution](#10-versioning-and-evolution)
11. [Complete Example](#11-complete-example)
12. [References](#12-references)

---

## 1. Abstract

This document specifies the LAUP Canonical Instruction Schema Standard (CISS), a portable, tool-agnostic format for AI coding tool instruction files. The standard defines a single source-of-truth file format — the canonical instruction file — that any conformant tool adapter can read, validate, and render to that tool's native instruction format without loss of content. The format is a superset of the Extended Markdown with YAML Frontmatter convention established by the Cursor MDC format and the behavioral norm of Markdown instruction files at project root, as adopted by Claude Code (`CLAUDE.md`), Gemini CLI (`GEMINI.md`), Windsurf (`.windsurfrules`), and others. It introduces a formally specified YAML frontmatter block for structured metadata, scope declarations, and per-tool rendering overrides, while preserving CommonMark Markdown as the medium for prose instruction content. By conforming to this standard, tool vendors eliminate the need for developers to maintain separate, manually synchronized instruction files across every AI coding tool in use on a project, enabling a single canonical file to serve as the authoritative source for all tool-specific instruction sets.

---

## 2. Status of This Document

This document specifies LAUP Canonical Instruction Schema Standard version 1.0.0. It is intended for production use. Please report issues to https://github.com/laup-platform/standards/issues.

---

## 3. Introduction

### 3.1 Background

As of February 2026, nine major AI coding tools are in active production use across the software development industry. Each tool provides a mechanism for developers to supply persistent prose instructions — behavioral guidelines, project conventions, security rules, and context — that the tool's language model incorporates into its working context. Each tool implements this mechanism using an incompatible file format:

| Tool           | Native Instruction File                        | Format Family                     |
|----------------|------------------------------------------------|-----------------------------------|
| Claude Code    | `CLAUDE.md`                                    | Markdown                          |
| GitHub Copilot | `.github/copilot-instructions.md`              | Markdown                          |
| Gemini CLI     | `GEMINI.md`                                    | Markdown                          |
| Windsurf       | `.windsurfrules`                               | Markdown                          |
| OpenCode       | `opencode.md`                                  | Markdown                          |
| Cursor         | `.cursorrules` / `.cursor/rules/*.mdc`         | Markdown + YAML frontmatter (MDC) |
| Aider          | `.aider.conf.yml`                              | YAML (+ Markdown via `--read`)    |
| Continue.dev   | `.continue/config.json`                        | JSON                              |
| Devin          | Knowledge Base (UI/API)                        | Markdown entries                  |

A development team using multiple tools across this set must author, version, and synchronize separate instruction files for each tool in use. There is no mechanism for propagating a change to one instruction file to the others, no shared schema, and no import or inheritance model. This fragmentation imposes a continuous maintenance burden and creates inevitable divergence between the instructions different tools receive for the same project.

### 3.2 Purpose of This Standard

The LAUP Canonical Instruction Schema Standard (CISS) resolves this fragmentation by defining a single canonical file format from which all tool-specific instruction files are derived by conformant tool adapters. The standard does not require tool vendors to change their native instruction file formats. Instead, it defines a superset format that contains the union of information required by all conformant tools, and specifies the obligations of a conformant tool adapter when reading and rendering that format to a tool's native output.

The standard is designed to build on the existing behavioral convention: Markdown files at project root. Eight of nine tools in scope already use Markdown as their native instruction format. The canonical file extends this convention minimally — adding a formally specified YAML frontmatter block for structured metadata — without disrupting the human authoring and reading experience of a plain Markdown file.

### 3.3 Design Goals

The standard is designed to satisfy the following goals:

1. **Human-readable and human-writable.** Canonical files must be readable and editable by any developer without specialized tooling. The format must be legible in a terminal, a GitHub file browser, and any standard text editor.

2. **Machine-parseable.** Canonical files must be parseable deterministically by tool adapters using widely available libraries in all major programming languages.

3. **Git-diffable.** Changes to a canonical file must produce meaningful, line-accurate diffs that can be reviewed in a pull request without ambiguity.

4. **Tool-agnostic.** The canonical file must not encode concepts that are specific to any one tool. Tool-specific configuration is confined to the per-tool override block in the frontmatter.

5. **Minimally novel.** The format must be grounded in an existing, recognized convention. Developers must not be required to learn a format invented by LAUP.

6. **Formally versioned.** The standard must provide a schema versioning mechanism that enables backwards-compatible evolution and explicit version negotiation between canonical files and adapters.

### 3.4 Relationship to Other LAUP Documents

This standard is the normative specification for the canonical instruction file format. It is derived from the architectural decision recorded in DOC-209 (ADR-001: Canonical Instruction Schema Format). The Config Sync Engine design (DOC-202) specifies how canonical files are stored, distributed, and synchronized; this standard specifies only the format of the files being synchronized. The governance process that controls changes to this standard is defined in DOC-501.

---

## 4. Terminology

### 4.1 Normative Language

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in RFC 2119.

### 4.2 Key Terms

**Canonical File.** A text file conforming to this standard. A canonical file is the single authoritative source of instruction content for one or more AI coding tools operating within a defined scope. A canonical file is identified by its file name and location according to the rules in Section 5.1.

**Adapter.** A software component, typically part of a tool's native implementation or the LAUP Config Sync Engine, that reads a canonical file and renders it to the tool's native instruction format. An adapter that conforms to this standard is called a **conformant adapter**.

**Renderer.** The subsystem within an adapter responsible for transforming canonical content into a tool-native output file or data structure. The renderer is invoked by the adapter after the canonical file has been parsed and validated.

**Scope.** The organizational level at which a canonical file applies. Scope determines which developers, projects, and teams are governed by the instructions in a given canonical file, and how multiple canonical files at different scopes are merged into a single effective instruction set. The recognized scope values are defined in Section 5.3.2.

**Frontmatter Block.** The optional YAML metadata block at the beginning of a canonical file, delimited by `---` lines. The frontmatter block contains structured metadata, scope declarations, and per-tool rendering overrides.

**Markdown Body.** The CommonMark Markdown content that follows the frontmatter block (or comprises the entire file if no frontmatter block is present). The Markdown body contains the prose instruction content delivered to AI coding tools.

**Instruction Section.** A named division of the Markdown body, defined by an H2-level heading (`##`). Instruction sections are the primary unit of content organization within a canonical file and the primary unit of scope merging and locking.

**Tool ID.** A normalized string identifier for a specific AI coding tool, used as a key in the `tools` frontmatter map. Recognized tool IDs are defined in Section 5.3.4.

**Schema Version.** The version of the LAUP Canonical Instruction Schema Standard that a canonical file was authored against, declared in the `schema` frontmatter field. Schema versioning follows Semantic Versioning 2.0.0 and is governed by the rules in Section 10.

**Locked Section.** An instruction section designated in the `metadata.locked_sections` frontmatter array as immutable by lower-scope canonical files. Locked sections are defined in Section 7.3.

---

## 5. File Format Specification

### 5.1 File Naming and Location

The RECOMMENDED file name for a canonical instruction file is `AGENTS.md`, placed at the root of the project repository. This name is tool-agnostic and communicates the file's purpose to any developer regardless of which AI coding tool they use.

Conformant adapters MUST also accept the following tool-specific file names as canonical files, treating them as equivalent to `AGENTS.md` for all purposes defined in this standard:

- `CLAUDE.md` (Claude Code native name)
- `GEMINI.md` (Gemini CLI native name)
- `.windsurfrules` (Windsurf native name)
- `opencode.md` (OpenCode native name)
- `.cursorrules` (Cursor legacy native name)

When multiple canonical file names are present at the same directory level, a conformant adapter MUST use the following precedence order to select the canonical file to read: `AGENTS.md` > tool-specific name. An adapter MUST NOT silently merge the content of multiple canonical files found at the same scope level; only one canonical file per scope level is in effect for a given adapter.

The canonical file is RECOMMENDED to be placed at the root of the project repository (i.e., the directory containing the version control system's root directory marker, such as `.git`). Tools that support scope hierarchies (Section 7) MAY read canonical files at multiple directory levels; the rules governing such multi-level reading are specified in Section 7.

### 5.2 Encoding

A canonical file MUST be encoded as UTF-8. A canonical file MUST NOT include a byte order mark (BOM). Line endings MAY be LF (`\n`) or CRLF (`\r\n`); a conformant parser MUST normalize line endings to LF before parsing.

### 5.3 Document Structure

A canonical file consists of two parts: an optional frontmatter block followed by a Markdown body. Both parts are defined in the following subsections.

#### 5.3.1 Frontmatter Block

The frontmatter block is OPTIONAL. If present, the frontmatter block MUST be the first content in the file. The frontmatter block MUST be delimited as follows:

- The first line of the file MUST be exactly `---` (three hyphens, no leading or trailing whitespace, followed by a newline).
- The frontmatter block content follows on subsequent lines.
- The frontmatter block is terminated by a line consisting of exactly `---`.
- The Markdown body begins on the line immediately following the closing `---` delimiter.

The frontmatter block content MUST be valid YAML as defined by the YAML 1.2 specification. The YAML content MUST conform to the JSON Schema defined in Section 5.3.3. Parsers MUST use strict YAML loading (equivalent to `yaml.safe_load` in Python or the default `js-yaml` safe schema in Node.js) and MUST NOT perform implicit type coercion on string values that resemble numbers, booleans, or dates.

A canonical file that does not begin with `---` on its first line is a body-only canonical file. Conformant adapters MUST treat body-only canonical files as valid canonical files. In the absence of a frontmatter block, all frontmatter fields take their default values as specified in Section 5.3.3.

#### 5.3.2 Markdown Body

The Markdown body MUST conform to the CommonMark specification version 0.31.2 (https://spec.commonmark.org/0.31.2/). A conformant adapter MUST parse the Markdown body using a CommonMark-compliant parser. The adapter MUST NOT apply Markdown extensions or non-standard syntax that are not defined in CommonMark 0.31.2 unless those extensions are explicitly defined in per-tool override processing.

The Markdown body is organized into instruction sections defined by H2-level headings (`##`). The standard section names are specified in Section 6. Custom sections are permitted subject to the rules in Section 6.6.

A canonical file MAY include a top-level H1 heading (`#`) as the first element of the Markdown body. The H1 heading is treated as the human-readable title of the canonical file and is RECOMMENDED to be included. Its content is not included in the instruction content delivered to tool adapters unless the adapter's rendering rules specify otherwise.

#### 5.3.3 YAML Frontmatter JSON Schema

The following JSON Schema (version 2020-12) is the normative definition of the YAML frontmatter block. The canonical JSON Schema document is published at `https://schemas.laup.dev/canonical-instruction/v1.0.0` and MUST be used as the authoritative reference for validation tooling.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://schemas.laup.dev/canonical-instruction/v1.0.0",
  "title": "LAUP Canonical Instruction Frontmatter",
  "description": "JSON Schema for the YAML frontmatter block of a LAUP canonical instruction file (DOC-503, v1.0.0).",
  "type": "object",
  "required": [],
  "additionalProperties": false,
  "properties": {
    "schema": {
      "type": "string",
      "const": "laup/canonical-instruction/v1.0.0",
      "description": "Declares the schema version this file was authored against. MUST be present when the frontmatter block is present. If absent, adapters MUST treat the file as conforming to v1.0.0."
    },
    "scope": {
      "type": "string",
      "enum": ["org", "team", "project", "developer"],
      "default": "project",
      "description": "The organizational scope at which this canonical file applies. When absent, adapters MUST treat the scope as 'project'."
    },
    "version": {
      "type": "string",
      "pattern": "^\\d+\\.\\d+\\.\\d+$",
      "description": "A Semantic Versioning 2.0.0 version string for the content of this canonical file. This is the version of the canonical file's content, not the schema version. Managed by the authoring team."
    },
    "tools": {
      "type": "object",
      "description": "Per-tool rendering overrides. Keys are recognized tool IDs (see Section 5.3.4). Values are tool-specific override objects.",
      "additionalProperties": {
        "type": "object",
        "description": "A tool-specific override object. The structure of this object is defined by the adapter for the tool identified by the key.",
        "properties": {
          "enabled": {
            "type": "boolean",
            "default": true,
            "description": "If false, the adapter for this tool MUST NOT render this canonical file to the tool's native format. Defaults to true."
          },
          "overrides": {
            "type": "object",
            "description": "Arbitrary key-value pairs passed to the adapter for this tool as rendering overrides. The adapter for the tool defines the recognized fields and their semantics."
          }
        },
        "additionalProperties": true
      }
    },
    "metadata": {
      "type": "object",
      "description": "Informational metadata about this canonical file.",
      "additionalProperties": false,
      "properties": {
        "created_at": {
          "type": "string",
          "format": "date-time",
          "description": "ISO 8601 date-time string representing when this canonical file was first created."
        },
        "updated_at": {
          "type": "string",
          "format": "date-time",
          "description": "ISO 8601 date-time string representing when this canonical file was last modified."
        },
        "locked_sections": {
          "type": "array",
          "items": {
            "type": "string"
          },
          "description": "An array of instruction section names (H2 heading text, without the leading '## ') that are locked against override by lower-scope canonical files. See Section 7.3."
        },
        "owner": {
          "type": "string",
          "description": "The team or individual responsible for maintaining this canonical file."
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          },
          "description": "Arbitrary string tags for organizational and discovery purposes."
        }
      }
    }
  }
}
```

The following table provides normative descriptions of each top-level frontmatter field:

| Field        | Type     | Required | Default     | Description |
|--------------|----------|----------|-------------|-------------|
| `schema`     | string   | SHOULD   | `"laup/canonical-instruction/v1.0.0"` | Schema version declaration. SHOULD be present in all canonical files that include a frontmatter block. |
| `scope`      | string   | MAY      | `"project"` | The organizational scope of this canonical file. One of `"org"`, `"team"`, `"project"`, `"developer"`. |
| `version`    | string   | MAY      | —           | SemVer content version of this file. Managed by the authoring team, not by the LAUP platform. |
| `tools`      | object   | MAY      | `{}`        | Per-tool rendering overrides. Keys are tool IDs; values are adapter-defined override objects. |
| `metadata`   | object   | MAY      | `{}`        | Informational metadata. Does not affect rendering. |

#### 5.3.4 Recognized Tool IDs

The `tools` frontmatter map uses tool IDs as keys. The following tool IDs are recognized in this version of the standard:

| Tool ID        | Tool Name       | Native Instruction File                        |
|----------------|-----------------|------------------------------------------------|
| `claude-code`  | Claude Code     | `CLAUDE.md`                                    |
| `copilot`      | GitHub Copilot  | `.github/copilot-instructions.md`              |
| `gemini`       | Gemini CLI      | `GEMINI.md`                                    |
| `windsurf`     | Windsurf        | `.windsurfrules`                               |
| `opencode`     | OpenCode        | `opencode.md`                                  |
| `cursor`       | Cursor          | `.cursor/rules/*.mdc`                          |
| `aider`        | Aider           | `.aider.conf.yml`                              |
| `continue`     | Continue.dev    | `.continue/config.json`                        |
| `devin`        | Devin           | Knowledge Base entry (API)                     |

Adapters encountering an unrecognized tool ID in the `tools` map SHOULD emit a validation warning. They MUST NOT treat an unrecognized tool ID as a fatal error, in order to permit forward compatibility with tool IDs introduced in future versions of this standard.

The `tools.[tool-id]` object always recognizes two universal fields: `enabled` (boolean, default `true`) and `overrides` (object). All other fields within a tool override object are defined by the adapter for that tool and are outside the scope of this standard. Adapters MUST document their recognized override fields.

---

## 6. Section Definitions

Instruction sections are defined by H2-level headings (`## Section Name`) in the Markdown body. This section defines the standard section names and their normative semantics. Conformant adapters MUST preserve the content of all standard sections in their rendered output unless an explicit per-tool rendering rule specifies a different behavior for that section.

### 6.1 `## Project Context`

The `## Project Context` section provides background information about the project: what it does, its purpose, its technology stack, and the high-level architectural patterns in use. This section is primarily informational and is intended to orient the AI coding tool's working context before it begins responding to user requests.

Content in this section SHOULD include:

- A brief description of what the project builds or provides.
- The primary programming languages and frameworks in use.
- Significant architectural patterns (e.g., hexagonal architecture, event sourcing, microservices).
- Any non-obvious project constraints that affect how the tool should approach tasks.

Content in this section SHOULD NOT include actionable behavioral instructions; those belong in `## Coding Conventions` or `## Security Rules`. The distinction is between descriptive content (what the project is) and prescriptive content (what the tool must do).

### 6.2 `## Coding Conventions`

The `## Coding Conventions` section specifies the behavioral style and code quality rules that the AI coding tool MUST follow when generating or modifying code in this project. This section is the primary location for language-specific conventions, formatting rules, naming standards, framework usage patterns, and linting requirements.

Content in this section SHOULD include:

- Language-specific style rules (e.g., preferred idioms, prohibited constructs).
- Formatting conventions not enforced by automated tooling (e.g., specific comment patterns, function length guidelines).
- Framework and library usage conventions (e.g., which state management approach to use in a React application).
- Testing conventions (e.g., file naming, test organization, coverage requirements).
- Import organization conventions.

Linting and formatting rules that are enforced by automated tooling (e.g., ESLint, Prettier, Black) SHOULD be referenced by name rather than restated in full, unless the tool-specific configuration cannot be inferred from the tool configuration files present in the repository.

### 6.3 `## Security Rules`

The `## Security Rules` section specifies security-relevant instructions governing what AI coding tools MUST and MUST NOT do within this project. This section has elevated precedence in scope merging: when a parent-scope canonical file defines security rules, they SHOULD be treated as contributing required constraints rather than optional guidance, regardless of the `locked_sections` mechanism.

Content in this section SHOULD include:

- Prohibited operations (e.g., prohibited bash commands, prohibited file operations).
- Data handling requirements (e.g., rules about how secrets, credentials, or PII must be handled).
- Network access constraints (e.g., whether the tool may make outbound HTTP requests).
- Code generation restrictions (e.g., prohibition of certain cryptographic implementations, requirement to use project-approved libraries).
- Approval requirements for sensitive operations.

Conformant adapters that support tool-level permission or restriction mechanisms MUST map the content of this section into those mechanisms when rendering. For tools that support structured permission schemas (e.g., Claude Code's `allowedTools`/`deniedTools`), adapters SHOULD attempt to extract structured constraints from this section and populate the tool's permission schema accordingly, in addition to including the prose content in the rendered instruction body.

### 6.4 `## Tool Extensions`

The `## Tool Extensions` section specifies integrations, plugins, MCP servers, and external context sources that the AI coding tool SHOULD use when operating in this project. The content of this section is tool-specific in nature, but is placed in the canonical file rather than the per-tool `tools` frontmatter override to permit prose documentation of the extensions alongside their declarations.

Content in this section SHOULD include:

- MCP (Model Context Protocol) server declarations, including the server name, purpose, and connection details.
- Plugin or extension names and their intended use within this project.
- External context sources (e.g., documentation URLs, API specifications) the tool should reference.
- Any tool-invocation patterns specific to this project's development workflow.

When a specific tool extension is available only for a subset of conformant tools, the content SHOULD use a subsection (H3 heading) named after the tool or tool category to which the extension applies (e.g., `### Claude Code`, `### Cursor`). Adapters for tools not named in a subsection MAY omit that subsection's content from their rendered output.

### 6.5 `## Memory Configuration`

The `## Memory Configuration` section specifies what information the AI coding tool SHOULD retain or recall across sessions within this project. Different tools implement memory and context persistence in different ways; this section provides a tool-agnostic declaration of the persistent context requirements.

Content in this section SHOULD include:

- Key facts about the project that should be available in every session (e.g., the location of important configuration files, the names of critical services).
- Ongoing work items or decisions that should be tracked across sessions.
- Any project-specific memory management instructions (e.g., when to refresh context, what to do when context is stale).

Adapters for tools that support structured memory or knowledge base features SHOULD map the content of this section into those features. Adapters for tools without persistent memory features MAY include the content of this section in the rendered instruction body for use as in-context documentation.

### 6.6 Custom Sections

Authors MAY define custom instruction sections beyond the standard sections defined in Sections 6.1 through 6.5. Custom sections are permitted and are preserved by conformant adapters.

Custom sections that are intended to be tool-agnostic MUST use plain H2 headings with no namespace prefix (e.g., `## Release Process`, `## Onboarding Instructions`).

Custom sections that are vendor-specific or tool-specific SHOULD use the namespaced heading convention `## [vendor]:Section Name`, where `[vendor]` is the tool ID as defined in Section 5.3.4 (e.g., `## [cursor]:Rule Globs`, `## [aider]:Model Configuration`). Adapters for the named tool SHOULD render namespaced sections intended for them; adapters for other tools MAY omit them from their rendered output.

Conformant adapters MUST NOT fail or produce an error when encountering an unrecognized custom section. Adapters MUST preserve all non-namespaced custom sections in their rendered output. Adapters MAY omit sections namespaced for a different tool.

---

## 7. Scope Hierarchy

### 7.1 Overview

The canonical instruction schema supports a four-level scope hierarchy that mirrors common organizational structures in software development. Each level corresponds to a different breadth of applicability:

| Scope Value   | Applicability                                                                   |
|---------------|---------------------------------------------------------------------------------|
| `org`         | Applies to all projects and developers within the organization.                 |
| `team`        | Applies to all projects and developers within a designated team.                |
| `project`     | Applies to all developers working on a specific project or repository.          |
| `developer`   | Applies to a specific developer's working environment across their projects.    |

A typical deployment involves multiple canonical files at different scope levels. The scope hierarchy defines how those files interact: which content takes precedence, how content from multiple levels is combined, and which content is immutable at a given level.

### 7.2 Precedence

When two canonical files at different scope levels define conflicting instructions for the same section, the more specific scope takes precedence. The precedence order, from highest to lowest precedence, is:

```text
developer > project > team > org
```

A developer-scope canonical file's instructions for a given section take precedence over project-, team-, and org-scope instructions for the same section. A project-scope canonical file's instructions take precedence over team- and org-scope instructions.

This precedence applies only to permitted overrides. Locked sections (Section 7.3) are not subject to precedence rules; a locked section from a parent scope cannot be overridden by any lower-scope canonical file regardless of precedence.

### 7.3 Locked Sections

A canonical file at any scope level MAY declare one or more instruction sections as locked using the `metadata.locked_sections` frontmatter field. A locked section is an instruction section that lower-scope canonical files are not permitted to override.

The `metadata.locked_sections` field contains an array of instruction section names as they appear in the Markdown body (H2 heading text, without the leading `##`). For example:

```yaml
metadata:
  locked_sections:
    - Security Rules
    - Tool Extensions
```

When a section is locked at a given scope level, conformant adapters MUST use the content of that section from the scope level at which it is locked, and MUST NOT substitute or prepend content from lower-scope canonical files for that section. The locked section content is treated as the authoritative and final content for that section in the merged instruction set.

Locking is declared by the canonical file that owns the section; it cannot be imposed by a child scope. A lower-scope canonical file cannot lock a section that a higher-scope file has not already locked.

### 7.4 Inheritance and Merge Behavior

Child scopes extend parent scopes; they do not replace them. The merged instruction set delivered to a tool adapter is constructed by combining canonical files from all applicable scope levels according to the following rules:

1. **Section enumeration.** The set of instruction sections in the merged result is the union of all instruction sections present in all applicable canonical files, across all scope levels.

2. **Section content assembly.** For each instruction section in the merged result:
   a. If the section is locked at any scope level, the content from the locking scope level is used exclusively for that section. Content for that section from all lower-scope canonical files is discarded.
   b. If the section is not locked, the content for that section is assembled by concatenating the section content from all applicable scope levels, ordered from org to developer (most general to most specific). A horizontal rule (`---`) or a blank line SHOULD be inserted between content blocks from different scope levels to visually distinguish their origins.

3. **Frontmatter field merge.** Per-tool override fields in the `tools` frontmatter map are merged such that lower-scope (more specific) fields take precedence over higher-scope fields for the same tool ID and field name. Fields present only in one scope level are preserved unchanged.

4. **Security Rules precedence.** Notwithstanding rule 2(b) above, content from the `## Security Rules` section at higher scope levels SHOULD be placed before content from lower scope levels in the assembled section, to ensure that organizational security constraints are encountered first in the rendered output.

Conformant adapters MUST implement this merge behavior when operating in a multi-scope deployment. Adapters operating with only a single canonical file (no scope hierarchy) MUST treat the single file as complete and MUST NOT attempt to locate additional canonical files at other scope levels unless explicitly configured to do so.

### 7.5 Scope Resolution

A conformant adapter MUST determine which canonical files are applicable to the current invocation context by examining the file system path of the project being worked on, relative to the configured scope file locations. The scope resolution rules are:

- The `org`-scope canonical file location is configured at the LAUP platform level and is outside the scope of this standard.
- The `team`-scope canonical file location is configured at the LAUP platform level and is outside the scope of this standard.
- The `project`-scope canonical file is the canonical file found at the project root directory, identified per Section 5.1.
- The `developer`-scope canonical file is located in the developer's home directory configuration path (e.g., `~/.config/laup/AGENTS.md` or equivalent per-platform location).

When a canonical file is found at multiple scope levels, all applicable canonical files MUST be processed according to the merge behavior in Section 7.4.

---

## 8. Tool Adapter Requirements

This section specifies the obligations of a conformant tool adapter. A tool adapter is conformant with this standard if and only if it satisfies all MUST and MUST NOT requirements in this section.

### 8.1 Mandatory Requirements (MUST)

**8.1.1** A conformant adapter MUST read the canonical file identified per Section 5.1 and render tool-native output from its contents.

**8.1.2** A conformant adapter MUST preserve the content of all standard instruction sections (Sections 6.1 through 6.5) in the rendered output, subject to the per-section rendering notes in Section 6. Preserving content means that the semantic instruction content of each standard section appears in the tool's effective instruction set as a result of the rendering. The exact formatting or placement of the content in the tool-native output MAY differ from its presentation in the canonical file, provided the semantic content is not altered.

**8.1.3** A conformant adapter MUST handle a canonical file with no frontmatter block gracefully. In the absence of a frontmatter block, the adapter MUST treat the file as a project-scope canonical file with no per-tool overrides. The adapter MUST NOT fail or produce an error when processing a body-only canonical file.

**8.1.4** A conformant adapter MUST handle a schema version mismatch gracefully. When the `schema` field in the frontmatter declares a version that the adapter does not recognize, the adapter MUST emit a warning to the user or operator describing the version mismatch. The adapter MUST then attempt best-effort rendering using the most recent schema version it supports. The adapter MUST NOT refuse to render or produce a fatal error solely on the basis of a schema version mismatch.

**8.1.5** A conformant adapter MUST NOT modify the canonical file during rendering. Rendering is a read-only operation on the canonical file. The adapter's output is written to the tool-native output file or data structure; the canonical file is left unchanged.

**8.1.6** A conformant adapter MUST NOT produce a fatal error when encountering an unrecognized custom section in the canonical file body. The adapter MUST include the content of non-namespaced custom sections in the rendered output.

**8.1.7** A conformant adapter MUST implement the scope merge behavior defined in Section 7.4 when operating in a multi-scope deployment context where multiple canonical files are applicable.

**8.1.8** A conformant adapter MUST enforce locked section semantics as defined in Section 7.3 when processing canonical files that declare `metadata.locked_sections`.

### 8.2 Recommended Requirements (SHOULD)

**8.2.1** A conformant adapter SHOULD support per-tool overrides from the `tools.[tool-id]` frontmatter block. When the adapter's tool ID is present as a key in the `tools` map, the adapter SHOULD apply the override values from that object to its rendering process. The specific override fields recognized by the adapter are defined by the adapter; the adapter SHOULD document all recognized override fields.

**8.2.2** A conformant adapter SHOULD emit a validation warning (not a fatal error) when it encounters unrecognized fields in the frontmatter block. This warning SHOULD include the field path and SHOULD suggest that the field may be intended for a different schema version or tool.

**8.2.3** A conformant adapter SHOULD validate the canonical file's frontmatter against the published JSON Schema at `https://schemas.laup.dev/canonical-instruction/v1.0.0` before rendering. Validation warnings SHOULD be surfaced to the user or operator; validation errors (schema violations) SHOULD cause the adapter to emit a diagnostic report before proceeding with best-effort rendering.

**8.2.4** A conformant adapter SHOULD support the `enabled` field within per-tool override objects. When `tools.[tool-id].enabled` is `false`, the adapter SHOULD skip rendering for that tool and SHOULD log the skip decision.

**8.2.5** A conformant adapter SHOULD preserve the order of instruction sections from the canonical file in its rendered output, where the tool's native format permits ordered content.

**8.2.6** A conformant adapter SHOULD document which canonical file names it accepts (per Section 5.1) and which tool IDs it registers.

### 8.3 Optional Capabilities (MAY)

**8.3.1** A conformant adapter MAY provide a watch mode that monitors the canonical file for changes and re-renders tool-native output automatically when the canonical file is modified.

**8.3.2** A conformant adapter MAY provide a diff mode that reports the delta between the current tool-native output and the output that would be produced by rendering the current canonical file, without writing the output.

**8.3.3** A conformant adapter MAY extract structured permission constraints from the `## Security Rules` section and populate the tool's native permission schema, in addition to including the section prose in the rendered instruction body.

**8.3.4** A conformant adapter MAY support partial rendering, in which only a subset of instruction sections are rendered to the tool-native output, based on tool capability or user configuration.

---

## 9. Validation

### 9.1 JSON Schema

The normative JSON Schema for the canonical file frontmatter block is published at:

```text
https://schemas.laup.dev/canonical-instruction/v1.0.0
```

This schema document conforms to JSON Schema 2020-12. Validation tooling MUST use this schema when validating canonical file frontmatter. The schema is also registered in the SchemaStore catalog (https://schemastore.org) for automatic IDE integration.

### 9.2 Reference Implementations

Two reference parser implementations are provided for implementers:

**Node.js / JavaScript / TypeScript:**

- Package: `@laup/canonical-parser`
- Registry: npm (https://www.npmjs.com/package/@laup/canonical-parser)
- Usage: `import { parseCanonicalFile, validateCanonicalFile } from '@laup/canonical-parser'`

**Python:**

- Package: `laup-canonical-parser`
- Registry: PyPI (https://pypi.org/project/laup-canonical-parser/)
- Usage: `from laup.canonical import parse_canonical_file, validate_canonical_file`

Both reference implementations provide:

- Frontmatter extraction and YAML parsing with strict safe-load configuration.
- JSON Schema validation of the frontmatter object against the published schema.
- CommonMark parsing of the Markdown body.
- Instruction section extraction (returns a map of section name to section content).
- Scope merge computation given a list of canonical file paths ordered by scope level.

### 9.3 CLI Validation

The LAUP CLI provides canonical file validation via the following command:

```sh
laup validate canonical [file]
```

When `[file]` is omitted, the CLI searches the current directory for a canonical file using the name precedence rules in Section 5.1. The command performs the following validation checks in order:

1. **Encoding check.** The file is valid UTF-8 with no BOM.
2. **Structural check.** If a frontmatter block is present, the opening and closing `---` delimiters are correctly placed and the frontmatter content is valid YAML.
3. **JSON Schema validation.** The frontmatter object conforms to the schema at `https://schemas.laup.dev/canonical-instruction/v1.0.0`. All violations are reported with JSON Pointer paths and constraint descriptions.
4. **Markdown lint.** The Markdown body conforms to CommonMark 0.31.2. LAUP-specific lint rules are applied, including heading hierarchy validation, code block language identifier requirements, and line length advisories.
5. **Tool ID check.** All keys in the `tools` frontmatter map are recognized tool IDs as defined in Section 5.3.4. Unrecognized keys produce warnings, not errors.
6. **Locked section integrity.** Section names listed in `metadata.locked_sections` correspond to H2 headings present in the Markdown body.

The CLI exits with code 0 if no errors are found (warnings do not affect exit code). It exits with code 1 if any errors are found. All output is written to stderr for errors and warnings, stdout for success messages.

### 9.4 Conformance Test Suite for Adapters

A conformance test suite for tool adapters is provided to enable tool vendors and community implementers to verify that their adapter implementations satisfy the requirements in Section 8. The test suite is invoked via:

```sh
npx laup-adapter-test --capability=CONFIG_READ --capability=CONFIG_WRITE
```

The `--capability` flag selects which capability groups to test. The following capability groups are defined:

| Capability       | Tests                                                                                  |
|------------------|----------------------------------------------------------------------------------------|
| `CONFIG_READ`    | Adapter correctly reads and parses canonical files, including body-only files, files with frontmatter, and files with all standard sections. |
| `CONFIG_WRITE`   | Adapter correctly renders tool-native output, preserving all standard section content. |
| `SCOPE_MERGE`    | Adapter correctly implements multi-scope merge behavior per Section 7.4.               |
| `LOCK_ENFORCE`   | Adapter correctly enforces locked section semantics per Section 7.3.                   |
| `VERSION_COMPAT` | Adapter correctly handles schema version mismatches per Section 8.1.4.                 |
| `OVERRIDE_APPLY` | Adapter correctly applies per-tool `tools.[tool-id]` overrides.                        |

A conformant adapter MUST pass all tests in the `CONFIG_READ` and `CONFIG_WRITE` capability groups. Passing tests in the remaining groups is RECOMMENDED but not required for baseline conformance.

---

## 10. Versioning and Evolution

### 10.1 Semantic Versioning

This standard follows Semantic Versioning 2.0.0 (https://semver.org). The version number of the standard takes the form `MAJOR.MINOR.PATCH`.

- **PATCH** increments indicate corrections to the specification text that do not change normative behavior (e.g., typographical corrections, clarifications that do not alter adapter requirements).
- **MINOR** increments indicate backwards-compatible additions to the standard (e.g., new OPTIONAL frontmatter fields, new recognized tool IDs, new OPTIONAL adapter capabilities).
- **MAJOR** increments indicate breaking changes to the standard that require adapter updates and may require canonical file migration.

### 10.2 Breaking Changes

The following constitute breaking changes and require a MAJOR version increment:

- Removing a field from the frontmatter schema that was previously permitted or required.
- Changing the type, format, or enum values of an existing frontmatter field in a way that invalidates previously valid canonical files.
- Changing the merge semantics defined in Section 7.4 such that existing multi-scope deployments produce different merged instruction sets.
- Changing the adapter requirements in Section 8 such that a previously conformant adapter is no longer conformant.
- Renaming a standard instruction section defined in Section 6.

The following do not constitute breaking changes:

- Adding a new OPTIONAL frontmatter field.
- Adding a new recognized tool ID to Table 5.3.4.
- Adding a new standard instruction section to Section 6 (new sections are always OPTIONAL in prior schema versions).
- Adding a new OPTIONAL or RECOMMENDED adapter requirement.
- Adding a new capability group to the conformance test suite.

### 10.3 RFC Process

All changes to this standard — whether PATCH, MINOR, or MAJOR — MUST be proposed via the LAUP RFC process defined in DOC-501. A change proposal that has not completed the RFC process MUST NOT be reflected in a published version of this standard.

The RFC process for this standard requires:

- A written RFC document describing the proposed change, its motivation, and its impact on existing canonical files and conformant adapters.
- A public comment period of no less than 14 days for PATCH changes, 30 days for MINOR changes, and 60 days for MAJOR changes.
- Approval by the Platform Architecture Team.
- An implementation period in which the reference parser and conformance test suite are updated to reflect the change before the new standard version is published.

### 10.4 Version Negotiation

Canonical files declare their target schema version in the `schema` frontmatter field. Conformant adapters use this field to determine which version of the standard governs the canonical file being processed.

Adapters MUST support canonical files targeting the current standard version and the two immediately preceding MINOR versions within the same MAJOR version (N-2 support window). For example, an adapter conformant with standard version 1.3.0 MUST also correctly process canonical files targeting versions 1.2.x and 1.1.x.

When an adapter encounters a canonical file targeting a MAJOR version it does not support, it MUST emit an error message describing the version incompatibility and MUST NOT silently render incorrect output.

When an adapter encounters a canonical file targeting a MINOR version newer than the adapter's highest supported MINOR version within the same MAJOR, it MUST emit a warning and proceed with best-effort rendering per Section 8.1.4.

When the `schema` field is absent from a frontmatter block, the adapter MUST treat the file as targeting the current production version of the standard (1.0.0 at time of this document's publication).

When no frontmatter block is present, the adapter MUST treat the file as a body-only canonical file targeting the current production version.

### 10.5 Changelog

Changes to this standard are recorded in this section in reverse chronological order.

#### Version 1.0.0 — 2026-02-25

Initial publication of the LAUP Canonical Instruction Schema Standard. This version establishes:

- The canonical file format: UTF-8 encoded Markdown with optional YAML frontmatter.
- The frontmatter JSON Schema, including `schema`, `scope`, `version`, `tools`, and `metadata` fields.
- The five standard instruction sections: `## Project Context`, `## Coding Conventions`, `## Security Rules`, `## Tool Extensions`, `## Memory Configuration`.
- The four-level scope hierarchy: `org`, `team`, `project`, `developer`.
- The locked sections mechanism.
- The section merge semantics.
- The conformant adapter requirements.
- The validation tooling and CLI interface.
- The versioning and RFC process rules.

---

## 11. Complete Example

The following is a fully valid canonical instruction file demonstrating all standard sections, frontmatter fields, and formatting conventions. This file is suitable for use as a project template.

````markdown
---
schema: laup/canonical-instruction/v1.0.0
scope: project
version: 1.2.0
tools:
  claude-code:
    enabled: true
    overrides:
      allowedTools:
        - Read
        - Write
        - Edit
        - Bash
      deniedTools:
        - Bash(git push*)
        - Bash(rm -rf*)
  cursor:
    enabled: true
    overrides:
      globs:
        - "src/**/*.ts"
        - "src/**/*.tsx"
        - "tests/**/*.ts"
      alwaysApply: false
      description: >
        Acme Platform coding conventions and architecture rules.
        Apply to all TypeScript source and test files.
  aider:
    enabled: true
    overrides:
      model: claude-sonnet-4-6
      editorModel: claude-sonnet-4-6
      autoCommits: false
  copilot:
    enabled: true
  gemini:
    enabled: false
metadata:
  created_at: "2026-01-15T09:00:00Z"
  updated_at: "2026-02-25T14:30:00Z"
  owner: backend-platform-team
  locked_sections:
    - Security Rules
  tags:
    - typescript
    - microservices
    - acme-platform
---

# Acme Platform — Project Instructions

You are working on the Acme Platform, a distributed microservices system that
provides the core infrastructure for Acme Corporation's product suite. Read
this file carefully before taking any action. When in doubt about an
irreversible operation, ask for confirmation before proceeding.

## Project Context

The Acme Platform consists of approximately 40 microservices organized into
four domain clusters: Identity, Commerce, Fulfillment, and Notifications.
Services communicate primarily via gRPC for synchronous calls and Apache Kafka
for asynchronous events.

**Technology stack:**

- Language: TypeScript 5.x, strict mode, targeting Node.js 22 LTS
- Framework: Fastify 5.x for HTTP services; no Express
- ORM: Drizzle ORM with PostgreSQL 16 (read replicas available via `db.reader`)
- Message broker: Apache Kafka (Confluent Cloud); schemas in Schema Registry
- Infrastructure: AWS EKS, Terraform-managed; no manual infrastructure changes
- CI/CD: GitHub Actions; all deployments via GitOps (ArgoCD)
- Monorepo tooling: Turborepo with pnpm workspaces

**Architecture pattern:** Hexagonal (ports and adapters). Business logic in
`src/domain/`; HTTP adapters in `src/adapters/http/`; database adapters in
`src/adapters/db/`; Kafka adapters in `src/adapters/kafka/`. Import direction:
`adapters` MAY import `domain`; `domain` MUST NOT import `adapters`.

## Coding Conventions

### TypeScript

- Use `strict: true` in all `tsconfig.json` files. Never disable strict checks
  with `@ts-ignore` or `@ts-expect-error` without a comment explaining why.
- Prefer `const` over `let`. Never use `var`.
- Use explicit return types on all exported functions and class methods.
- Prefer `unknown` over `any`. If `any` is necessary, add a `// TODO: type this` comment.
- Use named exports; avoid default exports except for framework entry points.

### Imports

Organize imports in three groups, separated by blank lines:

1. Node.js built-in modules (prefixed `node:`)
2. Third-party packages
3. Internal modules (prefixed `@acme/` or relative `./`)

Example:

```typescript
import { readFile } from 'node:fs/promises';

import { z } from 'zod';
import type { FastifyInstance } from 'fastify';

import { UserRepository } from '@acme/identity-domain';
import { createLogger } from './logger.js';
```

### Error Handling

- All errors thrown across service boundaries MUST be typed errors extending
  `AcmeError` from `@acme/errors`.
- Never swallow errors with empty `catch` blocks.
- Use `Result<T, E>` from `@acme/result` for operations that have expected
  failure modes. Use `throw` only for unexpected/unrecoverable conditions.

### Testing

- Unit tests: placed alongside the source file as `[name].test.ts`.
- Integration tests: placed in `tests/integration/[service-name]/`.
- End-to-end tests: placed in `tests/e2e/`.
- Use Vitest for all test suites. Do not add Jest.
- Minimum branch coverage enforced in CI: 80% for domain code, 60% for adapters.
- Mock external dependencies (databases, Kafka, HTTP clients) in unit tests.
  Do not make real network calls in unit tests.

### Git Workflow

- Do not push directly to `main` or `release/*` branches.
- Commit messages MUST follow Conventional Commits: `feat:`, `fix:`, `chore:`,
  `docs:`, `refactor:`, `test:`, `ci:`.
- Each commit MUST represent a single logical change.
- PR titles MUST follow the same Conventional Commits convention.

## Security Rules

These rules are locked and apply to all developers and all tools operating
on this repository. They may not be overridden by developer-scope canonical
files.

- **Never commit secrets.** Do not write API keys, passwords, private keys,
  or connection strings into any file tracked by git. Use environment variables
  loaded from `.env` (gitignored) or from AWS Secrets Manager via the
  `@acme/secrets` library.
- **Never push to main directly.** All changes to `main` MUST go through a
  pull request with at least one approved review.
- **Never run destructive database operations without explicit confirmation.**
  Before executing any `DROP TABLE`, `DELETE FROM` without a `WHERE` clause,
  or schema migration that drops columns, confirm with the user.
- **Never execute `rm -rf` on paths outside the project directory.**
- **Never call external APIs not already used by this project** without
  confirming with the user that the integration is approved.
- **Never generate cryptographic implementations.** Use the approved
  `@acme/crypto` library for all cryptographic operations. Do not write custom
  cipher, hash, or signature logic.
- **Approval required** before any action that deploys to production or
  staging environments.

## Tool Extensions

### MCP Servers

The following MCP servers are configured for this project and SHOULD be used
when the tool supports MCP:

- **`acme-schema-registry`** — Provides read access to the Confluent Schema
  Registry. Use this to retrieve Avro/Protobuf schemas before writing Kafka
  producers or consumers. Connection: `mcp://localhost:3100/schema-registry`
- **`acme-db-introspection`** — Provides read access to the PostgreSQL schema
  for all services. Use this to inspect table definitions before writing
  queries or migrations. Connection: `mcp://localhost:3101/db`
- **`acme-api-docs`** — Provides read access to internal API documentation
  (OpenAPI 3.1 specs) for all services. Use when writing service clients or
  integration tests. Connection: `mcp://localhost:3102/api-docs`

### Claude Code

The `Bash` tool is permitted for running tests, building the project, and
running linters. Use `pnpm` as the package manager; do not use `npm` or `yarn`.

Recommended workflow:

1. `pnpm turbo build` — build all packages
2. `pnpm turbo test` — run all tests
3. `pnpm turbo lint` — run ESLint and TypeScript type checking

### Cursor

Apply the rules in this file to all TypeScript source and test files. The
glob patterns in the frontmatter are configured to match `src/**/*.ts`,
`src/**/*.tsx`, and `tests/**/*.ts`.

## Memory Configuration

Retain the following facts across sessions:

- The primary package manager is `pnpm`. All install and script commands use
  `pnpm`, not `npm` or `yarn`.
- The monorepo root is the directory containing `pnpm-workspace.yaml`.
- Service packages are located in `packages/services/[service-name]/`.
- Shared library packages are located in `packages/libs/[lib-name]/`.
- The `@acme/errors`, `@acme/result`, `@acme/crypto`, and `@acme/secrets`
  packages are always available as internal dependencies; do not add external
  alternatives for these concerns.
- Database migrations are managed by Drizzle Kit. Run
  `pnpm drizzle-kit generate` to generate a migration after schema changes.
  Never edit generated migration files manually.
- The staging environment is `acme-staging.internal`; the production
  environment is `acme-prod.internal`. Do not hardcode these URLs; reference
  them via environment variables `ACME_STAGING_URL` and `ACME_PROD_URL`.

## Release Process

Releases are managed by the Release Engineering team using the GitOps
pipeline. Development teams do not manage releases directly.

To request a release:

1. Ensure all changes are merged to `main` and CI is green.
2. Open a release request issue in the `acme-platform/releases` repository
   using the release request template.
3. Release Engineering will coordinate staging deployment, validation, and
   production promotion.

Do not attempt to trigger deployments manually via `kubectl`, `argocd`, or
direct AWS console actions.

````

---

## 12. References

### LAUP Internal Documents

| Document | Description |
|----------|-------------|
| DOC-202  | Config Sync Engine Design — specifies the Config Hub architecture that distributes canonical files; this standard specifies the format of the files being distributed. |
| DOC-209  | ADR-001: Canonical Instruction Schema Format — the architectural decision record that selected the Extended Markdown with YAML Frontmatter (MDC Superset) format; provides the full option analysis and rationale for this standard's format choice. |
| DOC-302  | Adapter Implementation Guide — specifies the implementation requirements for LAUP tool adapters in greater detail than Section 8 of this standard, including per-tool rendering transformation tables. |
| DOC-501  | LAUP Governance Model and RFC Process — defines the RFC process referenced in Section 10.3 of this standard. |

### External Specifications and Resources

| Resource | URL |
|----------|-----|
| CommonMark Specification (0.31.2) | https://spec.commonmark.org/0.31.2/ |
| JSON Schema Specification (2020-12) | https://json-schema.org/specification |
| Cursor MDC Format Documentation | https://docs.cursor.com/context/rules |
| RFC 2119 — Key Words for Use in RFCs | https://www.rfc-editor.org/rfc/rfc2119 |
| Semantic Versioning 2.0.0 | https://semver.org |
| YAML 1.2 Specification | https://yaml.org/spec/1.2.2/ |
| `gray-matter` (Node.js frontmatter parser) | https://github.com/jonschlinkert/gray-matter |
| `python-frontmatter` (Python frontmatter parser) | https://github.com/eyeseast/python-frontmatter |
| SchemaStore (JSON Schema catalog) | https://schemastore.org |
| LAUP Canonical Instruction JSON Schema | https://schemas.laup.dev/canonical-instruction/v1.0.0 |
| `@laup/canonical-parser` (npm) | https://www.npmjs.com/package/@laup/canonical-parser |
| `laup-canonical-parser` (PyPI) | https://pypi.org/project/laup-canonical-parser/ |
| LAUP Standards Issue Tracker | https://github.com/laup-platform/standards/issues |

---

*End of DOC-503 — Canonical Instruction Schema Standard v1.0.0*
