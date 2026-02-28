# DOC-504: Portable Skill Schema Standard — LAUP — LLM Agent Unification Provider

| Field          | Value                                             |
|----------------|---------------------------------------------------|
| Document ID    | DOC-504                                           |
| Standard       | Portable Skill Schema Standard                    |
| Version        | 1.0.0                                             |
| Status         | Production                                        |
| Effective Date | 2025-01-01                                        |
| Authors        | Platform Architecture Team                        |
| Audience       | Tool Vendors, Skill Authors, Implementers, Eng    |
| Classification | Public — Phase 5 Governance                       |
| Issue Tracker  | github.com/laup-platform/standards/issues         |
| Related Docs   | DOC-203, DOC-303, DOC-501, DOC-502, DOC-503       |

---

## Table of Contents

1. [Abstract](#1-abstract)
2. [Status of This Document](#2-status-of-this-document)
3. [Introduction](#3-introduction)
4. [Terminology](#4-terminology)
5. [Skill Document Format](#5-skill-document-format)
6. [Input Definitions](#6-input-definitions)
7. [Template Rendering Rules](#7-template-rendering-rules)
8. [Tool Hints Specification](#8-tool-hints-specification)
9. [Skill Packages](#9-skill-packages)
10. [Versioning and Compatibility](#10-versioning-and-compatibility)
11. [Adapter Rendering Requirements](#11-adapter-rendering-requirements)
12. [Complete Reference Example](#12-complete-reference-example)
13. [References](#13-references)

---

## 1. Abstract

The LAUP Portable Skill Schema Standard (PSSS) defines a tool-agnostic YAML document format for encoding AI coding tool skills — parameterized prompt templates, slash commands, and agent workflows — in a single, canonical representation that any conformant LAUP adapter can render to the tool's native invocation form. The standard exists to solve the Skill Lock-in problem: as of 2025, each of the nine AI coding tools integrated with the LLM Agent Unification Provider stores its skills, slash commands, and prompt templates in a proprietary, incompatible format. A slash command authored for Cursor cannot be imported by Claude Code; an Aider workflow cannot be transferred to Continue.dev; a GitHub Copilot prompt template has no portable representation that Windsurf can consume. The Portable Skill Schema Standard resolves this fragmentation by providing a common interchange format with formally specified input typing, template rendering rules, per-tool rendering overrides (tool hints), and package bundling conventions. Conformance to this standard enables skill authors to write a skill once and publish it to the LAUP Skill Library, where any conformant adapter can retrieve, validate, render, and inject it into its target tool's native interface without loss of intent, without manual reformatting, and without requiring the skill author to have any knowledge of the target tool's native format.

---

## 2. Status of This Document

This document specifies the LAUP Portable Skill Schema Standard (PSSS) version 1.0.0. It is in **Production** status, effective 2025-01-01. This document supersedes all prior draft and pre-release specifications of the Portable Skill Schema. Implementations conforming to this document are considered production-ready and eligible for submission to the LAUP Skill Library.

Please report errors, ambiguities, or implementation issues to the LAUP standards issue tracker at [github.com/laup-platform/standards/issues](https://github.com/laup-platform/standards/issues). Tag issues with the label `doc-504`.

Changes to this specification follow the RFC process defined in DOC-501 (Governance Model). A new major version of this specification is required for any change that is incompatible with previously conformant skill documents. Minor versions may add new optional fields or clarify normative language without invalidating existing conformant documents.

---

## 3. Introduction

### 3.1 The Skill Lock-in Problem

Every AI coding tool in the LAUP ecosystem provides a mechanism by which developers can define reusable, parameterized prompt templates — capabilities that the tool's documentation variously calls skills, slash commands, prompt templates, snippets, or workflows. These mechanisms exist to encode expert knowledge about a project, a codebase, a domain, or a process into a repeatable, invocable unit that any team member can trigger without needing to reconstruct the underlying prompt from scratch. They are among the highest-leverage features available in AI coding tools, because they convert ad hoc prompting into reproducible, shareable engineering assets.

The problem is that each of the nine AI coding tools in the LAUP ecosystem encodes these assets in an incompatible native format:

| Tool           | Native Skill / Command Format                          | Storage Location                          |
|----------------|--------------------------------------------------------|-------------------------------------------|
| Claude Code    | Slash commands in `CLAUDE.md` (Markdown prose)         | `CLAUDE.md` at project root               |
| GitHub Copilot | Prompt files (`.prompt.md`) and extension commands     | `.github/prompts/*.prompt.md`             |
| Gemini CLI     | Custom commands in `GEMINI.md` (Markdown prose)        | `GEMINI.md` at project root               |
| OpenCode       | Slash commands embedded in `opencode.md`               | `opencode.md` at project root             |
| Cursor         | Composer commands and `.mdc` rule files                | `.cursor/rules/*.mdc`                     |
| Windsurf       | Cascade commands and flow templates                    | `.windsurfrules` + Windsurf-specific JSON |
| Aider          | Custom `/commands` via Python entry points             | `.aider.conf.yml` + Python modules        |
| Continue.dev   | Custom slash commands in config                        | `.continue/config.json` (`slashCommands`) |
| Devin          | Playbooks and task templates                           | UI-managed Knowledge Base entries         |

The incompatibility operates at every level: the schema for defining a skill, the mechanism for declaring typed parameters, the syntax for conditional rendering, and the injection point through which the rendered output reaches the model. A skill written as a Continue.dev slash command in `.continue/config.json` requires a complete reimplementation to work as a Cursor Composer command. A Cursor `.mdc` rule file with YAML frontmatter cannot be directly imported by Aider. There is no shared registry, no shared schema, and no portable representation.

This fragmentation imposes three concrete costs on development teams:

1. **Duplication of authoring effort.** A team using three AI tools must author the same skill three times, each time in a different format and with a different toolchain.
2. **Drift between tool-specific implementations.** When a skill is improved in one tool's native format, the other implementations do not receive the update. Over time, the same conceptual skill diverges into a set of inconsistent tool-specific variants.
3. **Loss of institutional knowledge on tool transition.** When a team migrates from one AI tool to another, the entire skill library accumulated under the old tool's format is not transferable. Engineering investment in prompt engineering is tied to the tool, not the team.

### 3.2 Design Goals

The Portable Skill Schema Standard is designed to satisfy four goals.

**Portability.** A skill document conforming to this standard MUST be renderable by any conformant LAUP adapter to that adapter's native tool format without modification by the skill author. The skill author declares intent; the adapter is responsible for rendering.

**Type Safety.** Skill inputs MUST be typed, and adapters MUST validate input values against their declared types and constraints before rendering. Type errors MUST produce descriptive failure messages that allow the invoking user or system to correct the input without examining the skill source.

**Composability.** Skill packages MUST be expressible as collections of individual skills with declared inter-package dependencies. A skill in one package MUST be able to be used as a component in a skill in another package through the package dependency mechanism.

**Backward Compatibility.** A conformant adapter MUST be able to load and render a skill whose MAJOR version matches the MAJOR version the adapter was compiled against, regardless of the MINOR or PATCH version. Breaking changes to skills MUST be expressed as a new MAJOR version rather than an in-place modification to an existing published version.

### 3.3 Relationship to Other LAUP Documents

This standard is one of three documents that together define the complete LAUP skill system.

**DOC-203 (Skill Library Design)** defines the server-side Skill Library service: the storage model, the publishing API, the search and discovery mechanisms, the access control model, and the version retention policy. DOC-203 is the authoritative reference for how skills are stored and retrieved; this document is the authoritative reference for what a valid skill document looks like and how it is rendered.

**DOC-303 (Skill Authoring Guide)** is the practitioner's guide to writing skills conforming to this standard. It provides annotated examples, authoring anti-patterns, guidance on choosing input types, and tool-specific authoring tips. DOC-303 is non-normative; in any conflict with this document, this document prevails.

**DOC-502 (Vendor Standards)** defines the broader conformance requirements for tool adapters, including the skill rendering interface as one component of the larger adapter interface. DOC-502's adapter certification requirements include conformance to the rendering requirements in Section 11 of this document.

---

## 4. Terminology

### 4.1 RFC 2119 Normative Language

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in RFC 2119 (BCP 14). These terms appear in uppercase throughout this document when they are used in their normative RFC 2119 sense. Lowercase uses of these words carry their ordinary English meaning.

### 4.2 Definitions

**Skill.** A Skill is a single portable prompt template document conforming to the schema defined in Section 5 of this document. A skill encodes a parameterized, reusable AI coding task in a tool-agnostic representation. The term "skill" is used throughout this document as a synonym for "portable skill document."

**Skill Package.** A Skill Package is a collection of one or more skills bundled with a `package.yaml` manifest file and distributed as a `.laup-skills` archive. Skill packages are the unit of publishing and dependency declaration in the LAUP Skill Library.

**Skill Identifier.** A Skill Identifier is the globally unique `id` field of a skill document. Skill identifiers use reverse-domain notation (e.g., `com.example.write-unit-test`) to ensure global uniqueness without a central registry of short names. Skill identifiers MUST be stable across all versions of a skill; a change to the `id` field constitutes a new skill, not a new version.

**Skill Version.** A Skill Version is the semver string in the `version` field of a skill document. Skill versions follow Semantic Versioning 2.0.0 (semver.org). The combination of a Skill Identifier and a Skill Version uniquely identifies a specific skill document in the LAUP Skill Library.

**Input.** An Input is a typed, named parameter declared in the `inputs` array of a skill document. Inputs are the mechanism through which a skill's invoking context — a user, an IDE command, an agent loop — supplies runtime values that are substituted into the skill's template before rendering.

**Template.** A Template is the `template` field of a skill document: the default rendering string that, after variable substitution, produces the prompt text or configuration fragment that is injected into the target tool. Templates use Handlebars-compatible syntax for variable substitution, conditional blocks, and iteration.

**Tool Hint.** A Tool Hint is an entry in the `tool_hints` map of a skill document that provides a tool-specific rendering string or rendering configuration object for a specific target tool. Tool hints allow skill authors to optimize a skill's rendering for a particular tool's interface while preserving a universal default template for all other tools.

**Renderer.** A Renderer is the component within a LAUP adapter responsible for accepting a skill document, a set of input values, and a render context, and producing a rendered skill output suitable for injection into the target tool. The rendering interface that renderers MUST implement is defined in Section 11.

**Capability.** A Capability is a named feature string that a tool or adapter may or may not support. Skills declare their required capabilities in the `required_capabilities` field. Tools that do not support all of a skill's required capabilities MUST NOT attempt to render that skill; they SHOULD surface a descriptive error to the user listing the unsupported capabilities.

**Scope.** Scope defines the visibility and accessibility of a skill within the LAUP platform. The four scopes defined by this standard are `public` (visible to all LAUP users), `org` (visible within the publishing organization), `team` (visible to a designated team within an organization), and `private` (visible only to the publishing user).

**Portable Skill.** A Portable Skill is a skill document that (a) conforms to the schema defined in Section 5 of this document, (b) passes validation against the JSON Schema provided in Section 5, and (c) has been published to, or is being evaluated for publication to, the LAUP Skill Library. All skill documents conforming to this standard are portable skills by definition; the adjective "portable" emphasizes the contrast with tool-native skill formats.

---

## 5. Skill Document Format

### 5.1 File Format and Encoding

A portable skill document is a YAML 1.2 document stored in a file with the `.skill.yaml` extension. Files MUST be encoded in UTF-8. Files MUST NOT include a byte order mark (BOM). YAML multi-document syntax (documents separated by `---`) MUST NOT be used; each `.skill.yaml` file contains exactly one skill document.

### 5.2 Top-Level Field Reference

The following fields constitute the complete schema of a portable skill document.

#### `id` (required)

A globally unique skill identifier using reverse-domain notation. The identifier MUST match the regular expression `^[a-z0-9]([a-z0-9-]*[a-z0-9])?(\.[a-z0-9]([a-z0-9-]*[a-z0-9])?)*$`. The identifier MUST remain stable across all published versions of the skill. A change to the `id` field constitutes a new, distinct skill.

#### `name` (required)

A human-readable display name for the skill. The name MUST be a non-empty string of no more than 128 characters. The name SHOULD be concise and actionable (e.g., "Write Unit Test", "Generate API Documentation"). The name is the primary label displayed in tool UIs and skill library search results.

#### `version` (required)

A Semantic Versioning 2.0.0 version string (e.g., `1.0.0`, `2.3.1-beta.1`). The version MUST match the regular expression `^(0|[1-9]\d*)\.(0|[1-9]\d*)\.(0|[1-9]\d*)(?:-((?:0|[1-9]\d*|\d*[a-zA-Z-][0-9a-zA-Z-]*)(?:\.(?:0|[1-9]\d*|\d*[a-zA-Z-][0-9a-zA-Z-]*))*))?(?:\+([0-9a-zA-Z-]+(?:\.[0-9a-zA-Z-]+)*))?$`. Pre-release versions (those with a pre-release label) MUST NOT be published to the LAUP Skill Library as stable releases.

#### `description` (required)

A one-sentence description of what the skill does. The description MUST be a non-empty string of no more than 512 characters. The description SHOULD be written as a single imperative sentence beginning with a verb (e.g., "Generates a comprehensive unit test file for a given source file and test framework."). The description appears in skill library search results and tool UI tooltips.

#### `category` (required)

The functional category of the skill. The value MUST be one of the following enumerated strings:

| Category Value | Description |
| --- | --- |
| `code-generation` | Skills that produce new source code from a specification |
| `code-review` | Skills that analyze existing code and produce review output |
| `refactoring` | Skills that transform existing code structure |
| `testing` | Skills that generate or improve test coverage |
| `documentation` | Skills that generate inline or external documentation |
| `debugging` | Skills that diagnose and fix errors or unexpected behavior |
| `security` | Skills that identify or remediate security vulnerabilities |
| `infrastructure` | Skills related to CI/CD, IaC, containerization, and ops |
| `workflow` | Skills that orchestrate multi-step agent workflows |
| `custom` | Skills that do not fit any of the above categories |

#### `tags` (optional)

An array of lowercase, hyphen-delimited string tags. Each tag MUST match the regular expression `^[a-z0-9][a-z0-9-]*[a-z0-9]$` and MUST NOT exceed 64 characters. The array MUST NOT contain duplicate values. Tags are used for secondary filtering and discovery in the LAUP Skill Library.

#### `visibility` (required)

The access scope of the skill. The value MUST be one of `public`, `org`, `team`, or `private`. Visibility controls which LAUP users and adapters may retrieve and render the skill. The semantics of each value are defined in the LAUP Skill Library service specification (DOC-203).

#### `required_capabilities` (optional)

An array of capability strings identifying features that the target tool must support to render the skill. Each capability string MUST be one of the capability identifiers defined in the LAUP capability registry (maintained alongside the tool ID registry referenced in DOC-503). Well-known capability strings include:

| Capability String | Meaning                                                          |
|-------------------|------------------------------------------------------------------|
| `mcp`             | Tool must support MCP (Model Context Protocol) server invocation |
| `tool-use`        | Tool must support structured tool/function calling               |
| `file-system`     | Tool must be able to read from and write to the file system      |
| `image-input`     | Tool must accept image inputs in context                         |
| `multi-agent`     | Tool must support spawning or coordinating sub-agents            |
| `streaming`       | Tool must support streaming output                               |
| `web-search`      | Tool must support web search tool invocation                     |

If `required_capabilities` is omitted or empty, the skill is assumed to require no special capabilities beyond basic prompt completion.

#### `inputs` (optional)

An array of input definition objects. The schema for each input definition is specified in full in Section 6. If omitted, the skill accepts no inputs and the template MUST NOT contain any `{{variable}}` tokens referring to inputs.

#### `template` (required)

The default rendering template for the skill. The template MUST be a non-empty string and MUST NOT exceed 32,768 characters (32 KiB) before input substitution. The template uses Handlebars-compatible syntax as defined in Section 7. When no tool hint is available for the target tool, renderers MUST use this template.

#### `tool_hints` (optional)

A map of tool ID strings to tool-specific rendering overrides. Valid tool ID keys are defined in the LAUP tool ID registry (the same registry referenced in DOC-503). The schema and semantics of tool hint values are defined in full in Section 8.

#### `deprecated` (optional)

A boolean field. When set to `true`, the skill is marked as deprecated. Adapters SHOULD surface a deprecation warning to the user when loading a deprecated skill. Deprecated skills MUST declare a `deprecation_message` field. Skills MUST NOT be deleted from the LAUP Skill Library unless the deletion has been approved by the Platform Steering Committee (PSC) as defined in DOC-501.

#### `deprecation_message` (optional)

A human-readable string explaining why the skill is deprecated and what users should use instead. MUST be present when `deprecated` is `true`. MUST NOT exceed 1,024 characters.

#### `metadata` (optional)

An object containing additional descriptive metadata about the skill. The metadata object schema is defined below. All metadata fields are optional within the object; the object itself may be omitted entirely.

- `author`: A string identifying the skill author (a personal name, a team name, or an organization name).
- `license`: An SPDX license identifier string (e.g., `MIT`, `Apache-2.0`, `CC-BY-4.0`).
- `documentation_url`: A URL string pointing to additional documentation for the skill.
- `created_at`: An ISO 8601 date-time string recording when the skill was first authored.
- `updated_at`: An ISO 8601 date-time string recording when the skill was most recently modified.
- `homepage_url`: A URL string for the skill's homepage, repository, or project page.

### 5.3 JSON Schema

The following JSON Schema 2020-12 document is the normative schema for portable skill documents. Conformant implementations MUST validate skill documents against this schema before accepting them as valid portable skills. Schema validation is a necessary but not sufficient condition for conformance; additional normative requirements defined in this document (such as template length limits and the referential integrity of `{{variable}}` tokens to declared inputs) are not fully expressible in JSON Schema and MUST be enforced by the implementing validator.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://schemas.laup-platform.dev/portable-skill/v1.0.0/skill.schema.json",
  "title": "LAUP Portable Skill Schema",
  "description": "JSON Schema 2020-12 for a LAUP Portable Skill document (DOC-504 v1.0.0).",
  "type": "object",
  "required": ["id", "name", "version", "description", "category", "visibility", "template"],
  "additionalProperties": false,
  "properties": {
    "id": {
      "type": "string",
      "description": "Globally unique reverse-domain skill identifier.",
      "pattern": "^[a-z0-9]([a-z0-9-]*[a-z0-9])?(\\.[a-z0-9]([a-z0-9-]*[a-z0-9])?)*$",
      "minLength": 3,
      "maxLength": 256
    },
    "name": {
      "type": "string",
      "description": "Human-readable display name for the skill.",
      "minLength": 1,
      "maxLength": 128
    },
    "version": {
      "type": "string",
      "description": "Semantic Versioning 2.0.0 version string.",
      "pattern": "^(0|[1-9]\\d*)\\.(0|[1-9]\\d*)\\.(0|[1-9]\\d*)(?:-((?:0|[1-9]\\d*|\\d*[a-zA-Z-][0-9a-zA-Z-]*)(?:\\.(?:0|[1-9]\\d*|\\d*[a-zA-Z-][0-9a-zA-Z-]*))*))?(?:\\+([0-9a-zA-Z-]+(?:\\.[0-9a-zA-Z-]+)*))?$"
    },
    "description": {
      "type": "string",
      "description": "One-sentence description of what the skill does.",
      "minLength": 1,
      "maxLength": 512
    },
    "category": {
      "type": "string",
      "description": "Functional category of the skill.",
      "enum": [
        "code-generation",
        "code-review",
        "refactoring",
        "testing",
        "documentation",
        "debugging",
        "security",
        "infrastructure",
        "workflow",
        "custom"
      ]
    },
    "tags": {
      "type": "array",
      "description": "Optional array of lowercase hyphen-delimited tag strings.",
      "items": {
        "type": "string",
        "pattern": "^[a-z0-9][a-z0-9-]*[a-z0-9]$",
        "maxLength": 64
      },
      "uniqueItems": true,
      "maxItems": 32
    },
    "visibility": {
      "type": "string",
      "description": "Access scope of the skill.",
      "enum": ["public", "org", "team", "private"]
    },
    "required_capabilities": {
      "type": "array",
      "description": "Capability strings that the target tool must support to render this skill.",
      "items": {
        "type": "string",
        "minLength": 1,
        "maxLength": 64
      },
      "uniqueItems": true
    },
    "inputs": {
      "type": "array",
      "description": "Array of typed input parameter definitions.",
      "items": {
        "$ref": "#/$defs/InputDefinition"
      }
    },
    "template": {
      "type": "string",
      "description": "Default Handlebars-compatible rendering template.",
      "minLength": 1,
      "maxLength": 32768
    },
    "tool_hints": {
      "type": "object",
      "description": "Map of tool IDs to tool-specific rendering overrides.",
      "additionalProperties": {
        "oneOf": [
          {
            "type": "string",
            "description": "Alternate rendering template string for this tool.",
            "minLength": 1,
            "maxLength": 32768
          },
          {
            "$ref": "#/$defs/ToolHintObject"
          }
        ]
      }
    },
    "deprecated": {
      "type": "boolean",
      "description": "When true, this skill is deprecated. Must accompany deprecation_message.",
      "default": false
    },
    "deprecation_message": {
      "type": "string",
      "description": "Human-readable deprecation explanation and migration guidance.",
      "minLength": 1,
      "maxLength": 1024
    },
    "metadata": {
      "$ref": "#/$defs/SkillMetadata"
    }
  },
  "if": {
    "properties": { "deprecated": { "const": true } }
  },
  "then": {
    "required": ["deprecation_message"]
  },
  "$defs": {
    "InputDefinition": {
      "type": "object",
      "required": ["name", "type", "description"],
      "additionalProperties": false,
      "properties": {
        "name": {
          "type": "string",
          "description": "The template variable name for this input. Must be unique within the skill.",
          "pattern": "^[a-zA-Z_][a-zA-Z0-9_]*$",
          "minLength": 1,
          "maxLength": 64
        },
        "type": {
          "type": "string",
          "description": "The data type of this input.",
          "enum": ["string", "number", "boolean", "enum", "file-path", "code-snippet"]
        },
        "description": {
          "type": "string",
          "description": "Human-readable description of what this input represents.",
          "minLength": 1,
          "maxLength": 256
        },
        "required": {
          "type": "boolean",
          "description": "Whether this input must be provided at render time.",
          "default": false
        },
        "default": {
          "description": "Default value used when the input is not required and not provided.",
          "oneOf": [
            { "type": "string" },
            { "type": "number" },
            { "type": "boolean" }
          ]
        },
        "validation": {
          "$ref": "#/$defs/InputValidation"
        },
        "ui_label": {
          "type": "string",
          "description": "Optional label for this input as displayed in tool UIs.",
          "maxLength": 128
        },
        "ui_placeholder": {
          "type": "string",
          "description": "Optional placeholder text for UI input fields.",
          "maxLength": 256
        }
      }
    },
    "InputValidation": {
      "type": "object",
      "additionalProperties": false,
      "description": "Type-specific validation constraints for an input.",
      "properties": {
        "pattern": {
          "type": "string",
          "description": "For type=string: a regex pattern the value must match."
        },
        "min_length": {
          "type": "integer",
          "description": "For type=string: minimum string length.",
          "minimum": 0
        },
        "max_length": {
          "type": "integer",
          "description": "For type=string: maximum string length.",
          "minimum": 1
        },
        "min": {
          "type": "number",
          "description": "For type=number: minimum numeric value (inclusive)."
        },
        "max": {
          "type": "number",
          "description": "For type=number: maximum numeric value (inclusive)."
        },
        "values": {
          "type": "array",
          "description": "For type=enum: the exhaustive list of allowed values.",
          "items": { "type": "string" },
          "minItems": 1,
          "uniqueItems": true
        },
        "allowed_extensions": {
          "type": "array",
          "description": "For type=file-path: allowlist of permitted file extensions.",
          "items": {
            "type": "string",
            "pattern": "^\\.[a-zA-Z0-9]+$"
          },
          "uniqueItems": true
        },
        "max_size_bytes": {
          "type": "integer",
          "description": "For type=file-path or type=code-snippet: maximum content size in bytes.",
          "minimum": 1
        },
        "language": {
          "type": "string",
          "description": "For type=code-snippet: expected programming language identifier."
        }
      }
    },
    "ToolHintObject": {
      "type": "object",
      "additionalProperties": false,
      "description": "Structured tool hint object providing a tool-specific rendering override.",
      "properties": {
        "template": {
          "type": "string",
          "description": "Tool-specific rendering template.",
          "minLength": 1,
          "maxLength": 32768
        },
        "format": {
          "type": "string",
          "description": "The output format expected by the target tool.",
          "enum": ["markdown", "yaml", "json", "plain-text"]
        },
        "inject_point": {
          "type": "string",
          "description": "The location in the tool's configuration where the rendered skill is injected.",
          "enum": [
            "system-prompt",
            "slash-commands",
            "keybindings",
            "context-window",
            "custom-instructions",
            "prompt-file",
            "config-json",
            "rules-file",
            "playbook"
          ]
        }
      }
    },
    "SkillMetadata": {
      "type": "object",
      "additionalProperties": false,
      "description": "Optional metadata fields for a portable skill document.",
      "properties": {
        "author": {
          "type": "string",
          "description": "The author of the skill.",
          "maxLength": 256
        },
        "license": {
          "type": "string",
          "description": "SPDX license identifier for the skill.",
          "maxLength": 64
        },
        "documentation_url": {
          "type": "string",
          "description": "URL pointing to additional documentation.",
          "format": "uri"
        },
        "homepage_url": {
          "type": "string",
          "description": "URL for the skill's homepage, repository, or project page.",
          "format": "uri"
        },
        "created_at": {
          "type": "string",
          "description": "ISO 8601 date-time when the skill was first authored.",
          "format": "date-time"
        },
        "updated_at": {
          "type": "string",
          "description": "ISO 8601 date-time when the skill was most recently modified.",
          "format": "date-time"
        }
      }
    }
  }
}
```

---

## 6. Input Definitions

### 6.1 Overview

The `inputs` field of a skill document declares the typed parameters that must or may be supplied when the skill is invoked. Inputs serve two roles simultaneously: they are the mechanism for runtime customization of the template (replacing `{{variable_name}}` tokens with concrete values), and they are the specification that tools and adapters use to render appropriate UI fields, command-line argument parsers, or API input schemas for skill invocation.

Every skill with any `{{variable_name}}` token in its template or in any tool hint template MUST declare a corresponding input with a matching `name`. Renderers MUST reject a skill whose template references a variable name that is not declared in the `inputs` array. The converse is also true: a declared input whose name does not appear in any template or tool hint template SHOULD generate a validation warning, as it represents dead configuration.

### 6.2 Input Types

The `type` field of an input definition MUST be one of the following six values. Adapters and validators MUST enforce the type contract at render time.

#### `string`

A free-form Unicode text value. String inputs SHOULD declare a `description` that conveys format expectations to the human author. String inputs MAY declare `validation.pattern` (a regex that the value must match), `validation.min_length`, and `validation.max_length`. Renderers MUST reject a string input value that fails the declared pattern or length constraints.

#### `number`

A numeric value. Number inputs MAY declare `validation.min` and `validation.max` (both inclusive). If both are present, `min` MUST be less than or equal to `max`. The runtime representation of a number input is a JSON number (IEEE 754 double-precision float). Renderers MUST reject a number input value that falls outside the declared min/max range.

#### `boolean`

A true/false value. Boolean inputs do not support validation constraints beyond the type constraint itself. The runtime representation MUST be the JSON boolean values `true` or `false`. When rendered into a template, boolean inputs are substituted as the strings `"true"` or `"false"` unless a tool hint specifies alternate serialization.

#### `enum`

A string value constrained to one of a finite set of allowed values. Enum inputs MUST declare `validation.values` as a non-empty array of unique string values. Renderers MUST reject any value not present in `validation.values`. Adapters SHOULD render enum inputs as drop-down selectors or radio groups in tool UIs.

#### `file-path`

A path to a file in the project's file system, relative to the project root. File-path inputs MAY declare `validation.allowed_extensions` to restrict which file types are permitted. File-path inputs MAY declare `validation.max_size_bytes` to limit the maximum size of the referenced file's contents. When a file-path input is substituted into a template using the plain `{{input_name}}` token, the substituted value is the file's textual contents read at render time, not the path string itself. Use the `{{input_name.path}}` accessor to substitute the path string only. Renderers MUST validate that the referenced file exists and is readable before rendering.

#### `code-snippet`

A block of source code provided inline at invocation time. Code-snippet inputs MAY declare `validation.language` to indicate the expected programming language. Code-snippet inputs MAY declare `validation.max_size_bytes`. The runtime value is a raw string containing the source code. When rendered into a template, code-snippet values SHOULD be wrapped in a fenced code block unless the surrounding template context already provides appropriate formatting. Adapters SHOULD render code-snippet inputs as multi-line text areas with optional language-aware syntax highlighting in tool UIs.

### 6.3 Input Reference Syntax in Templates

Within a template or tool hint template, an input is referenced by enclosing its `name` in double curly braces: `{{input_name}}`. The following accessor variants are also defined:

| Accessor Syntax           | Meaning                                              |
|---------------------------|------------------------------------------------------|
| `{{input_name}}`          | Substitute the resolved value of the input           |
| `{{input_name.path}}`     | `file-path` only: substitute the path string         |
| `{{input_name.language}}` | `code-snippet` only: substitute the language ID      |

All accessor variants MUST refer to inputs declared in the `inputs` array. Renderers MUST reject a template containing an unrecognized accessor variant for a given input type.

### 6.4 Input Display in Tool UIs

For tools that present a skill invocation UI (a dialog, a command palette input, a sidebar form), adapters SHOULD use the following input field mappings:

- The input's `ui_label` field (if present) MUST be used as the field label. If `ui_label` is absent, the input's `name` field SHOULD be used, formatted as Title Case with underscores replaced by spaces.
- The input's `ui_placeholder` field (if present) MUST be used as the text field placeholder.
- The input's `description` field SHOULD be displayed as a tooltip or inline help text adjacent to the field.
- Required inputs MUST be visually distinguished from optional inputs (e.g., with an asterisk or a "Required" badge).
- `enum` inputs SHOULD be rendered as drop-down selectors with `validation.values` as the option list.
- `boolean` inputs SHOULD be rendered as toggle switches or checkboxes.
- `file-path` inputs SHOULD be rendered with a file browser button that filters by `validation.allowed_extensions` when that constraint is declared.
- `code-snippet` inputs SHOULD be rendered as multi-line text areas, with syntax highlighting if `validation.language` is declared.

### 6.5 Input Validation Requirements

Renderers MUST perform the following validation steps in order before proceeding to template substitution:

1. **Presence check.** For each input with `required: true`, the renderer MUST verify that a value has been provided. If a required input is absent, rendering MUST fail with an error message of the form: `Required input '{{name}}' was not provided for skill '{{skill_id}}'.`

2. **Type check.** The renderer MUST verify that the provided value is compatible with the declared type. Type mismatches MUST produce an error message identifying the input name, the declared type, and the actual value type received.

3. **Constraint check.** The renderer MUST apply all declared `validation` constraints to the provided value and reject values that fail any constraint, with a descriptive error identifying the constraint that was violated.

4. **File access check.** For `file-path` inputs, the renderer MUST verify that the referenced path is readable from the adapter's working directory context and does not resolve to a path outside the project root (path traversal prevention). Any path containing `..` segments that would escape the project root MUST be rejected.

5. **Default substitution.** For inputs with `required: false` that have no provided value, the renderer MUST substitute the `default` value if one is declared. If no default is declared, the renderer MUST apply the missing-optional-input rules defined in Section 7.

---

## 7. Template Rendering Rules

### 7.1 Overview

The template rendering process transforms a skill's `template` string (or a tool-hint-specific template string) into the final rendered output by performing variable substitution, evaluating conditional blocks, and executing iteration blocks. The rendering process uses a Handlebars-compatible syntax. Renderers MUST produce identical output for the same input values and the same template regardless of the adapter implementation or target tool, with the exception of tool-hint overrides as defined in Section 8.

### 7.2 Variable Substitution

Variable substitution is the primary rendering operation. The rules governing substitution are normative.

**Rule 7.2.1 — Required input substitution.** A `{{variable_name}}` token whose name matches a declared input with `required: true` MUST be replaced with the string representation of the provided input value. If the input has not been provided, rendering MUST fail as specified in Section 6.5.

**Rule 7.2.2 — Optional input with default.** A `{{variable_name}}` token whose name matches a declared input with `required: false` and a declared `default` value, and for which no value has been provided at invocation time, MUST be replaced with the string representation of the `default` value.

**Rule 7.2.3 — Optional input without default.** A `{{variable_name}}` token whose name matches a declared input with `required: false` and no `default` value, and for which no value has been provided at invocation time, MUST be removed from the template output entirely. The token MUST be replaced with the empty string. Surrounding whitespace that would produce an awkward blank line in the output SHOULD also be collapsed, but this collapsing behavior is OPTIONAL; the token removal is REQUIRED.

**Rule 7.2.4 — Undefined variable reference.** A `{{variable_name}}` token whose name does not match any declared input MUST cause the renderer to fail with an error message identifying the unknown variable name and the skill ID. Renderers MUST NOT silently produce output containing unresolved tokens.

**Rule 7.2.5 — Case sensitivity.** Variable names are case-sensitive. `{{FileName}}` and `{{filename}}` are distinct tokens referring to distinct inputs.

### 7.3 Conditional Blocks

Conditional blocks allow sections of the template to be included or excluded based on whether an input value is truthy. The syntax is Handlebars-compatible.

**Opening tag:** `{{#if variable_name}}`
**Closing tag:** `{{/if}}`
**Else tag (optional):** `{{else}}`

A conditional block MUST evaluate the named variable as a boolean using the following truthiness rules:

| Value                          | Truthiness |
|--------------------------------|------------|
| Boolean `true`                 | Truthy     |
| Boolean `false`                | Falsy      |
| Non-empty string               | Truthy     |
| Empty string `""`              | Falsy      |
| Number `0`                     | Falsy      |
| Any non-zero number            | Truthy     |
| Input not provided, no default | Falsy      |

Conditional blocks MAY be nested. Renderers MUST correctly resolve nested conditional blocks without flattening or short-circuiting the inner conditions.

**Example:**

```handlebars
{{#if include_examples}}
## Examples
{{examples}}
{{else}}
No examples provided.
{{/if}}
```

### 7.4 Iteration Blocks

Iteration blocks allow sections of the template to be repeated once per element of a list-valued input. The syntax is Handlebars-compatible.

**Opening tag:** `{{#each variable_name}}`
**Closing tag:** `{{/each}}`
**Current element accessor:** `{{this}}`
**Zero-based index accessor:** `{{@index}}`
**One-based index accessor:** `{{@number}}` (defined as `@index + 1`)

List-valued inputs are declared with type `string`. The input value MUST be provided as a newline-delimited string, where each line is one list element. Renderers MUST split the input value on newline characters (`\n`) before iteration. Empty lines resulting from splitting MUST be skipped.

**Example:**

```handlebars
Review the following files:
{{#each files}}
{{@number}}. {{this}}
{{/each}}
```

For an input `files` with value `"src/auth.ts\nsrc/session.ts\nsrc/user.ts"`, this renders as:

```text
Review the following files:
1. src/auth.ts
2. src/session.ts
3. src/user.ts
```

### 7.5 Escaping

**Rule 7.5.1 — No automatic HTML or Markdown escaping.** Templates are trusted content authored by the skill author. Renderers MUST NOT automatically escape HTML entities, Markdown special characters, or any other character sequences in the substituted values. If a skill requires escaped output, the skill author is responsible for designing the template accordingly.

**Rule 7.5.2 — Literal curly braces.** To include a literal `{{` or `}}` in the rendered output (i.e., to prevent interpretation as a template token), the author MUST use the escape sequences `\{{` and `\}}` respectively. Renderers MUST replace `\{{` with `{{` and `\}}` with `}}` after all other substitution processing is complete.

### 7.6 Template Length Limits

**Rule 7.6.1 — Pre-substitution limit.** A template string (including the default template and all tool hint templates) MUST NOT exceed 32,768 characters (32 KiB) before input substitution. Validators MUST reject skill documents containing templates that exceed this limit.

**Rule 7.6.2 — Post-substitution advisory limit.** After input substitution, the rendered output SHOULD NOT exceed 131,072 characters (128 KiB). Renderers SHOULD emit a warning when post-substitution output exceeds this limit, but MUST NOT automatically truncate the output. It is the responsibility of the invoking tool adapter to enforce any model context limits applicable to the target tool.

### 7.7 Rendering Failure Behavior

When rendering fails due to any normative violation — a missing required input, a type mismatch, a constraint violation, a missing file, or an undefined variable reference — the renderer MUST:

1. Produce no output. A partial or truncated rendered output MUST NOT be returned.
2. Return a structured error containing: the skill ID, the skill version, the error type (one of: `missing-required-input`, `type-mismatch`, `constraint-violation`, `file-not-found`, `undefined-variable`), a human-readable message, and the name of the input or variable that caused the failure.
3. Log the error at the ERROR level in the adapter's logging system.

---

## 8. Tool Hints Specification

### 8.1 Overview

The `tool_hints` field of a skill document allows a skill author to provide tool-specific rendering overrides that produce output better suited to a particular target tool's native interface. Tool hints are the mechanism by which a single portable skill can produce a Cursor `.mdc` rule fragment for Cursor, a JSON slash command object for Continue.dev, and a Markdown prose section for Claude Code — all from the same canonical skill document.

Tool hints are entirely optional. A skill without `tool_hints` is fully conformant and renderable by all conformant adapters; those adapters will use the default `template`. Tool hints are a quality-of-experience improvement, not a correctness requirement. A skill author SHOULD add tool hints when the default template would produce a rendering that is awkward or suboptimal in a particular target tool's native format.

### 8.2 Tool Hint Key Requirements

The keys of the `tool_hints` map MUST be valid tool ID strings from the LAUP tool ID registry. The LAUP tool ID registry is the same registry referenced in DOC-503 (Canonical Instruction Schema Standard). As of this document's effective date, the registered tool IDs are:

| Tool ID          | Tool Name      |
|------------------|----------------|
| `claude-code`    | Claude Code    |
| `github-copilot` | GitHub Copilot |
| `gemini-cli`     | Gemini CLI     |
| `opencode`       | OpenCode       |
| `cursor`         | Cursor         |
| `windsurf`       | Windsurf       |
| `aider`          | Aider          |
| `continue-dev`   | Continue.dev   |
| `devin`          | Devin          |

Adapters MUST silently ignore tool hint keys that are not recognized as registered tool IDs. This ensures forward compatibility as new tools are added to the registry.

### 8.3 Tool Hint Value Forms

A tool hint value MUST be one of two forms.

**String form.** A plain string is treated as an alternate rendering template for the target tool. All rendering rules defined in Section 7 apply to this string exactly as they apply to the default `template`. The string form is appropriate when the only difference between the tool-specific rendering and the default rendering is the template text itself.

**Object form.** An object with the following fields:

- `template` (optional): An alternate rendering template string. If omitted, the default `template` is used for rendering.
- `format` (optional): The output format expected by the target tool. MUST be one of `markdown`, `yaml`, `json`, or `plain-text`. If omitted, no format constraint is applied.
- `inject_point` (optional): The location in the tool's configuration or runtime where the rendered output is injected. MUST be one of the values in the inject point registry defined in Section 8.4.

Tool hint objects MUST NOT require any field to be present; all fields are individually optional. An empty object `{}` is a valid tool hint object, though it provides no override over the default rendering. Renderers MUST treat absent fields in a tool hint object as falling back to the default behavior for that field.

### 8.4 Inject Point Registry

The following table defines the valid `inject_point` values and which tools support each injection point.

| Inject Point Value    | Description                                                                     | Supported Tools                                     |
|-----------------------|---------------------------------------------------------------------------------|-----------------------------------------------------|
| `system-prompt`       | Injected into the model's system prompt at invocation time                      | `claude-code`, `gemini-cli`, `opencode`, `windsurf` |
| `slash-commands`      | Registered as a named slash command in the tool's command palette               | `claude-code`, `opencode`, `continue-dev`, `cursor` |
| `keybindings`         | Bound to a keyboard shortcut                                                    | `cursor`, `windsurf`                                |
| `context-window`      | Prepended to the context window at the start of each model invocation           | `claude-code`, `gemini-cli`, `cursor`, `windsurf`   |
| `custom-instructions` | Added to the tool's persistent custom instructions or background context        | `github-copilot`, `windsurf`, `cursor`              |
| `prompt-file`         | Written as a named prompt file in the tool's prompt file directory              | `github-copilot`                                    |
| `config-json`         | Injected as a structured entry into the tool's JSON configuration file          | `continue-dev`, `aider`                             |
| `rules-file`          | Written as a `.mdc` rule entry in the tool's rules directory                    | `cursor`                                            |
| `playbook`            | Published as a named playbook or knowledge base entry                           | `devin`                                             |

### 8.5 Fallback Behavior

**Rule 8.5.1 — No matching hint.** If the target adapter's tool ID does not appear as a key in the `tool_hints` map, the renderer MUST fall back to the default `template`. The renderer MUST NOT fail simply because no tool hint is present for the target tool.

**Rule 8.5.2 — Partial hint object.** When the tool hint value is an object form, fields absent from the object MUST fall back to their defaults: the skill's default `template` for the `template` field, no format constraint for the `format` field, and no inject point specification for the `inject_point` field.

**Rule 8.5.3 — Empty hint string.** An empty string (`""`) as a tool hint value MUST be treated as a rendering error. Renderers MUST reject empty tool hint strings with an error message identifying the tool ID and skill ID.

### 8.6 Inject Point Reporting

Adapters SHOULD include the resolved `inject_point` value in the metadata of the rendered skill output, as specified in the `RenderedSkill` interface in Section 11. This allows orchestration layers to route the rendered output to the correct injection mechanism without requiring re-examination of the skill document.

---

## 9. Skill Packages

### 9.1 Overview

A skill package is the unit of distribution for portable skills. A package bundles one or more skill documents together with a `package.yaml` manifest file, declares inter-package dependencies, and is distributed as a `.laup-skills` archive. The LAUP Skill Library indexes skills at the package level; individual skills are retrieved and resolved through their containing package.

Packaging is OPTIONAL for development and local use: a single `.skill.yaml` file may be loaded and rendered by a conformant adapter without being bundled into a package. Packaging is REQUIRED for publication to the LAUP Skill Library.

### 9.2 Package Directory Structure

A skill package on disk MUST conform to the following directory layout before archiving:

```text
my-package/
├── package.yaml           # Required: package manifest
├── skills/
│   ├── write-unit-test.skill.yaml
│   ├── review-pr.skill.yaml
│   └── generate-docs.skill.yaml
└── README.md              # Optional: human-readable package documentation
```

The `skills/` directory MUST contain all skill files referenced in the `package.yaml` manifest's `skills` array. Skill files MAY be organized into subdirectories within `skills/`; the `skills` array in `package.yaml` MUST include the relative path from the package root for any skill file in a subdirectory.

### 9.3 Archive Format

A skill package MUST be distributed as a `.laup-skills` file. The `.laup-skills` format is a ZIP archive (PKZIP-compatible, deflate compression) containing the package directory structure as described above. The archive MUST include the `package.yaml` file at the root of the archive (not in a subdirectory). Archive creation tools MUST preserve file encoding (UTF-8 for all text files).

### 9.4 The `package.yaml` Manifest

The `package.yaml` manifest file is a YAML 1.2 document that describes the package and its contents. The manifest MUST be present at the root of the package directory and at the root of the `.laup-skills` archive.

#### `package.yaml` Field Reference

**`id`** (required): A globally unique package identifier using the same reverse-domain notation as skill IDs (e.g., `com.example.testing-skills`). Package IDs MUST be distinct from the skill IDs they contain.

**`name`** (required): A human-readable display name for the package.

**`version`** (required): A semver string following the same rules as skill versions. The package version is independent of the versions of the skills it contains.

**`description`** (required): A one-sentence description of the package's purpose and contents.

**`visibility`** (required): Package-level visibility. Uses the same four values as skill-level visibility. The package visibility MUST be at least as permissive as the most permissive skill it contains. A `private` package MUST NOT contain `public` skills.

**`skills`** (required): An array of skill file reference objects. Each object specifies the path to a skill file within the package and MUST include a `path` field (string: relative path from the package root, beginning with `skills/`) and MAY include an `alias` field (string: an alternate short name for the skill within this package's namespace).

**`dependencies`** (optional): An array of package dependency declarations. Each dependency specifies another package that must be available in the LAUP Skill Library for this package to be installed. Each dependency object has the following fields:

- `id` (required): The package ID of the dependency.
- `version_range` (required): A semver range string (compatible with node-semver range syntax) specifying which versions of the dependency are acceptable.
- `optional` (optional): A boolean indicating whether absence of the dependency causes a hard installation failure. Defaults to `false`.

**`metadata`** (optional): An object containing package-level metadata with the same field structure as the skill-level `metadata` object defined in Section 5.

**`homepage_url`** (optional): A URL string for the package's homepage, repository, or documentation site.

**`keywords`** (optional): An array of keyword strings for package-level search and discovery.

### 9.5 Package JSON Schema

The following JSON Schema 2020-12 document is the normative schema for `package.yaml` manifests.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://schemas.laup-platform.dev/portable-skill/v1.0.0/package.schema.json",
  "title": "LAUP Skill Package Manifest Schema",
  "description": "JSON Schema 2020-12 for a LAUP Skill Package manifest (package.yaml). DOC-504 v1.0.0.",
  "type": "object",
  "required": ["id", "name", "version", "description", "skills", "visibility"],
  "additionalProperties": false,
  "properties": {
    "id": {
      "type": "string",
      "description": "Globally unique reverse-domain package identifier.",
      "pattern": "^[a-z0-9]([a-z0-9-]*[a-z0-9])?(\\.[a-z0-9]([a-z0-9-]*[a-z0-9])?)*$",
      "minLength": 3,
      "maxLength": 256
    },
    "name": {
      "type": "string",
      "description": "Human-readable display name for the package.",
      "minLength": 1,
      "maxLength": 128
    },
    "version": {
      "type": "string",
      "description": "Semantic Versioning 2.0.0 version string for the package.",
      "pattern": "^(0|[1-9]\\d*)\\.(0|[1-9]\\d*)\\.(0|[1-9]\\d*)(?:-((?:0|[1-9]\\d*|\\d*[a-zA-Z-][0-9a-zA-Z-]*)(?:\\.(?:0|[1-9]\\d*|\\d*[a-zA-Z-][0-9a-zA-Z-]*))*))?(?:\\+([0-9a-zA-Z-]+(?:\\.[0-9a-zA-Z-]+)*))?$"
    },
    "description": {
      "type": "string",
      "description": "One-sentence description of the package's purpose.",
      "minLength": 1,
      "maxLength": 512
    },
    "visibility": {
      "type": "string",
      "description": "Access scope of the package.",
      "enum": ["public", "org", "team", "private"]
    },
    "skills": {
      "type": "array",
      "description": "Array of skill file references included in this package.",
      "minItems": 1,
      "items": {
        "$ref": "#/$defs/SkillFileReference"
      }
    },
    "dependencies": {
      "type": "array",
      "description": "Array of other packages that this package depends on.",
      "items": {
        "$ref": "#/$defs/PackageDependency"
      }
    },
    "metadata": {
      "$ref": "#/$defs/PackageMetadata"
    },
    "homepage_url": {
      "type": "string",
      "description": "URL for the package's homepage, repository, or documentation.",
      "format": "uri"
    },
    "keywords": {
      "type": "array",
      "description": "Keyword strings for package-level search and discovery.",
      "items": {
        "type": "string",
        "maxLength": 64
      },
      "uniqueItems": true,
      "maxItems": 32
    }
  },
  "$defs": {
    "SkillFileReference": {
      "type": "object",
      "required": ["path"],
      "additionalProperties": false,
      "properties": {
        "path": {
          "type": "string",
          "description": "Relative path to the skill file from the package root.",
          "pattern": "^skills/.*\\.skill\\.yaml$",
          "minLength": 1,
          "maxLength": 512
        },
        "alias": {
          "type": "string",
          "description": "Optional short alias for the skill within this package's namespace.",
          "pattern": "^[a-z0-9][a-z0-9-]*[a-z0-9]$",
          "maxLength": 128
        }
      }
    },
    "PackageDependency": {
      "type": "object",
      "required": ["id", "version_range"],
      "additionalProperties": false,
      "properties": {
        "id": {
          "type": "string",
          "description": "Package ID of the dependency.",
          "pattern": "^[a-z0-9]([a-z0-9-]*[a-z0-9])?(\\.[a-z0-9]([a-z0-9-]*[a-z0-9])?)*$"
        },
        "version_range": {
          "type": "string",
          "description": "Semver range string specifying acceptable dependency versions.",
          "minLength": 1
        },
        "optional": {
          "type": "boolean",
          "description": "If true, absence of this dependency does not cause a hard installation failure.",
          "default": false
        }
      }
    },
    "PackageMetadata": {
      "type": "object",
      "additionalProperties": false,
      "description": "Optional metadata for a skill package.",
      "properties": {
        "author": {
          "type": "string",
          "description": "The author of the package.",
          "maxLength": 256
        },
        "license": {
          "type": "string",
          "description": "SPDX license identifier for the package.",
          "maxLength": 64
        },
        "documentation_url": {
          "type": "string",
          "description": "URL pointing to additional package documentation.",
          "format": "uri"
        },
        "created_at": {
          "type": "string",
          "description": "ISO 8601 date-time when the package was first published.",
          "format": "date-time"
        },
        "updated_at": {
          "type": "string",
          "description": "ISO 8601 date-time when the package was most recently updated.",
          "format": "date-time"
        }
      }
    }
  }
}
```

### 9.6 Package Namespacing

The package ID acts as a namespace prefix for all skills contained in the package. When a skill is retrieved from the LAUP Skill Library through a package, it is addressable using the composite identifier `{package_id}/{skill_alias}` (where `skill_alias` is the alias declared in the skill file reference, or the skill file's basename without `.skill.yaml` if no alias is declared).

The skill's own `id` field remains the globally unique identifier for the skill across all contexts. Package namespace addressing is a convenience mechanism for skill discovery and invocation, not a replacement for the globally unique `id`.

---

## 10. Versioning and Compatibility

### 10.1 Semver Requirement

All portable skill documents and skill package manifests MUST use Semantic Versioning 2.0.0 (semver.org) for their `version` field. The three-component version string `MAJOR.MINOR.PATCH` carries the following semantics for skills and packages under this standard.

### 10.2 Breaking Changes — MAJOR Version Bump Required

A change to a skill or package constitutes a breaking change if it can cause an adapter that previously rendered the skill successfully to fail or produce materially different output when presented with the same inputs. The following changes MUST trigger a MAJOR version bump:

| Change Type                                    | Rationale                                                                     |
|------------------------------------------------|-------------------------------------------------------------------------------|
| Adding a new `required` input                  | Existing invocations that omit the new input will fail at render time         |
| Removing an existing input                     | Existing invocations supplying the removed input will encounter type errors   |
| Changing the `type` of an existing input       | Existing invocations providing values of the old type may fail validation     |
| Narrowing `validation` constraints             | Values that previously passed validation may now be rejected                  |
| Removing a `{{variable}}` token from template  | Adapters that depended on the output location of that token are broken        |
| Changing the skill `id`                        | A changed `id` is a new skill; existing references are broken                 |
| Removing a tool hint that adapters depended on | Adapters fall back to default template, which may be a regression             |

A MAJOR version bump MUST result in a new published version in the LAUP Skill Library. The old MAJOR version MUST be retained as a separately installable version. The LAUP Skill Library MUST NOT replace or overwrite an existing published version.

### 10.3 Non-Breaking Changes — MINOR or PATCH Version Bump

The following changes are non-breaking and MUST NOT trigger a MAJOR version bump:

| Change Type                             | Recommended Version Level |
|-----------------------------------------|---------------------------|
| Adding a new optional input             | MINOR                     |
| Adding a new tool hint                  | MINOR                     |
| Widening `validation` constraints       | MINOR                     |
| Improving the `description` field text  | PATCH                     |
| Adding tags                             | PATCH                     |
| Updating `metadata` fields              | PATCH                     |
| Fixing a typo in the template           | PATCH                     |
| Adding a `deprecation_message`          | PATCH                     |

A MINOR version bump SHOULD be used when new functionality is added that adapters may optionally utilize. A PATCH version bump SHOULD be used for corrections and improvements that do not affect the skill's functional behavior.

### 10.4 Deprecation Policy

Skills SHOULD NOT be removed from the LAUP Skill Library without first undergoing a deprecation period. The deprecation lifecycle is as follows:

1. The skill author sets `deprecated: true` and provides a `deprecation_message` explaining the reason for deprecation and identifying the replacement skill or approach. This is published as a PATCH version bump.
2. Adapters SHOULD surface the deprecation warning to the user at invocation time from the moment the deprecated version is installed.
3. After a minimum deprecation period of 90 days, the skill author MAY request deletion through the LAUP Skill Library API.
4. Deletion requests for `public` skills MUST be reviewed and approved by the Platform Steering Committee (PSC) as defined in DOC-501. Deletion requests for `private` and `org`-scoped skills MAY be approved by the skill author directly.

Skills deleted from the LAUP Skill Library MUST be marked with a tombstone record that preserves the skill ID, the deletion date, and a short deletion notice. The tombstone record allows adapters and orchestration systems to surface a descriptive error rather than a generic "not found" response when a deleted skill is referenced.

### 10.5 Adapter Compatibility Requirements

**Rule 10.5.1 — MAJOR version grace.** Adapters MUST support loading and rendering any published version of a skill whose MAJOR version matches the MAJOR version the adapter was compiled against, regardless of the MINOR or PATCH version.

**Rule 10.5.2 — Cross-MAJOR graceful degradation.** When an adapter encounters a skill whose MAJOR version does not match the MAJOR version the adapter was compiled against, the adapter MUST NOT crash or produce a silent incorrect rendering. The adapter MUST return a structured error with an error type of `incompatible-skill-version`, identifying the skill ID, the skill's MAJOR version, and the adapter's supported MAJOR version.

**Rule 10.5.3 — Unknown fields.** When an adapter encounters a skill document containing fields not defined in the version of this standard the adapter was compiled against, the adapter MUST ignore those fields silently. Adapters MUST NOT fail validation on the presence of unknown fields, to preserve forward compatibility with future MINOR additions to this standard.

---

## 11. Adapter Rendering Requirements

### 11.1 Overview

A conformant LAUP adapter MUST implement the complete skill rendering interface defined in this section. The interface is described in TypeScript notation for clarity; adapter implementations in other languages MUST implement semantically equivalent behavior. An adapter that fails to implement any REQUIRED behavior defined in this section is not skill-compliant and MUST NOT display the "LAUP Skill Support" badge in its product or listing in the LAUP adapter registry.

### 11.2 The Rendering Interface

A conformant adapter MUST implement the following rendering function with the following semantics:

```typescript
interface PortableSkill {
  id: string;
  name: string;
  version: string;
  description: string;
  category: string;
  visibility: string;
  required_capabilities?: string[];
  inputs?: InputDefinition[];
  template: string;
  tool_hints?: Record<string, string | ToolHintObject>;
  deprecated?: boolean;
  deprecation_message?: string;
  metadata?: SkillMetadata;
}

interface RenderContext {
  tool_id: string;                       // The registered tool ID of this adapter
  input_values: Record<string, unknown>; // Map of input name to provided value
  project_root?: string;                 // Absolute path to project root (for file-path inputs)
  user_id?: string;                      // Authenticated user ID (for audit logging)
  session_id?: string;                   // Session identifier (for caching and correlation)
}

interface RenderedSkill {
  skill_id: string;         // The skill's id field
  skill_version: string;    // The skill's version field
  tool_id: string;          // The tool ID this was rendered for
  rendered_content: string; // The final rendered string after all substitution
  format?: string;          // The format of rendered_content (from tool hint, if present)
  inject_point?: string;    // The inject_point specified by the tool hint, if present
  used_tool_hint: boolean;  // Whether a tool hint was applied (false = used default template)
  warnings: string[];       // Non-fatal warnings (e.g., deprecation notices)
}

interface RenderError {
  skill_id: string;
  skill_version: string;
  error_type:
    | "missing-required-input"
    | "type-mismatch"
    | "constraint-violation"
    | "file-not-found"
    | "undefined-variable"
    | "incompatible-skill-version"
    | "template-too-long"
    | "capability-not-supported";
  message: string;
  field?: string; // The input name or variable name that caused the error
}

// The function every conformant adapter MUST implement:
function renderSkill(
  skill: PortableSkill,
  context: RenderContext
): RenderedSkill | RenderError;
```

### 11.3 Rendering Algorithm

A conformant adapter MUST implement the `renderSkill` function with the following behavior, in the following order:

1. **Version check.** If the skill's MAJOR version does not match the adapter's supported MAJOR version, return a `RenderError` with `error_type: "incompatible-skill-version"`.

2. **Capability check.** For each capability in `required_capabilities`, verify that the adapter's tool supports it. If any required capability is unsupported, return a `RenderError` with `error_type: "capability-not-supported"` and a `message` listing all unsupported capabilities.

3. **Deprecation check.** If `deprecated` is `true`, add the `deprecation_message` as a warning to the `warnings` array of the eventual `RenderedSkill`. Do NOT return an error; deprecated skills MUST still be renderable.

4. **Template selection.** Check `tool_hints` for a key matching `context.tool_id`. If found, select the tool hint's template (or the default template if the hint object has no `template` field). Set `used_tool_hint` accordingly.

5. **Input validation.** Execute all validation steps specified in Section 6.5, in order. On any validation failure, return the appropriate `RenderError`.

6. **Template rendering.** Execute the rendering algorithm defined in Section 7, applying variable substitution, conditional block evaluation, and iteration block expansion. If any rendering error occurs (undefined variable reference, etc.), return the appropriate `RenderError`.

7. **Output assembly.** Assemble the `RenderedSkill` object with `rendered_content` set to the fully rendered template string, `format` and `inject_point` set from the tool hint object (if a tool hint object was used), and `used_tool_hint` set accurately.

8. **Return.** Return the `RenderedSkill` object.

### 11.4 Caching

Adapters MAY cache the result of `renderSkill` for a given combination of skill ID, skill version, tool ID, and input values.

**Rule 11.4.1 — Version invalidation.** If caching is implemented, the adapter MUST invalidate the cached result when the skill's version changes. A cached rendering of version `1.0.0` MUST NOT be returned for version `1.0.1`.

**Rule 11.4.2 — Input sensitivity.** The cache key MUST include a representation of the complete `input_values` map. Adapters MUST NOT return a cached result for a different set of input values.

**Rule 11.4.3 — File-path input invalidation.** If the skill has any `file-path` inputs, the adapter MUST NOT cache the rendered result across file system changes to the referenced files. Adapters MAY implement file-modification-time-based cache invalidation to satisfy this requirement.

### 11.5 Skill Compliance Testing

The LAUP Adapter SDK provides a standard conformance test suite (`laup-adapter-cts`) that tool adapter authors MUST execute against their adapter implementation before submitting for Tier 2 certification (as defined in DOC-502). The conformance test suite validates all normative requirements in this section. Adapters that fail any conformance test case are not skill-compliant and MUST NOT be submitted for certification without first resolving all failures.

---

## 12. Complete Reference Example

### 12.1 The Skill Document

The following is a complete, production-ready portable skill document demonstrating all features defined in this standard: typed inputs including string, enum, boolean, file-path, and code-snippet types; conditional blocks; iteration blocks; tool hints for four tools in both string and object forms; and a complete metadata block.

````yaml
id: com.laup-platform.review-pull-request
name: Review Pull Request
version: 1.2.0
description: Performs a structured code review of a pull request, checking for correctness, security issues, test coverage, and adherence to project conventions.
category: code-review
tags:
  - pull-request
  - code-review
  - security
  - testing
visibility: public

required_capabilities:
  - file-system

inputs:
  - name: pr_title
    type: string
    description: The title of the pull request being reviewed.
    required: true
    ui_label: PR Title
    ui_placeholder: "e.g., feat: add OAuth2 authentication to user API"
    validation:
      min_length: 3
      max_length: 256

  - name: pr_description
    type: string
    description: The full text description of the pull request, including context and motivation.
    required: false
    ui_label: PR Description
    ui_placeholder: Paste the PR description here (optional)
    validation:
      max_length: 4096

  - name: review_focus
    type: enum
    description: The primary focus area for this review pass.
    required: true
    ui_label: Review Focus
    validation:
      values:
        - correctness
        - security
        - performance
        - test-coverage
        - conventions
        - full

  - name: source_file
    type: file-path
    description: The primary source file to review. Its contents will be included in the review context.
    required: true
    ui_label: Source File
    validation:
      allowed_extensions:
        - .ts
        - .tsx
        - .js
        - .jsx
        - .py
        - .go
        - .rs
        - .java
        - .cs
      max_size_bytes: 131072

  - name: test_file
    type: file-path
    description: The corresponding test file, if one exists. Its contents will be reviewed for coverage.
    required: false
    ui_label: Test File (optional)
    validation:
      allowed_extensions:
        - .ts
        - .tsx
        - .js
        - .jsx
        - .py
        - .go
        - .rs
        - .java
        - .cs

  - name: inline_snippet
    type: code-snippet
    description: An optional specific code snippet to focus the review on, if different from the full file.
    required: false
    ui_label: Specific Code Snippet (optional)
    validation:
      max_size_bytes: 16384

  - name: checklist_items
    type: string
    description: Additional checklist items to evaluate during the review, one per line.
    required: false
    ui_label: Custom Checklist Items (one per line)
    validation:
      max_length: 2048

  - name: include_suggestions
    type: boolean
    description: Whether the review should include specific code-level improvement suggestions.
    required: false
    default: true
    ui_label: Include Code Suggestions

template: |
  # Pull Request Code Review

  **PR Title:** {{pr_title}}
  {{#if pr_description}}

  **PR Description:**
  {{pr_description}}
  {{/if}}

  **Review Focus:** {{review_focus}}

  ---

  ## Source File Under Review

  File: `{{source_file.path}}`

  ~~~
  {{source_file}}
  ~~~

  {{#if test_file}}
  ## Test File

  File: `{{test_file.path}}`

  ~~~
  {{test_file}}
  ~~~
  {{/if}}

  {{#if inline_snippet}}
  ## Specific Code Snippet for Focused Review

  ~~~{{inline_snippet.language}}
  {{inline_snippet}}
  ~~~
  {{/if}}

  ---

  ## Review Instructions

  Perform a {{review_focus}} review of the source file above. Structure your review as follows:

  ### 1. Summary
  Provide a 2-3 sentence summary of what the code does and whether it achieves the stated PR goal.

  ### 2. {{review_focus}} Analysis
  Provide a detailed analysis focused on {{review_focus}}. Be specific: cite line numbers and explain
  the concern or finding clearly.

  ### 3. Issues Found
  List each issue as:
  - **[Severity: Critical | High | Medium | Low]** Description of the issue. Line reference if applicable.

  {{#if checklist_items}}
  ### 4. Custom Checklist
  Evaluate each of the following items and mark as Pass, Fail, or N/A:

  {{#each checklist_items}}
  - [ ] {{this}}
  {{/each}}
  {{/if}}

  {{#if include_suggestions}}
  ### 5. Code Improvement Suggestions
  Provide specific, actionable code-level suggestions. Include corrected code snippets where helpful.
  {{/if}}

  ### Final Verdict
  State one of: **Approve**, **Request Changes**, or **Needs Discussion**.
  Provide a one-sentence justification.

tool_hints:
  claude-code:
    template: |
      Review the following pull request with a focus on {{review_focus}}.

      PR: {{pr_title}}
      {{#if pr_description}}
      Context: {{pr_description}}
      {{/if}}

      Source file (`{{source_file.path}}`):
      ~~~
      {{source_file}}
      ~~~

      {{#if test_file}}
      Test file (`{{test_file.path}}`):
      ~~~
      {{test_file}}
      ~~~
      {{/if}}

      {{#if inline_snippet}}
      Focused snippet:
      ~~~{{inline_snippet.language}}
      {{inline_snippet}}
      ~~~
      {{/if}}

      Produce a structured review with: Summary, {{review_focus}} Analysis, Issues (with severity
      labels: Critical / High / Medium / Low){{#if include_suggestions}}, Code Suggestions{{/if}},
      and a Final Verdict (Approve / Request Changes / Needs Discussion).

      {{#if checklist_items}}
      Also evaluate each of the following custom checklist items:
      {{#each checklist_items}}
      - {{this}}
      {{/each}}
      {{/if}}
    format: markdown
    inject_point: slash-commands

  cursor:
    template: |
      ---
      description: Review pull request — {{pr_title}}
      globs: ["{{source_file.path}}"{{#if test_file}}, "{{test_file.path}}"{{/if}}]
      ---

      # PR Review: {{pr_title}}

      Focus: **{{review_focus}}**

      {{#if pr_description}}
      > {{pr_description}}
      {{/if}}

      Review the file(s) in scope. Produce:
      1. Summary (2-3 sentences)
      2. {{review_focus}} findings with line references
      3. Issue list with severity labels (Critical / High / Medium / Low)
      {{#if include_suggestions}}
      4. Concrete code improvement suggestions with corrected snippets
      {{/if}}
      5. Final verdict: Approve / Request Changes / Needs Discussion

      {{#if checklist_items}}
      Custom checklist (mark each Pass / Fail / N/A):
      {{#each checklist_items}}
      - [ ] {{this}}
      {{/each}}
      {{/if}}
    format: markdown
    inject_point: rules-file

  continue-dev: |
    {
      "name": "review-pr",
      "description": "Review pull request: {{pr_title}}",
      "prompt": "Perform a {{review_focus}} code review of `{{source_file.path}}`. PR title: {{pr_title}}.{{#if pr_description}} Context: {{pr_description}}.{{/if}} Identify issues with severity labels (Critical/High/Medium/Low).{{#if include_suggestions}} Include specific code improvement suggestions.{{/if}} Conclude with Approve, Request Changes, or Needs Discussion."
    }

  devin:
    template: |
      ## Playbook: Review Pull Request

      **Trigger:** When asked to review a pull request.

      **Inputs collected from user:**
      - PR Title: {{pr_title}}
      - Review Focus: {{review_focus}}
      - Source File: {{source_file.path}}

      **Execution steps:**
      1. Read the source file at `{{source_file.path}}` in full.
      {{#if test_file}}
      2. Read the test file at `{{test_file.path}}` and assess coverage of the source file.
      {{/if}}
      3. Perform a {{review_focus}} analysis of the source file. Cite specific line numbers.
      4. Produce a structured review: Summary, Findings (with severity), {{#if include_suggestions}}Code Suggestions, {{/if}}Final Verdict.

      {{#if checklist_items}}
      **Custom checks to evaluate (mark each Pass / Fail / N/A):**
      {{#each checklist_items}}
      - {{this}}
      {{/each}}
      {{/if}}
    format: markdown
    inject_point: playbook

metadata:
  author: LAUP Platform Team
  license: Apache-2.0
  documentation_url: https://docs.laup-platform.dev/skills/review-pull-request
  homepage_url: https://github.com/laup-platform/official-skills
  created_at: "2025-01-01T00:00:00Z"
  updated_at: "2025-06-15T12:00:00Z"
```

### 12.2 Rendered Output for Claude Code

The following shows the rendered output produced by the Claude Code adapter (`tool_id: "claude-code"`) when invoked with the inputs below. The adapter locates the `claude-code` entry in `tool_hints`, selects its `template`, applies all substitutions, and resolves `inject_point: slash-commands`.

**Input values provided at invocation:**

```yaml
pr_title: "feat: add rate limiting middleware to API gateway"
pr_description: "Adds token-bucket rate limiting to all public API endpoints. Limits are configurable per-route via environment variables."
review_focus: correctness
source_file: "src/middleware/rate-limiter.ts"
test_file: "src/middleware/rate-limiter.test.ts"
inline_snippet: null
checklist_items: "Token bucket implementation is thread-safe\nLimits are applied before authentication\nError responses follow RFC 7807"
include_suggestions: true
```

**Rendered content:**

````markdown
Review the following pull request with a focus on correctness.

PR: feat: add rate limiting middleware to API gateway
Context: Adds token-bucket rate limiting to all public API endpoints. Limits are configurable per-route via environment variables.

Source file (`src/middleware/rate-limiter.ts`):
```
[contents of src/middleware/rate-limiter.ts, read from disk at render time]
```

Test file (`src/middleware/rate-limiter.test.ts`):
```
[contents of src/middleware/rate-limiter.test.ts, read from disk at render time]
```

Produce a structured review with: Summary, correctness Analysis, Issues (with severity
labels: Critical / High / Medium / Low), Code Suggestions,
and a Final Verdict (Approve / Request Changes / Needs Discussion).

Also evaluate each of the following custom checklist items:
- Token bucket implementation is thread-safe
- Limits are applied before authentication
- Error responses follow RFC 7807
````

**Rendered skill metadata returned by `renderSkill`:**

```json
{
  "skill_id": "com.laup-platform.review-pull-request",
  "skill_version": "1.2.0",
  "tool_id": "claude-code",
  "format": "markdown",
  "inject_point": "slash-commands",
  "used_tool_hint": true,
  "warnings": []
}
```

### 12.3 Rendered Output for Cursor

The same skill rendered by the Cursor adapter (`tool_id: "cursor"`) with the same input values uses the `cursor` tool hint and produces output formatted as a Cursor `.mdc` rule file fragment with YAML frontmatter.

**Rendered content:**

```markdown
---
description: Review pull request — feat: add rate limiting middleware to API gateway
globs: ["src/middleware/rate-limiter.ts", "src/middleware/rate-limiter.test.ts"]
---

# PR Review: feat: add rate limiting middleware to API gateway

Focus: **correctness**

> Adds token-bucket rate limiting to all public API endpoints. Limits are configurable per-route via environment variables.

Review the file(s) in scope. Produce:
1. Summary (2-3 sentences)
2. correctness findings with line references
3. Issue list with severity labels (Critical / High / Medium / Low)
4. Concrete code improvement suggestions with corrected snippets
5. Final verdict: Approve / Request Changes / Needs Discussion

Custom checklist (mark each Pass / Fail / N/A):
- [ ] Token bucket implementation is thread-safe
- [ ] Limits are applied before authentication
- [ ] Error responses follow RFC 7807
```

**Rendered skill metadata returned by `renderSkill`:**

```json
{
  "skill_id": "com.laup-platform.review-pull-request",
  "skill_version": "1.2.0",
  "tool_id": "cursor",
  "format": "markdown",
  "inject_point": "rules-file",
  "used_tool_hint": true,
  "warnings": []
}
```

The Cursor adapter's routing logic reads `inject_point: "rules-file"` from the rendered metadata and writes the rendered content to `.cursor/rules/review-pr.mdc` in the project. The YAML frontmatter `globs` field causes Cursor to activate this rule automatically whenever the user opens either `src/middleware/rate-limiter.ts` or `src/middleware/rate-limiter.test.ts`. The same skill invocation that produced a conversational slash command for Claude Code has produced a context-aware automatic rule for Cursor — without any action from the skill author beyond authoring the tool hint.

### 12.4 Fallback Rendering for Unregistered Tools

If the same skill is rendered by a conformant adapter for a tool with no entry in `tool_hints` — for example, an adapter for a newly registered tool `agentic-ide` — the adapter falls back to the default `template`. The rendered content is the full structured PR review prompt with the complete markdown headings, numbered sections, and nested conditional blocks defined in the default template. The adapter returns `used_tool_hint: false` and omits `format` and `inject_point` from the rendered skill metadata. No special action is required from the skill author; the fallback is automatic and normatively required by Rule 8.5.1. This property ensures that a skill published before a new tool joins the LAUP ecosystem is immediately usable by that tool's adapter without requiring an update to the skill document.

---

## 13. References

### 13.1 Normative References

| Reference           | Document                                                                                     |
|---------------------|----------------------------------------------------------------------------------------------|
| DOC-203             | LAUP Skill Library Design (internal). Defines the Skill Library storage model, publishing API, access control, and version retention policy referenced in Sections 9 and 10 of this document. |
| DOC-303             | LAUP Skill Authoring Guide (internal). Non-normative practitioner's guide to writing portable skill documents conforming to this standard. |
| DOC-501             | LAUP Platform Governance Model. Defines the RFC process, the Platform Steering Committee (PSC) authority over skill deletion, and the breaking change policy that governs amendments to this standard. |
| DOC-502             | LAUP Tool Vendor Partnership and Integration Standards. Defines adapter certification tiers and requirements, including skill rendering conformance as a certification prerequisite. |
| DOC-503             | LAUP Canonical Instruction Schema Standard. Defines the LAUP tool ID registry and the inject point taxonomy referenced in Sections 8.2 and 8.4 of this document. |
| DOC-504             | This document. LAUP Portable Skill Schema Standard, version 1.0.0. |
| RFC 2119            | Bradner, S., "Key words for use in RFCs to Indicate Requirement Levels", BCP 14, RFC 2119, March 1997. https://www.rfc-editor.org/rfc/rfc2119 |
| JSON Schema 2020-12 | Wright, A., Andrews, H., Hutton, B., Dennis, G., "JSON Schema: A Media Type for Describing JSON Documents", 2020. https://json-schema.org/specification |
| Semver 2.0.0        | Preston-Werner, T., "Semantic Versioning 2.0.0". https://semver.org |

### 13.2 Informative References

| Reference  | Document                                                                                                                                           |
|------------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| Handlebars | "Handlebars Language Guide". https://handlebarsjs.com/guide/ — the template syntax that this standard's rendering rules are designed to be compatible with. Implementations are not required to use the Handlebars library; they are required to implement the subset of Handlebars syntax defined in Section 7. |
| SPDX       | "SPDX License List". https://spdx.org/licenses/ — the source for SPDX license identifier strings used in the `metadata.license` field.            |
| PKZIP      | PKWARE, "APPNOTE.TXT — .ZIP File Format Specification". https://pkware.cachefly.net/webdocs/casestudies/APPNOTE.TXT — the archive format used for `.laup-skills` distribution packages. |
| YAML 1.2   | Ben-Kiki, O., Evans, C., Ingerson, B., "YAML Ain't Markup Language (YAML) Version 1.2", 3rd Edition, October 2009. https://yaml.org/spec/1.2/ — the document format used for skill files and package manifests. |

---

*This document is maintained by the LAUP Platform Architecture Team. Issue reports and proposals for amendment should be filed at https://github.com/laup-platform/standards/issues with the label `doc-504`. Changes to this specification follow the RFC process defined in DOC-501.*
