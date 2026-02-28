# DOC-303: Skill Schema & Authoring Guide

# LAUP — LLM Agent Unification Provider

| Field          | Value                                              |
|----------------|----------------------------------------------------|
| Document ID    | DOC-303                                            |
| Version        | 1.0.0                                              |
| Status         | Draft                                              |
| Date           | 2026-02-25                                         |
| Authors        | Platform Developer Experience Team                 |
| Audience       | Developers, Prompt Engineers, Tool Power Users     |
| Classification | Internal — Phase 3 Development                    |

---

## Table of Contents

1. [What is a Portable Skill?](#1-what-is-a-portable-skill)
2. [Portable Skill Schema Reference](#2-portable-skill-schema-reference)
3. [Your First Skill — Tutorial](#3-your-first-skill--tutorial)
4. [Variable Substitution Syntax](#4-variable-substitution-syntax)
5. [Tool-Specific Rendering Hints](#5-tool-specific-rendering-hints)
6. [Skill Composition](#6-skill-composition)
7. [Testing Your Skill](#7-testing-your-skill)
8. [Publishing to the Marketplace](#8-publishing-to-the-marketplace)
9. [Skill Best Practices](#9-skill-best-practices)
10. [Complete Worked Examples](#10-complete-worked-examples)

---

## 1. What is a Portable Skill?

If you have used Claude Code for more than a few days, you have probably created a skill — a Markdown file in `~/.claude/skills/` that becomes a slash command. You might have a `/review` skill that instructs the model to focus on security, or a `/docstring` skill that generates documentation in your team's preferred format. These files are useful precisely because they capture your prompt engineering work in a reusable form, so you do not have to retype the same careful instructions every time you want the same kind of help.

The problem is that this work is locked to Claude Code. If you switch to Cursor for a project, your skills do not come with you. Your colleague who uses Continue.dev cannot benefit from the prompt library you have spent weeks refining. The engineer who uses Gemini CLI on their machine has to start from scratch. Every tool has its own incompatible format: Cursor stores reusable prompts as Notepads managed through a GUI; Continue.dev defines slash commands as TypeScript functions; Devin uses Playbooks in its web UI. None of these formats can be shared with the others without manual reformatting.

A portable skill solves this problem. Instead of writing your prompt template once for each tool, you write it once in LAUP's tool-neutral YAML format, and LAUP renders it natively into every tool you use. A single `code-review.yaml` file becomes `/code-review` in Claude Code, becomes `@CodeReview` in Cursor, becomes `/code-review` in Continue.dev, and becomes a Gemini CLI plugin command — all at once, all automatically, whenever you install the skill into your project.

The key insight is that the valuable part of a skill — the carefully written prompt instructions — has nothing to do with the tool. Whether the model reads your code review instructions from a Markdown file or from a TypeScript function or from a Notepad entry, the instructions themselves are the same. LAUP separates the prompt content from the tool-specific packaging, stores the content once in a portable schema, and handles all the packaging automatically.

### How it Compares to What You Already Know

If you are a Claude Code user, a portable skill is like a Claude Code skill file (`~/.claude/skills/review.md`) but with a structured YAML wrapper that adds parameter definitions, tool compatibility declarations, and metadata. The Markdown content of your existing skill file maps directly to the `prompt.body` field in the portable schema.

If you are a Cursor user, a portable skill is like a Notepad, but shareable via CLI and automatically synchronized to every tool in your workflow. You write it once; Cursor's Notepad is generated from it automatically.

If you are a Continue.dev user, a portable skill is like a static slash command entry in your `config.json`, but without the need to touch JSON or TypeScript. The LAUP skill runner context provider handles the invocation mechanics for you.

The rest of this guide teaches you everything you need to know to write portable skills that work well across all of these tools, publish them to the LAUP Skill Marketplace, and share your prompt engineering work with your team and the broader community.

---

## 2. Portable Skill Schema Reference

A portable skill is a YAML file. It has a fixed top-level structure with eight possible sections, three of which are required and five of which are optional. This section documents every field in every section with enough detail that you can write a complete skill without needing to reference any other document.

The canonical schema version is `"1"`. Every skill file must begin with this declaration:

```yaml
schema_version: "1"
```

### 2.1 Metadata Fields

The `metadata` block is required. It captures the human-readable identity and administrative attributes of the skill. Every field except `tags`, `license`, `created_at`, and `updated_at` is required for publication to the marketplace.

```yaml
metadata:
  id: "laup/code-review"
  name: "Code Review"
  version: "1.0.0"
  description: >
    Performs a structured code review of the currently selected files, examining
    them for security vulnerabilities, performance hazards, style consistency,
    and adherence to project coding standards. Produces a prioritized list of
    findings with severity ratings and specific line references.
  author: "your-name@your-org.com"
  tags:
    - code-quality
    - security
    - review
  license: "MIT"
```

**`id`** is the unique identifier for your skill within its namespace. The format is `{namespace}/{skill-name}`. Your namespace is determined by where you publish: the public `laup/` namespace is for community skills, `@your-org/` is for organization-private skills, and `@your-org/your-team/` is for team-private skills. Personal skills use `@your-username/`. Skill IDs are immutable once published; they cannot be renamed. Choose a name that reflects the skill's purpose clearly, because it will become the basis of the slash command name in most tools.

**`name`** is the display name shown in marketplace listings and in tool-native skill menus. Keep it under 40 characters and make it immediately understandable to someone who has never seen your skill before. "Code Review" is better than "CR Tool" or "My Review Skill".

**`version`** follows semantic versioning strictly: `MAJOR.MINOR.PATCH`. Every publication must increment this number. The rules governing when to bump each component are explained in detail in Section 8. For a skill you are writing for the first time, start at `"1.0.0"`.

**`description`** is the full prose description of what the skill does. This text appears on the marketplace listing page and in tool-native help menus. Write it for a developer who is deciding whether to install your skill: be specific enough that they can tell whether it is relevant to their task without having to read the prompt body. A one-paragraph description is usually right. YAML's block scalar syntax (`>`) folds line breaks into spaces, which is convenient for long descriptions.

**`author`** is your email address or username. For skills published by a team, use a team alias. This field is displayed publicly on the marketplace listing.

**`tags`** is an array of strings used for marketplace discovery. Include tags for the domain your skill operates in (`security`, `testing`, `documentation`, `database`), the operations it performs (`review`, `refactoring`, `generation`), and any relevant technology stacks (`python`, `typescript`, `kubernetes`, `postgresql`). More tags improve discoverability; there is no penalty for including many relevant tags.

**`license`** is an SPDX license identifier. For public marketplace skills this field is required; for organization-private skills it may be omitted. If you are publishing a skill for community use and want to be permissive, `"MIT"` or `"Apache-2.0"` are standard choices.

**`created_at`** and **`updated_at`** are ISO 8601 timestamps. You may include them in your skill file for local tracking, but the registry overwrites them with accurate timestamps at publication time.

### 2.2 Compatibility Matrix

The `compatibility` block is required. It declares which tools your skill supports and how each tool invokes it. You only need to list the tools you actually intend to support; a skill does not need to support every tool to be published.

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
    - tool: "gemini-cli"
      invocation: "/code-review"
      requires_version: null
    - tool: "opencode"
      invocation: "/code-review"
      requires_version: null
    - tool: "github-copilot"
      invocation: "context-injection"
      requires_version: null
```

The `tool` field uses LAUP's canonical tool identifiers: `claude-code`, `cursor`, `continue-dev`, `github-copilot`, `gemini-cli`, `opencode`, `windsurf`, `aider`, or `devin`. These identifiers are lowercase hyphenated strings.

The `invocation` field tells LAUP how the skill is invoked in each tool. For slash-command tools (Claude Code, Continue.dev, Gemini CLI, OpenCode, Aider) this is the slash command string including the leading slash. For Cursor it is the `@NotepadName` reference — use PascalCase without spaces. For GitHub Copilot, which does not support user-defined slash commands, use the special value `"context-injection"`, which causes the skill to be injected as a custom instruction rather than a callable command.

The `requires_version` field declares the minimum tool version required for correct rendering. Use standard semver comparison operators (`>=`, `>`, `<`, `<=`, `^`, `~`). Use `null` if there is no version constraint. LAUP checks this during installation and warns the developer if their tool version does not meet the requirement.

A note on Cursor: because Cursor's `@NotepadName` syntax does not support passing parameters at invocation time, skills with parameters that have no meaningful defaults work less well in Cursor than in slash-command tools. If your skill is parameter-heavy and every parameter is required, consider omitting Cursor from the compatibility matrix or documenting the limitation clearly. See Section 3.6 of DOC-203 for a full compatibility matrix of which skill capabilities work in which tools.

### 2.3 Prompt Block

The `prompt` block is required. It contains the tool-agnostic prompt body and the invocation trigger classification. This is the intellectual core of your skill.

```yaml
prompt:
  body: |
    You are performing a structured code review of the files provided in
    the current context. Your review must address all four dimensions
    described below.

    Focus area for this review: {{focus_area}}

    ## Review Dimensions

    ### 1. Security
    Examine the code for injection vulnerabilities, authentication and
    authorization flaws, insecure deserialization, and hard-coded credentials.

    ### 2. Performance
    Identify N+1 query patterns, unbounded loops, and unnecessary blocking I/O.

    ### 3. Style and Readability
    Apply the project's coding standards. Flag naming convention violations,
    excessive cyclomatic complexity, and missing error handling.

    ### 4. Architectural Concerns
    Note inappropriate dependency directions and abstractions that will be
    difficult to test or extend.

    ## Output Format
    Produce a Markdown table: Severity | File | Line(s) | Dimension | Finding
    Sort by Severity descending. Follow with a one-paragraph executive summary.
  invocation_trigger: "slash-command"
```

**`body`** is the complete prompt text that LAUP injects into the model's context when the skill is invoked. Write it the way you would write any careful prompt: be explicit about what you want, structure it with headers and bullet points for clarity, and be specific about the output format you expect. The body may contain `{{variable}}` placeholders that correspond to entries in the `parameters` block (described in Section 2.4 and in detail in Section 4).

Use YAML's literal block scalar syntax (`|`) for the body field. This preserves newlines exactly as written, which is important for maintaining your prompt's structure. Markdown formatting in the body is rendered correctly by Claude Code and most other tools; it is treated as plain text in tools that do not render Markdown.

**`invocation_trigger`** classifies how the skill is activated. The supported values are:

- `slash-command`: The developer explicitly invokes the skill by typing a slash command. This is the most common trigger and the right choice for the vast majority of skills.
- `context-injection`: The skill is injected into the model's context automatically, without explicit invocation. Use this for skills intended to condition baseline model behavior rather than perform a specific action on demand. This trigger is primarily used for GitHub Copilot, which does not support user-defined slash commands.
- `file-trigger`: The skill is invoked automatically when a file matching a glob pattern is opened or modified. This trigger requires a sibling `trigger_glob` field (e.g., `trigger_glob: "**/*.sql"`) and is rendered as a conditional rule in tools that support it (for example, Cursor's MDC rules with `globs` frontmatter).

### 2.4 Parameters Block

The `parameters` block is optional but strongly recommended for any skill whose behavior should vary based on context. Each parameter corresponds to a `{{variable_name}}` placeholder in the prompt body. If your skill has no placeholders, you do not need this block.

```yaml
parameters:
  - name: "focus_area"
    type: "string"
    description: >
      The specific area to focus on during the review. When provided, the
      reviewer pays particular attention to this dimension in addition to
      the standard checks.
    required: false
    default: "all dimensions"

  - name: "severity_threshold"
    type: "string"
    description: >
      The minimum severity level to include in the output table. Findings
      below this threshold are omitted. Useful for high-volume codebases
      where you only want to see critical issues.
    required: false
    default: "Low"
    enum:
      - "Critical"
      - "High"
      - "Medium"
      - "Low"
      - "Informational"

  - name: "complexity_threshold"
    type: "integer"
    description: >
      Cyclomatic complexity value above which a function is flagged for
      refactoring in the style dimension.
    required: false
    default: 10
    minimum: 5
    maximum: 30
```

Each parameter definition has the following fields:

**`name`** is the variable name as it appears in the prompt body, without the double braces. It must be a valid identifier: lowercase letters, numbers, and underscores only, beginning with a letter.

**`type`** is the data type. The supported types are `string`, `integer`, `number`, `boolean`, and `array`. The type is used for validation at invocation time: if a developer passes a value that cannot be parsed as the declared type, the invocation fails with a clear error.

**`description`** explains what the parameter controls, how it affects the skill's behavior, and what a developer should pass. Write this for the developer who is about to invoke your skill in their IDE.

**`required`** is a boolean. If `true` and no `default` is provided, the developer must supply this parameter at invocation time or the invocation fails. If `false` or omitted, the parameter is optional and its default value is used when not provided.

**`default`** is the value substituted when the parameter is not provided by the developer. For optional parameters, always provide a meaningful default rather than leaving it null — null defaults that make their way into the prompt body create confusing output.

**`enum`** is an array of allowed string values. When present, the validation layer rejects any value not in this list. Use `enum` whenever the parameter accepts only a fixed set of valid values (severity levels, database systems, programming languages, output formats).

**`minimum`** and **`maximum`** are numeric bounds for `integer` and `number` parameters. Values outside these bounds are rejected at invocation time.

### 2.5 Rendering Hints

The `rendering_hints` block is optional. It provides per-tool cosmetic overrides that adjust how the skill appears in each tool's native UI without changing the prompt body in any way. The prompt body is the single source of truth for what the model receives; rendering hints only affect packaging.

```yaml
rendering_hints:
  claude-code:
    frontmatter: |
      # Code Review
      Performs a structured code review across security, performance, style,
      and architectural dimensions.
    footer: |
      ---
      *Skill: @your-org/code-review v1.0.0*
  cursor:
    notepad_title: "Code Review (LAUP)"
    notepad_description: >
      Structured code review across four dimensions. Reference with @CodeReview.
  continue-dev:
    slash_command_description: >
      Run a structured code review. Options: --focus-area, --severity-threshold,
      --complexity-threshold
  github-copilot:
    injection_scope: "workspace"
    injection_condition: "user requests a code review or asks to review code"
```

The `frontmatter` and `footer` fields for Claude Code add text before and after the prompt body in the rendered Markdown file. Use `frontmatter` for a title and brief description that will appear at the top of the skill file when a developer opens it; use `footer` for attribution or usage notes.

The `notepad_title` and `notepad_description` fields for Cursor set the Notepad entry's display name and description in Cursor's UI. The title becomes the `@Name` reference: a title of `"Code Review (LAUP)"` makes the skill referenceable as `@CodeReview(LAUP)`, but since spaces are not allowed in `@` references, LAUP normalizes the title to produce the actual reference name. Keeping the title clean and alphanumeric avoids surprises.

The `slash_command_description` for Continue.dev sets the description text that appears when the developer types `/` in Continue.dev's command palette and your skill appears in the list. Make it actionable — describe what happens when you run the command, not just what the skill does.

For GitHub Copilot, `injection_scope` controls where the custom instruction is applied (`"workspace"` or `"file"`), and `injection_condition` is a natural language description of when the instruction should be applied by the Copilot AI.

Rendering hints that attempt to modify the prompt body are rejected by schema validation. This constraint is intentional: the whole point of a portable skill is that the model receives the same instructions regardless of which tool invokes it. If you find yourself wanting a fundamentally different prompt for a specific tool, that is a signal that you need two separate skills, not one skill with a rendering hint.

### 2.6 Preconditions and Postconditions

The `preconditions` block is optional. It declares what context your skill assumes is available when it is invoked. Preconditions are informational — they populate your skill's marketplace description and may generate warnings in supporting tool UIs — but by default they are not enforced at runtime. They are your way of telling developers "here is what you need to have set up before this skill will give you useful results."

```yaml
preconditions:
  - type: "file-selection"
    description: >
      One or more source code files must be open or selected in the tool's
      context. Without file context, the review has nothing to act on.
    required: true

  - type: "project-context"
    description: >
      A project instruction file (CLAUDE.md, .cursorrules, or equivalent)
      should be present to provide project-specific coding standards for
      the style dimension.
    required: false

  - type: "git-repository"
    description: >
      The project should be a git repository so that diff context can be
      used to focus the review on recently changed lines.
    required: false
```

Supported precondition `type` values include: `file-selection` (files must be selected or in context), `git-repository` (the working directory must be a git repository), `project-context` (a project instruction file must be present), `environment-variable` (a named environment variable must be set), `mcp-server` (a specific MCP server must be registered), and `skill-dependency` (another LAUP skill must be installed, which is automatically enforced by the dependency resolver).

The `postconditions` block is also optional and similarly informational. It describes what the skill produces, setting expectations for developers who are evaluating whether to install your skill.

```yaml
postconditions:
  - description: >
      A Markdown table of code review findings sorted by severity, with file
      path, line numbers, review dimension, finding text, and remediation
      recommendation for each entry.
  - description: >
      A one-paragraph executive summary of overall code health and the most
      critical finding.
```

### 2.7 Dependencies

The `dependencies` block is optional. It lists other LAUP skills that your skill requires to be installed in the same project. When a developer installs your skill, LAUP automatically installs all required dependencies. Optional dependencies are installed if available. The dependency mechanism is described in detail in Section 6.

```yaml
dependencies:
  - skill_id: "laup/project-context-loader"
    version: "^1.0.0"
    required: true
  - skill_id: "laup/severity-rubric"
    version: ">=2.1.0 <3.0.0"
    required: false
```

---

## 3. Your First Skill — Tutorial

This section walks you through creating a working portable skill from scratch. By the end, you will have a `code-review` skill installed in your local environment and running in Claude Code. The same skill will be ready to use in any other LAUP-integrated tool you have set up.

### Step 1: Install the LAUP CLI

The LAUP CLI (`laup`) is the tool you use for everything related to skills: creating, validating, simulating, testing, installing, and publishing. Install it with npm:

```bash
npm install -g @laup/cli
```

Verify the installation:

```bash
laup --version
# laup/2.1.0 darwin-arm64 node-v22.x.x
```

If you have not yet authenticated with the LAUP platform, run `laup auth login` to open the authentication flow in your browser. You will need to authenticate before you can install skills from the marketplace or publish your own.

### Step 2: Create a New Skill File

The `laup skill new` command creates a skill file with a pre-populated template based on the name you provide:

```bash
laup skill new code-review
```

This creates a file called `code-review.yaml` in your current directory. Open it in your editor. It will look like this:

```yaml
schema_version: "1"

metadata:
  id: ""           # Fill in: your-namespace/code-review
  name: "Code Review"
  version: "1.0.0"
  description: ""  # Fill in: what does this skill do?
  author: ""       # Fill in: your email or username
  tags: []
  license: "MIT"

compatibility:
  supported_tools:
    - tool: "claude-code"
      invocation: "/code-review"
      requires_version: null

prompt:
  body: |
    # Replace this with your prompt
  invocation_trigger: "slash-command"
```

### Step 3: Fill in the Metadata

Start by filling in the fields that identify your skill. For this tutorial, use your personal namespace for the ID:

```yaml
metadata:
  id: "@your-username/code-review"
  name: "Code Review"
  version: "1.0.0"
  description: >
    Performs a structured code review of the files in the current context,
    examining them for security vulnerabilities, performance hazards, style
    inconsistencies, and architectural concerns. Produces a prioritized
    findings table with severity ratings and a brief executive summary.
  author: "your-name@your-org.com"
  tags:
    - code-quality
    - review
    - security
  license: "MIT"
```

### Step 4: Declare Tool Compatibility

For this tutorial skill, declare support for Claude Code, Continue.dev, and Gemini CLI. Add Cursor as well, since we will add a rendering hint for it later:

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
    - tool: "gemini-cli"
      invocation: "/code-review"
      requires_version: null
```

### Step 5: Add a Parameter

This skill will accept a `focus_area` parameter that lets the developer direct the model's attention toward a specific concern. Add a `parameters` block:

```yaml
parameters:
  - name: "focus_area"
    type: "string"
    description: >
      An optional focus area for the review. When provided, the reviewer
      pays particular attention to this area. Leave unset or pass "all" to
      review all dimensions with equal weight.
    required: false
    default: "all"
```

### Step 6: Write the Prompt Body

This is the most important step. Write the prompt body as you would write any effective prompt: clear, structured, explicit about the output format you want. Notice that `{{focus_area}}` appears in the prompt body — it will be replaced with the developer's provided value (or the default `"all"`) at invocation time.

```yaml
prompt:
  body: |
    You are performing a code review of the source files provided in the
    current context. Be thorough and specific. Every finding must include
    the exact file path and line number(s), a clear description of the
    issue, and a concrete recommendation for fixing it.

    Focus area for this review: {{focus_area}}
    (If "all", review all dimensions with equal weight. If a specific area
    is named, prioritize that area while still noting Critical findings in
    other dimensions.)

    ## Review Dimensions

    ### Security
    Look for: injection vulnerabilities (SQL, command, path traversal),
    authentication and authorization flaws, hard-coded secrets, insecure
    cryptographic primitives, and input validation gaps.

    ### Performance
    Look for: N+1 query patterns, unbounded loops over large collections,
    missing database indexes implied by query patterns, unnecessary blocking
    I/O in async contexts, and large in-memory allocations.

    ### Style and Readability
    Apply the project's conventions as described in any project context file
    (CLAUDE.md, .cursorrules, etc.). Flag: naming convention violations,
    functions with cyclomatic complexity above 10, missing error handling,
    and business logic without test coverage.

    ### Architectural Concerns
    Note: inappropriate dependency directions between modules, abstractions
    that will be difficult to test or extend, and deviations from the
    project's established patterns.

    ## Output Format

    Produce a Markdown table with these columns:
    Severity | File | Line(s) | Dimension | Finding | Recommendation

    Use these severity ratings: Critical / High / Medium / Low / Informational

    Sort the table by Severity descending (Critical first).

    After the table, write a one-paragraph executive summary: overall code
    health assessment, the single most important finding, and whether you
    recommend this code for merge as-is, merge after addressing High/Critical
    findings, or do-not-merge.
  invocation_trigger: "slash-command"
```

### Step 7: Add Preconditions

Tell future users of your skill what context they need:

```yaml
preconditions:
  - type: "file-selection"
    description: >
      One or more source code files should be open in the current context.
      The skill reviews whatever the tool has provided as context.
    required: true
  - type: "project-context"
    description: >
      A CLAUDE.md or .cursorrules file in the project root improves the
      quality of style feedback by providing project-specific conventions.
    required: false
```

### Step 8: Validate the Skill

Before doing anything else with your skill, run the validator. It checks the schema structure, verifies that all `{{variable}}` references in the body have parameter definitions, and ensures your semver string is valid:

```bash
laup skill validate code-review.yaml
```

A clean skill produces output like this:

```text
Validating code-review.yaml...

Schema conformance    OK
Parameter references  OK  (1 referenced, 1 defined)
Version format        OK  (1.0.0)
Tool compatibility    OK  (4 tools declared)
Dependency format     OK  (none declared)

Validation passed: 0 errors, 0 warnings
```

If you have a problem — for example, a `{{variable}}` in the body with no matching parameter definition — the validator tells you exactly what is wrong:

```text
Validation failed: 1 error

  ERROR  Unresolved variable reference: {{language}}
         Variable referenced in prompt.body at line 34 has no entry in
         the parameters block. Add a parameter definition for "language"
         or remove the reference from the prompt body.
```

Fix any errors before proceeding. Warnings do not block publication but are worth understanding.

### Step 9: Preview the Rendering

The `laup skill simulate` command runs your skill through a tool's renderer and shows you exactly what the rendered artifact will look like, without writing anything to your machine. Use this to verify that your skill will appear correctly in each tool before installing it:

```bash
laup skill simulate code-review.yaml --tool=claude-code
```

The output shows the full content of the Markdown file that would be created at `~/.claude/skills/code-review.md`. You can check that your prompt body looks right, that parameter placeholders appear where you expect them, and that the structure makes sense.

```bash
laup skill simulate code-review.yaml --tool=cursor
```

For Cursor, the simulation shows the Notepad title, description, and content that would be created through Cursor's extension API.

```bash
laup skill simulate code-review.yaml --all-tools
```

The `--all-tools` flag simulates rendering for every tool in your compatibility matrix in a single command. This is the fastest way to catch tool-specific rendering issues before installation.

### Step 10: Install the Skill Locally

Once the simulation output looks correct, install the skill into your local environment:

```bash
laup skill install ./code-review.yaml
```

LAUP installs the skill for all registered tools on your machine. If you have Claude Code, Continue.dev, and Gemini CLI configured in your LAUP adapter, it installs the skill for all three simultaneously. You will see output like:

```text
Installing @your-username/code-review v1.0.0...

  claude-code     Installed  ~/.claude/skills/code-review.md
  cursor          Installed  Notepad "CodeReview" created
  continue-dev    Installed  /code-review added to .continue/config.yaml
  gemini-cli      Installed  ~/.gemini/plugins/code-review.json

Installation complete. Skill is ready to use.
```

### Step 11: Use the Skill

Open Claude Code and type:

```text
/code-review
```

The skill invokes with `focus_area` set to its default value of `"all"`. To override the default and focus on security:

```text
/code-review focus_area=security
```

In Continue.dev the syntax is similar:

```text
/code-review --focus-area=security
```

In Cursor, type `@CodeReview` in the chat input to reference the Notepad. Since Cursor does not support passing parameters at invocation time, the Notepad content uses the default value of `"all"` for `focus_area`. If you want a security-focused review in Cursor, you can type `@CodeReview focus on security` and the model will adjust based on your chat context.

---

## 4. Variable Substitution Syntax

Variable substitution is how portable skills are parameterized. The `{{double-brace}}` syntax in your prompt body is a placeholder that LAUP replaces with a concrete value at invocation time. Understanding the substitution rules is essential for writing skills that behave predictably.

### Simple Substitution

The basic form is `{{variable_name}}` where `variable_name` matches the `name` field of a parameter definition exactly, including case. The substitution is a simple string replacement: every occurrence of `{{variable_name}}` in the prompt body is replaced with the resolved string value of that parameter.

```yaml
prompt:
  body: |
    Review this code for {{focus_area}} issues.
    Target language: {{language}}
```

Given `focus_area=security` and `language=Python`, the resolved prompt becomes:

```text
Review this code for security issues.
Target language: Python
```

Substitution is literal. If the parameter value contains characters that look like YAML syntax, template syntax, or anything else, they are substituted literally without interpretation. A value of `"{{nested}}"` substitutes the literal string `{{nested}}`; it does not trigger recursive substitution. A value containing newlines inserts those newlines into the prompt body. A value containing Markdown formatting will be rendered as Markdown in tools that support it.

### Default Values in the Template

If a parameter is optional and has a `default` defined in the parameters block, the default value is used when the parameter is not provided at invocation time. You do not need any special template syntax to express this: the default is defined in the schema, not in the prompt body.

However, the schema also supports inline defaults using the pipe syntax `{{variable_name|default_value}}` as a convenience for simple cases where you want to make the default visible directly in the prompt body. This form is semantically equivalent to declaring a default in the parameters block, but it is visible inline in the prompt:

```yaml
prompt:
  body: |
    Language: {{language|auto-detect}}
    Severity threshold: {{severity_threshold|Low}}
```

The inline default does not replace the parameters block definition. If both are present, the parameters block takes precedence — the inline default is used only as a fallback if neither the invocation nor the parameters block provides a value. For clarity, prefer declaring all defaults in the parameters block and avoid the inline syntax in complex skills.

### What Happens When a Required Parameter is Missing

If a parameter is declared as `required: true` with no `default`, and the developer invokes the skill without providing that parameter, the invocation fails before the prompt is submitted to the model. The developer sees a structured error message:

```text
Error: Missing required parameter "migration_file"

  Skill: @your-org/db-migration-review v2.0.0
  Parameter: migration_file (required, no default)
  Description: Path to the SQL migration file to review.

  Provide this parameter when invoking the skill:
    /db-migration-review migration_file=path/to/migration.sql
```

The invocation does not proceed in a degraded state with an empty placeholder visible in the model's prompt. Failing loudly with a clear error is preferable to submitting a prompt with literal `{{migration_file}}` text in it, which would confuse both the model and the developer.

### What is NOT Supported

The variable substitution system is intentionally limited. The prompt body supports only simple value substitution — no loops, no conditionals, no function calls, and no recursive template evaluation.

You cannot write:

```yaml
# This is not valid — conditionals are not supported
prompt:
  body: |
    {% if focus_area == "security" %}
    Focus exclusively on security vulnerabilities.
    {% else %}
    Review all dimensions.
    {% endif %}
```

You cannot write:

```yaml
# This is not valid — loops are not supported
prompt:
  body: |
    {% for file in selected_files %}
    Review {{file}} for issues.
    {% endfor %}
```

These constraints are deliberate. Supporting template evaluation would require executing code at skill rendering time, which creates an injection attack surface and makes skill behavior unpredictable and difficult to audit. Skills that appear to do the same thing but behave differently based on hidden parameter combinations are a trust and debugging problem for everyone who installs them.

If your skill needs to behave substantially differently based on a parameter value, the right approach is to write multiple focused skills rather than one skill with complex internal logic. If the variation is minor — a different sentence, a different emphasis — write both variants into the prompt body and let the model handle the conditional logic based on the parameter value it receives as context. Language models are good at following instructions like "focus particularly on X if X is specified; review all dimensions if X is 'all'".

### How Parameters are Provided at Invocation Time

Each tool uses its own syntax for passing parameters to a skill at invocation time. LAUP adapters normalize these into the same parameter resolution logic.

In **Claude Code**, parameters are passed as space-separated `key=value` pairs after the slash command:

```text
/code-review focus_area=security language=Python
```

In **Continue.dev**, parameters are passed using `--key=value` flag syntax:

```text
/code-review --focus-area=security --language=Python
```

Note that Continue.dev normalizes parameter names by converting underscores to hyphens in the CLI flag syntax, so the parameter named `focus_area` in the schema is passed as `--focus-area`.

In **Cursor**, there is no runtime parameter syntax. All parameters are resolved to their defaults when the Notepad is created during installation. If you need a different value, you interact with Cursor normally — type your message including context like "focus on security" — and the model interprets it from your chat message alongside the injected Notepad content.

In **Gemini CLI**, parameters follow Gemini CLI's plugin argument syntax:

```text
/code-review --focus-area=security --language=Python
```

In **OpenCode**, parameters are passed as `key=value` pairs:

```text
/code-review focus_area=security
```

---

## 5. Tool-Specific Rendering Hints

Rendering hints exist for a specific and narrow purpose: allowing you to customize how your skill appears in each tool's native UI without changing the prompt body that the model receives. They are cosmetic packaging, nothing more. If you find yourself wanting to change the model's instructions for a specific tool, you need a different skill, not a rendering hint.

### When to Use Rendering Hints

Use rendering hints when:

- You want your skill's Markdown file in Claude Code to have a descriptive title comment at the top, making it easier for developers to understand when browsing `~/.claude/skills/` directly.
- You want the Cursor Notepad title to include your organization's name for discoverability in Cursor's Notepad panel.
- You want the Continue.dev slash command description to list the available parameters, because Continue.dev shows this description in its command palette.
- You want GitHub Copilot to apply the skill's context injection only in specific circumstances.

Do not use rendering hints when:

- You want the model to behave differently in different tools. Write two skills.
- You want to add tool-specific instructions that are not in the prompt body. This is not supported and will be rejected by the validator.
- You want to override the invocation name (e.g., make the skill `/cr` in Claude Code but `/code-review` in Gemini CLI). The invocation name is part of the compatibility matrix declaration, not a rendering hint.

### A Complete Example with Three Tools

Here is a skill fragment showing rendering hints for Claude Code, Cursor, and Continue.dev:

```yaml
rendering_hints:
  claude-code:
    frontmatter: |
      # Security Audit
      Performs a deep security audit of the selected files. Checks for
      OWASP Top 10 vulnerabilities, insecure dependency usage, and
      secrets in code.
    footer: |
      ---
      *Skill: @acme/security-audit v1.2.0 | Maintained by the security team*
  cursor:
    notepad_title: "Security Audit (ACME)"
    notepad_description: >
      Deep security audit covering OWASP Top 10, insecure dependencies, and
      secrets detection. Use @SecurityAudit(ACME) when reviewing sensitive
      code paths or before any external-facing release.
  continue-dev:
    slash_command_description: >
      Run a deep security audit on the current file selection.
      Options: --vulnerability-class [owasp|secrets|dependencies|all],
               --severity-threshold [Critical|High|Medium|Low]
```

The rendered Claude Code Markdown file will look like this:

```markdown
# Security Audit
Performs a deep security audit of the selected files. Checks for
OWASP Top 10 vulnerabilities, insecure dependency usage, and
secrets in code.

[...full prompt body here...]

---
*Skill: @acme/security-audit v1.2.0 | Maintained by the security team*
```

The Cursor Notepad will be created with the title "Security Audit (ACME)" and the description text, making it clearly branded and easy to find in Cursor's panel.

The Continue.dev command palette will show the `slash_command_description` text when a developer types `/security-audit` in Continue.dev, listing the available parameters inline in the IDE.

### What Can and Cannot be Overridden Per Tool

The following table summarizes what each tool's rendering hint section can control:

| Override | Claude Code | Cursor | Continue.dev | GitHub Copilot | Gemini CLI | OpenCode |
|---|---|---|---|---|---|---|
| Frontmatter / title comment | `frontmatter` | - | - | - | - | - |
| Footer / attribution text | `footer` | - | - | - | - | - |
| Display name / title | - | `notepad_title` | - | - | - | - |
| Description / help text | - | `notepad_description` | `slash_command_description` | - | - | - |
| Injection scope | - | - | - | `injection_scope` | - | - |
| Injection condition | - | - | - | `injection_condition` | - | - |

The prompt body cannot be overridden in any tool's rendering hint section. Schema validation rejects any rendering hint that attempts to modify the prompt content.

---

## 6. Skill Composition

As you build more skills, you will notice repeated content. A severity rubric that appears in three different review skills. A standard output format that eight skills all use. Shared definitions of vulnerability categories. Skill composition allows you to extract this shared content into standalone library skills and declare dependencies on them, so that each individual skill stays focused and the shared content is maintained in one place.

### Declaring a Dependency

Dependencies are declared in the `dependencies` block of your skill file. Each entry specifies the skill ID of the dependency and a version range using standard semver notation:

```yaml
dependencies:
  - skill_id: "laup/severity-rubric"
    version: "^1.0.0"
    required: true
  - skill_id: "laup/owasp-definitions"
    version: ">=2.0.0 <3.0.0"
    required: false
```

A `required: true` dependency is a hard requirement. If the dependency cannot be installed — because it does not exist in the registry, because no version satisfies the range, or because it conflicts with another dependency — the installation of your skill fails. Your skill must not be installed without this dependency because it would not function correctly.

A `required: false` dependency is an optional enhancement. Your skill works without it but produces better results when it is present. Optional dependencies are installed automatically when they are available and compatible; their absence does not block installation.

### How Dependencies are Resolved and Installed

When a developer installs your skill, LAUP performs dependency resolution before confirming the installation. The resolver builds a complete dependency graph by recursively examining the `dependencies` block of your skill and all of your skill's transitive dependencies. For each dependency in the graph, it finds the newest published version that satisfies the declared version range. It checks whether each dependency is already installed in the project and whether the installed version is compatible with the required range.

If the dependency graph is conflict-free, the installer presents the developer with a summary and asks for confirmation:

```text
Installing @acme/security-audit v1.2.0...

  Dependencies to install:
    laup/severity-rubric v1.4.0     (required by @acme/security-audit)
    laup/owasp-definitions v2.1.0   (required by @acme/security-audit, optional)

  Total: 3 skills will be installed.

  Proceed? [Y/n]
```

Dependencies are installed in reverse-dependency order: your skill's dependencies are installed before your skill itself, so that when your skill is rendered, all of its dependencies are already available.

### Avoiding Circular Dependencies

A circular dependency is when skill A depends on skill B which depends back on skill A (either directly or through a chain of other skills). Circular dependencies cannot exist in the published marketplace — the publication pipeline detects them and rejects any skill that would create a cycle, with an error message showing the full cycle path.

The practical rule to avoid circular dependencies is: if skill A and skill B both need shared content, extract that shared content into a third skill C that has no dependencies, and have both A and B depend on C. Library skills — skills that define rubrics, vocabulary, or standard formats but do not themselves do any reviewing or generating — should have no dependencies at all.

### Best Practices for Skill Composition

Keep library skills focused on a single concept. A skill named `laup/severity-rubric` should define only the severity classification system; it should not also include formatting rules and vulnerability definitions. Focused library skills are more reusable than broad ones, because many different application skills can depend on a narrow library skill without pulling in content they do not need.

Avoid deep dependency chains. If your skill depends on A which depends on B which depends on C, you have a three-level chain. Chains deeper than two or three levels become difficult to reason about: a change to C can have non-obvious effects on your skill's rendered output, and version conflicts become more likely as the number of intermediate dependencies grows. Flat dependency graphs are easier to maintain.

When you update a library skill that other skills depend on, apply the same breaking-change rules that apply to any skill: if you change the prompt content in a way that alters meaning, increment the MAJOR version. Any skill that declared `required: "^1.0.0"` will not auto-update to your v2.0.0, which protects those skills' authors from surprise changes. They can evaluate the v2.0.0 change and choose to update their version range when ready.

---

## 7. Testing Your Skill

A skill file that passes schema validation is syntactically correct but not necessarily functionally correct. Parameter substitution might not work as expected, a required parameter might fail silently instead of producing a clear error, or the rendered output for a specific tool might be malformed in a subtle way. The LAUP skill testing framework gives you structured tools to catch these problems before your skill reaches the people who install it.

### Schema Validation: `laup skill validate`

Schema validation is the first layer and the fastest to run. It requires no platform connection and no installed tools:

```bash
laup skill validate code-review.yaml
```

The validator checks:

- All required fields are present and have values of the correct type.
- Every `{{variable}}` reference in the prompt body has a corresponding parameter definition. Unreferenced parameter definitions produce warnings (they are likely either dead code or a typo in the parameter name).
- The version string is valid semver.
- For each tool in the compatibility matrix, the invocation syntax is appropriate for that tool (e.g., the Cursor invocation uses `@Name` format, not a slash command).
- Each dependency entry has a valid LAUP skill ID and a valid semver range.
- If a tests block is present, each test case has the required fields.

The exit code is `0` for a clean validation, `1` for warnings only, and `2` for errors. This makes `laup skill validate` composable with CI/CD pipelines: a non-zero exit code blocks the pipeline and surfaces the validation output. Use `--json` flag for machine-readable output:

```bash
laup skill validate code-review.yaml --json
```

### Rendering Simulation: `laup skill simulate`

The second layer runs your skill through each supported tool's renderer to verify that the rendered output is well-formed and matches your expectations:

```bash
laup skill simulate code-review.yaml --tool=claude-code
laup skill simulate code-review.yaml --tool=cursor
laup skill simulate code-review.yaml --tool=continue-dev
laup skill simulate code-review.yaml --all-tools
```

Simulation invokes the real renderers against your skill definition using a mock delivery context — nothing is written to your machine. The output for each tool shows the exact rendered artifact: the full content of the Markdown file for Claude Code, the Notepad entry structure for Cursor, the JSON slash command config fragment for Continue.dev. Inspect each output carefully:

- Does the prompt body appear intact and correctly formatted?
- Are parameter placeholders in the right positions?
- For Claude Code, does the frontmatter (if you declared one) appear at the top?
- For Cursor, is the notepad title what you intended?
- For Continue.dev, is the slash command description visible and helpful?

The simulation also validates rendering hint application: if you declared hints for a tool, they must appear in the rendered output. A rendering hint that has no visible effect signals either a malformed hint or a rendering bug worth investigating before publication.

### Writing Test Cases

The most powerful testing layer is the `tests` block in your skill schema. Test cases specify concrete parameter inputs and assert that the rendered prompt has specific properties. These tests are repeatable, shareable (the test cases travel with the skill definition), and runnable in CI/CD.

```yaml
tests:
  - name: "default-render"
    description: "Skill renders correctly with no parameters provided"
    input:
      parameters: {}
    expected_behavior: "renders_without_error"

  - name: "security-focus"
    description: "focus_area parameter is substituted into the prompt"
    input:
      parameters:
        focus_area: "security"
    expected_behavior: "parameter_substituted:focus_area"

  - name: "security-focus-content-check"
    description: "Security focus renders the security section prominently"
    input:
      parameters:
        focus_area: "security"
    expected_behavior: "prompt_contains:Focus area for this review: security"

  - name: "high-complexity-threshold"
    description: "Integer parameter substitution works correctly"
    input:
      parameters:
        focus_area: "all"
        complexity_threshold: 20
    expected_behavior: "prompt_contains:complexity_threshold"
```

The `expected_behavior` field supports these assertion types:

- `renders_without_error`: The skill renders without throwing a validation or substitution error. This is the minimum baseline test; include it for every skill.
- `parameter_substituted:{param_name}`: The rendered prompt does not contain the literal `{{param_name}}` text (verifying that substitution occurred). This catches cases where a parameter reference in the body does not match the parameter name in the schema.
- `prompt_contains:{substring}`: The rendered prompt contains the specified substring after substitution. Use this to verify that parameter values appear where you expect them and that required prompt sections are present.
- `prompt_not_contains:{substring}`: The rendered prompt does not contain the specified substring. Use this to verify that conditional phrasing is not leaking into the output when a parameter is set to a value that should suppress it.
- `fails_with_missing_parameter:{param_name}`: The render fails because a required parameter was not provided and has no default. Use this to verify that required parameters are correctly declared and that missing them produces a failure rather than a silent empty substitution.

### Running Tests: `laup skill test`

Execute all test cases in your skill's `tests` block with:

```bash
laup skill test code-review.yaml
```

The output reports each test case and each assertion within it:

```text
Running test suite for @your-username/code-review v1.0.0
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  default-render
    renders_without_error                                  PASS

  security-focus
    parameter_substituted:focus_area                       PASS

  security-focus-content-check
    prompt_contains:Focus area for this review: security   PASS

  high-complexity-threshold
    prompt_contains:complexity_threshold                   PASS

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
4 test cases passed, 0 failed
```

A failing test shows the assertion that failed and what it found:

```text
  security-focus-content-check
    prompt_contains:Focus area for this review: security   FAIL
      Expected prompt to contain: "Focus area for this review: security"
      Actual rendered prompt (excerpt):
        "...focus_area issues.
         Target language: all..."
      Hint: Check that the variable reference in your prompt body matches
            the parameter name exactly. Found "focus_area" as a variable
            name; expected "Focus area for this review: {{focus_area}}".
```

### Conformance Requirements for Marketplace Publication

To publish a skill to the public `laup/` namespace — the curated official namespace — your skill must include a minimum conformance test suite:

1. A default render test with an empty parameters object that asserts `renders_without_error`.
2. For each required parameter: a test case that omits that parameter and asserts `fails_with_missing_parameter:{param_name}`.
3. At least one full-parameter test that provides valid values for all parameters and asserts both `renders_without_error` and at least one `prompt_contains` assertion.

Skills published to organization namespaces (`@org/`) are strongly encouraged but not required to include these tests. The marketplace listing displays a "Conformance Tested" badge for skills with passing tests, which is a visible quality signal to potential installers. All else being equal, developers install tested skills over untested ones.

---

## 8. Publishing to the Marketplace

Once your skill is validated, tested, and working well in local simulations, you can publish it to the LAUP Skill Marketplace, making it installable by your team or the broader community with a single CLI command.

### Pre-Publication Checklist

Before running `laup skill publish`, go through this checklist:

- All required metadata fields are filled in: `id`, `name`, `version`, `description`, `author`.
- The description is helpful and specific — a developer reading it should know within two sentences whether this skill is relevant to them.
- The compatibility matrix correctly lists the tools you have actually tested the skill in. Do not claim support for a tool you have not simulated and verified.
- All `{{variable}}` references in the prompt body have corresponding parameter definitions with descriptions that a developer can understand.
- Required parameters have clear descriptions explaining what to pass.
- Optional parameters have sensible default values, not null.
- Your skill includes at least one test case (required for the `laup/` namespace; strongly recommended everywhere).
- `laup skill validate` passes with zero errors.
- `laup skill test` passes with zero failures.
- `laup skill simulate --all-tools` shows correct rendering for all declared tools.
- You have set a license in the metadata block (required for the `laup/` public namespace).

### Publishing

With a clean validation, publish with:

```bash
laup skill publish code-review.yaml
```

The CLI sends your skill file to the Skill Registry Service, which performs server-side validation (the same checks as `laup skill validate`, plus namespace ownership verification, version collision check, and content safety scanning). If everything passes, your skill is published.

For skills published to organization namespaces (`@org/`), publication is immediate. The skill is available to organization members as soon as the command returns.

For skills published to the public `laup/` namespace, the skill enters `pending-review` status. A member of the LAUP curation team reviews it for quality, safety, and accuracy of the compatibility matrix. Review typically completes within 2 business days. You will receive an email notification when your skill is approved and becomes publicly discoverable, or if the reviewer requests changes.

### Namespaces

Your skill's namespace determines who can discover and install it:

- **`laup/`**: Public, curated. Discoverable by all LAUP users. Requires curator review. For community-quality skills of broad utility.
- **`@your-org/`**: Organization-private. Only discoverable by authenticated members of your organization. No curator review required. For proprietary team skills.
- **`@your-org/your-team/`**: Team-private. Only discoverable by members of a specific team within your organization. For highly domain-specific skills maintained by a single team.
- **`@your-username/`**: Personal. Only discoverable by you. No review required. For personal skills and works in progress.

Your skill's namespace is determined by the `id` field in the metadata block. You must have write access to the namespace you publish to. Organization and team namespace access is managed by your LAUP administrator.

### Semantic Versioning: When to Bump What

Every publication must increment the version number. Getting versioning right matters because teams pin their skills to version ranges, and an unexpected breaking change in a `MINOR` or `PATCH` release breaks their workflows.

Increment the **MAJOR** version (e.g., `1.0.0` to `2.0.0`) when you make a breaking change:

- You change the prompt body in a way that materially alters what the model does — adding a review dimension, changing the output format, altering severity classifications, or rewording instructions in a way that changes the scope of the review.
- You remove a parameter (any script or CI system passing that parameter will now fail).
- You rename a parameter.
- You add a new required parameter with no default (existing invocations without the new parameter will fail).
- You remove a tool from the compatibility matrix (users on that tool will lose the skill on their next sync).
- You change the `invocation_trigger`.

Increment the **MINOR** version (e.g., `1.0.0` to `1.1.0`) when you make a backward-compatible addition:

- You add a new optional parameter with a non-null default.
- You add a new tool to the compatibility matrix.
- You add or update test cases without changing the prompt.

Increment the **PATCH** version (e.g., `1.0.0` to `1.0.1`) for backward-compatible fixes:

- You fix a typo in the prompt body that does not change meaning.
- You update rendering hints without changing the prompt body.
- You improve the description, tags, or other metadata fields.
- You update the skill's preconditions or postconditions.

When in doubt, increment MAJOR. Users who have pinned to `^1.0.0` will not auto-update to `2.0.0`; they have to actively decide to upgrade. This is the correct behavior for breaking changes. Users who are surprised by a breaking change in a MINOR update will stop pinning to flexible ranges, which makes the ecosystem more fragile for everyone.

### Updating a Published Skill

To publish an updated version:

1. Edit `code-review.yaml` and increment the version field.
2. Run `laup skill validate code-review.yaml` and fix any issues.
3. Run `laup skill test code-review.yaml` and fix any failures.
4. Publish the new version:

```bash
laup skill publish code-review.yaml --version=1.1.0
```

The `--version` flag overrides the version in the file. This is useful if you want to keep the version in your file at a working value during development and set the publication version explicitly at publish time. If the flag is omitted, the version from the file is used.

Projects that have pinned to a caret range (e.g., `^1.0.0`) and have auto-update enabled will receive the `1.1.0` version automatically on their next sync. Projects pinned to an exact version (e.g., `1.0.0`) will not update.

### Deprecating a Skill Version

When you want to steer users away from an old version without deleting it, deprecate it. Deprecated versions remain available for download but display a warning in tools and appear lower in marketplace search results:

```bash
laup skill deprecate @your-username/code-review@1.0.0 \
  --reason="Version 1.0.0 uses an older review rubric. Upgrade to v2.0.0 for improved security coverage." \
  --replacement="@your-username/code-review@>=2.0.0"
```

Deprecated versions must remain available for at least 90 days before they can be deleted. This gives teams time to test the replacement and update their version pins. Deleting a version during the 90-day window is blocked by the registry. After the retention period, you may delete the version:

```bash
laup skill delete @your-username/code-review@1.0.0
```

Deletion is irreversible and triggers removal of the rendered artifacts from all tool adapters that have the deprecated version installed.

---

## 9. Skill Best Practices

Writing a skill that works in one tool is straightforward. Writing a skill that works well in six tools, that produces consistent and useful output regardless of how it is invoked, and that people are glad they installed three months later — that takes more thought. These practices are distilled from the experience of the LAUP platform team and early skill authors.

### Write for the Lowest-Common-Denominator Tool First

Before thinking about rendering hints or tool-specific optimizations, write a prompt body that would work correctly if it were dropped into any basic text field in any AI tool. Do not rely on any tool-specific context injection, MCP server access, or sub-agent capabilities in your core prompt. This is the prompt body your skill declares, and it is the same body that every tool's renderer uses.

Once the core prompt is solid, use rendering hints to add cosmetic improvements for tools that support them. Use the compatibility matrix's `requires_version` field to declare when a skill requires a tool feature that is not universally available. But always start from a prompt that works without any of those enhancements.

### Keep Prompt Bodies Concise

There is a natural temptation to write an exhaustive prompt that covers every edge case, every exception, every output format detail. Resist it. Verbose prompts have two failure modes. First, in tools with limited context windows or context injection limits, a very long prompt body competes with the developer's own context for space in the model's attention. Second, models perform better with clear, structured prompts than with encyclopedic ones — more words do not automatically mean better instructions.

A good prompt body is long enough to be unambiguous and short enough to be read in under two minutes. Use numbered lists and headers to structure complex instructions instead of dense paragraphs. If a prompt genuinely needs to be long, consider splitting it into a library skill that defines shared concepts and an application skill that references the library.

### Use Parameters for the Variable Parts; Do Not Hardcode Project-Specific Values

If you find yourself writing a skill with a hardcoded database table name, a hardcoded team name, or a hardcoded directory path, stop. Those are project-specific values that will make your skill useless to anyone outside your specific project. Extract them as parameters.

The same applies to values that are likely to change over time: a current library version, a compliance standard version number, a coding standard document name. Parameters make skills adaptable; hardcoded values make skills brittle.

### Test in at Least Two Tools Before Publishing

Simulating rendering is not the same as using the skill in real tool sessions. Before publishing, actually invoke your skill in at least two different tools and verify that:

- The model receives the prompt you intended, with parameters substituted correctly.
- The output format you requested in the prompt body is actually produced.
- The invocation experience feels natural in each tool — the slash command name is intuitive, the parameter syntax is documented (either in the Continue.dev description or via `laup skill info`).

If you only own one tool, ask a colleague who uses a different tool to run `laup skill install ./code-review.yaml` locally and test it. The cross-tool testing burden is smaller than it sounds once you have the simulation workflow in place.

### Include Preconditions: Tell Users What Context the Skill Needs

A skill that silently produces poor results because the developer did not have the right context set up is frustrating. A skill that clearly tells you "this skill works best with a project context file" gives you something actionable. Always declare preconditions honestly. If your skill only makes sense when a file is selected, declare `type: "file-selection"` with `required: true`. If it benefits from a git repository but works without one, declare it with `required: false`.

Preconditions also appear in the marketplace listing. A clear preconditions list helps developers evaluate whether a skill fits their workflow before they install it, reducing install-and-regret.

### Version Conservatively: Breaking Changes Require a MAJOR Bump

Teams that build automation around your skill — CI pipelines that parse your skill's output, team conventions that depend on your skill's output format, multiple developers who have learned the invocation syntax — are relying on stability. When you change something that affects any of these, increment MAJOR. The cost is minor: users who want the new behavior update their version pin. The cost of an unannounced breaking change in a MINOR release is much higher: broken workflows, confused developers, and loss of trust in the skill's reliability.

If you are unsure whether a change is breaking, apply this test: could an existing user's workflow produce a different result after this update, without them changing anything in their invocation? If yes, it is a breaking change. Increment MAJOR.

---

## 10. Complete Worked Examples

The following two complete skill files are ready to install and use. They illustrate the full schema with every block in use. Annotated inline comments explain the choices made.

### Example 1: `database-migration-review.yaml`

This skill reviews a SQL migration file for safety issues before merge. It is parameterized for the database system and an estimated row count, which calibrate the severity of lock safety warnings. It supports five tools and includes a full test suite.

```yaml
schema_version: "1"

metadata:
  # Using a personal namespace for this example. In a team setting,
  # this would be @your-org/database-migration-review.
  id: "@your-username/database-migration-review"
  name: "Database Migration Review"
  version: "1.0.0"
  description: >
    Reviews a SQL migration file for correctness, safety, and reversibility
    before it is merged and deployed to production. Checks for missing rollback
    scripts, lock-heavy DDL operations that may cause downtime, unsafe data
    migrations, foreign key and index creation patterns, and adherence to the
    project's migration naming conventions. Produces a structured report with
    a clear PASS / REVIEW REQUIRED / BLOCKED verdict.
  author: "your-name@your-org.com"
  tags:
    - database
    - sql
    - migrations
    - safety
    - review
    - postgresql
    - mysql
  license: "MIT"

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
    You are reviewing a SQL migration file before it is deployed to production.
    Your review must be safety-focused and thorough. Assume this migration will
    run against a live database.

    Database system: {{db_system}}
    Estimated rows in the largest affected table: {{estimated_row_count}}

    Evaluate the migration against each dimension below. For each issue found,
    assign one of these ratings:

    - BLOCKER — Do not deploy. Must be fixed before this migration can merge.
    - WARNING — Proceed with caution. Review with a DBA before deploying.
    - SUGGESTION — Best practice improvement. Low urgency.

    ## Dimension 1: Reversibility
    - Is a down-migration (rollback) script present alongside the up-migration?
    - Can every operation in the up-migration be reversed without data loss?
    - For destructive operations (DROP COLUMN, DROP TABLE, TRUNCATE), is there
      an explicit data archival step documented?
    - If irreversibility is intentional, is it clearly documented with a
      justification in the migration file?

    ## Dimension 2: Lock Safety
    - Identify all DDL operations that acquire table-level or row-level locks.
    - For {{db_system}}, describe the lock mode and the expected duration at
      {{estimated_row_count}} rows.
    - Flag any operation likely to cause more than 5 seconds of table
      unavailability as a BLOCKER unless the operation uses an online DDL
      approach appropriate for {{db_system}} (e.g., CONCURRENTLY for
      PostgreSQL, pt-online-schema-change or gh-ost for MySQL).
    - Check that new indexes are created using CONCURRENTLY (PostgreSQL) or
      equivalent non-locking patterns.

    ## Dimension 3: Data Integrity
    - Are all new NOT NULL columns given a safe default value for the backfill
      before the NOT NULL constraint is applied?
    - Are foreign key constraints added in a separate migration step or using
      NOT VALID + VALIDATE CONSTRAINT (PostgreSQL) to avoid a full table scan
      with a lock?
    - Are any UNIQUE constraints being added to a column that may contain
      existing duplicates? If so, flag as BLOCKER until duplicates are resolved.
    - Does the migration modify data in a way that could be inconsistent if
      the migration is run multiple times? (i.e., is it idempotent?)

    ## Dimension 4: Convention Compliance
    - Does the migration filename follow the project's naming convention
      (typically YYYYMMDDHHMMSS_brief_description.sql)?
    - Are all new table and column names snake_case?
    - Are there any hardcoded environment-specific values (hostnames, IPs,
      non-portable defaults) that should be parameterized?
    - Is the migration file clearly commented, explaining the purpose of
      each operation for future reviewers?

    ## Output Format

    Begin your response with a verdict on its own line:
    PASS | REVIEW REQUIRED | BLOCKED

    Then produce a findings table with these columns:
    Rating | Dimension | Location | Issue | Recommendation

    If no issues are found in a dimension, include a single row for that
    dimension with Rating "PASS" and "No issues found" in the Issue column.

    If any BLOCKERs are present, end with a "## How to Fix Blockers" section
    that gives specific, actionable remediation steps for each BLOCKER.
  invocation_trigger: "slash-command"

parameters:
  - name: "db_system"
    type: "string"
    description: >
      The target database system. Used to tailor lock safety analysis and
      recommend system-specific online DDL approaches (e.g., CONCURRENTLY
      for PostgreSQL, gh-ost for MySQL).
    required: false
    default: "postgresql"
    enum:
      - "postgresql"
      - "mysql"
      - "mariadb"
      - "sqlite"
      - "mssql"

  - name: "estimated_row_count"
    type: "string"
    description: >
      An estimate of the number of rows in the largest table affected by
      this migration. Used to calibrate lock duration risk. Accepts plain
      numbers ("1000000") or human-readable strings ("10 million").
      Use "unknown" if you do not know.
    required: false
    default: "unknown"

rendering_hints:
  claude-code:
    frontmatter: |
      # Database Migration Review
      Reviews a SQL migration for lock safety, reversibility, data integrity,
      and convention compliance before it is deployed to production.
    footer: |
      ---
      *Skill: @your-username/database-migration-review v1.0.0*
      *Open the migration file before invoking. Defaults: db_system=postgresql*
  cursor:
    notepad_title: "DB Migration Review"
    notepad_description: >
      Reviews a SQL migration file for production safety. Covers reversibility,
      lock safety, data integrity, and convention compliance. Use
      @DBMigrationReview before merging any database migration PR.
  continue-dev:
    slash_command_description: >
      Review the open migration file for production safety.
      Options: --db-system [postgresql|mysql|mariadb|sqlite|mssql],
               --estimated-row-count [number or "unknown"]

preconditions:
  - type: "file-selection"
    description: >
      A SQL migration file should be open in the current context. The skill
      reviews the migration content provided by the tool. For best results,
      open the specific migration file you want to review before invoking.
    required: true
  - type: "git-repository"
    description: >
      The project should be a git repository. Diff context helps the skill
      understand which changes are new versus pre-existing.
    required: false

postconditions:
  - description: >
      A verdict line (PASS / REVIEW REQUIRED / BLOCKED), followed by a
      structured findings table covering all four review dimensions, followed
      by a "How to Fix Blockers" section if any blocking issues were found.

tests:
  - name: "default-render"
    description: "Skill renders correctly with default parameters (no arguments)"
    input:
      parameters: {}
    expected_behavior: "renders_without_error"

  - name: "postgresql-param-substitution"
    description: "db_system parameter is substituted into the prompt body"
    input:
      parameters:
        db_system: "postgresql"
        estimated_row_count: "5000000"
    expected_behavior: "parameter_substituted:db_system"

  - name: "postgresql-content-check"
    description: "PostgreSQL-specific content appears when db_system=postgresql"
    input:
      parameters:
        db_system: "postgresql"
        estimated_row_count: "5000000"
    expected_behavior: "prompt_contains:Database system: postgresql"

  - name: "mysql-content-check"
    description: "MySQL appears in the prompt when db_system=mysql"
    input:
      parameters:
        db_system: "mysql"
        estimated_row_count: "unknown"
    expected_behavior: "prompt_contains:Database system: mysql"

  - name: "row-count-substitution"
    description: "estimated_row_count parameter is substituted"
    input:
      parameters:
        db_system: "postgresql"
        estimated_row_count: "10000000"
    expected_behavior: "prompt_contains:10000000"
```

### Example 2: `pr-description-generator.yaml`

This skill generates a pull request description from the git diff in the current context. It is simpler than the migration review skill — fewer parameters, no enum constraints — and illustrates how an effectively parameterless skill can still benefit from the portable schema structure (metadata, compatibility matrix, preconditions) for shareability and marketplace publication.

```yaml
schema_version: "1"

metadata:
  id: "@your-username/pr-description-generator"
  name: "PR Description Generator"
  version: "1.0.0"
  description: >
    Generates a clear, professional pull request description from the git diff
    in the current context. Produces a summary of what changed and why, a list
    of the significant changes grouped by concern, a testing checklist, and any
    migration or deployment notes that reviewers should be aware of. Suitable
    for use immediately before opening a PR or as a starting point to refine.
  author: "your-name@your-org.com"
  tags:
    - git
    - pull-request
    - documentation
    - generation
    - workflow
  license: "MIT"

compatibility:
  supported_tools:
    - tool: "claude-code"
      invocation: "/pr-description"
      requires_version: ">=1.8.0"
    - tool: "continue-dev"
      invocation: "/pr-description"
      requires_version: ">=0.9.0"
    - tool: "gemini-cli"
      invocation: "/pr-description"
      requires_version: null
    - tool: "opencode"
      invocation: "/pr-description"
      requires_version: null
    # Cursor is intentionally omitted: this skill is most useful with
    # git diff context, which Cursor does not provide easily via @Notepad.

prompt:
  body: |
    You are generating a pull request description based on the git diff and
    any surrounding context available in this session. Write for the PR
    reviewers: your goal is to make their job easier by clearly explaining
    what changed, why it changed, and what they should pay attention to when
    reviewing.

    Audience: {{audience}}
    PR type: {{pr_type}}

    ## Instructions

    Read the diff and any open files in context. Then produce a PR description
    using the structure below. Write in clear, professional prose. Do not use
    filler phrases like "This PR introduces..." or "In this commit...". Start
    sentences directly with the action or outcome.

    ## PR Description Structure

    ### Summary
    One to three sentences. What is the purpose of this change? Why is it
    needed? Avoid restating what is obvious from the diff — explain the
    motivation and the outcome.

    ### What Changed
    A bulleted list of the significant changes, grouped by concern (e.g.,
    "API changes", "Database changes", "UI changes", "Configuration changes").
    Each bullet should be specific enough that a reviewer knows what file or
    component to look at.

    ### Testing
    A Markdown checklist of things a reviewer or QA should verify. Include:
    - Unit test coverage for new logic
    - Integration test scenarios
    - Manual verification steps if applicable
    - Edge cases that are not covered by automated tests

    ### Migration and Deployment Notes
    If this change requires any action during or after deployment (database
    migrations, environment variable changes, cache invalidation, feature flag
    updates, service restarts), list them here. If no special deployment steps
    are needed, write "None — standard deployment applies."

    ### References
    If you can identify related issues, tickets, or previous PRs from the
    diff context or branch name, list them here. If you cannot identify any,
    omit this section entirely.

    ## Tone Guidance
    {{tone_guidance}}
  invocation_trigger: "slash-command"

parameters:
  - name: "audience"
    type: "string"
    description: >
      The primary audience for this PR description. Affects the level of
      technical detail and assumed context in the generated description.
    required: false
    default: "technical peers"
    enum:
      - "technical peers"
      - "engineering manager"
      - "mixed technical and non-technical"

  - name: "pr_type"
    type: "string"
    description: >
      The type of change this PR represents. Used to calibrate which sections
      of the description to emphasize (e.g., a refactor PR emphasizes that
      behavior is unchanged; a feature PR emphasizes the new capability).
    required: false
    default: "feature"
    enum:
      - "feature"
      - "bugfix"
      - "refactor"
      - "dependency-update"
      - "configuration"
      - "documentation"
      - "hotfix"

  - name: "tone_guidance"
    type: "string"
    description: >
      Optional additional guidance for the tone or focus of the description.
      For example: "Emphasize backward compatibility" or "Highlight the
      performance improvement numbers if visible in the diff". Leave as the
      default for standard professional tone.
    required: false
    default: "Use standard professional tone. Be direct and specific."

rendering_hints:
  claude-code:
    frontmatter: |
      # PR Description Generator
      Generates a structured pull request description from the git diff in
      context. Run after staging your changes and opening the diff view.
    footer: |
      ---
      *Skill: @your-username/pr-description-generator v1.0.0*
      *Tip: For best results, ensure the git diff is visible in context.*
  continue-dev:
    slash_command_description: >
      Generate a PR description from the current git diff.
      Options: --audience [technical-peers|engineering-manager|mixed],
               --pr-type [feature|bugfix|refactor|dependency-update|...],
               --tone-guidance "custom guidance string"

preconditions:
  - type: "git-repository"
    description: >
      The project must be a git repository with uncommitted or staged changes
      visible in the tool's context. The skill generates its description from
      the diff content available in the session. Without diff context, the
      output will be generic and less useful.
    required: true
  - type: "file-selection"
    description: >
      Opening the files changed in this PR provides additional context beyond
      the diff alone, improving the accuracy of the testing checklist and
      deployment notes sections.
    required: false

postconditions:
  - description: >
      A structured pull request description with a Summary, What Changed,
      Testing checklist, Migration and Deployment Notes, and (if identifiable)
      References sections. Formatted in Markdown and ready to paste directly
      into a GitHub, GitLab, or Bitbucket PR description field.

tests:
  - name: "default-render"
    description: "Skill renders with all default parameters"
    input:
      parameters: {}
    expected_behavior: "renders_without_error"

  - name: "feature-pr-type-substituted"
    description: "pr_type parameter is substituted into the prompt"
    input:
      parameters:
        pr_type: "feature"
        audience: "technical peers"
        tone_guidance: "Use standard professional tone. Be direct and specific."
    expected_behavior: "parameter_substituted:pr_type"

  - name: "bugfix-content-check"
    description: "bugfix pr_type appears correctly in rendered prompt"
    input:
      parameters:
        pr_type: "bugfix"
        audience: "engineering manager"
        tone_guidance: "Emphasize impact to users and how the fix was verified."
    expected_behavior: "prompt_contains:PR type: bugfix"

  - name: "custom-tone-guidance"
    description: "Custom tone_guidance parameter substitutes correctly"
    input:
      parameters:
        pr_type: "refactor"
        audience: "technical peers"
        tone_guidance: "Emphasize that no behavior changes were introduced."
    expected_behavior: "prompt_contains:Emphasize that no behavior changes were introduced."

  - name: "all-parameters-full-render"
    description: "Full render with all parameters provided"
    input:
      parameters:
        pr_type: "hotfix"
        audience: "mixed technical and non-technical"
        tone_guidance: "Keep language accessible. Explain the user-visible impact."
    expected_behavior: "renders_without_error"
```

---

*This document is part of the LAUP Phase 3 Development series. See DOC-203 for the technical architecture of the Skill Registry Service that executes the schema described here. See DOC-304 for the Marketplace Curation Guidelines that govern which skills are accepted into the public `laup/` namespace. See DOC-201 for the overall LAUP system architecture context.*
