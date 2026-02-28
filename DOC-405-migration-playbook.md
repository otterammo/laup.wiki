# DOC-405: Migration & Adoption Playbook — LAUP (LLM Agent Unification Provider)

| Field          | Value                                                                                   |
|----------------|-----------------------------------------------------------------------------------------|
| Document ID    | DOC-405                                                                                 |
| Version        | 1.0.0                                                                                   |
| Status         | Draft                                                                                   |
| Date           | 2026-02-25                                                                              |
| Authors        | Platform Operations Team                                                                |
| Audience       | Engineering Managers, Platform Engineers, Tech Leads                                    |
| Classification | Internal — Phase 4 Operations                                                           |
| Related Docs   | DOC-101 (PRD), DOC-201 (Architecture), DOC-401 (Deployment), DOC-404 (User Onboarding) |

---

## Table of Contents

1. [Overview](#1-overview)
2. [Migration Readiness Assessment](#2-migration-readiness-assessment)
3. [Migration Architecture Overview](#3-migration-architecture-overview)
4. [Tool-by-Tool Migration Guides](#4-tool-by-tool-migration-guides)
5. [Phased Adoption Rollout](#5-phased-adoption-rollout)
6. [Change Management](#6-change-management)
7. [Rollback Procedures](#7-rollback-procedures)
8. [ROI Measurement Framework](#8-roi-measurement-framework)
9. [Common Migration Pitfalls](#9-common-migration-pitfalls)
10. [Migration Checklist](#10-migration-checklist)

---

## 1. Overview

### 1.1 Purpose of This Playbook

This playbook is the operational guide for engineering managers, platform engineers, and tech leads who are responsible for migrating a development organization from a fragmented multi-tool AI stack to the LLM Agent Unification Provider (LAUP). It complements the deployment guide (DOC-401), which covers infrastructure provisioning, and the end-user onboarding guide (DOC-404), which is written for individual developers. Where DOC-401 answers "how do we install and run LAUP?" and DOC-404 answers "how do I use LAUP as a developer?", this document answers "how do we move a team of real people, with real existing configurations and habits, from what they have today to LAUP?"

That distinction matters because migration is a two-part challenge. The technical part — extracting configuration from existing tool-specific files, translating it into LAUP's canonical schema, registering MCP servers in the MCP Registry, importing skills into the Skill Library, and verifying the results — is tractable and largely automatable. The organizational part — communicating the change, building champions, addressing developer objections, measuring adoption, and maintaining momentum through the inevitable friction of any platform transition — requires deliberate strategy that no amount of automation can substitute for. This playbook addresses both parts with equal weight.

### 1.2 Target Audiences

**Engineering managers** are responsible for team-level adoption outcomes. They need the phased rollout plan (Section 5), the change management playbook (Section 6), and the ROI measurement framework (Section 8). They are accountable for go/no-go decisions at phase transitions and for securing the organizational commitment that makes adoption stick.

**Platform engineers** are responsible for the technical migration work. They need the migration architecture overview (Section 3), the tool-by-tool migration guides (Section 4), the common migration pitfalls reference (Section 9), and the migration checklist (Section 10). They will typically be the ones running `laup migrate` commands, validating import results, and resolving edge cases.

**Tech leads** sit at the intersection of technical and organizational concerns. They need to understand the migration architecture well enough to make informed decisions about migration mode selection, and they need to understand the change management strategy well enough to support their engineering managers in communicating and driving adoption within their teams. The readiness assessment (Section 2) and the rollback procedures (Section 7) are particularly relevant to their accountability for technical risk.

### 1.3 Relationship to Other Documents

This playbook assumes that LAUP has already been deployed into your organization's infrastructure according to the procedures in DOC-401. If LAUP is not yet deployed, begin there. The architecture context established in DOC-201 is referenced throughout this document, particularly the descriptions of the Configuration Hub, Skill Library, Memory Layer, Permission Framework, Agent Handoff Protocol (AHP), MCP Registry, and Cost Dashboard. Readers who are unfamiliar with LAUP's component model should review DOC-201 Section 4 (Component Inventory) before proceeding.

The requirements that motivated LAUP's design — the seven structural hurdles identified in DOC-101 — provide the lens through which this playbook frames migration value. Migration from individual tool configurations to LAUP is valuable precisely because it resolves those seven hurdles at the infrastructure layer rather than requiring each development team to manage them manually. This playbook helps you realize that value in practice.

### 1.4 The Two-Part Migration Challenge

Every LAUP migration involves two distinct workstreams that must be coordinated but should not be conflated.

The **technical migration workstream** concerns data and configuration. It begins with an inventory of what exists today: which tool-specific config files, which MCP servers, which prompt templates and skills, which permission policies, and what the current cost baseline looks like. It proceeds through import, validation, and verification of that data into LAUP's subsystems. It concludes with a confirmed state in which LAUP is the authoritative source of truth for configuration, skills, memory, and permissions, and tool-specific files are being generated from LAUP rather than maintained manually.

The **organizational adoption workstream** concerns people and processes. It begins with stakeholder alignment and communication planning. It proceeds through a phased rollout in which a pilot team gains experience with LAUP, validates the playbook, and generates evidence of value that can be used to persuade subsequent teams. It concludes with org-wide adoption, policy standardization, and ongoing measurement of ROI. The organizational workstream is often the rate-limiting factor: developer trust is earned incrementally, and no amount of technical correctness can substitute for visible, measurable value in developers' daily work.

The phased adoption plan in Section 5 is designed to advance both workstreams in parallel. Each phase has technical deliverables and organizational deliverables, and both must be met before advancing to the next phase.

---

## 2. Migration Readiness Assessment

### 2.1 Why Readiness Assessment Matters

The single most common cause of LAUP migrations that stall or fail is underestimating scope before the first `laup migrate` command is run. Teams discover mid-migration that they have more MCP servers than they thought, or that their permission policies were never formally documented, or that the person who originally wrote the `.cursorrules` file has left the organization. A structured readiness assessment conducted before migration begins surfaces these issues when they are cheapest to resolve.

Plan to spend one to three days on this assessment, depending on team size and configuration complexity. The investment is consistently returned in avoided remediation time during the migration itself.

### 2.2 Pre-Migration Inventory Checklist

Complete every item in this checklist before proceeding to Section 3. Assign a specific person as owner for each item.

#### Tool Configuration Inventory

Walk every repository in scope and catalog the following files wherever they exist. Use the `laup assess` command to automate discovery across a directory tree:

```bash
# Scan a repository root for all recognized tool config files
laup assess --dir /path/to/repo --output inventory.json

# Scan an entire organization's repos (requires GitHub/GitLab token)
laup assess --org my-org --provider github --token $GH_TOKEN --output org-inventory.json
```

The files to look for manually, if you prefer to audit the output:

- `CLAUDE.md`, `~/.claude/CLAUDE.md` (Claude Code project and user-level instructions)
- `.github/copilot-instructions.md` (GitHub Copilot)
- `GEMINI.md` (Gemini CLI)
- `opencode.md` (OpenCode)
- `.cursorrules`, `.cursor/rules/*.mdc` (Cursor)
- `.windsurfrules` (Windsurf)
- `.aider.conf.yml`, `.aider.model.settings.yml` (Aider)
- `.continue/config.json` (Continue.dev)
- Any exported Devin workflow or policy documents

For each file found, record: the repository path, approximate line count, date of last modification, and the identity of the last author (from git log).

#### MCP Server Inventory

Catalog every MCP server currently in use. Sources include: Claude Code's `~/.claude/claude_desktop_config.json`, Cursor's MCP settings, Windsurf's MCP configuration, and any organization-managed MCP configuration files. For each server, record: server name, transport type (stdio, SSE, HTTP), command or URL, authentication method, and which tools currently use it.

```bash
# Discover MCP server references across all tool configs in a directory
laup assess --dir /path/to/repo --report mcp-servers
```

#### Active Skills and Prompt Templates

Catalog all prompt templates currently in use across tools. Sources include: Claude Code's `~/.claude/commands/` directory, Cursor Notepads exports, Continue.dev slash commands defined in `.continue/config.json`, and any shared prompt files in team repositories.

#### Permission and Policy Documentation

Collect all existing permission or policy documentation. This includes: Claude Code's `settings.json` allow/deny lists, Devin's UI-configured policy rules, any organization-level security runbooks that reference AI tool behavior, and any compliance-driven restrictions on AI tool use (e.g., "never send code from repositories tagged confidential to external APIs").

#### Cost Baseline

Pull the last 90 days of spend from every AI tool subscription and API provider in use. Record: tool name, monthly subscription cost, API spend (if applicable), number of seats, and any cost-per-seat metrics you already track. This baseline is required for the ROI measurement framework in Section 8.

### 2.3 Readiness Scoring Matrix

After completing the inventory checklist, score your organization on five dimensions using the scale below. The total score determines your recommended migration approach.

#### Dimension 1: Configuration Documentation Quality (0–4)

| Score | Description                                                                             |
| ----- | --------------------------------------------------------------------------------------- |
| 0     | Config files exist but were never deliberately authored; mostly boilerplate or empty    |
| 1     | Config files contain project-specific instructions but have significant drift           |
| 2     | Config files are intentionally maintained; moderate drift between tool variants         |
| 3     | Config files are well-maintained with low drift; primary owner identifiable             |
| 4     | Config files are versioned, reviewed, and kept in sync with a documented process        |

#### Dimension 2: MCP Server Inventory Completeness (0–4)

| Score | Description                                                                             |
| ----- | --------------------------------------------------------------------------------------- |
| 0     | No clear inventory; MCP servers were configured ad hoc by individual developers         |
| 1     | Partial inventory; some servers documented, others discovered only during assessment    |
| 2     | Most servers documented; credentials and owners known for majority                      |
| 3     | Complete inventory; all servers documented with owners, credentials, and transport      |
| 4     | Complete inventory with tested credentials, documented dependencies, rotation schedule  |

#### Dimension 3: Permission and Policy Maturity (0–4)

| Score | Description                                                                             |
| ----- | --------------------------------------------------------------------------------------- |
| 0     | No formal permission policies; developers use AI tools without organizational guardrails|
| 1     | Informal policies exist (e.g., "don't send secrets to AI") but not enforced technically |
| 2     | Some tools have technical controls; others rely entirely on developer judgment          |
| 3     | Permission policies are documented and enforced in most tools; minor gaps exist         |
| 4     | Comprehensive, documented permission policies enforced across all tools; reviewed       |

#### Dimension 4: Team Coordination Capacity (0–4)

| Score | Description                                                                             |
| ----- | --------------------------------------------------------------------------------------- |
| 0     | No dedicated person available to own migration; will be done on the side                |
| 1     | Part-time ownership; migration owner has significant competing priorities               |
| 2     | One platform engineer allocated, but migration not their primary responsibility         |
| 3     | Dedicated platform engineer with management support and protected time                  |
| 4     | Dedicated platform engineer plus tech lead involvement and executive sponsorship        |

#### Dimension 5: Developer Change Appetite (0–4)

| Score | Description                                                                             |
| ----- | --------------------------------------------------------------------------------------- |
| 0     | Significant resistance expected; past tooling changes have generated strong pushback    |
| 1     | Moderate resistance expected; developers protective of current AI tool workflows        |
| 2     | Neutral; developers neither enthusiastic nor resistant to platform-level changes        |
| 3     | Generally receptive; developers have expressed interest in solving config fragmentation |
| 4     | High enthusiasm; developers have actively requested a unified platform                  |

#### Score Interpretation

| Total Score | Readiness Level | Recommended Migration Approach                                                                                                                                   |
| ----------- | --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0–5         | Not Ready       | Pause migration; complete the readiness gaps identified before proceeding. Focus on documentation, MCP inventory, and identifying a migration owner.              |
| 6–9         | Foundational    | Begin with a narrow pilot (one team, one repository) in shadow mode. Expect more manual remediation work. Allow 4–6 weeks for pilot phase.                       |
| 10–14       | Moderate        | Proceed with pilot in shadow mode or co-pilot mode based on risk tolerance. Standard timeline applies.                                                           |
| 15–18       | Strong          | Proceed with confidence. Consider compressing pilot phase if developer appetite is high.                                                                         |
| 19–20       | Optimal         | Ideal conditions. Can consider starting pilot in co-pilot mode and accelerating to department-wide rollout after 4–5 weeks.                                      |

### 2.4 Readiness Assessment Output

At the end of the readiness assessment, produce a one-page Migration Readiness Report that captures: the inventory summary (number of config files, MCP servers, skills, and repositories in scope), the readiness score by dimension, the recommended migration approach based on score, the top three pre-migration gaps to close, and the proposed migration owner and pilot team. Share this report with your engineering manager and, where applicable, with your LAUP deployment team before proceeding.

---

## 3. Migration Architecture Overview

### 3.1 How LAUP Ingests Existing Configurations

LAUP's migration tooling is built around the `laup migrate` CLI command, which reads tool-specific configuration files, translates them into LAUP's canonical instruction schema (defined in DOC-209), and imports the results into the Configuration Hub. The same command handles MCP server registration into the MCP Registry, skill import into the Skill Library, and — where structured permission data can be extracted — initial policy seeding into the Permission Framework.

The migration pipeline operates in four steps for each tool:

**Step 1: Parse.** The `laup migrate` command reads the source file(s) for the specified tool using a tool-specific parser. Each parser understands the syntax and semantic conventions of its target tool format. Claude Code's parser, for example, understands the `## Allowed Tools` and `## Forbidden Patterns` sections that Claude Code recognizes as permission directives. Cursor's parser handles both the legacy `.cursorrules` flat-text format and the newer `.cursor/rules/*.mdc` structured rule files with YAML frontmatter.

**Step 2: Extract.** The parser emits a structured intermediate representation — an extraction manifest — that categorizes the parsed content into four buckets: instructions (prose that should be included in the canonical instruction file), MCP server definitions (server name, command, transport, environment variables), skill definitions (prompt templates with names and descriptions), and permission directives (allow/deny lists, tool restrictions, scope boundaries).

**Step 3: Translate.** LAUP's translation layer maps the extracted content to LAUP's canonical schemas. Instructions are normalized into the canonical instruction format defined in DOC-202. MCP server definitions are normalized to the MCP Registry schema defined in DOC-207. Skill definitions are normalized to the Skill Library schema defined in DOC-203. Permission directives are mapped to the Permission Framework policy schema defined in DOC-205.

**Step 4: Import.** The translated content is written to LAUP's subsystems via their respective APIs. The Configuration Hub receives the canonical instruction set. The MCP Registry receives the server definitions (without credentials — credentials are always collected separately and stored in your configured secrets backend). The Skill Library receives the imported skill definitions. The Permission Framework receives the seeded policy set for human review and approval.

### 3.2 Auto-Migrated vs. Manual-Review Content

Not all content can be reliably auto-migrated. Understanding the distinction is important for setting accurate expectations before running the migration commands.

#### Content Auto-Migrated with High Confidence

- Free-text instruction prose (always imported as-is, preserving the original wording)
- MCP server names, transports, and command/URL definitions
- Aider model and git configuration settings
- Continue.dev model provider definitions and context provider registrations
- Cursor rule metadata (rule type, file glob patterns, description fields)
- Named skills and prompt templates with explicit names and bodies

#### Content Requiring Manual Review After Import

- Credentials and API keys (never auto-migrated; always collected interactively or via secrets integration)
- Permission directives that use tool-specific semantics without direct LAUP equivalents
- Devin policies defined only through the UI (must be manually transcribed or re-entered)
- `.mdc` rule files with complex conditional logic or templating expressions
- Continue.dev custom commands with non-standard argument patterns
- Conflicting instructions across multiple source files from the same repository

When the migration command encounters content requiring manual review, it writes a `migration-review.md` file in the output directory that enumerates each item requiring attention, explains why it was flagged, and provides a suggested resolution. This file is the primary artifact that platform engineers review after running the initial import.

### 3.3 Migration Staging Modes

LAUP supports three staging modes that control the relationship between LAUP and the native tool-specific config files during the migration period. Choosing the right mode for your organization's risk tolerance and readiness level is a critical decision.

#### Shadow Mode

In shadow mode, LAUP reads your existing tool-specific config files but does not write to them or replace them. LAUP synthesizes a canonical representation of your configuration in the Configuration Hub, but the tool-specific files on disk remain the authoritative source for each tool. Developers continue using their tools exactly as before, with no behavior change.

Shadow mode is the appropriate starting point for all organizations scoring below 15 on the readiness matrix, and it is recommended as the starting point for all pilot teams regardless of readiness score. It allows your platform engineer to validate the import results, review the `migration-review.md` items, and build confidence in the canonical representation before any developer-visible changes are made.

```bash
# Enable shadow mode for a project directory
laup migrate --from all --dir ./ --mode shadow

# Check shadow mode status and validation report
laup migrate --status --dir ./

# Review items requiring manual attention
cat .laup/migration-review.md
```

#### Co-pilot Mode

In co-pilot mode, LAUP writes tool-specific config files alongside the native ones. Specifically, LAUP generates the tool-specific files from the canonical Configuration Hub content and writes them to their standard locations — overwriting the previous native versions. However, LAUP also maintains a backup of the pre-migration versions in `.laup/backups/`. Developers begin seeing LAUP-managed content in their tools, but if LAUP is unavailable, the last-written tool-specific files remain functional as static fallbacks.

Co-pilot mode is appropriate once shadow mode validation is complete and the platform engineer is confident that the canonical representation is accurate and complete. It is the recommended mode for pilot teams during weeks three through six of the adoption rollout.

```bash
# Transition from shadow mode to co-pilot mode
laup migrate --from all --dir ./ --mode copilot

# Verify that generated tool configs match expected content
laup migrate --verify --dir ./

# View diff between generated and previous native configs
laup migrate --diff --dir ./
```

#### Cutover Mode

In cutover mode, LAUP is the authoritative source of truth for all configuration. The tool-specific files on disk are managed entirely by LAUP — created, updated, and deleted by the platform as needed. Manual edits to the tool-specific files are detected and either rejected or overwritten, depending on your conflict resolution policy. This is the target steady state for a fully adopted LAUP deployment.

```bash
# Transition to cutover mode (irreversible without explicit rollback)
laup migrate --from all --dir ./ --mode cutover

# Confirm authoritative status
laup migrate --status --dir ./
# Expected output: Mode: CUTOVER | Authority: LAUP | Last sync: <timestamp>
```

### 3.4 Mode Selection Decision Matrix

Use this matrix to determine which mode to start with for your pilot team, based on team size and risk tolerance.

| Team Size | Risk Tolerance | Recommended Starting Mode | Notes |
|-----------|---------------|--------------------------|-------|
| < 5 developers | High | Co-pilot | Small blast radius; rapid iteration possible |
| < 5 developers | Low | Shadow | Validate thoroughly before any writes |
| 5–20 developers | High | Co-pilot | Acceptable with strong rollback plan |
| 5–20 developers | Low | Shadow → Co-pilot (2 weeks each) | Standard pilot approach |
| 20–100 developers | Any | Shadow | Always start in shadow at this scale |
| > 100 developers | Any | Shadow | Non-negotiable; never start in co-pilot at org scale |

---

## 4. Tool-by-Tool Migration Guides

### 4.1 Claude Code

#### Claude Code — Source Configuration Files

Claude Code uses two types of configuration files. The project-level instruction file — typically named `CLAUDE.md` and located in the repository root or any parent directory — contains free-text instructions, tool permissions, and MCP server references. The user-level instruction file at `~/.claude/CLAUDE.md` contains developer-specific instructions that apply across all projects. Claude Code also reads a settings file at `~/.claude/settings.json` (user level) and `.claude/settings.json` (project level) that controls allowed and forbidden tools, permission policies, and MCP server registration.

Claude Code's `~/.claude/projects/*/memory/MEMORY.md` files contain session-accumulated memory and are handled separately by LAUP's Memory Layer import process.

#### Claude Code — Migration Command

```bash
# Migrate project-level Claude Code configuration
laup migrate --from claude-code --dir ./ --mode shadow

# Migrate user-level Claude Code configuration
laup migrate --from claude-code --scope user --mode shadow

# Migrate memory files into the LAUP Memory Layer
laup migrate --from claude-code --component memory --user-dir ~/.claude

# Full migration including settings, memory, and project config
laup migrate --from claude-code --dir ./ --scope all --mode shadow
```

#### Claude Code — What Gets Imported Automatically

The `laup migrate --from claude-code` command imports the following content automatically:

- All instruction prose from `CLAUDE.md`, structured as the canonical instruction body in the Configuration Hub
- MCP server definitions from `settings.json` `mcpServers` block: server name, command, args array, and environment variable names (not values)
- `allowedTools` and `deniedTools` entries, translated to Permission Framework allow/deny entries
- Custom slash commands from `~/.claude/commands/*.md`, imported as skills into the Skill Library with their original filenames as skill identifiers
- Memory files from `~/.claude/projects/*/memory/MEMORY.md`, imported as structured memory entries into the Memory Layer

#### Claude Code — Known Edge Cases and Limitations

Claude Code's `CLAUDE.md` file sometimes contains sections with special semantic meaning to Claude Code that do not have direct LAUP equivalents — for example, the `## Bash tool settings` section with `allowed_commands` and `banned_commands` arrays. LAUP imports these as freeform instruction blocks tagged with the source tool context, and flags them in `migration-review.md` for manual translation into Permission Framework policies.

Claude Code supports a hierarchical `CLAUDE.md` lookup that walks up directory trees; a project may rely on a `CLAUDE.md` two or three directories above the project root. The `laup assess` command discovers these hierarchical files, but you must explicitly specify `--scan-parents` to include them in the migration:

```bash
laup migrate --from claude-code --dir ./ --scan-parents --mode shadow
```

MCP server environment variable values are never read from `settings.json` by the migration tool, even if present in plaintext. This is intentional. After running the migration, register MCP server credentials separately:

```bash
# Register credentials for an imported MCP server
laup mcp credential --server my-server-name --key API_KEY
```

#### Claude Code — Validation Steps After Import

```bash
# Verify that all instruction content was imported correctly
laup config validate --source claude-code --dir ./

# Check that MCP servers were registered (without credentials)
laup mcp list --filter source:claude-code

# Verify skill import
laup skill list --filter source:claude-code

# Check memory import
laup memory list --filter source:claude-code --limit 20

# Generate a diff report showing what changed
laup migrate --diff --from claude-code --dir ./
```

---

### 4.2 GitHub Copilot

#### GitHub Copilot — Source Configuration Files

GitHub Copilot reads project-level instructions from `.github/copilot-instructions.md`. This file contains free-text instructions that Copilot appends to every prompt. GitHub Copilot does not have a local configuration file for MCP servers or permission policies; those are managed through the GitHub web UI and the Copilot API at the organization level.

#### GitHub Copilot — Migration Command

```bash
# Migrate GitHub Copilot project instructions
laup migrate --from github-copilot --dir ./ --mode shadow

# Migrate from a specific repository path
laup migrate --from github-copilot --file .github/copilot-instructions.md --mode shadow
```

#### GitHub Copilot — What Gets Imported Automatically

- All instruction prose from `.github/copilot-instructions.md`, imported as the canonical instruction body in the Configuration Hub
- Markdown section structure (headings and their associated content) is preserved as the canonical instruction's section hierarchy
- If a Copilot content exclusion file (`.github/copilot-exclusions.yml`) is present, the path patterns are imported as Permission Framework file-scope exclusion rules

#### GitHub Copilot — Known Edge Cases and Limitations

GitHub Copilot instructions files are typically the most constrained of all the tool formats — they contain only free-text instructions with no structured metadata, no MCP server definitions, and no permission directives (beyond content exclusions). As a result, the GitHub Copilot migration is the simplest of all nine tools, but also the one with the least to import. If your `.github/copilot-instructions.md` is the most up-to-date and comprehensive of your organization's config files, it may be the best candidate for designation as the canonical source during shadow mode validation.

Organizations using GitHub Copilot's organization-level policy settings (configured through the GitHub web UI) must manually document those policies and re-enter them into LAUP's Permission Framework. There is no API-based import for GitHub's organization-level Copilot policies.

#### GitHub Copilot — Validation Steps After Import

```bash
# Verify instruction import
laup config validate --source github-copilot --dir ./

# Preview what the generated Copilot instructions file will look like
laup config render --tool github-copilot --dir ./

# Compare generated output to the original file
laup migrate --diff --from github-copilot --dir ./
```

---

### 4.3 Gemini CLI

#### Gemini CLI — Source Configuration Files

Gemini CLI reads project-level instructions from `GEMINI.md`, located in the repository root or any parent directory, following a similar hierarchical lookup to Claude Code. Gemini CLI also supports a user-level configuration at `~/.gemini/config.yaml` that controls model selection, safety settings, and tool extensions.

#### Gemini CLI — Migration Command

```bash
# Migrate Gemini CLI project-level configuration
laup migrate --from gemini-cli --dir ./ --mode shadow

# Migrate user-level Gemini CLI configuration
laup migrate --from gemini-cli --scope user --user-config ~/.gemini/config.yaml --mode shadow

# Migrate both project and user level
laup migrate --from gemini-cli --dir ./ --scope all --mode shadow
```

#### Gemini CLI — What Gets Imported Automatically

- All instruction prose from `GEMINI.md`, imported as the canonical instruction body in the Configuration Hub
- Model configuration from `~/.gemini/config.yaml` (model name, temperature, and token limit settings) imported as tool-specific overrides in the Configuration Hub
- Safety threshold settings from `config.yaml`, mapped to the nearest Permission Framework equivalents
- Tool extension definitions (Gemini CLI's equivalent of MCP tools), imported into the MCP Registry where a standard MCP transport mapping exists

#### Gemini CLI — Known Edge Cases and Limitations

Gemini CLI's tool extension format predates the MCP standard and uses a different schema. Extensions that use Gemini-native function calling definitions rather than MCP-compatible tool schemas will be imported into LAUP's MCP Registry as "legacy extension" entries and flagged for manual review. You will need to create an MCP-compatible wrapper or substitute a standard MCP server before these extensions can be used across other LAUP-registered tools.

Gemini CLI's `GEMINI.md` hierarchical lookup can result in multiple files contributing to the effective instruction set. The `laup migrate --from gemini-cli` command with `--scan-parents` discovers and imports all files in the hierarchy, merging them in the same order Gemini CLI would apply them. Review the merged result carefully for contradictions:

```bash
laup migrate --from gemini-cli --dir ./ --scan-parents --mode shadow
laup config validate --source gemini-cli --dir ./ --check-conflicts
```

#### Gemini CLI — Validation Steps After Import

```bash
# Verify instruction and config import
laup config validate --source gemini-cli --dir ./

# Check MCP Registry for imported tool extensions
laup mcp list --filter source:gemini-cli

# Preview generated GEMINI.md output
laup config render --tool gemini-cli --dir ./
```

---

### 4.4 OpenCode

#### OpenCode — Source Configuration Files

OpenCode reads project-level configuration from `opencode.md`, located in the repository root. Unlike most other tools, OpenCode's configuration file uses a structured format that separates instruction prose from explicit configuration sections for model selection, provider configuration, and custom modes.

#### OpenCode — Migration Command

```bash
# Migrate OpenCode configuration
laup migrate --from opencode --dir ./ --mode shadow

# Migrate with explicit file path
laup migrate --from opencode --file ./opencode.md --mode shadow
```

#### OpenCode — What Gets Imported Automatically

- Instruction prose sections from `opencode.md`, imported into the Configuration Hub
- Provider and model configuration (provider name, model ID, temperature), imported as tool-specific overrides
- Custom mode definitions (if present), imported as skills into the Skill Library with mode names as skill identifiers
- Any defined keyboard shortcuts or command aliases, imported as skill metadata

#### OpenCode — Known Edge Cases and Limitations

OpenCode's custom mode system is the most powerful of all the imported configurations but also the most OpenCode-specific. Custom modes can define entire behavioral presets — including which model to use, how to format responses, and what additional context to include. When these are imported as LAUP skills, they are represented as prompt templates that capture the behavioral intent, but the model selection and temperature components become tool-specific override metadata rather than embedded directives. Review each imported custom mode in the Skill Library to verify that the behavioral intent is preserved.

OpenCode version 2.0 and later supports a JSON-based `opencode.json` alternative configuration format. If your project uses `opencode.json`, pass the `--format json` flag:

```bash
laup migrate --from opencode --file ./opencode.json --format json --mode shadow
```

#### OpenCode — Validation Steps After Import

```bash
# Verify instruction and configuration import
laup config validate --source opencode --dir ./

# Verify custom mode import as skills
laup skill list --filter source:opencode

# Preview generated opencode.md output
laup config render --tool opencode --dir ./
```

---

### 4.5 Cursor

#### Source Configuration Files

Cursor uses two configuration formats. The legacy format is `.cursorrules`, a flat text file in the repository root containing free-text instructions. The current format uses `.cursor/rules/*.mdc` files — Markdown files with YAML frontmatter that specify rule metadata including name, description, rule type (`always`, `auto`, `agent-requested`, `manual`), and file glob patterns for context-aware rule application.

Both formats may coexist in the same repository if the project transitioned from legacy to current format without cleaning up the old file.

#### Migration Command

```bash
# Migrate Cursor configuration (auto-detects legacy and current formats)
laup migrate --from cursor --dir ./ --mode shadow

# Migrate legacy .cursorrules only
laup migrate --from cursor --format legacy --dir ./ --mode shadow

# Migrate .cursor/rules/*.mdc files only
laup migrate --from cursor --format mdc --dir ./ --mode shadow

# Migrate Cursor Notepads (requires Cursor data export)
laup migrate --from cursor --component notepads --file cursor-notepads-export.json --mode shadow
```

#### What Gets Imported Automatically

- Legacy `.cursorrules` content imported as a single canonical instruction body
- Each `.mdc` rule file imported as a separate rule entry in the Configuration Hub, preserving its name, description, rule type, and file glob conditions
- Rule type semantics mapped to LAUP Configuration Hub rule trigger types (`always`, `context-matched`, `agent-requested`, `manual`)
- File glob patterns from `.mdc` frontmatter preserved as context conditions in the imported rule entries
- Cursor Notepads exported via the Cursor UI (JSON export) imported as skills into the Skill Library

#### Known Edge Cases and Limitations

The `.cursor/rules/*.mdc` format supports a `globs` field in YAML frontmatter that applies the rule only when files matching those patterns are in context. LAUP's Configuration Hub rule trigger system supports equivalent context-matched conditions, and these are auto-imported. However, if a `.mdc` rule uses Cursor-specific template variables (e.g., `{{file_path}}`, `{{selection}}`), those variables are not translated — they are preserved as-is in the rule body and flagged in `migration-review.md` for manual substitution with LAUP's template variable syntax.

If both `.cursorrules` and `.cursor/rules/` exist in the same repository, the migration tool will import both and flag the duplication for manual resolution. You will need to decide whether to merge them, keep only the `.mdc` files (recommended), or maintain both as separate rule sets with different trigger conditions.

Cursor Notepads must be exported from the Cursor UI before they can be migrated. In Cursor, go to the Notepads panel, select all notepads, and use the Export option to generate a JSON export file. Then run the notepads migration command above.

#### Validation Steps After Import

```bash
# Verify rule import including type and glob conditions
laup config validate --source cursor --dir ./

# List all imported rules with their trigger types
laup config rules list --filter source:cursor

# Verify notepad/skill import
laup skill list --filter source:cursor

# Preview generated .cursorrules output (for backward compatibility)
laup config render --tool cursor --format legacy --dir ./

# Preview generated .cursor/rules/ output
laup config render --tool cursor --format mdc --dir ./
```

---

### 4.6 Windsurf

#### Source Configuration Files

Windsurf reads project-level instructions from `.windsurfrules` in the repository root. This is a flat text file with no structured schema — it contains free-text instructions that Windsurf prepends to every prompt context. Windsurf also supports user-level global rules configured through the IDE settings UI, which are stored in Windsurf's internal application data directory.

#### Migration Command

```bash
# Migrate Windsurf project-level configuration
laup migrate --from windsurf --dir ./ --mode shadow

# Migrate with explicit file path
laup migrate --from windsurf --file ./.windsurfrules --mode shadow
```

#### What Gets Imported Automatically

- All instruction prose from `.windsurfrules`, imported as the canonical instruction body in the Configuration Hub
- Windsurf's Cascade mode configuration (if encoded in the rules file as structured comments), imported as workflow hints in the Configuration Hub

#### Known Edge Cases and Limitations

Windsurf's `.windsurfrules` format is the simplest of all nine tools — it is pure free text with no schema, metadata, or structured sections. As a result, the import is straightforward but produces a single undifferentiated instruction block. If your `.windsurfrules` file has grown organically and contains multiple conceptually distinct sections, it is worth manually restructuring the canonical instruction file after import to separate concerns (code style, testing requirements, architectural constraints, etc.) into named sections. LAUP's Configuration Hub supports structured section hierarchy that the flat `.windsurfrules` format cannot represent.

User-level Windsurf rules (configured through the IDE settings UI) are stored in Windsurf's internal application data directory and are not accessible via the file system migration path. Developers who have configured personal rules through the UI will need to manually review those settings and add them to their user-level LAUP canonical instruction file.

#### Validation Steps After Import

```bash
# Verify instruction import
laup config validate --source windsurf --dir ./

# Preview generated .windsurfrules output
laup config render --tool windsurf --dir ./

# Compare generated output to the original
laup migrate --diff --from windsurf --dir ./
```

---

### 4.7 Aider

#### Source Configuration Files

Aider uses a YAML configuration file — `.aider.conf.yml` — that controls model selection, provider configuration, git behavior, editor settings, and a range of behavioral flags. Aider also supports a model-specific settings file (`.aider.model.settings.yml`) and an environment file (`.env`) for API keys. Unlike most other tools, Aider's configuration is primarily behavioral and operational rather than instructional — it controls how Aider runs, not what Aider says.

#### Migration Command

```bash
# Migrate Aider configuration
laup migrate --from aider --dir ./ --mode shadow

# Migrate with explicit config file path
laup migrate --from aider --file ./.aider.conf.yml --mode shadow

# Migrate model settings separately
laup migrate --from aider --component model-settings --file ./.aider.model.settings.yml --mode shadow
```

#### What Gets Imported Automatically

- Model configuration (`model`, `weak-model`, `editor-model` settings), imported as Aider-specific tool override configuration in the Configuration Hub
- Git behavior settings (`auto-commits`, `dirty-commits`, `attribute-author`, `attribute-committer`), imported as tool behavioral settings
- Architect mode configuration (`architect`, `editor-model`), imported as a workflow configuration preset
- Read-only file patterns (`read`), imported as Permission Framework read-only scope restrictions
- Test command configuration (`test-cmd`, `auto-test`), imported as tool operational settings

#### Known Edge Cases and Limitations

Aider's `.aider.conf.yml` does not contain instruction prose in the same sense as other tools — it is a behavioral configuration file, not an instruction file. If your team has been using Aider's `--system-prompt` option to provide instruction context, those prompts are typically defined in a separate file passed via command-line argument and are not captured in `.aider.conf.yml`. You will need to locate and manually import any system prompt files used with Aider.

Aider's `.env` file almost certainly contains API keys and should never be passed to the migration tool. The migration tool specifically ignores `.env` files even if they are present in the directory. After migration, register Aider's API credentials through LAUP's secrets integration:

```bash
# Register Aider API credentials post-migration
laup secret set --tool aider --key ANTHROPIC_API_KEY
laup secret set --tool aider --key OPENAI_API_KEY
```

The two-model architect-plus-editor pattern that makes Aider distinctive is preserved in LAUP as a tool-specific workflow configuration. When LAUP generates Aider's configuration from the canonical Configuration Hub settings, it will maintain the architect and editor model assignments you had before migration.

#### Validation Steps After Import

```bash
# Verify Aider configuration import
laup config validate --source aider --dir ./

# Check tool override configuration
laup config overrides list --tool aider --dir ./

# Preview generated .aider.conf.yml output
laup config render --tool aider --dir ./

# Verify secret placeholders (not values) are registered
laup secret list --tool aider
```

---

### 4.8 Continue.dev

#### Source Configuration Files

Continue.dev uses a JSON configuration file at `.continue/config.json` that defines model providers, context providers, slash commands (which are analogous to skills in LAUP's terminology), document sources, and custom rules. This is one of the more complex configuration formats in the ecosystem, as it encodes both operational configuration (which AI models to use) and instructional content (slash commands, custom rules) in a single structured file.

#### Migration Command

```bash
# Migrate Continue.dev configuration
laup migrate --from continue --dir ./ --mode shadow

# Migrate with explicit config file path
laup migrate --from continue --file .continue/config.json --mode shadow

# Migrate slash commands only as skills
laup migrate --from continue --component slash-commands --file .continue/config.json --mode shadow
```

#### What Gets Imported Automatically

- Model provider definitions (`models` array: provider, model, title, API base), imported as tool-specific provider override configuration in the Configuration Hub
- Slash command definitions (`slashCommands` array: name, description, prompt body), imported as skills into the Skill Library with slash command names as skill identifiers
- Context provider registrations (`contextProviders` array), imported as MCP Registry entries where the context provider has a standard transport equivalent
- Custom rules (if defined via the `customRules` extension), imported as rule entries in the Configuration Hub
- Tab autocomplete model configuration, imported as tool-specific override settings
- Document sources (indexed documentation URLs), imported as Memory Layer reference document entries

#### Known Edge Cases and Limitations

Continue.dev slash commands that use the `args` parameter to define dynamic argument prompts do not have a direct equivalent in LAUP's Skill Library schema. Skills in the Skill Library use a template variable syntax (`{{variable_name}}`) for parameterization. Slash commands with `args` will be imported with their argument definitions converted to template variables and flagged in `migration-review.md` for review. Verify that the template variable substitution preserves the intended behavior of each affected command.

Continue.dev's context providers include several that connect to IDE-specific features (open files, highlighted code, terminal output). These IDE-specific context providers are imported into the MCP Registry as "ide-context" entries tagged with the Continue.dev source, but they will only function when accessed through the Continue.dev adapter. When the same skill is accessed from other LAUP-registered tools, the IDE-specific context providers will not be available, and the skill will execute with the context providers that are universally available. Review each imported skill to verify that IDE-specific context dependencies are documented.

#### Validation Steps After Import

```bash
# Verify Continue.dev configuration import
laup config validate --source continue --dir ./

# Verify slash command import as skills
laup skill list --filter source:continue

# Check context provider import in MCP Registry
laup mcp list --filter source:continue

# Preview generated .continue/config.json output
laup config render --tool continue --dir ./
```

---

### 4.9 Devin

#### Source Configuration Files

Devin is unique among the nine tools in that it has no file-based configuration format. Devin's instructions, knowledge base entries, integrations, and policy rules are all configured through Devin's web UI, accessed at `app.devin.ai`. There is no `.devin.conf` or `DEVIN.md` file to migrate from — all configuration lives in Devin's cloud infrastructure.

#### Migration Command

Devin migration requires a manual export step from the Devin UI before the LAUP migration tool can process the configuration. From Devin's settings panel, navigate to Organization Settings > Export, and download the configuration export package. This produces a JSON file containing instructions, knowledge base entries, and integration configuration (without credentials).

```bash
# Migrate from Devin configuration export
laup migrate --from devin --file ./devin-config-export.json --mode shadow

# Migrate Devin knowledge base entries to LAUP Memory Layer
laup migrate --from devin --component knowledge-base --file ./devin-config-export.json --mode shadow

# Migrate Devin integrations to MCP Registry
laup migrate --from devin --component integrations --file ./devin-config-export.json --mode shadow
```

#### What Gets Imported Automatically

- System prompt / instruction content from the Devin export, imported as the canonical instruction body (or merged with the existing canonical instruction if other tools have already been migrated)
- Knowledge base entries from the Devin export, imported as Memory Layer entries tagged with the `devin-knowledge` source
- Integration definitions (Slack, GitHub, Linear, etc.), imported as MCP Registry entries where LAUP supports the equivalent integration
- Devin playbook steps (for tools that support structured playbooks), imported as skills into the Skill Library

#### Known Edge Cases and Limitations

Devin's policy rules — the restrictions on what Devin is and is not permitted to do — are defined entirely through the UI and are the configuration element least likely to transfer cleanly. Devin's policy system uses a structured but proprietary rule format that does not map one-to-one onto LAUP's Permission Framework policy schema. The migration tool imports Devin policy rules as best-effort translations and flags all of them in `migration-review.md` for mandatory human review. Do not assume that imported Devin policies are correctly represented in LAUP's Permission Framework without explicit review and testing.

Because Devin operates with long-horizon autonomy over extended sessions, the accuracy of its Permission Framework configuration in LAUP is especially high-stakes. After importing and reviewing the translated Devin policies, always conduct a test session in a sandboxed repository before cutting Devin over to LAUP-managed permissions.

#### Validation Steps After Import

```bash
# Verify Devin configuration import
laup config validate --source devin

# Review ALL flagged policy items (mandatory for Devin)
grep -A5 "source: devin" .laup/migration-review.md

# Verify knowledge base import in Memory Layer
laup memory list --filter source:devin

# Verify integration import in MCP Registry
laup mcp list --filter source:devin

# Run policy validation test
laup policy test --tool devin --scenario read-only-sandbox
```

---

## 5. Phased Adoption Rollout

### 5.1 Rollout Philosophy

The phased rollout plan described in this section is designed around three core principles. First, demonstrate value before demanding change. Each phase should produce visible, measurable improvements in developers' daily experience before asking them to change their behavior. If Phase 0 does not produce evidence of value that the pilot team can articulate in their own words, do not advance to Phase 1.

Second, let champions drive adoption, not mandates. Heavy-handed mandates to switch to LAUP will generate resistance proportional to the strength of the mandate. Developer trust is earned through the testimony of peers who have experienced the benefits firsthand. The champion network (described in Section 6) is the primary adoption mechanism; the phased timeline provides the structure within which champions can generate and share that testimony.

Third, measure everything from the beginning. The ROI measurement framework (Section 8) should be active from day one of Phase 0. Baseline measurements taken before any migration are essential for demonstrating ROI later. If you begin measuring in Phase 2, you will not have the pre-migration baseline to compare against.

### 5.2 Phase 0 — Infrastructure and Pilot Setup (Weeks 1–2)

Phase 0 exists to get the infrastructure working and to establish an initial baseline, not to drive adoption. By the end of Phase 0, one pilot team should have LAUP running in shadow mode for their primary repository, with all measurement instrumentation in place.

**Technical deliverables for Phase 0:**

The platform engineer deploys LAUP to production (or confirms that the cloud-managed instance is provisioned) per the procedures in DOC-401. The deployment health check passes:

```bash
laup health check --env production
# All services should report: HEALTHY
```

The pilot team's repositories are inventoried using `laup assess`, and the inventory is reviewed to establish the scope of the technical migration:

```bash
laup assess --dir /path/to/pilot-repo --output phase0-inventory.json
laup assess --report summary --input phase0-inventory.json
```

Shadow mode is activated for the pilot team's primary repository. No developer behavior changes are required:

```bash
laup migrate --from all --dir /path/to/pilot-repo --mode shadow
laup migrate --status --dir /path/to/pilot-repo
```

The `migration-review.md` file is reviewed and all flagged items are assigned to owners with resolution deadlines. The Cost Dashboard baseline is established by importing the last 90 days of spend data from all AI tools currently in use by the pilot team:

```bash
laup cost import --source csv --file ai-tool-spend-90d.csv --baseline
```

**Organizational deliverables for Phase 0:**

The pilot team is selected based on the following criteria: between four and twelve developers, uses at least two of the nine supported AI tools, has a tech lead who is willing to serve as the Phase 0 champion, and has no imminent deadlines that would make additional cognitive load problematic during weeks one and two.

The engineering manager communicates the Phase 0 purpose to the pilot team: this is a shadow observation exercise, not a behavior change. No one is being asked to change how they use their tools. LAUP is reading their existing configs to build a shared representation; they will see the results in Phase 1.

The Phase 0 kickoff meeting is held with the pilot team to introduce LAUP, explain the two-part migration challenge, and set expectations for Phase 1. The readiness assessment (Section 2) results are shared with the team.

**Phase 0 to Phase 1 Go/No-Go Criteria:**

- [ ] LAUP deployment health check passes for all services
- [ ] Shadow mode is active for the pilot repository with no errors
- [ ] `migration-review.md` items reviewed; critical items resolved
- [ ] Cost Dashboard baseline established with 90 days of historical data
- [ ] Pilot team briefed and at least one champion identified
- [ ] All pre-migration baseline metrics recorded (see Section 8)

### 5.3 Phase 1 — Pilot Team Full Adoption (Weeks 3–6)

Phase 1 is where the pilot team transitions from shadow observation to active use. The goal is to move the pilot team to co-pilot mode, have them begin experiencing the benefits of LAUP in their daily work, and produce the testimony and metrics that will support Phase 2 expansion.

**Technical deliverables for Phase 1:**

Transition the pilot repository from shadow mode to co-pilot mode at the start of week three. Before making the transition, resolve all critical items in `migration-review.md` and confirm the pilot team tech lead has reviewed and approved the canonical instruction content:

```bash
# Review and approve canonical instruction content
laup config review --dir /path/to/pilot-repo

# Transition to co-pilot mode
laup migrate --from all --dir /path/to/pilot-repo --mode copilot

# Verify transition
laup migrate --status --dir /path/to/pilot-repo
# Expected: Mode: COPILOT | Last sync: <timestamp>
```

Each pilot team member installs the LAUP CLI and configures their development environment per DOC-404. The platform engineer runs a two-hour onboarding session (not a lecture — hands-on with their actual repository and tools). The session should result in each developer being able to use `laup skill install`, `laup memory add`, and `laup config status` with confidence.

The pilot team's first three skills are identified, authored or imported, and distributed. These should be skills that each team member will use multiple times per week — a code review skill, a PR description generator, and a debugging workflow are common choices. The goal is to produce a tangible productivity benefit that developers experience within the first week:

```bash
# Install a shared skill for all pilot team members
laup skill install code-review --scope team
laup skill install pr-description --scope team
laup skill install debug-workflow --scope team
```

MCP server credentials are registered for all servers discovered during Phase 0. Each developer verifies that their tool-specific MCP configurations are now being managed by LAUP and that the servers are accessible:

```bash
laup mcp credential --server <server-name> --key <env-var-name>
laup mcp test --server <server-name>
```

**Organizational deliverables for Phase 1:**

The Phase 1 champion runs two informal office hours sessions during weeks four and five — one-hour open sessions where any pilot team member can bring questions, share observations, or report problems. These sessions serve the dual purpose of resolving blockers and generating candid feedback that will inform the Phase 2 playbook.

The engineering manager conducts brief one-on-one check-ins with each pilot team member at the end of week five. The goal is to surface any unvoiced concerns and to collect qualitative feedback on the value proposition: what is working well, what is not working, and what they wish LAUP could do that it currently cannot.

The pilot team champion prepares a five-minute Phase 1 readout to be presented to the broader engineering organization at the end of week six. This readout should include: what LAUP is in plain language, what the pilot team found valuable, what they found difficult, and what metrics changed during the pilot. This readout is the primary marketing artifact for Phase 2.

**Phase 1 to Phase 2 Go/No-Go Criteria:**

- [ ] All pilot team members have completed LAUP onboarding per DOC-404
- [ ] Co-pilot mode stable for at least two weeks with no sync errors
- [ ] At least three shared skills deployed and in active use by the team
- [ ] All MCP servers migrated with credentials registered and tested
- [ ] `migration-review.md` fully resolved (no open items)
- [ ] Phase 1 readout prepared and reviewed by engineering manager
- [ ] At least two pilot team members willing to serve as Phase 2 champions
- [ ] Phase 1 metric deltas documented (time-to-onboard, config drift count, skill reuse rate)
- [ ] Rollback procedure tested at least once (see Section 7)

### 5.4 Phase 2 — Department-Wide Rollout (Weeks 7–14)

Phase 2 expands LAUP adoption to all teams within the pilot team's department, using the validated playbook and trained champions from Phase 1. The goal is to reach full department adoption by week 14, with all teams operating in co-pilot mode and at least the highest-readiness teams beginning their transition to cutover mode.

**Technical deliverables for Phase 2:**

The platform engineer runs `laup assess` for all repositories in the department and produces a migration scope report:

```bash
laup assess --org my-org --team engineering --output phase2-scope.json
laup assess --report summary --input phase2-scope.json
```

Each team in the department receives a migration session with their assigned champion. The session follows the same structure as the Phase 1 onboarding: shadow mode activation, `migration-review.md` review, co-pilot mode transition, and skill installation. Teams are migrated in batches of two to four teams per week, allowing the platform engineer to respond to team-specific issues without being overwhelmed.

Teams that complete shadow mode validation ahead of schedule may transition to co-pilot mode early. Teams that surface significant migration complexity (many MCP servers, complex permission policies, or large skill libraries) may remain in shadow mode for an additional one to two weeks. Progress is tracked in the LAUP administration dashboard:

```bash
laup admin rollout status --phase 2
```

The Cost Dashboard begins reporting department-level cost aggregation during Phase 2. Budget owners should begin reviewing the Cost Dashboard weekly to track spend against the pre-migration baseline.

**Organizational deliverables for Phase 2:**

Each team of ten to fifteen developers should have one designated champion trained during Phase 1 (or trained by a Phase 1 champion during the first week of Phase 2). Champions host weekly fifteen-minute "LAUP tip of the week" sessions for their teams — brief demonstrations of a single feature or workflow improvement. These sessions maintain momentum and surface new use cases organically.

The engineering manager sends a department-wide communication at the start of Phase 2 that references the Phase 1 readout, acknowledges the pilot team's role, and sets the expectation for when each team will be onboarded (with specific dates, not vague "coming soon" language).

A shared Slack channel (or equivalent) is created for LAUP adoption support — a place where developers can ask questions, share tips, and report issues. The platform engineer monitors this channel daily during Phase 2.

**Phase 2 to Phase 3 Go/No-Go Criteria:**

- [ ] 100% of department teams have completed shadow mode validation
- [ ] 80% or more of department teams are operating in co-pilot mode
- [ ] Champion network covers every team (1 champion per 10–15 developers)
- [ ] No critical incidents unresolved from Phase 2 migration
- [ ] Department-level Cost Dashboard active and reviewed weekly
- [ ] Developer satisfaction survey conducted (target: 70%+ find LAUP valuable)
- [ ] Highest-readiness teams (3 or more) have begun cutover mode transition
- [ ] Permission Framework policies reviewed by security team for department-wide deployment
- [ ] Phase 3 stakeholder briefing prepared for executive audience

### 5.5 Phase 3 — Org-Wide Rollout and Policy Standardization (Weeks 15+)

Phase 3 is the final phase: rolling LAUP adoption out to the entire organization, standardizing permission policies at the organizational level, and beginning the sustained ROI measurement period. The duration of Phase 3 depends on organizational size; for organizations under 200 developers, plan for six to eight weeks. For organizations above 200 developers, plan for ten to sixteen weeks.

**Technical deliverables for Phase 3:**

The platform engineering team — which by Phase 3 should include at least two engineers, the original platform engineer plus one team member promoted from the champion network — runs `laup assess` for the full organization and produces a comprehensive migration scope report:

```bash
laup assess --org my-org --output phase3-org-scope.json
laup assess --report department-breakdown --input phase3-org-scope.json
```

The Permission Framework is elevated from per-team policy configuration to organization-level policy governance. The security team defines org-wide baseline policies, and the Permission Framework enforces them across all registered tools for all users. Team-level customizations are permitted within the bounds of the org-wide baseline:

```bash
# Publish org-wide baseline policies
laup policy publish --scope org --file org-baseline-policies.yml

# Verify org-wide policy enforcement
laup policy test --scope org --suite compliance-baseline
```

All remaining teams are migrated through shadow and co-pilot modes following the same process as Phase 2. High-adoption teams begin their transition to cutover mode. The target by end of Phase 3 is: 100% of teams in co-pilot mode or above, 50% or more of teams in cutover mode.

**Organizational deliverables for Phase 3:**

The 90-day ROI report is prepared and presented to executive stakeholders at the end of Phase 3 (or at the 90-day mark if Phase 3 extends beyond that). The report format is defined in Section 8.

The LAUP platform is declared "general availability" internally and the adoption metrics target — defined as 80% or more of developers reporting that LAUP is valuable in their daily workflow — is reported to executive leadership.

A formal LAUP Center of Excellence is established, comprising the platform engineering team, one representative from each department's champion network, and a liaison from the security team. The Center of Excellence owns ongoing governance: reviewing skill submissions, updating org-wide policies, managing tool adapter updates, and tracking ROI on an ongoing basis.

---

## 6. Change Management

### 6.1 Stakeholder Communication Strategy

Effective communication about LAUP migration requires different messages for different audiences. The mistake most organizations make is using the same technical framing for all stakeholders. Executive sponsors need a business value narrative. Engineering managers need a risk and timeline narrative. Individual developers need a "what does this mean for my daily work" narrative.

**For executive sponsors** (communicate at Phase 0 kickoff, Phase 2 start, Phase 3 completion):

LAUP solves a compounding problem that will get worse as the organization adds more AI coding tools to its stack. Today, every tool requires separate configuration, separate permission policies, and separate cost tracking. The more tools are added, the more this compounds. LAUP provides the infrastructure layer that sits below all AI tools, giving the organization a single place to manage configuration, enforce security policies, and control costs. The pilot team completed their migration in four weeks and reported a measurable reduction in AI-tool configuration maintenance time. Expansion to the full engineering organization is now underway.

**For engineering managers** (communicate at each phase transition with specific dates and expectations):

Provide the timeline for the team's LAUP onboarding with specific dates for shadow mode activation, co-pilot transition, and target cutover. During shadow mode, the team will see no changes to their workflow — LAUP is building the shared configuration representation in the background. During co-pilot mode, the team will begin using LAUP-managed configurations and gaining access to shared skills. Designate a champion and encourage attendance at the weekly tip sessions. Escalate any blockers directly to the platform engineer.

**For individual developers** (communicate at team onboarding session and through champion network):

The tools are not changing. The workflows are not changing. What is changing is that developers will no longer have to maintain multiple config files — LAUP will keep them in sync automatically. Developers gain access to shared skills that the team has built, usable from any AI tool. The first visible change is that tools that previously gave inconsistent advice will now give consistent advice based on the same canonical instructions. The second visible change is that the team's shared skills appear in all tools with a single install command. Beyond that, daily work stays the same.

### 6.2 Stakeholder Communication Templates

**Phase 0 Kickoff Email Template (Engineering Manager to Pilot Team):**

```text
Subject: LAUP Pilot — Starting This Week (No Action Required)

Hi [team],

We're starting a two-week shadow observation phase for the LAUP platform this week.
LAUP is designed to solve the config fragmentation problem — the fact that we have
[N] different AI tool config files that keep drifting apart.

For the next two weeks, nothing changes for you. LAUP will silently read our
existing config files and build a unified representation. You won't see any
difference in your tools.

After these two weeks, [champion name] will walk you through what LAUP found
and what Phase 1 looks like. I'll be sending weekly updates.

If you have questions, reply to this email or ping me directly.

[Manager name]
```

**Phase 1 Kickoff Email Template (Champion to Pilot Team):**

```text
Subject: LAUP Phase 1 Begins Monday — What to Expect

Hi [team],

Shadow mode observation is complete. Here's what LAUP found:
  - [N] config files across [M] repositories
  - [N] MCP servers currently in use
  - [N] skills/prompts ready to share across tools
  - [N] items requiring manual review (already resolved)

Starting Monday, we're moving to co-pilot mode. Here's what that means for you:
  - Your tool-specific config files will now be generated by LAUP from a single
    canonical source. You'll notice they look slightly different (more organized),
    but the instructions themselves are identical to what you had before.
  - You'll have access to [N] shared skills in all your AI tools.
  - Your MCP servers are now registered in LAUP — they work exactly as before,
    but they're managed centrally.

I'm hosting office hours on [day] at [time] if you have questions or want to
explore LAUP's features together. No agenda — bring your questions.

[Champion name]
```

### 6.3 Training Materials Checklist

Before beginning Phase 1 onboarding, the following training materials should be prepared or confirmed available:

- [ ] The end-user onboarding guide (DOC-404) — distribute the link to the pilot team
- [ ] A team-specific quick start document covering: your team's canonical config file location, how to install your team's shared skills, and how to access the MCP servers your team uses
- [ ] A five-minute recorded walkthrough video demonstrating the three most common LAUP operations: `laup config status`, `laup skill install`, and `laup memory add`
- [ ] A one-page reference card for the most frequently used `laup` CLI commands (suitable for pinning in a team Slack channel)
- [ ] A shared FAQ document in the team's wiki or knowledge base covering the developer objections in Section 6.4

Resist the temptation to over-produce training materials before the pilot. Start with DOC-404 and the team-specific quick start document. The video and reference card can be produced after seeing what questions the pilot team actually asks.

### 6.4 Champion Network Strategy

The champion network is the primary mechanism for sustained adoption. Without champions, LAUP adoption stalls after the initial engineering-driven onboarding because there is no ongoing source of peer-to-peer value demonstration.

**Champion selection criteria:** A good champion is not necessarily the most senior developer on the team. The best champions are developers who are genuinely enthusiastic about the problem LAUP solves (config fragmentation, skill portability), are respected by their peers as practical and pragmatic rather than as early adopters for its own sake, and are willing to commit approximately one hour per week to champion activities.

**Champion responsibilities:**

- Host a weekly fifteen-minute "LAUP tip" session for their team (can be async — a short Slack post with a tip and a prompt for questions)
- Monitor the team's LAUP adoption metrics and flag to the engineering manager if adoption is stalling
- Collect and escalate feature requests and bug reports through the formal feedback channel
- Serve as the first line of support for their team's LAUP questions before escalating to the platform engineer
- Attend a monthly champions cohort call with all other organization champions and the platform engineering team

**Champion training:** Champions receive a two-hour extended training session (beyond the standard developer onboarding) covering: the full `laup migrate` workflow, how to author and publish skills to the Skill Library, how to review and approve policy changes in the Permission Framework, and how to use the Cost Dashboard for team-level analysis.

**Champion-to-developer ratio:** Maintain a ratio of approximately one champion for every ten to fifteen developers. For a team of eight, one champion is sufficient. For a team of twenty, two champions with different technical specialties (one focused on configuration and skills, one focused on MCP and permission management) is preferable.

### 6.5 FAQ for Common Developer Objections

**"Why do I need this? My current setup works fine."**

Your current setup works fine for you, individually, right now. But there are costs you may not be tracking: the time you spend keeping your multiple config files consistent, the context you lose when you switch between tools, and the prompts you have built in one tool that are not available in another. LAUP does not ask you to change what you do — it handles the maintenance work for you and adds capabilities (shared skills, cross-tool memory, unified cost visibility) on top of what you already have. If after thirty days you genuinely find no value in LAUP, that is feedback the team wants to hear, and the platform engineer will work with you to understand why.

**"Will this break my existing AI tool workflow?"**

No. LAUP operates in co-pilot mode alongside your existing tool-specific config files. Your tools continue reading their native config files exactly as before — the difference is that those files are now generated and kept in sync by LAUP rather than maintained manually. If LAUP is unavailable, the last-generated versions of your tool-specific files remain on disk and your tools continue working normally. You can also switch any specific tool back to manual management at any time without affecting LAUP's operation for your other tools.

**"What about my existing configs? Will they be overwritten or lost?"**

Before LAUP writes anything to your repository, it creates backups of all existing config files in `.laup/backups/`. The `laup migrate --diff` command shows you exactly what will change before any write occurs. In shadow mode, nothing is written at all. In co-pilot mode, existing files are updated to reflect the canonical content, but the backup copies are always maintained. LAUP also integrates with git, so all config file changes appear in your repository's commit history.

**"I've spent months getting my .cursorrules exactly right. Can I keep them?"**

Yes. During the migration, your `.cursorrules` content is imported into LAUP's canonical instruction store exactly as written. LAUP then generates the `.cursorrules` file from that canonical content. The generated content will be functionally identical to what you had, though it may be reformatted for consistency. If there is specific content in your `.cursorrules` that you are concerned about, run `laup migrate --diff --from cursor --dir ./` in shadow mode to preview the generated output before committing to co-pilot mode.

**"What happens to my memory and conversation history when I switch?"**

LAUP's Memory Layer imports memory files from your existing tools (Claude Code's `MEMORY.md` files, Devin's knowledge base entries) and makes them available across all your tools. Your memory does not disappear — it becomes more accessible. New memories generated during LAUP-managed sessions are stored in the Memory Layer and are similarly available across tools. Cross-tool memory improves over time as the Memory Layer accumulates entries from real sessions.

**"I have API keys in my config files. Are those safe?"**

LAUP's migration tool specifically never reads, stores, or transmits API keys or credentials, even if they are present in config files. After migration, credentials are registered separately through LAUP's secrets integration, which stores them in your configured secrets backend (Vault, AWS Secrets Manager, or similar) — not in config files or in LAUP's database. If you currently have credentials embedded in config files, LAUP's migration is actually an opportunity to fix that security practice by moving them to the secrets backend.

### 6.6 Feedback Collection Process

Formal feedback should be collected at three points in the adoption cycle: at the end of Phase 1 (pilot team only), at the midpoint of Phase 2 (department-wide pulse check), and at the end of Phase 3 (organization-wide satisfaction survey).

Use a brief structured survey of five to seven questions with a mix of quantitative rating questions and open-ended response questions. Track the following quantitative indicators: overall LAUP satisfaction on a 1–5 scale, perceived time savings per week (options: none, 15 minutes, 30 minutes, 1 hour, 2 or more hours), likelihood to recommend LAUP to a colleague on a 0–10 NPS-style scale, and number of shared skills used per week.

In addition to formal surveys, maintain an always-open feedback channel (#laup-feedback in Slack or equivalent) and a GitHub Issues queue for bug reports and feature requests. Champions are responsible for ensuring that feedback from their teams reaches these channels promptly.

---

## 7. Rollback Procedures

### 7.1 Philosophy of Rollback

Rollback should be understood as a safety net, not as a sign of failure. The decision to roll back should be based on clear criteria — not on first-day friction or individual developer preferences — and should be treated as a temporary measure while the root cause is addressed, not as a permanent state.

Two categories of rollback exist. A **per-tool rollback** returns one specific tool's configuration to manual management while LAUP continues to manage all other tools. This is the appropriate response to most tool-specific issues — a bug in the Cursor adapter, an incompatibility with a specific tool version, or a developer who legitimately needs to override the canonical instructions for their workflow. A **full rollback** returns the entire repository or team to pre-LAUP configuration management. This is appropriate only in response to a critical incident — a LAUP platform outage, a corrupted canonical configuration affecting all tools, or a security incident requiring platform isolation.

### 7.2 Per-Tool Rollback from LAUP

To return a specific tool to manual management while keeping LAUP active for other tools:

```bash
# Pause LAUP management for a specific tool
laup adapter pause --tool cursor --dir ./

# Restore the pre-migration backup for a specific tool
laup rollback --tool cursor --dir ./ --restore-backup

# Verify that LAUP is no longer writing to the tool's config file
laup migrate --status --dir ./ --tool cursor
# Expected: Tool: cursor | Status: PAUSED | Last sync: <timestamp>
```

After rolling back a specific tool, the tool's native config file (restored from backup) becomes active again. LAUP continues to manage all other registered tools. The rolled-back tool remains registered in LAUP — it simply stops receiving LAUP-generated configuration writes until the adapter is resumed.

To resume LAUP management for a tool after a per-tool rollback:

```bash
# Resume LAUP management for a specific tool
laup adapter resume --tool cursor --dir ./

# Preview what LAUP will write before resuming writes
laup config render --tool cursor --dir ./
```

### 7.3 Full Repository Rollback

A full rollback returns all tools in a repository to their pre-migration config files and pauses all LAUP management for that repository. The target completion time for a full rollback is under fifteen minutes.

```bash
# Step 1: Pause all LAUP sync operations for the repository (immediate)
laup sync pause --dir ./
# Expected output: Sync paused. No further writes will occur.

# Step 2: Restore all pre-migration backup files (1–3 minutes)
laup rollback --all --dir ./ --restore-backup

# Step 3: Verify that all tool-specific files have been restored
laup rollback --verify --dir ./
# Expected output: All config files restored from backup. LAUP sync is PAUSED.

# Step 4: Confirm developer tools are reading native configs (not LAUP)
# Open each tool and verify it is loading correctly with the restored config.

# Step 5 (optional): Remove LAUP metadata from the repository
laup rollback --clean --dir ./
# WARNING: This removes .laup/ directory. Only do this if fully abandoning LAUP.
```

If LAUP itself is unavailable (the platform is down or unreachable), tool-specific config files remain on disk from the last LAUP sync cycle and tools continue reading them normally. In a full platform outage, no rollback action is required from the developer side — the tools simply operate on the cached configs. Platform-level outage procedures are covered in DOC-401.

### 7.4 Preserving LAUP Data During Rollback

Rolling back tool-specific config file management does not delete LAUP's stored data. The canonical instruction content in the Configuration Hub, the skills in the Skill Library, the memory entries in the Memory Layer, the permission policies in the Permission Framework, and the MCP server registrations in the MCP Registry are all preserved during any rollback operation.

This means that rollback is genuinely reversible. If you roll back to native configs, investigate and resolve the root cause, and then want to re-enable LAUP, you resume sync and LAUP's data is exactly as it was before the rollback. No re-migration is required.

```bash
# After resolving the root cause, verify LAUP data integrity before resuming
laup validate --all --dir ./

# Resume sync when ready
laup sync resume --dir ./
laup migrate --status --dir ./
```

The only data that may be missing after a rollback period is new memory entries generated during sessions that occurred while LAUP sync was paused. These entries are buffered by the tool adapters and are submitted to the Memory Layer when sync resumes. The buffer is maintained for 72 hours by default; if sync is paused for longer than 72 hours, buffered memory entries from that period may be lost.

### 7.5 When to Roll Back vs. Fix Forward

Roll back when:

- A LAUP-generated config file is causing a tool to behave incorrectly (incorrect instructions, missing MCP servers, broken permission rules)
- A critical security incident requires immediate isolation of LAUP from tool configuration management
- The LAUP platform is experiencing an extended outage (more than four hours) and developers are blocked on work that requires current config changes
- A specific tool version update has introduced a compatibility breaking change with the LAUP adapter

Fix forward when:

- Individual developers report that they prefer the old config layout or wording
- A skill or instruction is missing that could be added to the canonical config
- A non-critical `migration-review.md` item is unresolved
- Developers are experiencing a learning curve with the `laup` CLI

---

## 8. ROI Measurement Framework

### 8.1 Why ROI Measurement Matters for Migration

LAUP migration creates organizational investment — platform engineer time, developer attention during onboarding, and the risk capital of any workflow change. ROI measurement serves two purposes: it validates that the investment was worthwhile (and allows you to discontinue or redirect investment if it is not), and it provides the evidence base that sustains organizational commitment to the platform through the periods of adoption friction that inevitably occur.

Begin measuring from the very first day of Phase 0. The pre-migration baseline is irreplaceable — you cannot measure ROI without knowing where you started.

### 8.2 Core Metrics

**Time to Onboard New Developer**

Definition: The elapsed time from a developer's first day on the team to the point at which they have all relevant AI tools configured and their first LAUP-managed session confirmed. Measured in hours.

Pre-LAUP baseline: Measure the last three new developer onboardings and calculate the average time spent on AI tool configuration specifically (not total onboarding time). Ask the developers directly — "how many hours did you spend getting your AI tools set up?" — as this is rarely tracked formally.

Post-LAUP target: 80% reduction. If the pre-migration baseline was four hours, the target is under one hour. LAUP's automated configuration sync eliminates the majority of manual configuration work; the remaining time is spent on `laup auth`, `laup adapter install`, and `laup skill install` operations.

```bash
# Track new developer onboarding time in LAUP
laup admin metrics log --event developer-onboarded --user <user-id> --duration-minutes <N>
```

**Config Drift Incidents Per Month**

Definition: The number of times per month that a developer reports or discovers that two or more of their AI tool config files are providing inconsistent instructions or that a config change was not propagated to all tools. Measured by counting incidents logged in the team's issue tracker with the `ai-config-drift` label.

Pre-LAUP baseline: Retrospectively estimate the last three months by reviewing team communication channels for messages indicating config inconsistency between tools. This is a soft metric — the goal is order-of-magnitude improvement, not precise before/after comparison.

Post-LAUP target: Zero. Config drift is structurally eliminated by LAUP's canonical configuration model; if drift incidents occur post-LAUP, they represent bugs in the sync system, not maintenance failures.

**Permission Violation Incidents Per Month**

Definition: The number of times per month that an AI tool performs an action that violates the organization's intended permission policies (pushes to protected branches, sends restricted code to an external API, operates outside its authorized scope). Measured by audit log review in the Permission Framework.

```bash
# Query permission violation audit log
laup audit log --event permission-violation --start-date 2026-01-01 --end-date 2026-01-31
```

Pre-LAUP baseline: This metric may not have been tracked before LAUP. Use the first 30 days of LAUP's Permission Framework audit log (in shadow mode, where violations are logged but not blocked) as a proxy for the pre-LAUP violation rate.

Post-LAUP target: 90% reduction. LAUP enforces permission policies technically rather than relying on developer adherence to informal rules.

**Cost Per Developer Per Month**

Definition: The total monthly spend on AI tool subscriptions and API calls, divided by the number of active developers. Measured in USD.

```bash
# Pull current month cost per developer from Cost Dashboard
laup cost report --period current-month --breakdown per-developer

# Compare to baseline
laup cost report --period baseline --breakdown per-developer
```

Pre-LAUP baseline: The 90-day cost import completed in Phase 0 provides this baseline. Express as a monthly average.

Post-LAUP target: 15–25% reduction through elimination of redundant API calls (LAUP's MCP Registry deduplicates calls to shared MCP servers), subscription rationalization (some teams discover they are paying for overlapping tools), and budget policy enforcement (Cost Dashboard alerts prevent runaway API spend).

**Skill Reuse Rate**

Definition: The percentage of AI tool interactions (prompts) that involve a LAUP-managed shared skill, as opposed to an ad-hoc freeform prompt. Measured through tool adapter telemetry.

```bash
# Query skill utilization metrics
laup metrics skills --period last-30-days --breakdown by-team
```

Pre-LAUP baseline: Zero. Shared skill reuse is not measurable before LAUP because there is no shared skill system.

Post-LAUP target: 30% or higher by end of Phase 2. Skill reuse rate is the most direct proxy for whether LAUP's Skill Library is adding real value to developer workflows.

**Developer Satisfaction Score**

Definition: The average rating on a 1–5 scale for the question "LAUP makes my daily AI development workflow better" in the periodic developer satisfaction survey.

Target: 4.0 or higher by end of Phase 3.

### 8.3 Reporting Template

Produce a monthly LAUP adoption report using the following structure. Distribute to: engineering manager, tech leads, platform engineering team, and the LAUP Center of Excellence.

```markdown
## LAUP Adoption Report — [Month Year]

### Adoption Status
| Phase | Teams | Status | Notes |
|-------|-------|--------|-------|
| Phase 0 | [N] teams | Complete | |
| Phase 1 | [N] teams | Complete | |
| Phase 2 | [N] teams | [%] complete | |
| Phase 3 | [N] teams | [%] complete | |

### Core Metrics — Month-over-Month
| Metric | Baseline | Last Month | This Month | Change |
|--------|----------|------------|------------|--------|
| Time to Onboard (hours) | X | X | X | +/- X% |
| Config Drift Incidents | X | X | X | +/- X |
| Permission Violations | X | X | X | +/- X% |
| Cost per Developer ($/mo) | $X | $X | $X | +/- X% |
| Skill Reuse Rate | 0% | X% | X% | + X pp |
| Developer Satisfaction | — | X.X | X.X | +/- X |

### Skill Library Activity
- Total skills published: [N]
- New skills this month: [N]
- Most-used skill: [name] ([N] uses)
- Teams with 0 skill usage: [N] (action required)

### Issues and Blockers
[List of open incidents, blocked teams, or escalated issues]

### Next Month Priorities
[Top 3 platform engineer priorities for next month]
```

### 8.4 Ninety-Day ROI Summary Report

At the 90-day mark after Phase 3 begins (or at the conclusion of Phase 3 if it completes before 90 days), produce a formal ROI summary report for executive stakeholders. The report should include the following sections.

**Executive Summary (one page):** Total investment (platform engineer time, infrastructure costs, developer onboarding time), total measurable return (cost reduction, time savings, incident reduction), net ROI calculation, and a qualitative assessment of non-quantified benefits (consistency, security posture improvement, developer experience improvement).

**Metric Deep Dives (one page each):** For each of the five core metrics, a narrative explanation of the change, a chart showing the metric over time from baseline through 90 days, and a description of the specific mechanism through which LAUP created the improvement.

**Champion Testimonials (half page):** Three to five direct quotes from champions and developers describing specific ways LAUP has improved their daily work. These human-voice testimonials are often more persuasive to executive stakeholders than the quantitative metrics alone.

**Roadmap and Next Steps (half page):** The top three platform improvements or adoption initiatives planned for the next 90 days, with their expected impact on the core metrics.

---

## 9. Common Migration Pitfalls

### 9.1 Config Format Translation Errors

**Description:** When `laup migrate` processes a tool-specific config file, the parser misinterprets formatting conventions specific to that tool as structural markers, resulting in incorrectly extracted instruction content. This is most common with Cursor's `.mdc` files (where YAML frontmatter is misread as instruction prose) and with Aider's `.aider.conf.yml` (where YAML comment blocks are sometimes treated as instruction text).

**Root Cause:** Tool-specific config files use formatting conventions that are meaningful within that tool's context but are not part of a formally specified schema. The LAUP parser attempts to infer these conventions from heuristics, and those heuristics can fail on unusual formatting.

**Resolution:** Run `laup migrate --validate --from <tool> --dir ./` before committing to a migration. This performs a dry run and reports parsing confidence scores for each extracted element. Items with a confidence score below 0.7 are flagged for manual review. For `.mdc` files with complex YAML frontmatter, pass `--strict-mdc` to enforce the official Cursor `.mdc` spec rather than the heuristic parser.

```bash
laup migrate --validate --from cursor --dir ./ --strict-mdc
cat .laup/migration-validation-report.md
```

### 9.2 MCP Server Credential Migration

**Description:** Developers attempt to pass API keys and other credentials through the `laup migrate` command or by including them in the canonical instruction file. Credentials are silently stripped by the migration tool, resulting in MCP servers that are registered in the MCP Registry but unauthenticated — they will fail at runtime with authentication errors.

**Root Cause:** LAUP's migration tool is designed to never handle credentials. Environment variable names are captured (to know which secrets the server needs), but values are never read from source config files. This is a security feature, not a bug.

**Resolution:** After migration, register credentials for each MCP server separately using the `laup mcp credential` command. The `laup mcp test` command will then verify that authentication succeeds before any developer uses the server.

```bash
# List MCP servers requiring credential registration
laup mcp list --filter credentials:missing

# Register credentials for each server
laup mcp credential --server <server-name> --key API_KEY
# This opens a secure prompt; credentials are stored in your secrets backend

# Verify all servers are authenticated
laup mcp test --all
```

### 9.3 Permission Model Mismatches

**Description:** Claude Code's permission model uses a binary allow/deny list for tool operations. LAUP's Permission Framework uses a richer model with scoped permissions (repository scope, branch scope, file pattern scope, user scope). When Claude Code permission directives are imported, the binary allow/deny semantics are preserved, but the developer or security team expects LAUP's richer scope-based model — resulting in policies that are either more permissive or more restrictive than intended.

**Root Cause:** The migration tool correctly imports what the source config file says, but source config files express permissions in their native model, which may be less expressive than LAUP's Permission Framework. The translated policy is accurate to the source but may not reflect the actual intended policy.

**Resolution:** Treat all imported permission policies as drafts, not final configurations. After import, have the security team review every policy in the Permission Framework and enhance the scope definitions to match the organization's actual intended policy. The `migration-review.md` file flags all imported permission directives for this reason.

```bash
# List all imported permission policies with their source
laup policy list --filter source:imported

# Review and update a specific policy
laup policy edit --id <policy-id>

# Test policies against a set of representative operations
laup policy test --suite standard-operations
```

### 9.4 Memory Layer Cold Start

**Description:** After migrating to LAUP, developers expect cross-tool memory to work immediately — they want the context that Claude Code accumulated to be visible in Cursor and Windsurf from day one. In practice, the Memory Layer cold start period can be disappointing: imported memory entries from Claude Code's `MEMORY.md` files may be sparse or outdated, and cross-tool memory retrieval feels less useful than expected in the first two to four weeks.

**Root Cause:** Claude Code's `MEMORY.md` files represent the memory that Claude Code's automated memory system decided to record, which may not be comprehensive. More importantly, LAUP's Memory Layer uses semantic vector embeddings to retrieve relevant memory entries in context — and a freshly imported memory set does not yet have the density of entries needed for retrieval to feel meaningfully useful.

**Resolution:** Set accurate expectations with developers: cross-tool memory improves over time as LAUP accumulates entries from real sessions. During Phase 1, actively encourage developers to use `laup memory add` to manually add key architectural decisions, important context, and team conventions to the Memory Layer. Seeding the Memory Layer manually during the first two weeks dramatically improves the quality of the cold start experience.

```bash
# Manually add a memory entry
laup memory add --tags architecture,auth "We use JWT with RS256 for all service-to-service authentication. Tokens expire after 15 minutes."

# Check memory retrieval quality for a sample query
laup memory search "authentication"

# Review all memory entries added this week
laup memory list --since last-week
```

### 9.5 Skill Naming Conflicts

**Description:** When migrating from multiple tools simultaneously, skills imported from different tools share the same name. For example, a `code-review` slash command in Continue.dev and a `code-review` Notepad in Cursor both import as `code-review` in the Skill Library. LAUP's import process flags the conflict but does not auto-resolve it, leaving the skill in a `CONFLICT` state that prevents it from being installed.

**Root Cause:** Different tools independently developed prompt templates for the same use cases, often with slightly different content. The migration tool cannot determine which version is authoritative without human judgment.

**Resolution:** Review all skills in the `CONFLICT` state after migration. For each conflict, inspect both versions and choose one of three resolutions: keep one and discard the other, merge the two into a single canonical version, or rename one to create two distinct skills with different identifiers.

```bash
# List all skills in CONFLICT state
laup skill list --filter status:conflict

# View the conflicting versions of a specific skill
laup skill diff --id code-review

# Resolve by keeping one version
laup skill resolve --id code-review --keep-source continue

# Resolve by merging (opens editor with both versions side by side)
laup skill resolve --id code-review --merge

# Resolve by renaming one version
laup skill resolve --id code-review --rename-source cursor "code-review-cursor"
```

### 9.6 Duplicate Instructions

**Description:** When LAUP imports instructions from multiple tools that all contain similar content — all covering the same code style rules, the same architectural constraints, the same security guidelines — the canonical instruction file becomes very long and contains repeated or near-duplicate content.

**Root Cause:** Config file drift in practice means that teams added the same instruction to each tool's config file independently. When all of these files are imported and merged, the duplication is visible in the canonical config in a way it was not when each file was read in isolation.

**Resolution:** After completing the shadow mode import, review the canonical instruction file for duplicates using LAUP's deduplication report:

```bash
# Generate a deduplication report for the canonical instruction file
laup config deduplicate --dir ./ --report

# Apply automatic deduplication (removes exact duplicates only)
laup config deduplicate --dir ./ --apply --dry-run

# Confirm and apply
laup config deduplicate --dir ./ --apply
```

Near-duplicate instructions (semantically similar but worded differently) are flagged for manual review but not automatically removed. Use the report to identify these and manually consolidate them into a single canonical statement of each guideline.

### 9.7 Team Boundary Conflicts

**Description:** In organizations with multiple teams working in a monorepo, or with overlapping repository ownership, different teams have different canonical instruction requirements. When LAUP attempts to manage a repository that has multiple teams' configs, the canonical instruction file represents the union of all teams' requirements — which may include contradictions (Team A's security rules conflict with Team B's development workflow requirements).

**Root Cause:** LAUP's default migration mode creates a single canonical instruction file per repository. This works well for single-team repositories but is problematic for shared repositories where different directory trees belong to different teams.

**Resolution:** Use LAUP's team-scoped instruction feature to define different instruction sets for different directory scopes within a monorepo:

```bash
# Define a team-scoped instruction set for a specific directory path
laup config scope --path services/payments/ --team payments-team
laup config scope --path services/identity/ --team identity-team

# Migrate each team's instructions into their respective scopes
laup migrate --from all --dir services/payments/ --scope team:payments-team
laup migrate --from all --dir services/identity/ --scope team:identity-team
```

### 9.8 SSO Provisioning Lag

**Description:** After LAUP is deployed and SSO integration is configured per DOC-401 Section 6, developers report that they cannot authenticate to LAUP even though their SSO account exists. This is particularly common immediately after initial deployment and during Phase 2 rollout when large numbers of developers are onboarding simultaneously.

**Root Cause:** LAUP provisions user accounts on first successful SSO authentication. If the SSO provider's group membership sync has not yet propagated the developer's group memberships to LAUP's identity provider, the user will authenticate successfully but be denied access because their role cannot be determined from an empty group membership list. This typically resolves within one to four hours as SSO sync cycles complete, but it blocks onboarding sessions if it happens during a group onboarding event.

**Resolution:** Before a group onboarding session, confirm that all attendees have had their SSO accounts provisioned in LAUP. Run the pre-onboarding provisioning check at least four hours before the session:

```bash
# Check provisioning status for a list of users
laup admin users provision-check --file user-list.txt

# Manually trigger provisioning for specific users (requires admin privileges)
laup admin users provision --user user@company.com
```

### 9.9 Budget Policy Gap

**Description:** After migrating to LAUP and enabling the Cost Dashboard, organizations discover that developers or teams are consuming far more API budget than expected. The Cost Dashboard provides visibility, but no automated enforcement was configured, so the high-spend pattern continued for weeks before it was noticed.

**Root Cause:** LAUP's Cost Dashboard provides visibility by default, but budget enforcement policies (spend limits, rate limits, alerts) must be explicitly configured. Organizations that migrate to LAUP with the expectation that the Cost Dashboard will automatically prevent overspend are disappointed to find that it reports but does not enforce without explicit policy configuration.

**Resolution:** Configure budget policies in the Cost Dashboard immediately after establishing the baseline in Phase 0. Do not wait until overspend has already occurred.

```bash
# Set a monthly budget alert for a team
laup cost policy set --team engineering --monthly-limit 5000 --alert-at 80,90,100

# Set a per-developer daily API spend limit
laup cost policy set --scope per-developer --daily-limit 50 --action alert

# Set an org-wide hard limit (blocks API calls when exceeded)
laup cost policy set --scope org --monthly-limit 50000 --action block

# Review current budget policies
laup cost policy list
```

### 9.10 Tool Version Incompatibilities

**Description:** After LAUP migration, developers on older versions of a supported tool report that the LAUP-generated config file for their tool causes unexpected behavior — features that worked before migration no longer work, or the tool behaves differently than other team members using the current version.

**Root Cause:** LAUP's tool adapters target the current stable version of each tool. If a developer is running an older version of Cursor, Windsurf, Claude Code, or another tool, the LAUP-generated config file may use syntax or conventions that are not supported by the older version. This most frequently affects the Cursor `.mdc` format (introduced in Cursor 0.40) and Continue.dev's `config.json` schema (which changed significantly between version 0.8 and 1.0).

**Resolution:** Establish and enforce a minimum supported version for each AI tool in your organization. LAUP's compatibility matrix documents the minimum supported version for each adapter:

```bash
# Check the minimum supported version for each registered tool adapter
laup adapter versions --list

# Check a specific developer's installed tool versions
laup adapter versions --check --user developer@company.com

# Generate a version compliance report for the organization
laup admin compliance tool-versions --output tool-versions-report.md
```

For developers who cannot upgrade immediately, LAUP supports a `--compat-version` flag on the `laup config render` command that generates config files compatible with an older tool version. This is a short-term workaround; the long-term resolution is always to upgrade to the current supported version.

```bash
# Generate a Cursor-compatible config for an older Cursor version
laup config render --tool cursor --compat-version 0.38 --dir ./
```

---

## 10. Migration Checklist

### 10.1 Pre-Migration Checklist

Complete every item in this checklist before running any `laup migrate` commands in production. Check each item off when it is fully verified, not when it is in progress.

**Infrastructure and Access**

- [ ] LAUP platform is deployed and all services pass the health check: `laup health check --env production`
- [ ] Platform engineer has admin credentials for the LAUP deployment
- [ ] Pilot team repository is accessible by the platform engineer
- [ ] Secrets backend (Vault, AWS Secrets Manager, or equivalent) is integrated and accessible: `laup secret test`
- [ ] Git access to pilot repository is configured for LAUP (for committing generated config files): `laup git verify --dir /path/to/pilot-repo`

**Inventory and Assessment**

- [ ] `laup assess` has been run for the pilot repository and the inventory JSON file has been reviewed: `laup assess --dir /path/to/pilot-repo --output inventory.json`
- [ ] All tool-specific config files identified and their last-modified dates reviewed
- [ ] All MCP servers identified with their transport types and authentication methods
- [ ] All active skills and prompt templates cataloged
- [ ] All permission and policy documentation collected
- [ ] 90-day cost baseline established: `laup cost import --source csv --file ai-tool-spend-90d.csv --baseline`

**Readiness Assessment**

- [ ] Readiness scoring matrix completed (Section 2.3) with total score recorded
- [ ] Recommended migration mode selected based on score and team size
- [ ] Migration Readiness Report drafted and reviewed with engineering manager
- [ ] Top three pre-migration gaps identified and assigned to owners
- [ ] Pilot team identified and champion designated

**Baseline Metrics**

- [ ] Time-to-onboard average recorded (survey last three new hires)
- [ ] Config drift incident rate estimated from last 90 days
- [ ] Permission violation incidents estimated from last 90 days
- [ ] Cost per developer per month calculated from cost baseline
- [ ] Budget enforcement policies drafted (ready to configure in Phase 0 after baseline confirmed)

**Communication and Training**

- [ ] Phase 0 kickoff email drafted and ready to send (template in Section 6.2)
- [ ] DOC-404 link shared with pilot team in advance
- [ ] Champion has completed extended champion training session
- [ ] Rollback procedure reviewed and documented (tested in non-production environment)

---

### 10.2 Migration-Day Checklist (Shadow Mode Activation)

These steps are performed by the platform engineer on the day shadow mode is activated for a new team or repository.

**Preparation (30 minutes before activation)**

```bash
# Confirm LAUP platform is healthy
laup health check --env production
# All services must report HEALTHY before proceeding

# Pull the latest tool-specific config files
git -C /path/to/repo pull

# Run the pre-migration validation scan
laup migrate --validate --from all --dir /path/to/repo --output pre-migration-validation.json
cat pre-migration-validation.json
# Review parsing confidence scores; confirm no FATAL errors
```

**Shadow Mode Activation**

```bash
# Activate shadow mode for all supported tools in the repository
laup migrate --from all --dir /path/to/repo --mode shadow

# Confirm shadow mode is active
laup migrate --status --dir /path/to/repo
# Expected: Mode: SHADOW | All tools: READING | Last sync: <timestamp>

# Verify that no files were written (shadow mode should not write)
git -C /path/to/repo status
# Expected: nothing to commit (no files modified by LAUP)
```

**Review Migration Artifacts**

```bash
# Review the migration review file for flagged items
cat /path/to/repo/.laup/migration-review.md

# Count flagged items by severity
grep -c "CRITICAL" /path/to/repo/.laup/migration-review.md
grep -c "WARNING" /path/to/repo/.laup/migration-review.md

# All critical items must be assigned to owners before end of migration day
```

**Verify Imported Content**

```bash
# Verify canonical instruction content in Configuration Hub
laup config status --dir /path/to/repo
laup config show --dir /path/to/repo | head -50

# Verify MCP server registrations (without credentials)
laup mcp list --filter repo:/path/to/repo

# Verify skill imports
laup skill list --filter source:imported

# Check for skill naming conflicts
laup skill list --filter status:conflict

# Verify memory imports (if applicable)
laup memory list --filter source:imported --limit 10
```

**Register MCP Server Credentials**

```bash
# List all MCP servers requiring credentials
laup mcp list --filter credentials:missing

# For each server, register credentials (interactive secure prompt)
laup mcp credential --server <server-name> --key <env-var-name>

# Test all MCP servers after credential registration
laup mcp test --all

# Confirm all servers are authenticated
laup mcp list --filter status:authenticated
```

**Set Budget Policies**

```bash
# Configure budget alerts for the team
laup cost policy set --team <team-name> --monthly-limit <amount> --alert-at 80,90,100

# Confirm policy is active
laup cost policy list --team <team-name>
```

**End-of-Day Shadow Mode Verification**

```bash
# Generate shadow mode validation report
laup migrate --status --dir /path/to/repo --report shadow-mode-day1.md

# Confirm no sync errors occurred during the day
laup sync log --dir /path/to/repo --since today --filter level:error

# Archive migration artifacts for the record
mkdir -p /path/to/repo/.laup/migration-records/
cp /path/to/repo/.laup/migration-review.md \
   /path/to/repo/.laup/migration-records/migration-review-$(date +%Y%m%d).md
```

---

### 10.3 Post-Migration Checklist (Co-pilot Mode Transition)

These steps are performed after shadow mode validation is complete and the team is ready to transition to co-pilot mode.

**Pre-Transition Validation**

```bash
# Confirm all critical migration-review.md items are resolved
# (the following should produce no output if all critical items are resolved)
grep "CRITICAL" /path/to/repo/.laup/migration-review.md | grep -v "RESOLVED"

# Confirm all MCP servers are authenticated
laup mcp list --filter status:unauthenticated
# Expected: no output

# Confirm no skill conflicts remain unresolved
laup skill list --filter status:conflict
# Expected: no output

# Preview what co-pilot mode will write before activating
laup config render --tool all --dir /path/to/repo --dry-run
laup migrate --diff --from all --dir /path/to/repo
# Review the diff output; confirm the generated content looks correct
```

**Team Lead Approval**

Before transitioning to co-pilot mode, obtain explicit approval from the team tech lead confirming they have reviewed the canonical instruction content and are satisfied that it accurately represents the team's intended AI tool instructions. Record this approval in the team's migration log.

```bash
# View the canonical instruction file for review
laup config show --dir /path/to/repo

# Once approved, record the approval
laup migrate --approve-canonical --dir /path/to/repo --reviewer <tech-lead-username>
```

**Co-pilot Mode Activation**

```bash
# Transition to co-pilot mode
laup migrate --from all --dir /path/to/repo --mode copilot

# Verify transition was successful
laup migrate --status --dir /path/to/repo
# Expected: Mode: COPILOT | All tools: WRITING | Last sync: <timestamp>

# Verify git commits were created for generated config files
git -C /path/to/repo log --oneline -5
# Should show: "chore: sync LAUP-managed configs [laup-bot]" commits
```

**Developer Verification**

Each developer on the team should verify the following after co-pilot mode activation:

```bash
# Install LAUP CLI (if not already installed)
npm install -g @laup/cli
laup auth login

# Verify the LAUP adapter for each AI tool they use
laup adapter status --all

# Install the team's shared skills
laup skill install --scope team

# Verify memory access
laup memory list --limit 5

# Run a quick MCP server test
laup mcp test --all
```

**Post-Transition Monitoring (First 48 Hours)**

```bash
# Monitor sync health for the first 48 hours
laup sync log --dir /path/to/repo --since last-4h --filter level:error

# After 48 hours, generate a post-transition status report
laup migrate --status --dir /path/to/repo --report post-transition-48h.md
```

**Cutover Mode Readiness Check**

After at least two weeks in co-pilot mode with no sync errors and positive developer feedback, assess readiness for cutover mode:

```bash
# Generate a cutover readiness report
laup migrate --cutover-ready --dir /path/to/repo
# Checks: sync error rate < 0.1%, all developers onboarded,
# all skills active, all MCP servers authenticated, budget policies set

# If readiness criteria are met, proceed to cutover
laup migrate --from all --dir /path/to/repo --mode cutover

# Verify cutover status
laup migrate --status --dir /path/to/repo
# Expected: Mode: CUTOVER | Authority: LAUP | Last sync: <timestamp>
```

---

## Appendix A: Quick Reference — `laup migrate` Command Summary

| Command | Description |
|---------|-------------|
| `laup assess --dir ./` | Scan for all recognized tool config files |
| `laup migrate --from <tool> --dir ./ --mode shadow` | Activate shadow mode for a specific tool |
| `laup migrate --from all --dir ./ --mode shadow` | Activate shadow mode for all tools |
| `laup migrate --status --dir ./` | View current migration mode and sync status |
| `laup migrate --validate --from <tool> --dir ./` | Dry-run validation without writing |
| `laup migrate --diff --from <tool> --dir ./` | Preview changes before co-pilot mode |
| `laup migrate --from all --dir ./ --mode copilot` | Transition to co-pilot mode |
| `laup migrate --from all --dir ./ --mode cutover` | Transition to cutover mode |
| `laup rollback --all --dir ./ --restore-backup` | Full rollback to pre-migration backups |
| `laup adapter pause --tool <tool> --dir ./` | Pause LAUP management for one tool |
| `laup adapter resume --tool <tool> --dir ./` | Resume LAUP management for one tool |
| `laup sync pause --dir ./` | Pause all LAUP sync for a repository |
| `laup sync resume --dir ./` | Resume LAUP sync for a repository |
| `laup health check --env production` | Verify all platform services are healthy |

---

## Appendix B: Supported Tool Adapter Version Matrix

| Tool | Minimum Supported Version | Recommended Version | Notes |
|------|--------------------------|--------------------|----|
| Claude Code | 1.0.0 | Latest | `settings.json` format changed in 1.0; earlier versions not supported |
| GitHub Copilot | Any | Latest | Instructions format stable; no version-specific issues |
| Gemini CLI | 0.2.0 | Latest | `GEMINI.md` hierarchical lookup added in 0.2.0 |
| OpenCode | 1.5.0 | Latest | `opencode.json` format added in 1.5.0 |
| Cursor | 0.40.0 | Latest | `.mdc` rule format added in 0.40.0; `.cursorrules` supported in all versions |
| Windsurf | 1.0.0 | Latest | `.windsurfrules` format stable since 1.0.0 |
| Aider | 0.50.0 | Latest | `.aider.conf.yml` schema changes in 0.50.0 |
| Continue.dev | 1.0.0 | Latest | `config.json` schema changed significantly in 1.0.0 |
| Devin | N/A (UI-based) | Latest | UI export format; check compatibility with current release |

---

*This document is part of the LAUP Phase 4 Operations documentation set. Related documents: DOC-101 (Product Requirements), DOC-201 (System Architecture), DOC-401 (Deployment Guide), DOC-404 (User Onboarding Guide). For questions or corrections, contact the Platform Operations Team.*
