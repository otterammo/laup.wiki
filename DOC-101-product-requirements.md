# DOC-101: Product Requirements Document

# LAUP — LLM Agent Unification Provider

| Field | Value |
|---|---|
| Document ID | DOC-101 |
| Version | 1.0 |
| Status | Draft |
| Date | 2026-02-25 |
| Authors | Product, Engineering Leadership |
| Audience | Product, Engineering Leadership, Enterprise Customers |

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Problem Statement](#2-problem-statement)
3. [Solution Vision](#3-solution-vision)
4. [Target Personas](#4-target-personas)
5. [Success Metrics](#5-success-metrics)
6. [In-Scope vs. Out-of-Scope](#6-in-scope-vs-out-of-scope)
7. [Assumptions and Constraints](#7-assumptions-and-constraints)
8. [Competitive Landscape](#8-competitive-landscape)
9. [Risks](#9-risks)

---

## 1. Executive Summary

The LLM coding assistant market reached a meaningful inflection point in early 2026. Nine major tools — Claude Code, GitHub Copilot, Gemini CLI, OpenCode, Cursor, Windsurf, Aider, Continue.dev, and Devin — have matured into genuinely differentiated products that development teams want to use in combination. The premise is straightforward: no single tool dominates every workflow, and sophisticated teams naturally compose them. Claude Code's hook system and sub-agent architecture is irreplaceable for complex agentic workflows. Aider's two-model architect-plus-editor pattern optimizes cost and quality simultaneously. Devin's long-horizon autonomy enables multi-hour unattended execution. Cursor and Windsurf provide deep IDE integration that terminal-first tools cannot match.

The problem is that using more than one of these tools does not produce a coherent system — it produces a compound fragmentation penalty.

### 1.1 The Compound Fragmentation Problem

A developer using three AI coding tools simultaneously does not simply pay three times the cognitive overhead of using one. The overhead compounds across seven structural dimensions. Every new tool added to the stack multiplies the number of configuration files to maintain, the number of memory silos to manage, the number of MCP servers to re-register, and the number of permission policies to separately configure. The result is a developer tax measured in hours per week and hundreds of dollars per month in redundant subscriptions and duplicate API calls — before accounting for the cognitive switching cost of managing inconsistent interfaces, capability models, and safety postures simultaneously.

This compounding structure is the central insight motivating LAUP. The fragmentation is not a collection of minor inconveniences that each tool will eventually fix in isolation. It is a structural problem rooted in the absence of an infrastructure layer that sits below individual tools — one that can provide shared services (configuration, memory, skills, permissions, observability, MCP routing) that individual tools have no incentive to standardize across competitors.

### 1.2 The Seven Structural Hurdles

The ecosystem analysis identified seven discrete categories of friction affecting every developer operating a multi-tool AI stack:

1. **Configuration Fragmentation** — Nine tools, nine instruction file formats, no shared schema and no synchronization mechanism.
2. **Context and Memory Silos** — Most tools treat every session as a blank slate; knowledge accumulated in one tool is invisible to all others.
3. **Skill and Prompt Template Lock-in** — Prompt templates built for Cursor's Notepad system cannot be reused in Claude Code or Continue.dev; teams maintain divergent libraries.
4. **Tool Extension and MCP Re-configuration** — MCP servers must be registered separately in each MCP-capable tool; a three-tool stack means three separate registrations of the same server.
5. **Inconsistent Safety and Permission Models** — Only Claude Code and Devin provide meaningful per-tool controls; most tools have none, making consistent policy enforcement impossible across a mixed stack.
6. **Economic and Operational Overhead** — Typical multi-tool subscription stacks cost $150–$350+ per developer per month; cross-tool cost visibility is absent; API key sprawl creates security surface.
7. **Cognitive and Workflow Friction** — Inconsistent keyboard shortcuts, command syntax, capability models, and onboarding requirements per tool extract a continuous cognitive tax.

### 1.3 The Four Critical Unsolved Gaps

Beyond the seven ongoing hurdles, four specific problems remain without any mainstream solution as of early 2026. These represent the most acute pain points and the clearest opportunity for a purpose-built infrastructure platform:

1. **Instruction File Synchronization** — No mechanism exists to maintain a single source of truth for project instructions that automatically propagates to all registered tools. Developers manually maintain `CLAUDE.md`, `.cursorrules`, `GEMINI.md`, `.windsurfrules`, `opencode.md`, and others, or let them diverge.
2. **Cross-Tool Skill and Prompt Template Portability** — No export format, import mechanism, or shared schema enables a team's accumulated prompt library to move between tools. Templates must be re-authored for every tool format.
3. **Unified Permission and Safety Layer** — No infrastructure layer exists to define a single permission policy that enforces consistently across all agent tools in use. Org-wide safety postures require per-tool configuration where controls exist at all.
4. **Standard Agent Handoff Protocol** — When work moves between agents — from a planning context in Claude Code to autonomous execution in Devin, or from Cursor to Aider — there is no standard protocol for transferring context, history, and state. Every handoff is a manual reformatting exercise.

### 1.4 The LAUP Response

The LLM Agent Unification Provider (LAUP) is an infrastructure-layer product designed to sit below individual AI tools and provide the shared services that solve all four critical gaps while addressing the seven structural hurdles systematically. LAUP does not replace any individual tool. It makes a team's entire agent stack behave as a coherent system rather than a collection of isolated products.

---

## 2. Problem Statement

This section provides detailed, concrete descriptions of each of the seven structural hurdles, grounded in specific tool behaviors, file formats, and cost figures from the ecosystem analysis.

### 2.1 Configuration Fragmentation

**The core problem:** Each of the nine major tools uses its own instruction file format with no shared schema, no import mechanism, and no inheritance model. A developer who wants to give all of their AI tools the same project context — team conventions, architectural decisions, codebase structure, coding standards — must create and maintain a separate file for every tool in use.

The current file format landscape is as follows:

| Tool | Instruction File | Format |
|---|---|---|
| Claude Code | `CLAUDE.md` | Markdown (hierarchical, supports `@file` includes) |
| Gemini CLI | `GEMINI.md` | Markdown |
| GitHub Copilot | `.github/copilot-instructions.md` | Markdown |
| Cursor | `.cursorrules` or `.cursor/rules/*.mdc` | Markdown or MDC (Markdown + YAML frontmatter) |
| Windsurf | `.windsurfrules` | Markdown |
| OpenCode | `opencode.md` | Markdown |
| Aider | `.aider.conf.yml` | YAML (supplemented by `--read CONVENTIONS.md`) |
| Continue.dev | `.continue/config.json` | JSON or YAML |
| Devin | UI-driven (no file) | Platform UI |

The behavioral convention has converged toward Markdown files at the project root — `CLAUDE.md`, `GEMINI.md`, `.cursorrules`, `.windsurfrules`, `opencode.md` all follow this pattern despite carrying different names. But convergence in convention has not produced convergence in schema or synchronization. Cursor has complicated the picture further by introducing MDC format (`.cursor/rules/*.mdc`) with YAML frontmatter fields like `globs`, `description`, and `alwaysApply` that have no counterpart in other tools' formats.

In practice, developers maintaining a three-tool stack — a common configuration — face one of two outcomes: either they spend significant time manually synchronizing three or more instruction files whenever conventions change, or they allow the files to diverge, resulting in inconsistent tool behavior that is difficult to diagnose and correct.

The configuration fragmentation problem also extends to global and user-level configuration. Claude Code stores global instructions in `~/.claude/CLAUDE.md` and structured settings in `~/.claude/settings.json`. Aider uses `~/.aider.conf.yml` with an additional environment variable layer (`AIDER_MODEL`, `AIDER_API_KEY`, `AIDER_EDITOR_MODEL`). Gemini CLI reads from `~/.gemini/GEMINI.md`. Continue.dev merges `~/.continue/config.json` with project config. OpenCode uses `~/.config/opencode/config.toml` — the only tool in the ecosystem using TOML as its primary format. There is no shared user-level configuration that propagates preferences across tools.

### 2.2 Context and Memory Silos

**The core problem:** Most tools treat every new chat session as a blank slate. Architectural decisions, debugging discoveries, and team conventions accumulated during one session evaporate when the session ends. Between tools, knowledge isolation is total — there is no mechanism to share a memory store across Claude Code, Cursor, and Aider simultaneously.

The memory landscape across tools is highly uneven:

- **No persistent memory:** GitHub Copilot, Gemini CLI, and most Cursor sessions reset to zero each session. Gemini CLI's 1M+ token context window serves as a functional substitute within a session — entire codebases can fit in context — but nothing survives the session boundary.
- **Partial persistence:** Cursor Notepads provide a manually maintained cross-session knowledge store, where developers explicitly write reusable prompt blocks referenced via `@NotepadName`. This is persistence by hand, not by system. Windsurf's Memories feature actively stores and retrieves facts between sessions and represents a meaningful differentiator within that tool, but is entirely isolated from other tools.
- **Active memory systems:** Claude Code writes discovered facts to `~/.claude/projects/*/memory/MEMORY.md` via auto-memory hooks. The `MEMORY.md` file is loaded at session start (first 200 lines), with additional topic files for detailed notes. Devin's Knowledge Base provides full cross-session persistence — a semantic store of architectural decisions, team conventions, and credentials — and is a central reason Devin sessions become more effective over time.

The asymmetry creates a real problem for teams using multiple tools. Suppose a developer using Claude Code discovers that a particular database migration pattern should always use a specific transaction isolation level — a fact that took two hours of debugging to establish. Claude Code's auto-memory hook might write this to `MEMORY.md`. That knowledge is now accessible in future Claude Code sessions. But when the same developer opens Cursor or runs Aider on the same project, that knowledge is completely absent. They may rediscover the same problem, spend the same two hours, and still never have the knowledge available in the non-Claude Code tools.

At the team level, the problem compounds further. Different developers using different tools accumulate non-overlapping knowledge bases with no mechanism for consolidation or sharing.

### 2.3 Skill and Prompt Template Lock-in

**The core problem:** Each tool that provides a skill or prompt template system uses a proprietary format with no portability to other tools. Teams that invest in building high-quality prompt libraries must either limit themselves to one tool or maintain divergent, manually synchronized versions for each tool in use.

The skill and templating landscape is fragmented across incompatible paradigms:

- **Claude Code** — Markdown files placed in `~/.claude/skills/` become slash commands invoked as `/skill-name`. Skills can invoke sub-agents via the `Task` tool, enabling sophisticated multi-step workflows. A skill built for Claude Code cannot be used in any other tool.
- **Cursor** — Notepads are persistent prompt blocks referenced as `@NotepadName` in chat. They provide cross-session persistence but no parameterization or programmatic invocation. A Cursor Notepad cannot be imported into Claude Code or any other tool.
- **Devin** — Playbooks are parameterizable instruction templates invocable at session start or mid-session, shareable across an organization via the Devin platform — but only within the Devin platform.
- **Continue.dev** — Slash commands defined as TypeScript functions represent the most programmatically expressive templating system in the ecosystem. Playbooks support `{{parameter}}`-style parameterized templates. Neither format can be consumed by any other tool.
- **Aider** — Built-in commands only (`/ask`, `/code`, `/architect`, `/add`, `/drop`, `/diff`, `/git`, `/run`, `/undo`, `/reset`). No user-defined slash command system.
- **GitHub Copilot** — Fixed built-in slash commands (`/fix`, `/explain`, `/tests`, `/doc`, `/new`, `/newNotebook`) only. No user extension mechanism.
- **Gemini CLI, Windsurf, OpenCode** — Basic slash commands with no user-defined extension system.

Consider the concrete cost to a team that has invested in building a sophisticated prompt library. They might have 20 Cursor Notepads encoding their team's code review standards, refactoring patterns, test generation approaches, and documentation conventions. When a new team member joins and uses Claude Code or Aider instead of Cursor, every one of those 20 prompts must be manually re-authored in the target tool's format — assuming the target tool even has a comparable mechanism. When the original Notepads are updated, the re-authored versions in other tools must be manually updated as well. There is no automatic propagation.

### 2.4 Tool Extension and MCP Re-configuration

**The core problem:** Model Context Protocol (MCP) has emerged as the most promising cross-vendor standard for extending agents with external tools — databases, APIs, file systems, CI systems, and more. However, each MCP-capable tool requires its own separate configuration entry. A team using three MCP-capable tools must register the same MCP server three times in three different configuration files.

MCP support as of early 2026:

| Tool | MCP Support | Configuration Location |
|---|---|---|
| Claude Code | Full | `mcpServers` in `~/.claude/settings.json` |
| Gemini CLI | Full | Settings file |
| Cursor | Full | Cursor Settings |
| Windsurf | Full | Settings |
| OpenCode | Full | `config.toml` |
| GitHub Copilot | Preview | VS Code settings |
| Aider | None | N/A |
| Continue.dev | None | Uses own context provider system |
| Devin | None | UI-driven integrations |

A team operating Claude Code, Cursor, and Windsurf — all of which support MCP — must maintain three separate MCP server registrations. If a new MCP server is adopted (for example, a company-internal database MCP server providing schema access), it must be added to three configuration files, tested in three tools, and its access credentials managed in three places. When the MCP server changes its configuration schema or connection parameters, the change must be applied in all three locations.

Beyond the operational burden, MCP registration fragmentation creates inconsistency risk: a security-sensitive MCP server (one that provides write access to a production database, for example) might be correctly restricted in one tool's configuration but inadvertently granted broader access in another tool's configuration due to manual synchronization errors.

### 2.5 Inconsistent Safety and Permission Models

**The core problem:** The range of safety and permission controls across the nine major tools varies from comprehensive to nonexistent. Teams with security or compliance requirements cannot apply a consistent policy across their agent stack because most tools lack the necessary control mechanisms.

The current control landscape:

- **Claude Code** — The most capable per-tool permission model: `allowedTools`/`deniedTools` arrays in `settings.json`; three permission modes (auto, manual, restricted); `PreToolUse`, `PostToolUse`, `Stop`, `SubagentStop`, and `Notification` hooks that receive JSON over stdin and can veto tool execution by returning exit code 2. Enterprise policy layer for org-wide enforcement.
- **Devin** — The most comprehensive organizational safety model: human-in-the-loop approval gates for consequential actions, full audit logs of all actions taken, organization-level access controls, SSO integration, explicit confirmation before destructive operations.
- **Cursor, Windsurf, GitHub Copilot** — No meaningful per-tool permission controls. Safety relies entirely on model judgment.
- **Aider** — Minimal controls: `--no-auto-commit` flag requires manual review of all changes; `/undo` reverts the last auto-commit. No per-tool permission controls or hook system.
- **Gemini CLI, OpenCode, Continue.dev** — No per-tool permission controls.

The practical consequence for a security-conscious team is severe. Suppose an organization has established a policy that no AI agent may push directly to the `main` branch, or that agents must not call external APIs without human confirmation, or that agents may not read files outside the project directory. Implementing this policy using Claude Code's hook system is achievable. Implementing the same policy in Cursor, Windsurf, or GitHub Copilot is not possible using those tools' native capabilities. The policy either applies inconsistently — enforced in Claude Code but not in the other tools the same developers use — or the team must restrict itself to only using the one tool with adequate controls, sacrificing the capability differentiation that motivated a multi-tool stack.

For regulated industries — financial services, healthcare, defense — this gap is not an inconvenience. It is a compliance blocker. An audit trail that captures agent actions in Claude Code but is absent for the same developer's Cursor sessions is not a coherent audit trail.

### 2.6 Economic and Operational Overhead

**The core problem:** Running a multi-tool AI developer stack carries significant recurring cost with no unified visibility into how that cost is distributed, and no mechanism for optimization across tools.

The economics of a typical multi-tool stack are challenging:

- **Subscription cost:** A developer using three or four premium AI coding tools faces a subscription stack of $150–$350+ per month. Common combinations might include Cursor Pro ($20/month), GitHub Copilot Individual ($10/month), and Claude Code with Anthropic API usage (variable, commonly $50–$150+/month depending on usage intensity), plus potential Devin access at enterprise pricing.
- **API key sprawl:** Each provider requires separate credentials — Anthropic API keys for Claude Code, Google API keys for Gemini CLI, OpenAI API keys for tools using GPT-4o, GitHub tokens for Copilot. These credentials are scattered across tool configuration files, environment variables, and shell profiles. There is no centralized credential management, rotation policy, or audit trail for API key usage across tools.
- **No unified cost visibility:** Each tool reports usage independently — Anthropic's console shows Claude API usage, Google's console shows Gemini usage, GitHub shows Copilot seats. Cross-tool spend analysis requires manual aggregation from multiple dashboards. Attributing AI costs to specific projects, teams, or developers across tools is not possible without custom instrumentation.
- **Duplicate API calls:** When developers use multiple tools for similar tasks, the same model query may be issued redundantly. There is no cross-tool caching or deduplication mechanism.

For a platform engineering team managing AI tooling for 50 or more developers, these problems multiply in proportion to team size. Monthly AI tooling costs for a team of 50 can easily reach $15,000–$17,500+ with no visibility into which tools are providing value and which are idle.

### 2.7 Cognitive and Workflow Friction

**The core problem:** Each tool has different keyboard shortcuts, command syntax, capability models, and interaction patterns. Using multiple tools imposes a continuous cognitive switching cost that reduces developer productivity independent of the technical integration problems described above.

The specific friction points compound in a multi-tool stack:

- **Context switching:** Claude Code is terminal-first and invoked via CLI; Cursor and Windsurf are VS Code-based IDE experiences with GUI panels; Gemini CLI is terminal-based but uses different command syntax; Aider uses a REPL interaction model distinct from all others. Switching between them within a single work session requires a complete mental context shift.
- **Inconsistent capabilities:** A workflow built around Claude Code's `Task` tool for launching parallel sub-agents cannot be replicated in Aider or Gemini CLI, which have no sub-agent system. A workflow built around Aider's architect-plus-editor two-model pattern for cost optimization cannot be replicated in Claude Code or Cursor, which use a single-model interaction model. Developers must maintain separate mental models for what each tool can and cannot do.
- **Onboarding burden:** A developer joining a team that uses Claude Code, Cursor, and Aider must learn three distinct configuration models, three distinct command systems, and three distinct approaches to memory and context management — before writing a single line of code with AI assistance. This onboarding cost is paid again every time a new tool is added to the stack.
- **Quality inconsistency:** The same prompt issued to different tools may produce outputs of different quality because different models — GPT-4o, Claude Sonnet, Gemini 1.5 Pro — have different strengths and weaknesses. Developers must develop intuition for which tool to use for which type of task, adding a routing layer of cognitive work before every interaction.

---

## 3. Solution Vision

### 3.1 Architecture Principle

LAUP is an infrastructure-layer platform. It does not replace Claude Code, Cursor, Aider, or any other individual tool. It operates below those tools — as the shared substrate they run on — providing common services that individual tools have no incentive to build or standardize across competitors. The architectural pattern is analogous to how a service mesh operates below individual microservices, providing traffic management, security, and observability without modifying the services themselves.

LAUP achieves this through a combination of:

1. **Configuration management** — A canonical instruction registry that generates and synchronizes tool-specific instruction files automatically.
2. **Shared service APIs** — Memory, skill, permission, and observability services that tools connect to via standard interfaces (MCP, REST, and file-based adapters).
3. **Protocol standardization** — Common schemas for agent state handoff, skill definitions, and permission policies.

The platform is composed of seven capability areas, each addressing one or more of the structural hurdles and critical gaps identified in the problem statement.

### 3.2 Capability Area 1: Configuration Hub

**What it does:** The Configuration Hub is a centralized canonical instruction registry. Developers and teams author their project instructions, coding conventions, architectural context, and team standards in a single canonical document. The Configuration Hub is responsible for generating and synchronizing the tool-specific instruction files that each AI tool expects.

**How it works:** A single source document — the Canonical Instruction Document (CID) — is authored in a platform-neutral Markdown format. When the CID is updated, the Configuration Hub automatically generates and writes the following tool-specific files, applying any tool-required format transformations:

| Target File | Target Tool | Format Notes |
|---|---|---|
| `CLAUDE.md` | Claude Code | Markdown; preserves `@file` include directives |
| `GEMINI.md` | Gemini CLI | Markdown; no format transformation required |
| `.github/copilot-instructions.md` | GitHub Copilot | Markdown; creates `.github/` directory if absent |
| `.cursorrules` | Cursor (legacy) | Markdown |
| `.cursor/rules/laup-generated.mdc` | Cursor (current) | MDC with auto-generated YAML frontmatter |
| `.windsurfrules` | Windsurf | Markdown; no format transformation required |
| `opencode.md` | OpenCode | Markdown; no format transformation required |
| `.aider.conf.yml` | Aider | YAML; extracts structured fields from CID conventions |

The sync mechanism is file-system event-driven by default (watching the CID for changes) with a CLI command (`laup config sync`) for explicit triggering. For teams using version control, a pre-commit hook can enforce that all generated files are up to date before a commit is accepted.

The Configuration Hub also manages the three-level configuration hierarchy (org policy → user/global config → project config) that the ecosystem analysis identified as an emerging norm across Claude Code, Gemini CLI, Aider, and Continue.dev. Org-level policies are authored once in LAUP and propagate to all tool configurations at all levels.

**Key design decisions:**

- The CID is the authoritative source. Generated files are never edited directly. A warning is embedded in each generated file header.
- The platform supports escape hatches: tool-specific overrides can be appended to generated files for capabilities the CID format cannot express.
- MDC frontmatter fields (`globs`, `alwaysApply`) are computed from CID metadata annotations when generating Cursor-format rules.

### 3.3 Capability Area 2: Skill Library

**What it does:** The Skill Library is a portable prompt template marketplace with a shared schema. Teams author skills once in the LAUP Skill Definition Format (SDF) and the platform generates the tool-native representation for each installed tool.

**How it works:** A LAUP skill is a structured document with:

- A canonical name and description
- Parameter definitions with types and defaults
- The template body using `{{parameter}}`-style placeholders compatible with Continue.dev's Playbooks convention
- Invocation metadata: which tools support this skill, how to invoke it in each tool
- Sharing metadata: visibility (private, team, public), tags, version

The Skill Library generates the following tool-native representations automatically:

| Tool | Generated Artifact | Notes |
|---|---|---|
| Claude Code | `~/.claude/skills/<name>.md` | Markdown skill file; invoked as `/<name>` |
| Cursor | Notepad entry in Cursor settings | Injected via Cursor's configuration API |
| Continue.dev | TypeScript slash command in `~/.continue/config.json` | Generated wrapper function calling template |
| Devin | Playbook entry | Via Devin API |
| Gemini CLI | System prompt section | Injected as dedicated GEMINI.md section |
| Aider | `--read` supplementary file | Injected as readable conventions file |

The Skill Library additionally provides a public marketplace where open-source maintainers and tool vendors can publish skills for community consumption. A team can import a community skill with a single command (`laup skill import <skill-id>`) and have it immediately available in all their registered tools.

### 3.4 Capability Area 3: Context and Memory Layer

**What it does:** The Context and Memory Layer provides cross-tool persistent memory compatible with both Mem0 and Zep patterns. Facts, decisions, and context accumulated in any tool session are stored in a shared, queryable memory store and made available to all registered tools at session start.

**How it works:** LAUP deploys a memory service (self-hosted or LAUP-managed cloud) that exposes:

1. A **write API** that tools use to persist facts from their sessions. For Claude Code, this replaces or supplements the `~/.claude/projects/*/memory/MEMORY.md` auto-memory system with a cross-tool write target. For tools without native memory systems, LAUP session wrappers (shell aliases or IDE plugins) intercept session output and extract facts via a lightweight LLM call.

2. A **read API** that returns relevant memory entries for a given project and task context. At session start, the LAUP-injected preamble to each tool's instruction file includes a dynamically generated memory summary retrieved from this API.

3. A **Mem0-compatible interface** for teams that have already adopted Mem0 as their memory backend. LAUP can proxy to an existing Mem0 or Zep deployment rather than managing its own memory store.

The memory layer respects tool isolation where required: memories can be scoped to a project, a team, a user, or the full organization. Sensitive memories (credentials, security findings) support a separate access-controlled tier.

### 3.5 Capability Area 4: Permission and Safety Framework

**What it does:** The Permission and Safety Framework enables teams to define a single permission policy that enforces consistently across all registered AI tools — regardless of each tool's native control capabilities.

**How it works:** LAUP defines a Permission Policy Document (PPD) — a declarative YAML schema — that expresses allowed and denied actions, required human confirmation gates, and audit log requirements in tool-agnostic terms. The framework then applies this policy through the best available enforcement mechanism for each tool:

- **Claude Code:** The PPD is translated into `allowedTools`/`deniedTools` arrays and `PreToolUse` hook scripts that enforce policy via exit code 2 vetoes. This provides the strongest enforcement fidelity.
- **Cursor, Windsurf, GitHub Copilot:** The PPD's restrictions are injected into the tool's instruction file as explicit behavioral constraints. This provides soft enforcement (model must comply) rather than hard enforcement (system enforces).
- **Aider:** Policy is enforced via configuration flags (`--no-auto-commit` for write restrictions) and instruction-level constraints.
- **Devin:** Policy is translated into Devin's human-in-the-loop gate configuration via the Devin API.

All tool interactions are logged to LAUP's unified audit log regardless of enforcement mechanism. This provides a complete audit trail even when the tool-level enforcement is soft. The audit log is exportable in SIEM-compatible formats (JSON, CEF) for integration with enterprise security tooling.

The framework additionally enforces policy at the MCP layer: an MCP proxy component in LAUP intercepts all MCP tool calls from registered tools and applies the PPD before allowing calls to pass through to MCP servers. This provides hard enforcement for MCP-mediated tool use across all tools simultaneously, regardless of each tool's native permission model.

### 3.6 Capability Area 5: Agent Orchestration and Handoff

**What it does:** The Agent Orchestration and Handoff capability provides a standard protocol — the LAUP Handoff Protocol (LHP) — for passing agent state, context, history, and task specifications between tools when work transitions from one tool to another.

**How it works:** LHP defines a structured handoff document (JSON) containing:

- **Task specification:** What is being done, the goal, success criteria, and any constraints
- **Context snapshot:** Relevant files, recent changes, key findings from the current session
- **Memory reference:** Pointer to relevant memories in the Context and Memory Layer
- **History summary:** Compressed summary of the current session's significant actions and decisions
- **Pending items:** Unresolved questions, blockers, or items requiring human review
- **Target tool preferences:** Any tool-specific context for the receiving tool

LAUP provides CLI commands for handoff initiation (`laup handoff --from claude-code --to devin`) and receipt (`laup handoff receive --tool devin`), which generate and consume LHP documents respectively. For common handoff patterns — from planning in Claude Code to autonomous execution in Devin, from initial draft in Cursor to review in Aider — the platform provides pre-built handoff templates that minimize required fields.

The protocol is also available as an MCP tool exposed to all registered tools, enabling an agent in Claude Code to initiate a handoff to another tool autonomously as part of a larger workflow.

### 3.7 Capability Area 6: MCP Registry

**What it does:** The MCP Registry is a single registration point for all MCP servers that propagates registrations to all MCP-capable tools automatically. Register an MCP server once in LAUP; all tools with MCP support are configured to access it.

**How it works:** LAUP maintains a central MCP server registry — a structured manifest of all MCP servers the team uses, including connection parameters, authentication credentials (stored in LAUP's secret store, not in tool config files), and capability descriptions. When the registry is updated, LAUP automatically propagates the relevant connection parameters to each tool's MCP configuration:

| Tool | MCP Config Location |
|---|---|
| Claude Code | `mcpServers` block in `~/.claude/settings.json` |
| Gemini CLI | MCP settings file |
| Cursor | Cursor Settings MCP configuration |
| Windsurf | Windsurf Settings MCP configuration |
| OpenCode | `[mcp]` section of `config.toml` |
| GitHub Copilot | VS Code MCP settings (preview) |

The MCP Registry also functions as a proxy layer — LAUP can optionally act as an MCP proxy that all tools connect to, with the registry routing requests to the actual MCP servers. This architecture enables:

1. **Centralized access control:** The Permission and Safety Framework's PPD is enforced at the proxy for all MCP calls from all tools.
2. **Unified observability:** All MCP tool calls are logged to the Cost and Observability Dashboard regardless of which tool initiated them.
3. **Credential isolation:** MCP server credentials live only in the LAUP secret store; individual tool config files contain only the proxy endpoint URL and a short-lived token.

### 3.8 Capability Area 7: Cost and Observability Dashboard

**What it does:** The Cost and Observability Dashboard provides unified cost attribution and usage analytics across all registered AI tools and API providers.

**How it works:** LAUP instruments AI tool usage through a combination of API proxy integration (for providers that allow it), tool-specific telemetry collection, and session accounting hooks. The dashboard provides:

- **Cross-tool cost attribution:** Total spend per day, week, and month across all tools and providers, broken down by tool, model, project, and (where available) developer.
- **Per-capability cost analysis:** MCP tool call costs, memory retrieval costs, and direct inference costs tracked separately.
- **Subscription optimization:** Analysis of subscription utilization versus API usage to identify where switching from subscription to API (or vice versa) would reduce cost.
- **Budget alerts:** Configurable thresholds that trigger alerts when spend crosses defined levels across any tool or combination of tools.
- **Usage patterns:** Session frequency, average session duration, and tool switching patterns per developer — enabling platform engineers to understand how tools are actually being used.
- **Model routing recommendations:** Identification of task patterns where a cheaper model would produce acceptable quality, surfaced as actionable optimization recommendations compatible with Aider's architect-plus-editor cost optimization pattern.

The dashboard is available via a web UI, a CLI (`laup cost report`), and an API for integration with FinOps platforms (Apptio, CloudHealth, etc.).

---

## 4. Target Personas

### 4.1 The Composed-Stack Solo Developer

**Name:** Alex
**Role:** Senior Software Engineer, individual contributor
**Context:** Alex works across a range of projects — personal open-source work, freelance contracts, and their main employer's codebase. They have experimented extensively with AI coding tools and currently use Claude Code for complex agentic tasks that require sub-agent orchestration, Cursor for day-to-day IDE-integrated editing, and Aider for quick Git-native changes from the terminal. They have strong opinions about which tool is best for which task.

**Current pain:** Alex maintains three separate instruction files per project — `CLAUDE.md`, `.cursorrules`, and `.aider.conf.yml` — with similar but not identical content. When they update their coding conventions (they recently adopted a new error handling pattern), they must remember to update all three files. They have been burned twice by Cursor having outdated conventions when `CLAUDE.md` was already updated. Alex has also built a small library of Cursor Notepads encoding their most-used workflows, and is frustrated that these are useless in Claude Code. Their monthly AI spend is approximately $180 and they have no visibility into whether that spend is distributed sensibly across tools.

**What LAUP solves for Alex:** The Configuration Hub eliminates the three-file maintenance problem — Alex authors once and all tools are synchronized automatically. The Skill Library ports their Cursor Notepads to Claude Code and Aider skill formats. The Cost Dashboard shows Alex their actual spend distribution, revealing (in a hypothetical) that 70% of their usage is in Claude Code and their Cursor subscription is significantly underutilized.

**Key success signal:** Alex reports spending less than 5 minutes per week on cross-tool configuration maintenance, down from 30+ minutes. Their Cursor Notepads are accessible in Claude Code with no re-authoring required.

### 4.2 The Enterprise Security and Compliance Officer

**Name:** Morgan
**Role:** AI Security Lead, enterprise financial services firm
**Context:** Morgan's organization has 200 software engineers who have been given access to AI coding tools following a governance review. The approved tool set includes Claude Code and GitHub Copilot, with Cursor permitted on a team-by-team basis pending additional review. Morgan is responsible for ensuring that AI tool use complies with the firm's data handling policies: no code containing PII may be sent to external model APIs; no AI agent may write to production infrastructure repositories without human approval; all AI-generated code changes must be logged for the six-month retention period required by the firm's compliance framework.

**Current pain:** Morgan can configure Claude Code's `allowedTools`/`deniedTools` arrays and hook system to enforce some of these policies, but the configuration must be manually distributed to all 200 developers and there is no mechanism to verify compliance. GitHub Copilot offers no per-tool permission controls — Morgan can only rely on Copilot's model-level content policies, which do not address the firm's specific requirements. Cursor also has no hook system. Most critically, there is no unified audit log. Morgan cannot demonstrate to auditors that AI-generated changes are tracked across all tools in use.

**What LAUP solves for Morgan:** The Permission and Safety Framework provides a single PPD that applies to all tools. For Claude Code, hard enforcement via hooks. For GitHub Copilot and Cursor, instruction-level constraints. For all tools, MCP-proxy-level enforcement for any tool calls. The unified audit log provides the required six-month retention and SIEM-compatible export. The org-level policy propagation in the Configuration Hub ensures all 200 developers are running current policy without per-developer distribution.

**Key success signal:** Morgan can demonstrate a complete audit trail of AI-generated code changes across all tools in a compliance review. Policy deployment time from policy authoring to enforcement across all developers drops from days (manual distribution) to minutes (automated propagation).

### 4.3 The Platform Engineer

**Name:** Jordan
**Role:** Staff Platform Engineer, Developer Experience team
**Context:** Jordan manages the internal developer tooling platform for a 300-person engineering organization. Following a period of organic AI tool adoption where different teams chose different tools, Jordan has been tasked with rationalizing the AI tooling stack: reducing total cost, improving consistency of the developer experience, and providing engineering leadership with visibility into how AI tools are being used and what value they are delivering. The current state includes Claude Code in widespread use, Cursor adopted by the frontend teams, Aider popular among the platform and infrastructure teams, and GitHub Copilot deployed org-wide through an enterprise agreement.

**Current pain:** Jordan has no unified view of AI tool usage or cost across the organization. Anthropic's console shows Claude API usage but not Cursor or Copilot usage. There is no way to attribute AI costs to specific teams or projects. Onboarding new engineers requires documenting four separate AI tool configurations — each team's `CLAUDE.md`, `.cursorrules`, `.aider.conf.yml`, and Copilot settings are all slightly different, and the differences are not intentional. MCP servers adopted by one team for database access must be manually registered in each tool by each developer. Jordan has received requests from three different teams to help them share their prompt libraries with other teams, but there is no infrastructure to support this.

**What LAUP solves for Jordan:** The Configuration Hub enables Jordan to manage a single canonical instruction document per project, with the platform handling all tool-specific file generation. The MCP Registry eliminates per-developer MCP registration: Jordan registers the database MCP server once, and all developers across all tools have it available. The Skill Library enables teams to publish their prompt libraries for org-wide consumption. The Cost Dashboard provides Jordan with the per-team, per-project cost attribution that engineering leadership needs. Onboarding is reduced to a single LAUP setup step that propagates all tool configurations automatically.

**Key success signal:** Time to fully configure a new developer's AI tooling environment drops from 2+ hours (following documentation for four tools) to under 15 minutes (LAUP setup propagates all configurations). MCP server adoption across all tools is automatic upon registry update.

### 4.4 The Open Source Maintainer

**Name:** Sam
**Role:** Maintainer, popular open-source TypeScript library
**Context:** Sam maintains a widely-used open-source library with 40+ contributors spanning three continents. The project has accumulated sophisticated project conventions — architecture patterns, testing standards, documentation requirements, and contribution workflows — that are encoded in the project's `CLAUDE.md` and a small library of Claude Code skills. The problem is that not all contributors use Claude Code. A significant portion use Cursor, several prefer Continue.dev, and a few use Aider. Contributors who do not use Claude Code do not benefit from the project's accumulated instruction file investment, and the project currently has no mechanism to distribute skills across tools.

**Current pain:** Sam spends significant time in code review correcting AI-generated contributions that violated project conventions that are clearly documented in `CLAUDE.md` but invisible to contributors using Cursor or Aider. When Sam updates `CLAUDE.md`, Cursor and Aider users' experience does not change. The Claude Code skills Sam has built for common contribution workflows (generating CHANGELOG entries, checking API compatibility, generating test cases from public interface changes) are invisible to 40%+ of contributors.

**What LAUP solves for Sam:** The Configuration Hub enables Sam to commit a single CID to the repository. When contributors clone the project and run `laup config sync`, all tool-specific instruction files are generated automatically. LAUP-generated files are committed to the repository, so contributors who do not run LAUP still benefit. The Skill Library enables Sam to publish the project's skills as community-shareable LAUP skills. Contributors using any supported tool can install and invoke the skills in their tool of choice.

**Key success signal:** Code review comments citing convention violations that exist in `CLAUDE.md` decrease by 60%+ within two months of adopting LAUP. All contributors using any of the four tools in the contributor base benefit equally from the project's instruction investment.

### 4.5 The FinOps and Engineering Leader

**Name:** Taylor
**Role:** VP Engineering, Series C SaaS company
**Context:** Taylor is responsible for an engineering organization of 75 developers with a technology budget that includes a growing AI tooling line item. AI tool spend across the organization has grown from near-zero two years ago to approximately $45,000 annually, and the growth rate is accelerating. Taylor has received a request from the CFO to provide quarterly reporting on AI tool ROI — both cost attribution and productivity impact. Taylor currently cannot answer basic questions: which tools are used most, by which teams, for what types of work, at what cost, or whether that cost is producing proportional productivity gains.

**Current pain:** Taylor's engineering managers each manage their own team's AI tool choices and costs independently. There is no consolidated view. Vendor invoices are separate (Anthropic, GitHub, OpenAI, Cursor). Seat allocation for subscription-based tools (GitHub Copilot, Cursor Pro) is managed by IT with no usage data to inform right-sizing decisions. Taylor suspects several Cursor Pro subscriptions are assigned to developers who primarily use Claude Code and barely touch Cursor, but cannot confirm this without usage data.

**What LAUP solves for Taylor:** The Cost and Observability Dashboard provides Taylor with the consolidated cost attribution, per-tool usage analytics, and subscription utilization data needed for CFO reporting. Budget alerts ensure Taylor is notified before monthly spend exceeds thresholds. The model routing recommendations surface specific optimization opportunities (developers using expensive API access for tasks that cheaper models handle equally well) that Taylor can act on. Over time, session and usage pattern data begins to surface productivity correlations that support ROI analysis.

**Key success signal:** Taylor can produce the quarterly AI tooling cost attribution report in under one hour using LAUP dashboard exports, compared to 2+ days of manual aggregation from five separate vendor dashboards. Subscription right-sizing recommendations from the dashboard reduce annual subscription spend by 15–25%.

---

## 5. Success Metrics

Success metrics are organized by capability area and time horizon (3-month, 6-month, 12-month targets from general availability).

### 5.1 Configuration Hub

| Metric | 3-Month Target | 6-Month Target | 12-Month Target |
|---|---|---|---|
| Instruction files kept in sync | >95% of registered projects have all tool files updated within 60 seconds of CID change | >99% | >99.9% |
| Time to onboard new tool to project | Baseline established | <5 minutes per tool | <2 minutes per tool |
| Developer time spent on cross-tool config maintenance per week | Baseline established | 80% reduction vs. pre-LAUP | 90% reduction vs. pre-LAUP |
| Configuration drift incidents (tool file diverges from CID) | <5% of projects per month | <1% | <0.1% |

### 5.2 Skill Library

| Metric | 3-Month Target | 6-Month Target | 12-Month Target |
|---|---|---|---|
| Skills published to public marketplace | 100 | 500 | 2,000 |
| Tool coverage per skill (average tools a published skill supports) | 3 tools | 5 tools | 7 tools |
| Time to port existing skill to new tool format | <5 minutes with LAUP tooling | <2 minutes | Automatic generation |
| Team skill re-use rate | Baseline established | 50% of team skills used by 3+ team members | 70% of team skills used by 3+ team members |

### 5.3 Context and Memory Layer

| Metric | 3-Month Target | 6-Month Target | 12-Month Target |
|---|---|---|---|
| Cross-tool memory availability | Memory written in Tool A available in Tool B within 30 seconds | Within 5 seconds | Real-time |
| Memory recall accuracy (relevant memories surfaced for task context) | >80% precision | >90% precision | >95% precision |
| Session start time overhead from memory injection | <3 seconds additional latency | <1 second | <500ms |
| Knowledge retention (facts written once still retrievable after 90 days) | 100% | 100% | 100% |

### 5.4 Permission and Safety Framework

| Metric | 3-Month Target | 6-Month Target | 12-Month Target |
|---|---|---|---|
| Policy deployment time (PPD change to enforcement across all tools) | <5 minutes | <2 minutes | <30 seconds |
| Audit log coverage (% of AI tool actions captured) | >95% for MCP-mediated actions; >80% overall | >99% for MCP; >95% overall | >99.9% across all action types |
| Policy violation detection rate (hard-enforced violations blocked) | 100% for Claude Code hook-enforced policies | 100% for all hard-enforcement pathways | 100% across all enforcement mechanisms |
| Compliance report generation time | <1 hour manual aggregation from LAUP exports | Automated report generation | On-demand report generation in <5 minutes |

### 5.5 Agent Orchestration and Handoff

| Metric | 3-Month Target | 6-Month Target | 12-Month Target |
|---|---|---|---|
| Time to prepare manual handoff (pre-LAUP) vs. LAUP-assisted handoff | Baseline established | 70% time reduction | 90% time reduction |
| Context fidelity score (% of relevant context successfully transferred) | >75% on developer-rated evaluations | >85% | >95% |
| Supported tool pairs for handoff | 3 pairs | 10 pairs | All registered tool combinations |
| Handoff protocol adoption (% of cross-tool work using LHP) | Baseline established | 30% of multi-tool sessions | 60% of multi-tool sessions |

### 5.6 MCP Registry

| Metric | 3-Month Target | 6-Month Target | 12-Month Target |
|---|---|---|---|
| Time to propagate MCP registration to all tools | <60 seconds | <10 seconds | <2 seconds |
| MCP coverage (% of registered MCP servers available in all compatible tools) | 100% | 100% | 100% |
| Configuration errors due to manual MCP registration | 80% reduction vs. pre-LAUP | 95% reduction | 99% reduction |
| MCP proxy uptime | 99.5% | 99.9% | 99.95% |

### 5.7 Cost and Observability Dashboard

| Metric | 3-Month Target | 6-Month Target | 12-Month Target |
|---|---|---|---|
| Cost attribution accuracy (% of AI spend correctly attributed to project/team) | >90% for API-based tools | >95% for all tools | >99% |
| Time to generate monthly cost report | <30 minutes using dashboard exports | <10 minutes | Automated with zero manual steps |
| Subscription optimization savings (annualized, per customer) | >5% of AI tooling budget | >10% | >20% |
| Alert response time (budget threshold breach to notification) | <15 minutes | <5 minutes | <1 minute |

---

## 6. In-Scope vs. Out-of-Scope

### 6.1 In Scope — Phase 1

The following capabilities are in scope for the initial platform release (Phase 1):

- **Configuration Hub** — Canonical Instruction Document authoring, tool-specific file generation for all nine tools in the ecosystem analysis, file-system sync mechanism, three-level policy hierarchy management.
- **Skill Library** — LAUP Skill Definition Format, tool-native artifact generation for Claude Code, Cursor, and Continue.dev (highest-priority targets by developer adoption), CLI for skill import/export, private team skill registry.
- **Context and Memory Layer** — Write and read APIs, Mem0-compatible interface, per-project memory scoping, integration with Claude Code's auto-memory system.
- **Permission and Safety Framework** — Permission Policy Document schema, Claude Code hook-based hard enforcement, instruction-level soft enforcement for other tools, MCP proxy enforcement, unified audit log with JSON export.
- **MCP Registry** — Central registry manifest, auto-propagation to all MCP-capable tools, credential isolation in LAUP secret store.
- **Cost and Observability Dashboard** — Per-tool cost tracking for API-based tools (Claude/Anthropic, Google/Gemini, OpenAI-compatible), usage analytics, budget alerts, web UI and CLI.
- **Agent Orchestration and Handoff** — LAUP Handoff Protocol v1.0, CLI tools for handoff initiation and receipt, initial support for Claude Code to Devin and Claude Code to Aider handoff patterns.

### 6.2 Out of Scope — Explicit Boundaries

The following are explicitly out of scope, now and by design. These boundaries define what LAUP is not:

**LAUP does not train or fine-tune models.** LAUP operates entirely at the configuration, memory, orchestration, and observability layers. It does not collect training data, fine-tune underlying models, or make any modifications to the inference behavior of any AI tool or provider. Model quality improvements are outside the platform's scope.

**LAUP does not store raw source code.** The platform handles instruction files, skill templates, memory facts extracted from sessions, and configuration metadata. It does not store, index, or process raw source code. Code remains in the developer's file system and version control. This boundary is non-negotiable for enterprise security and data governance reasons.

**LAUP does not replace individual AI tools.** The platform does not provide an AI coding assistant capability, does not generate code, does not have its own chat or agentic interface, and does not compete with Claude Code, Cursor, Aider, or any other tool the platform supports. LAUP derives its value from the existence and continued improvement of the individual tools in the ecosystem.

**LAUP does not perform model inference.** All AI capabilities are provided by the registered tools and their underlying models. LAUP may invoke a lightweight LLM call for specific internal functions (memory fact extraction, context summarization for handoffs) but does not provide general-purpose inference or expose an inference API.

**LAUP does not manage developer identity or authentication.** The platform integrates with existing identity providers (SSO/SAML, OIDC) but does not serve as an identity provider itself. User provisioning, authentication, and authorization use the organization's existing systems.

**LAUP does not replace code review systems.** The audit log and observability capabilities support compliance workflows but do not provide code review, static analysis, or approval workflows. These remain in existing systems (GitHub PRs, GitLab MRs, etc.).

**Explicitly deferred to Phase 2 and beyond:**

- Skill Library support for Devin Playbooks, Aider, and Gemini CLI
- Context and Memory Layer Zep-native integration
- Agent Orchestration support beyond Claude Code and Devin/Aider handoff pairs
- FinOps platform integrations (Apptio, CloudHealth)
- Public skill marketplace with discovery and rating features
- IDE plugin for LAUP configuration management (vs. CLI-only in Phase 1)

### 6.3 Scope Boundaries by Dimension

| Dimension | In Scope | Out of Scope |
|---|---|---|
| Data handled | Instruction files, skill templates, memory facts, config metadata, usage telemetry | Raw source code, secrets (stored but not read by platform), model weights |
| Tool interactions | Configuration file generation, API-based registration (MCP, Devin), file-system events | Direct tool code modification, model inference interception |
| Infrastructure | Lightweight proxy (MCP), file-system watcher, memory service, dashboard | Model serving, code indexing, source control hosting |
| User-facing capabilities | Configuration management, skill publishing, memory query, policy authoring, cost reporting | AI chat, code generation, pull request creation |

---

## 7. Assumptions and Constraints

### 7.1 Platform Dependencies

**MCP Protocol Stability**

LAUP's MCP Registry and enforcement proxy depend on MCP maintaining a stable schema for server registration and tool call routing. The ecosystem analysis notes that MCP support is currently in preview for GitHub Copilot, and the protocol itself is still maturing. LAUP Phase 1 targets MCP 1.0-compatible tools. Breaking changes to the MCP protocol schema require corresponding LAUP updates within one release cycle (target: two weeks).

**Tool Configuration API Access**

Several capabilities require that tools expose programmatic configuration access:

- The Skill Library's Cursor Notepad injection depends on Cursor providing a configuration API or a well-documented file-based alternative.
- The Skill Library's Devin Playbook injection depends on the Devin API (which exists for enterprise customers) remaining stable.
- The Cost Dashboard's subscription utilization tracking for Cursor Pro and GitHub Copilot depends on vendor APIs or webhook integrations that may not currently exist.

Where programmatic access is unavailable, LAUP falls back to file-system-based mechanisms and documents manual steps.

**File-System Access**

The Configuration Hub assumes LAUP runs with read/write access to the project root directory and user home directory. In sandboxed environments (CI/CD, containerized development) this may require explicit capability grants.

**Memory Service Infrastructure**

The Context and Memory Layer requires either a LAUP-managed cloud instance or developer-operated infrastructure (a vector database, typically). Phase 1 ships with a managed cloud tier (default) and a self-hosted option using a supported vector database (Qdrant or Chroma). Zep and Mem0 integration requires that developers already have running instances of those services.

### 7.2 Technical Constraints

**No Network Access to Tool Internals**

LAUP cannot intercept or modify the communication between AI tools and their model APIs, except where an explicit proxy configuration is possible (MCP proxy pattern). The platform's enforcement and observability capabilities are bounded by what is achievable through configuration files, hooks, and proxy layers.

**Hook Availability**

Hard permission enforcement via hooks is currently only available in Claude Code. Other tools (Cursor, Windsurf, GitHub Copilot) do not expose hook systems as of the analysis date. Enforcement for those tools is instruction-level only until they expose hooks or comparable mechanisms.

**Memory Extraction Accuracy**

The Context and Memory Layer's automatic fact extraction from sessions that do not have native memory systems (Cursor, GitHub Copilot) is performed by a lightweight LLM call against session content. Extraction accuracy is not perfect. The platform targets >80% precision (see Success Metrics) but is designed around a human correction model where developers can review, edit, and delete extracted memories.

**Devin API Availability**

Devin's API is currently available for enterprise customers only. LAUP's Devin integrations (Skill Library Playbook injection, Agent Handoff support) are gated on Devin API access and are therefore enterprise-tier features.

### 7.3 Organizational Assumptions

**Tool Vendor Non-Hostility**

LAUP assumes that tool vendors will not actively block configuration file generation, session telemetry collection, or MCP proxy intermediation. If a vendor changes their product to detect and refuse LAUP-generated configuration files, LAUP's capabilities for that tool degrade gracefully to unsupported status. Maintaining tool vendor relationships and monitoring for breaking changes is an ongoing operational requirement.

**Developer Willingness to Route Through Platform**

The MCP proxy and session telemetry collection assume developers are willing to route tool traffic through LAUP. Privacy-sensitive developers may opt out of telemetry collection (telemetry is opt-in). The MCP proxy is optional (direct MCP registration is available as a fallback) but reduces observability and enforcement fidelity when bypassed.

**Codebase Version Control**

The Configuration Hub's synchronization model assumes project instruction files are version-controlled alongside code. Teams that do not version-control configuration files (uncommon but not impossible) will need process changes to adopt LAUP's sync model.

---

## 8. Competitive Landscape

### 8.1 Existing Partial Solutions

The ecosystem analysis identified sixteen tools across five problem domains that provide partial coverage of the fragmentation problem. Four categories of existing solutions are most relevant to LAUP's positioning:

**LiteLLM (API and Provider Unification)**

LiteLLM is an open-source OpenAI-compatible proxy that unifies API access across 100+ LLM models. It provides authentication management, rate limiting, cost tracking, and model routing. LiteLLM is excellent at what it does and LAUP treats it as a compatible dependency rather than a competitive target — the MCP Registry's proxy can be composed with a LiteLLM deployment.

*Why LiteLLM is insufficient for the four critical gaps:* LiteLLM operates at the API layer and knows nothing about the AI coding tools sitting above it. It cannot generate or synchronize instruction files for Claude Code, Cursor, and Windsurf. It has no concept of skills, memory, or agent handoff. It provides cost tracking for API calls but cannot track subscription-based tool usage (Cursor Pro, GitHub Copilot seats). It has no permission policy enforcement mechanism for tool behaviors above the API layer.

**Mem0 and Zep (Memory and Context Persistence)**

Mem0 and Zep are purpose-built memory services for LLM applications that provide intelligent, persistent, queryable memory stores. Both are well-designed for their domain and LAUP's Context and Memory Layer is designed to be compatible with both rather than replacing them.

*Why Mem0/Zep alone are insufficient:* Neither Mem0 nor Zep solves the cross-tool integration problem. They require each tool to be independently integrated against their SDK or API. A team using Claude Code, Cursor, and Aider would need to independently integrate all three tools with Mem0 — and most tools (Cursor, GitHub Copilot, Aider) have no native Mem0 integration and no plugin system through which one could be added. The memory service is a necessary component but not sufficient on its own.

**Helicone (Observability and Cost Tracking)**

Helicone is an open-source request logging proxy that sits between applications and LLM APIs, providing cost tracking, prompt versioning, and user-level analytics. It is strong at API-level observability.

*Why Helicone is insufficient:* Like LiteLLM, Helicone operates at the API layer and cannot provide observability for tool behaviors that do not manifest as API calls (configuration states, MCP tool use, session boundaries, skill invocations). It cannot track subscription-based tool usage. It provides no configuration management, skill library, permission enforcement, or handoff capabilities.

**Dotfiles Repositories and Configuration Templates**

Many developer teams address the configuration fragmentation problem through shared dotfiles repositories — a version-controlled collection of configuration files that developers clone and symlink. Some teams have created project templates that include pre-populated versions of `CLAUDE.md`, `.cursorrules`, and other tool instruction files.

*Why dotfiles repositories are insufficient:* Dotfiles repositories solve the distribution problem but not the synchronization problem. When a shared convention changes, every developer must manually pull the updated dotfiles and all tool-specific files must be manually updated. There is no automated propagation. Dotfiles repos also do not address memory silos, skill portability, permission enforcement, cost observability, or agent handoff. They are a stopgap, not a platform.

### 8.2 Competitive Positioning Summary

| Solution | Config Sync | Skill Portability | Unified Permissions | Agent Handoff | Cost Observability | Memory |
|---|---|---|---|---|---|---|
| **LiteLLM** | No | No | No | No | Partial (API only) | No |
| **Mem0 / Zep** | No | No | No | No | No | Yes (per-tool integration) |
| **Helicone** | No | No | No | No | Partial (API only) | No |
| **Dotfiles repos** | Partial (manual) | No | No | No | No | No |
| **Portkey** | No | No | Partial (API guardrails) | No | Partial (API only) | No |
| **LangSmith** | No | No | No | No | Yes (LangChain-native) | No |
| **LAUP** | Yes | Yes | Yes | Yes | Yes (all tools) | Yes (cross-tool) |

No existing solution addresses all four critical gaps simultaneously. LAUP is the first purpose-built infrastructure platform designed to solve the compound fragmentation problem at the architectural level.

### 8.3 Build-vs.-Buy Considerations for Enterprise Customers

Enterprise customers evaluating LAUP will frequently ask whether the capabilities can be built internally. The answer is yes — the ecosystem analysis provides the technical specification for doing so. The build cost includes: one or more platform engineers investing in implementing tool-specific configuration generators and sync mechanisms; custom MCP proxy infrastructure; a memory service integration; and custom observability instrumentation for each tool in use. Based on the analysis scope, a competent team could build a partial solution (Configuration Hub + MCP Registry) in 3–6 engineer-months. A complete solution comparable to LAUP's full capability surface would require 12–18 engineer-months of initial development plus ongoing maintenance as tools update their configuration schemas. LAUP amortizes this investment across all customers, providing a faster time-to-value and a lower total cost of ownership than internal builds for most organizations.

---

## 9. Risks

### 9.1 Configuration Hub Risks

**Risk:** Tool vendors change instruction file formats or introduce breaking schema changes, requiring LAUP to update its generators before users experience broken tool configurations.

*Likelihood:* Medium. The ecosystem analysis documents that Cursor recently introduced the `.cursor/rules/*.mdc` format (with YAML frontmatter) alongside the legacy `.cursorrules` format. Format evolution is ongoing.

*Mitigation:* LAUP maintains a tool compatibility matrix with schema version tracking. Each supported tool format is versioned. When a tool releases a new format version, LAUP ships an updated generator within two weeks. The platform supports generating both old and new formats during transition periods. Developer-facing changelogs document format updates. A community-contribution model for generator updates reduces the maintenance burden on the LAUP team.

**Risk:** Developers edit generated files directly, causing drift between the CID and tool-specific files that LAUP cannot resolve without data loss.

*Likelihood:* High (common developer behavior).

*Mitigation:* Generated files include a machine-readable header marking them as LAUP-generated. The `laup config sync` command detects manual edits and prompts for resolution (overwrite with CID content, preserve manual changes as tool-specific overrides, or abort). An escape-hatch mechanism allows tool-specific sections in generated files that the sync process preserves unchanged.

### 9.2 Skill Library Risks

**Risk:** Tool vendors change their skill/template mechanisms (e.g., Cursor retiring Notepads, Claude Code changing the skills directory convention), breaking generated skill artifacts.

*Likelihood:* Medium. Skill systems are less stable than instruction file conventions.

*Mitigation:* Same versioning and compatibility matrix approach as Configuration Hub. Skill generation targets are prioritized by tool maturity: Claude Code's skills system (stable, documented) and Continue.dev's slash commands (stable, open-source) are highest-confidence targets; Cursor Notepads and Devin Playbooks carry higher change risk.

**Risk:** The public skill marketplace attracts low-quality or malicious skill submissions that damage developer trust.

*Likelihood:* Low initially, increasing with marketplace growth.

*Mitigation:* Published skills undergo automated safety review (checking for injection patterns, excessive permissions requests). Community-rating system surfaces quality. Verified publisher program for trusted organizations. Enterprise customers can restrict skill imports to internal registry only.

### 9.3 Context and Memory Layer Risks

**Risk:** Automatic memory fact extraction produces low-quality or inaccurate memories that pollute the shared memory store and degrade all tools' behavior.

*Likelihood:* Medium. LLM-based extraction is not perfect.

*Mitigation:* Memory writes from automatic extraction go to a staging area requiring developer confirmation before entering the shared store. Claude Code's native memory system (which produces high-quality facts) is given direct write access, bypassing staging. Developer UI for reviewing, editing, and deleting memories provides ongoing quality control.

**Risk:** The memory service becomes a high-value target for data exfiltration — it contains accumulated knowledge about codebases, architectures, and team conventions.

*Likelihood:* Medium for enterprise customers.

*Mitigation:* Memory is stored at rest encrypted. Access is scoped by project and user. Sensitive memory tier (opt-in) requires additional authentication. Self-hosted deployment option available for highest-security environments. Memory content is explicitly not raw source code (by design), limiting the blast radius of any breach.

### 9.4 Permission and Safety Framework Risks

**Risk:** Developers discover that soft-enforcement (instruction-level) controls in Cursor, Windsurf, and GitHub Copilot can be bypassed by rephrasing requests — undermining the appearance of comprehensive policy coverage.

*Likelihood:* High. Instruction-level enforcement is well-known to be bypassable.

*Mitigation:* LAUP's documentation and enterprise sales materials are explicit about the distinction between hard enforcement (Claude Code hooks, MCP proxy) and soft enforcement (instruction-level). The MCP proxy provides hard enforcement for all MCP-mediated tool calls regardless of the invoking tool, which covers the highest-risk action categories. Customers requiring hard enforcement for all actions are advised to limit the permitted tool set to those with hook systems.

**Risk:** The MCP proxy becomes a single point of failure for all MCP tool calls across all registered tools.

*Likelihood:* Low with proper infrastructure.

*Mitigation:* The MCP proxy is designed for high availability with active-passive failover. Fallback configuration (direct MCP server connections without proxy) is automatically deployed when the proxy is unreachable, with reduced enforcement and observability coverage until the proxy recovers. SLA commitment for the managed proxy: 99.9% monthly uptime.

### 9.5 Agent Orchestration and Handoff Risks

**Risk:** The LAUP Handoff Protocol (LHP) is adopted by LAUP customers but not by tool vendors, resulting in a platform-specific format that does not achieve the interoperability benefits of a true standard.

*Likelihood:* High in Phase 1. Low in the long term if LHP gains vendor adoption.

*Mitigation:* LHP is designed as an open specification from day one and published under a permissive license. LAUP engages tool vendors (particularly Anthropic for Claude Code and Cognition AI for Devin) as design partners during protocol development. The protocol is submitted to relevant standards bodies (MCP governance, if established) for consideration. LAUP's value proposition for handoff does not depend on vendor adoption — the CLI tools work regardless — but vendor adoption would enable native in-tool handoff initiation.

### 9.6 MCP Registry Risks

**Risk:** A tool vendor blocks or deprecates MCP support, reducing the registry's propagation coverage.

*Likelihood:* Low. MCP adoption is accelerating, not retreating. The trajectory described in the ecosystem analysis is strongly toward universal MCP adoption.

*Mitigation:* LAUP monitors tool vendor announcements for MCP-related changes. If a tool deprecates MCP (unlikely), LAUP falls back to file-based configuration injection for that tool's extension capabilities. The registry maintains compatibility with both current MCP versions and older schemas.

### 9.7 Cost and Observability Dashboard Risks

**Risk:** Tool vendors do not provide API access to usage telemetry, making accurate cost attribution impossible for subscription-based tools.

*Likelihood:* High for some tools. GitHub Copilot's usage data is available via the GitHub API for enterprise customers but not individual accounts. Cursor Pro does not currently expose usage telemetry programmatically.

*Mitigation:* Phase 1 dashboard accuracy is highest for API-based tool usage (Anthropic API, Google API, OpenAI-compatible) where all requests can be proxied and measured. Subscription tools show seat-level data (cost per seat, seats assigned, seats active) rather than usage-level data where APIs are unavailable. LAUP maintains a vendor partnership roadmap for obtaining telemetry access.

**Risk:** The Cost Dashboard creates a surveillance dynamic that reduces developer trust in the platform.

*Likelihood:* Medium in developer-centric organizations.

*Mitigation:* Individual developer usage data is visible to the developer themselves and to designated platform engineers and managers — not to all team members. Opt-in granular telemetry with opt-out for personal identity (aggregate team-level data only) satisfies most organizational observability needs while respecting developer privacy preferences. Data retention policies are configurable.

---

*Document ID: DOC-101 | Version: 1.0 | LAUP Phase 1 Requirements | Confidential*
