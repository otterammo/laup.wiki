# DOC-201: System Architecture Document

# LAUP — LLM Agent Unification Provider

| Field         | Value                                           |
|---------------|-------------------------------------------------|
| Document ID   | DOC-201                                         |
| Version       | 1.0.0                                           |
| Status        | Draft                                           |
| Date          | 2026-02-25                                      |
| Authors       | Platform Architecture Team                     |
| Audience      | Engineering, Platform Operations, Security      |
| Classification| Internal — Phase 2 Architecture                |

---

## Table of Contents

1. [Overview](#1-overview)
2. [Architecture Principles](#2-architecture-principles)
3. [System Context](#3-system-context)
4. [Component Inventory](#4-component-inventory)
5. [Data Flow Diagrams](#5-data-flow-diagrams)
6. [Communication Patterns](#6-communication-patterns)
7. [Technology Stack](#7-technology-stack)
8. [Deployment Topology Options](#8-deployment-topology-options)
9. [Cross-Cutting Concerns](#9-cross-cutting-concerns)
10. [Architectural Decision Summary](#10-architectural-decision-summary)
11. [Component Interaction Matrix](#11-component-interaction-matrix)

---

## 1. Overview

### 1.1 Purpose

This System Architecture Document (SAD) defines the top-level architectural blueprint for the LLM Agent Unification Provider (LAUP). It establishes the structural decomposition of the system into major subsystems, the data flows between those subsystems, the communication patterns that connect them, the technology choices that underpin each layer, and the cross-cutting concerns — authentication, audit, observability, secret handling, error handling, and graceful degradation — that apply uniformly across all components.

This document serves as the integrating reference for all Phase 2 architecture deliverables. It establishes the vocabulary and structural boundaries within which every subsequent component design document (DOC-202 through DOC-212) must operate. Where a decision is not yet made, this document records the decision as deferred and references the Architectural Decision Record (ADR) that will resolve it.

### 1.2 Audience

This document is written for four primary audiences:

**Platform engineers** designing and implementing individual LAUP subsystems need the full component inventory, data flow diagrams, and communication patterns to understand how their subsystem fits into the whole and which contracts they are obliged to honor.

**Security engineers** reviewing the platform's security posture need the cross-cutting concerns section and the secret handling and audit architecture to verify that the system satisfies the security requirements defined in DOC-104.

**Platform operations engineers** planning deployment infrastructure need the deployment topology options and the technology stack sections to determine the infrastructure required for each environment.

**Technical leadership and architecture reviewers** evaluating the soundness of the overall design need the architecture principles, system context, and architectural decision summary sections.

Readers who are primarily interested in the requirements that motivated this architecture should consult the Phase 1 requirements documents directly. This document assumes familiarity with those documents and does not repeat requirements verbatim.

### 1.3 Scope

This document covers the LAUP platform in its entirety: all components that are operated by LAUP (whether as cloud-managed SaaS or as customer-operated self-hosted deployments), the external systems with which LAUP integrates, and the client surfaces through which operators and developers interact with the platform.

This document does not cover:

- The internal implementation design of individual subsystems (addressed in DOC-202 through DOC-208)
- The detailed API contract for any service endpoint (addressed in service-specific interface documents)
- Operational runbooks, alerting rules, or capacity planning models (addressed in Phase 4 operations documents)
- Governance policies, SLA management, or enterprise license terms (addressed in Phase 5 governance documents)
- The user experience or visual design of the Admin Web UI or Developer CLI

### 1.4 Relationship to Other Documents

This document occupies the apex of the Phase 2 architecture document hierarchy. The table below maps this document's coverage to its downstream companions:

| This Section                        | Detailed in          |
|-------------------------------------|----------------------|
| Config Sync Engine                  | DOC-202              |
| Skill Registry Service              | DOC-203              |
| Memory/Context Store                | DOC-204              |
| Policy Evaluation Engine            | DOC-205              |
| Orchestration Bus                   | DOC-206              |
| MCP Registry                        | DOC-207              |
| Cost Aggregator                     | DOC-208              |
| Identity & Auth Service             | DOC-209 (ADR)        |
| Tool Adapter Layer                  | DOC-210 (ADR)        |
| Key architectural decisions         | DOC-209 through DOC-212 |

This document is derived from the following Phase 1 requirements documents, which must be read for full context:

- **DOC-101** — Product Requirements Document: business goals, personas, and feature scope
- **DOC-103** — Capability Requirements Specification: enumerated functional requirements (CONF-001 through HAND-012)
- **DOC-104** — Non-Functional Requirements Specification: performance, scalability, security, and compliance requirements

The source analysis document `llm-agent-ecosystem.md` (February 2026) provides the problem-domain context. The four unsolved gaps identified in that document — instruction file synchronization, cross-tool skill portability, unified permission enforcement, and standard agent handoff — are the four primary architectural concerns addressed herein.

---

## 2. Architecture Principles

Every architectural decision made during LAUP's design and implementation must be evaluated against the principles in this section. These principles are not aspirational statements; they are hard constraints. Where a proposed design violates one of these principles, the design team must either reconcile the conflict explicitly in an ADR or change the design to conform.

### Principle 1: Tool Continuity Under Platform Unavailability

The LAUP platform must never be a runtime dependency for AI agent tools. If LAUP becomes unreachable for any reason — planned maintenance, network partition, platform failure — every registered tool must continue to operate without interruption, using the last successfully synchronized configuration. This principle is encoded in NFR-AVAIL-003, which requires a minimum of 72 hours of autonomous tool operation on cached configuration.

Architecturally, this principle forbids any design in which a tool must contact LAUP at the moment of use (for example, fetching permission decisions synchronously from the policy engine on every tool action, or resolving instruction files from LAUP storage at session start). All state that tools require for normal operation must be cached locally and refreshed through a background synchronization mechanism, not fetched on demand.

### Principle 2: No Tool Vendor Lock-In in the Platform Core

The LAUP platform core — the components that manage canonical state (instructions, skills, memory, policies, MCP registrations) — must have no compile-time or structural dependency on any specific tool vendor. Tool-specific rendering, translation, and integration logic belongs exclusively in the Tool Adapter Layer (see Section 4.9). This principle ensures that adding support for a new tool never requires changes to the core.

This principle has a corollary: the canonical schemas for instructions, skills, and agent handoff packets must be designed as tool-neutral abstractions. They should not be shaped to match any single tool's native format.

### Principle 3: Secrets Never Transit the Platform in Plaintext

API keys, credentials, tokens, and any other secret material must never appear in LAUP's data plane. When a user registers an MCP server credential or an LLM provider API key with LAUP, the credential value is forwarded immediately to an integrated secrets management system (HashiCorp Vault, AWS Secrets Manager, or equivalent) and replaced with an opaque secret reference ID before being stored in any LAUP data store. All subsequent references to that credential use the opaque ID only; the credential value is resolved from the secrets manager at the moment of use within the trust boundary of the consuming service.

This principle is non-negotiable. LAUP occupies a position of significant trust in the developer toolchain. A breach that exposed API keys for multiple LLM providers across an entire organization would be catastrophic. Every service, every API, every log pipeline, and every audit record must be designed with the assumption that credential values must never traverse them.

### Principle 4: Configuration as Code — All Platform State Is Auditable and Versionable

Every object managed by LAUP — canonical instruction documents, portable skill definitions, policy rule sets, MCP server registrations, memory entries, organization settings — must have a version history and an immutable audit trail. Platform state must be inspectable at any point in time: what did a given instruction set say at 14:35:00 UTC on a given date, and who changed it, and from what to what?

This principle shapes the storage architecture: LAUP uses append-only or versioned storage patterns for all canonical state, not in-place mutation. Audit log entries are written as a precondition of any state-mutating operation completing successfully (write-ahead audit logging).

### Principle 5: Fail-Closed by Default for Permission Enforcement

When the policy evaluation engine encounters an error — a malformed policy document, an unreachable backend, an evaluation that produces an ambiguous result — it must default to deny. It is preferable to block a legitimate tool action than to permit a potentially unauthorized one.

This principle applies at every layer of the permission stack. If the Policy Evaluation Engine is unreachable, the local policy cache must be consulted; if the cache has expired beyond its configured TTL, the tool adapter must block the action and report the evaluation failure to the observability system. Permission decisions must never default to allow in the face of uncertainty.

### Principle 6: Adapter Pattern for All Tool Integrations

Every integration with a specific AI tool must be implemented as a self-contained Tool Adapter that implements a standardized adapter interface. Adding support for a new tool means implementing a new adapter, not modifying any core service. Removing or disabling a tool adapter must not affect any other tool or any core service.

Each adapter is responsible for exactly four concerns: rendering canonical content to the tool's native format, propagating rendered content to the tool via the tool's preferred mechanism (file write, extension API, etc.), receiving tool events and translating them to LAUP's canonical event format, and caching the most recent canonical state for graceful degradation mode.

### Principle 7: Standards-First

Where a well-established open standard addresses an architectural concern, LAUP must adopt or extend that standard rather than invent a proprietary alternative. This principle applies directly to the following concerns:

- **Tool extension:** MCP (Model Context Protocol) for MCP server integration
- **Observability:** OpenTelemetry (OTEL) for distributed traces, metrics, and logs
- **Identity and authentication:** OAuth 2.0, OIDC 1.0, SAML 2.0, and SCIM 2.0
- **Policy expression:** Cedar policy language for permission rule evaluation
- **API description:** OpenAPI 3.0 for all public-facing REST APIs
- **Trace context propagation:** W3C Trace Context (traceparent/tracestate headers)
- **Secret management:** Vault-compatible secret reference patterns (rather than proprietary credential storage)

Proprietary protocols or formats are permissible only for concerns that have no adequate open standard and only when the proprietary design is published and documented for third-party implementation.

### Principle 8: Minimal Footprint in Developer Workflows

During normal operation, LAUP should be invisible to developers. Instruction files appear in the right places; skills are available as slash commands; MCP servers are registered in every tool; memory is queried and written automatically. The developer does not need to know that LAUP is orchestrating any of this.

This principle constrains the developer-facing design of LAUP's client components. The local sync agent that runs on the developer's machine must operate silently in the background, consuming minimal CPU and memory. The Developer CLI must be available for explicit interaction but must never require interaction during normal automated operation. The tool adapters must not modify any files outside LAUP's managed scope without explicit developer authorization.

---

## 3. System Context

The following ASCII diagram shows LAUP's position within its operational environment. LAUP is a hub: it receives configuration, policy, skill, and memory data from operators and developers, and it propagates managed state to all registered AI agent tools. It delegates specific concerns — identity, secrets, observability — to specialized external systems.

```text
  ┌─────────────────────────────────────────────────────────────────────────────────┐
  │                          DEVELOPER ENVIRONMENT                                  │
  │                                                                                 │
  │   ┌──────────────┐  ┌──────────────┐  ┌───────────────┐  ┌──────────────────┐  │
  │   │  Claude Code │  │    Cursor    │  │   Windsurf    │  │   Gemini CLI     │  │
  │   └──────┬───────┘  └──────┬───────┘  └───────┬───────┘  └────────┬─────────┘  │
  │          │                 │                  │                   │             │
  │   ┌──────┴──┐  ┌───────────┴──┐  ┌────────────┴───┐  ┌───────────┴────────┐   │
  │   │ Aider   │  │ GitHub       │  │   OpenCode     │  │   Continue.dev     │   │
  │   └──────┬──┘  │ Copilot      │  └────────┬───────┘  └───────────┬────────┘   │
  │          │     └──────┬───────┘           │                      │             │
  │          │            │           ┌───────┴──┐                   │             │
  │          │            │           │   Devin  │                   │             │
  │          │            │           └────┬─────┘                   │             │
  │          │            │                │                         │             │
  │          └──────────┬─┴────────────────┴─────────────────────────┘             │
  │                     │     Tool Adapter Layer (per-tool local agents)            │
  └─────────────────────┼───────────────────────────────────────────────────────────┘
                        │  Sync push / event pull (WebSocket / SSE / file watch)
                        │
  ┌─────────────────────┼───────────────────────────────────────────────────────────┐
  │                     │          LAUP PLATFORM                                    │
  │                     │                                                           │
  │  ┌──────────────────▼──────────────────────────────────────────────────────┐   │
  │  │                        API Gateway / Auth Layer                          │   │
  │  │              (OAuth 2.0 / OIDC, rate limiting, routing)                  │   │
  │  └──────┬─────────────┬────────────┬───────────┬──────────────┬────────────┘   │
  │         │             │            │           │              │                 │
  │  ┌──────▼──────┐ ┌────▼────┐ ┌────▼────┐ ┌───▼──────┐ ┌─────▼──────┐         │
  │  │ Config Sync │ │  Skill  │ │ Memory/ │ │  Policy  │ │   MCP      │         │
  │  │   Engine    │ │Registry │ │ Context │ │Evaluation│ │  Registry  │         │
  │  │             │ │ Service │ │  Store  │ │  Engine  │ │  Service   │         │
  │  └──────┬──────┘ └────┬────┘ └────┬────┘ └───┬──────┘ └─────┬──────┘         │
  │         │             │            │           │              │                 │
  │  ┌──────▼─────────────▼────────────▼───────────▼──────────────▼──────────┐   │
  │  │                       Orchestration Bus                                 │   │
  │  │          (Agent Handoff Packet routing, event distribution)             │   │
  │  └───────────────────────────────┬─────────────────────────────────────────┘   │
  │                                  │                                              │
  │  ┌─────────────────────────┐  ┌──▼──────────────────────┐                      │
  │  │    Cost Aggregator      │  │  Identity & Auth Service │                      │
  │  │  (usage, attribution,   │  │ (OAuth 2.0/OIDC, SAML,  │                      │
  │  │   budget enforcement)   │  │  SCIM, session mgmt)     │                      │
  │  └─────────────────────────┘  └─────────────────────────┘                      │
  │                                                                                 │
  └──────────┬──────────────────────────────┬────────────────────────────────────┘
             │                              │
   ┌─────────┴──────────────────┐  ┌────────┴──────────────────────────────────┐
   │    CLIENT SURFACES         │  │       EXTERNAL DEPENDENCIES                │
   │                            │  │                                             │
   │  ┌───────────────────────┐ │  │  ┌──────────────────┐  ┌───────────────┐  │
   │  │  Developer CLI        │ │  │  │  Identity Providers│  │ Cloud KMS /   │  │
   │  │  (laup CLI binary)    │ │  │  │  (Okta, Azure AD, │  │ HashiCorp     │  │
   │  └───────────────────────┘ │  │  │   Google, SAML)   │  │ Vault         │  │
   │                            │  │  └──────────────────┘  └───────────────┘  │
   │  ┌───────────────────────┐ │  │                                             │
   │  │  Admin Web UI         │ │  │  ┌──────────────────┐  ┌───────────────┐  │
   │  │  (web console)        │ │  │  │   MCP Servers    │  │ Memory Backend│  │
   │  └───────────────────────┘ │  │  │  (customer-hosted│  │ (Mem0 / Zep)  │  │
   │                            │  │  │   or third-party)│  └───────────────┘  │
   │  ┌───────────────────────┐ │  │  └──────────────────┘                      │
   │  │  OTEL Collector /     │ │  │                                             │
   │  │  Metrics Dashboard    │ │  │  ┌──────────────────┐  ┌───────────────┐  │
   │  └───────────────────────┘ │  │  │  Cedar Policy    │  │ Cloud Object  │  │
   │                            │  │  │  Engine          │  │ Storage       │  │
   └────────────────────────────┘  │  └──────────────────┘  └───────────────┘  │
                                   └───────────────────────────────────────────┘
```

### 3.1 Context Boundary Rationale

**Registered AI tools** sit entirely outside the LAUP platform boundary. LAUP does not run inside these tools; it communicates with them through Tool Adapters that are installed alongside the tools on the developer's machine. This design is fundamental to Principle 1 (tool continuity) and Principle 8 (minimal footprint): the adapters operate locally and cache all managed state, so tool operation never requires a live connection to the platform.

**External identity providers** are kept outside the platform boundary because LAUP must integrate with identity systems that organizations already operate. LAUP's Identity and Auth Service federates with external IdPs using OIDC and SAML; it does not replace them. This avoids requiring organizations to migrate their users into a new identity system.

**Secrets management** is delegated entirely to external systems (HashiCorp Vault, AWS KMS, etc.) in compliance with Principle 3. LAUP holds no credential values in its own storage.

**MCP Servers** are operated by customers or third parties. LAUP's MCP Registry maintains their registration metadata and propagates that metadata to registered tools, but it does not operate the servers themselves.

**The Cedar Policy Engine** is integrated as a library or sidecar, not as an external network dependency, to satisfy the strict policy evaluation latency requirement (NFR-PERF-006: p99 < 10ms). The Cedar integration is described in Section 4.4.

---

## 4. Component Inventory

This section describes each major LAUP subsystem: its purpose, its internal structure, and its external responsibilities. Each description is written from a black-box perspective — defining what the component does and the contracts it honors — rather than specifying its internal implementation (which is delegated to the component's dedicated design document).

### 4.1 Config Sync Engine

**Purpose.** The Config Sync Engine is the foundational subsystem of LAUP. It owns the canonical instruction store, runs the tool adapter fleet, and manages the full lifecycle of instruction synchronization from canonical form to per-tool rendered output.

**Canonical Instruction Store.** The engine maintains a versioned, append-only store of canonical instruction documents organized by scope: organization, team, and project. Each document conforms to the LAUP canonical instruction schema (CONF-001). Writes are version-controlled with optimistic locking (CONF-011); every write produces an immutable audit log entry (CONF-012). The store is backed by a git-compatible version history or a relational database with full version table, depending on the deployment topology (deferred to ADR DOC-209).

**Rendering Pipeline.** When a canonical instruction document is created or updated, the engine invokes the rendering pipeline: each registered tool adapter is given the updated canonical document and asked to produce the tool-specific rendered output. The rendering pipeline runs adapters concurrently and collects results. Adapter failures are recorded and surfaced to the observability system without blocking successful adapters.

**Propagation Dispatch.** After rendering, the engine dispatches each rendered output to the corresponding tool adapter for delivery to the tool. For file-based tools (Claude Code, Gemini CLI, Aider, OpenCode), this means writing the rendered file to the appropriate location on the developer's machine via the adapter's local agent. For IDE-based tools (Cursor, Windsurf, GitHub Copilot), this means communicating with the tool's extension API. Propagation must complete at p95 within 30 seconds of the canonical document being written (NFR-PERF-001). A push-based WebSocket or Server-Sent Events channel connects the engine to each active adapter to achieve this latency.

**Sync Lifecycle Management.** The engine tracks the synchronization state of every registered tool for every canonical document: which version is currently active in each tool, whether propagation is in progress, and whether the adapter is in degraded (offline) mode. This state is stored in a distributed in-memory store (Redis Cluster) for fast lookup by the adapter fleet.

**Scope Hierarchy Resolution.** The engine implements the three-scope merge algorithm defined in CONF-004: organization instructions are resolved first, then team overrides, then project overrides, with project-scope values winning except where a higher scope marks a value as locked. The resolved effective document for any project can be queried at any time.

**Key outbound contracts:**

- Emits `document.updated` events to the Orchestration Bus for downstream consumption by the Cost Aggregator and Observability pipeline
- Calls Tool Adapter Layer adapters to render and deliver instruction updates
- Writes audit entries to the Audit Log pipeline

### 4.2 Skill Registry Service

**Purpose.** The Skill Registry Service manages the full lifecycle of portable skill definitions: authoring, validation, versioning, distribution via a marketplace model, and delivery to registered tools as native invocation formats.

**Portable Skill Store.** Skills are stored using the LAUP portable skill schema (SKILL-001), which captures skill name, description, version (semver), parameter definitions with types and defaults, the prompt body with parameter placeholder syntax, invocation trigger, and visibility scope. All published versions of each skill are retained (SKILL-003); deprecation is a metadata flag, not deletion.

**Marketplace Catalog.** The service operates a searchable, browsable marketplace (SKILL-005). Skills are indexed in a full-text and semantic search engine (Elasticsearch or OpenSearch) to support the p95 search latency requirement of 500ms for a catalog of 10,000+ skills (NFR-PERF-003, NFR-SCALE-004). Marketplace listings are publicly readable without authentication; publishing requires authentication.

**Skill Rendering.** Like the Config Sync Engine's rendering pipeline, the Skill Registry Service includes per-tool skill renderers that compile a portable skill into the native invocation format for each supported tool. Phase 1 renderers cover Claude Code (Markdown skill file in `~/.claude/skills/`), Cursor (Notepad entry), and Continue.dev (slash command definition). These renderers are implemented using the same Tool Adapter Layer interface as the instruction renderers, ensuring that adding a new tool automatically extends skill rendering without changes to the registry core.

**Execution Routing.** When an agent invokes a LAUP-managed skill, the invocation is routed through the Skill Registry Service, which resolves the correct skill version, substitutes parameter values, and dispatches the rendered prompt to the requesting tool session. Unresolved required parameters produce a structured error (SKILL-004). For tools that support native parameterization, the service delegates parameter collection to the tool's native mechanism.

**Version and Access Management.** The service enforces semver pinning: projects can pin to a specific version, a minor version range, or the latest (SKILL-003). Visibility access control (SKILL-010) is enforced at query time: `org-private` and `team-private` skills are filtered from responses for requests outside the owning organization or team.

**Key outbound contracts:**

- Emits skill invocation events to the Cost Aggregator for usage attribution
- Notifies the Orchestration Bus on skill install/uninstall for propagation to tool adapters
- Writes audit entries for publish, install, deprecate, and visibility change operations

### 4.3 Memory/Context Store

**Purpose.** The Memory/Context Store provides a centralized, semantically queryable, cross-tool memory layer that persists knowledge across agent sessions and across all registered tools on a project.

**Scope Model.** Memory entries exist in one of three scopes: session (ephemeral, expires at session end or after a configurable TTL), project (persists for the life of the project, visible to all agents on the project), and organizational (persists indefinitely, visible to all agents across the organization) (MEM-001). The scope determines both the persistence policy and the access control policy.

**Dual Retrieval Modes.** The store supports two complementary retrieval paths. Semantic search (MEM-002) uses vector embedding over memory text to return ranked results for natural language queries; this path is backed by a vector database (pgvector, Weaviate, or equivalent) with the embedding model configurable. Exact key lookup (MEM-003) provides deterministic retrieval of a specific memory entry by ID or by an explicit human-readable key, backed by a conventional key-value store with p99 latency of 50ms (NFR-PERF-005).

**Cross-Tool Sharing.** Any memory written by one registered tool is available to all other registered tools within the same scope within 5 seconds of write acknowledgment (MEM-004). This is the primary mechanism by which context accumulated in one tool benefits all tools working on the same project.

**Mem0 and Zep Compatibility.** The Memory/Context Store exposes API endpoints compatible with both Mem0's REST API call signatures (MEM-005) and Zep's session-based memory model (MEM-006). Teams already using either library can migrate to LAUP by changing a configuration endpoint with no code changes.

**Automatic Extraction Pipeline.** At session end (or at configurable intervals during long sessions), the extraction pipeline analyzes session transcripts to identify facts worthy of persistence — architectural decisions, discovered constraints, debugging outcomes — and writes them to the appropriate scope at or above a configurable confidence threshold (MEM-007). The review queue is optional and off by default.

**Retention and Decay.** The store applies configurable time-decay scoring to semantic search results (MEM-014), ensuring that stale memories do not dominate results. Periodic summarization (MEM-013) compresses older entries into compact summaries to manage storage growth, with originals archived for auditability.

**Key outbound contracts:**

- Emits memory write/update/delete events to the Audit Log pipeline
- Notifies subscribed tool adapters of memory updates that fall within their configured scope interest
- Exposes a search and retrieval API to the Orchestration Bus for agent handoff context assembly

### 4.4 Policy Evaluation Engine

**Purpose.** The Policy Evaluation Engine is the unified safety and permission enforcement layer for LAUP. It evaluates whether a proposed tool action is permitted under the organization's current policy rule set, and it provides the infrastructure for emergency controls.

**Cedar Integration.** Policy rules are expressed in the Cedar policy language, which provides a structured, auditable, and formally well-defined policy expression format (Principle 7). Cedar is integrated as a library or sidecar within the Policy Evaluation Engine process, not as a network service, to satisfy the p99 < 10ms policy evaluation latency requirement (NFR-PERF-006). The Cedar evaluation core is entirely in-process; the policy rule set is loaded into memory from the policy store and kept hot, with a 5-second cache invalidation window after any policy update.

**Policy Rule Model.** Policy rules are stored in LAUP's canonical policy format (PERM-002), which expresses allow/deny effects, actions (tool capabilities or operations), resources (targets with glob pattern support), conditions (conditional expressions), and scope (org/team/project). The RBAC model (PERM-003) adds identity and role dimensions: built-in roles (`developer`, `team-lead`, `security-admin`, `platform-admin`) are evaluated alongside explicit allow/deny rules.

**Evaluation Path.** When a tool adapter intercepts an agent action, it packages a policy evaluation request — actor identity, action type, resource identifier, and any relevant context attributes — and submits it to the Policy Evaluation Engine. The engine evaluates all applicable rules in priority order (PERM-004) and returns a structured decision: allow or deny, with the specific rule that produced the decision identified. Denied decisions are logged to the Audit Log pipeline before the deny response is returned. The action is blocked before it reaches the external system; the denial is unconditional (Principle 5).

**Fail-Closed Behavior.** If the policy rule cache is stale (TTL exceeded) and the policy store is unreachable, all policy evaluation requests default to deny until the cache is refreshed. This is the canonical expression of Principle 5.

**Emergency Controls.** The engine exposes an emergency kill-switch API that allows a `security-admin` to immediately halt all agent activity across all tools for an organization. Kill-switch state is replicated to all tool adapters via the Orchestration Bus within 10 seconds of activation. During kill-switch active state, all policy evaluations return deny regardless of rule content (PERM-007 of DOC-103).

**Audit Logging.** Every policy evaluation decision — allow or deny — is written to the Audit Log pipeline (PERM-005). The audit record includes: actor identity, action, resource, decision, the specific rule that determined the decision, and a timestamp. Evaluation failures (errors, cache misses resolved to deny) are logged with the failure reason.

**Key outbound contracts:**

- Returns synchronous allow/deny decisions to calling tool adapters
- Emits all policy decisions as events to the Audit Log pipeline
- Publishes policy rule change notifications to the Orchestration Bus for cache invalidation distribution to all adapter instances

### 4.5 Orchestration Bus

**Purpose.** The Orchestration Bus is the internal message backbone of the LAUP platform. It carries events between components asynchronously and provides the infrastructure for agent-to-agent handoff.

**Agent Handoff Packet (AHP) Format.** The bus defines and enforces the canonical Agent Handoff Packet format: the structured envelope used when transferring task context from one AI agent tool to another. An AHP contains the source tool identifier, the target tool identifier, the task description, the current context state (selected memory entries, relevant instruction sections, active skills), in-progress file modifications, conversation history summary, and any pending tool calls. The AHP format is documented as an open schema and is tool-neutral.

**Routing.** When a source tool adapter submits an AHP to the bus, the bus resolves the target tool adapter based on the target tool identifier in the packet, optionally consulting routing rules configured by the operator. The bus delivers the AHP to the target adapter, which unpacks it into the target tool's native session initialization format. This is the primary mechanism for inter-agent handoff without manual context copying (HAND-001 through HAND-012 of DOC-103).

**Event Distribution.** Beyond agent handoff, the bus distributes internal platform events: instruction sync notifications, policy cache invalidation signals, skill install/uninstall events, memory update notifications, and emergency kill-switch state changes. The bus uses a durable message queue (Kafka or NATS JetStream) to ensure at-least-once delivery with subscriber acknowledgment. Topic partitioning by organization ID provides tenant-level isolation and prevents noisy-neighbor effects.

**Transport.** The bus operates over HTTP/2 internally and exposes a webhook-compatible outbound notification interface for external integrations. Tool adapters maintain persistent WebSocket or SSE connections to the bus for low-latency event delivery.

**Key outbound contracts:**

- Delivers AHPs to target tool adapters
- Distributes platform events to all subscribed components
- Exposes webhook endpoints for external event consumers

### 4.6 MCP Registry

**Purpose.** The MCP Registry maintains the single-registration MCP server catalog for an organization. An MCP server registered once in LAUP is automatically propagated to all registered tools that support MCP, eliminating the per-tool re-registration burden that currently requires developers to configure each tool separately.

**Server Catalog.** The registry stores MCP server registrations: server name, transport type (HTTP, stdio, WebSocket), endpoint URL or command, authentication type and secret reference (using opaque secret reference IDs, never credential values), health check configuration, and scope (org/team/project). Registrations are versioned and audited.

**Credential Management.** When a user registers an MCP server with credentials, the registration flow immediately forwards credential values to the configured secrets management system and stores only the returned opaque reference ID in the MCP Registry store. At propagation time, the registry passes the opaque reference ID to each tool adapter; the adapter resolves the actual credential from the secrets manager within its local trust boundary before configuring the tool.

**Propagation to Tools.** When a new MCP server is registered or an existing registration is updated, the registry publishes a propagation event to the Orchestration Bus. Each registered tool adapter receives the event and updates the tool's MCP configuration in the tool's native format. For tools that use `mcpServers` in a JSON settings file (Claude Code, Gemini CLI), the adapter writes the updated configuration. For IDE-based tools, the adapter communicates via the tool's extension API.

**Health Monitoring.** The registry performs periodic health checks against registered MCP servers (configurable interval, default: 60 seconds). Servers that fail health checks are marked unhealthy and surfaced on the operator dashboard. The registry does not automatically deregister unhealthy servers; that decision is left to the operator.

**Key outbound contracts:**

- Publishes MCP registration change events to the Orchestration Bus for adapter propagation
- Calls secrets management system to register credentials and resolve references
- Emits health check results to the observability system

### 4.7 Cost Aggregator

**Purpose.** The Cost Aggregator provides unified LLM usage collection, cost attribution by tool and project, budget enforcement, and the cost visibility dashboard API.

**Usage Event Ingestion.** Tool adapters emit usage events to the Cost Aggregator whenever an LLM API call is made through a LAUP-managed session. Each event includes the tool identifier, the model identifier, the number of input and output tokens, the project and organization scope, the actor identity, and a timestamp. The event pipeline uses an asynchronous ingest path (events are not in the critical path of LLM calls) to avoid adding latency to developer interactions.

**Attribution Model.** The Cost Aggregator associates each usage event with an organization, a project, a team, and an individual developer, enabling granular cost breakdowns. Cost is calculated using the current pricing for each model (pricing tables are maintained by the aggregator and updated when providers change rates).

**Budget Enforcement.** Organizations and teams can configure spending budgets at multiple granularities: per-developer per-day, per-project per-month, per-tool per-month, or organization-wide per-month. When a budget threshold is approached (configurable warning at 80% and hard limit at 100%), the aggregator emits a budget alert event to the Orchestration Bus, which delivers it to the affected tool adapters. Adapters can be configured to notify developers or (if the hard limit is reached and the configuration permits) to block new LLM calls until the budget period resets.

**Dashboard API.** The aggregator exposes a REST API for the Admin Web UI and the Developer CLI, providing cost breakdown queries by any combination of scope, time range, tool, model, and project. The API also exposes aggregated spending projections based on current-period burn rate.

**Key outbound contracts:**

- Emits budget threshold events to the Orchestration Bus
- Exposes cost dashboard REST API to the Admin Web UI and Developer CLI
- Writes cost summary events to the observability system as custom metrics

### 4.8 Identity and Auth Service

**Purpose.** The Identity and Auth Service is the authentication and authorization gateway for all of LAUP. Every API request to any LAUP service passes through this layer for token validation and identity resolution.

**Protocol Support.** The service supports OAuth 2.0 with PKCE for interactive user authentication, OAuth 2.0 client credentials for machine-to-machine (M2M) authentication (CLI tools, CI/CD pipelines, tool adapters), OIDC 1.0 for SSO federation with enterprise identity providers (Okta, Azure AD/Entra ID, Google Workspace, and any OIDC-compliant IdP), SAML 2.0 for legacy enterprise IdPs, and SCIM 2.0 for automated user provisioning and de-provisioning (NFR-INTER-005).

**Token Validation.** Tokens are validated on every API request. Cached token validation targets p95 < 5ms for a 90% cache hit rate; full token introspection against the IdP targets p95 < 50ms (NFR-PERF-008). Revoked tokens are rejected within 60 seconds of revocation (PERM-001). Session tokens have a maximum lifetime of 24 hours with refresh token rotation (NFR-SEC-012).

**RBAC Enforcement.** The service maintains the RBAC role assignments for all users across all scopes. Role assignment and revocation are recorded in the audit log. The Policy Evaluation Engine consults identity claims resolved by this service when evaluating RBAC-conditioned policy rules.

**SCIM Provisioning.** SCIM 2.0 support enables automated user lifecycle management. When a user is provisioned via SCIM (typically via an enterprise IdP's provisioning agent), the service creates the LAUP user record and assigns default roles as configured by the organization's provisioning policy. When a user is de-provisioned, all active sessions are terminated and API keys are revoked.

**Key outbound contracts:**

- Validates tokens for all incoming API requests across all LAUP services
- Emits identity events (login, logout, role change, revocation) to the Audit Log pipeline
- Provides identity claims to the Policy Evaluation Engine for RBAC evaluation

### 4.9 Tool Adapter Layer

**Purpose.** The Tool Adapter Layer is the collection of per-tool integration modules that bridge the LAUP platform to each registered AI agent tool. Each adapter implements a standard interface and is responsible for all concerns specific to its target tool.

**Standard Adapter Interface.** Every adapter implements the following interface:

- `render_instructions(canonical_doc) -> native_output` — Transforms a canonical instruction document into the tool's native format
- `deliver_instructions(native_output, delivery_context)` — Delivers the rendered output to the tool via its preferred mechanism (file write, extension API call, etc.)
- `render_skill(portable_skill) -> native_invocation` — Transforms a portable skill definition into the tool's native skill/slash command format
- `render_mcp_config(mcp_registrations) -> native_mcp_config` — Transforms MCP registry entries into the tool's native MCP configuration format
- `deliver_mcp_config(native_mcp_config, delivery_context)` — Delivers the rendered MCP configuration to the tool
- `intercept_action(action_descriptor) -> policy_decision` — Intercepts a tool action, submits it to the Policy Evaluation Engine, and enforces the decision
- `package_ahp(session_context) -> agent_handoff_packet` — Packages the current session state into an Agent Handoff Packet for transfer to another tool
- `receive_ahp(agent_handoff_packet) -> session_init_config` — Unpacks an incoming AHP into the tool's native session initialization format
- `cache_state(canonical_state)` — Caches the most recent canonical state (instructions, skills, policies, MCP config) for graceful degradation mode

**Per-Tool Adapters.** Phase 1 includes adapters for: Claude Code, Cursor, Windsurf, Gemini CLI, GitHub Copilot, OpenCode, Aider, Continue.dev, and Devin. Each adapter encapsulates all knowledge of that tool's specific file formats, configuration paths, extension APIs, and behavioral quirks.

**Local Agent Runtime.** Each adapter runs as a lightweight local agent process on the developer's machine. The local agent maintains a persistent connection to the LAUP platform (WebSocket or SSE) for receiving instruction, skill, MCP, and policy updates. It also maintains the local graceful degradation cache: all active canonical state stored as encrypted files on disk, consulted at tool startup before any network connection is attempted (NFR-AVAIL-003).

**Adding a New Tool.** Adding support for a new tool requires implementing a new adapter module that satisfies the standard adapter interface. No changes to any LAUP core service are required (Principle 6). The new adapter is registered with the platform via the MCP Registry's adapter catalog, and from that point forward the platform includes the new tool in all synchronization, skill, policy, and handoff operations.

---

## 5. Data Flow Diagrams

This section presents data flow diagrams for the four critical gap solutions identified in the source analysis: instruction synchronization, skill portability, permission enforcement, and agent handoff. Each diagram traces the complete path of a representative operation from trigger to completion.

### 5.1 Instruction Sync Flow

This flow describes what happens when a developer edits the canonical instruction set for a project, triggering propagation to all registered tools.

```text
  Developer / CI pipeline
        │
        │  PUT /v1/orgs/{org}/projects/{proj}/instructions
        │  {canonicalDocument: {...}, version: N}
        ▼
  ┌──────────────────────────────────────────────────────────────┐
  │  API Gateway                                                 │
  │  1. Validate OAuth 2.0 / OIDC token (Identity & Auth Svc)   │
  │  2. Authorize: actor has write access to project scope       │
  │  3. Validate canonical document against schema              │
  │  4. Check optimistic lock: version == current server version │
  └──────────────────────────┬───────────────────────────────────┘
                             │  Validated write request
                             ▼
  ┌──────────────────────────────────────────────────────────────┐
  │  Config Sync Engine — Instruction Store                      │
  │  5. Write new document version (append-only)                 │
  │  6. Write audit log entry (actor, timestamp, diff)           │
  │  7. Emit document.updated event → Orchestration Bus          │
  │  8. Resolve scope hierarchy: merge org + team + project      │
  │  9. Produce effective merged document                        │
  └──────────────────────────┬───────────────────────────────────┘
                             │  Effective merged document
                             ▼
  ┌──────────────────────────────────────────────────────────────┐
  │  Config Sync Engine — Rendering Pipeline                     │
  │  10. Fan out to all registered Tool Adapters (concurrent)    │
  │      For each adapter:                                       │
  │        a. Call adapter.render_instructions(canonical_doc)    │
  │        b. Get back native rendered output                    │
  │        c. Record render success/failure per adapter          │
  └──────────────────────────┬───────────────────────────────────┘
                             │  Per-tool rendered outputs
                             ▼
  ┌──────────────────────────────────────────────────────────────┐
  │  Config Sync Engine — Propagation Dispatch                   │
  │  11. Fan out to all registered Tool Adapter local agents     │
  │      (via WebSocket push or SSE to local adapter process)    │
  │      For each adapter:                                       │
  │        a. Deliver rendered output to local agent             │
  │        b. Local agent calls adapter.deliver_instructions()   │
  │           - File-based tools: write rendered file to disk    │
  │           - IDE tools: call tool's extension API             │
  │        c. Adapter updates local graceful degradation cache   │
  │        d. Adapter acknowledges delivery                      │
  │  12. Record propagation latency per adapter                  │
  │  13. Surface any adapter failures to observability system    │
  └──────────────────────────┬───────────────────────────────────┘
                             │
                             ▼
         All registered tools now operating with updated instructions
         (p95 elapsed time from step 5 to step 11d: < 30 seconds)
```

**Graceful degradation path:** If a tool adapter's local agent is offline (developer machine unreachable), the propagation dispatch records the adapter as pending. When the local agent reconnects, the Config Sync Engine re-delivers the most recent canonical state as a catch-up sync. The tool continues operating on its cached state until the reconnect occurs.

### 5.2 Skill Portability Flow

This flow describes the lifecycle of a skill from authorship to invocation across multiple tools.

```text
  Skill Author
        │
        │  laup skill publish ./my-skill.yaml
        ▼
  ┌──────────────────────────────────────────────────────────────┐
  │  Skill Registry Service — Publish Pipeline                   │
  │  1. Validate portable skill schema                           │
  │  2. Validate invocation trigger: no collision with           │
  │     built-in commands in any supported tool                  │
  │  3. Run skill tests if tests[] defined in schema             │
  │  4. Assign skill ID (org-id/skill-name@version)              │
  │  5. Store skill in versioned skill catalog                   │
  │  6. Index skill in marketplace search engine                 │
  │  7. Write audit log entry (publish event)                    │
  └──────────────────────────┬───────────────────────────────────┘
                             │  Skill published to marketplace
                             ▼
  Team Lead / Developer
        │
        │  laup skill install org-id/my-skill
        ▼
  ┌──────────────────────────────────────────────────────────────┐
  │  Skill Registry Service — Install Pipeline                   │
  │  8. Resolve version (pinned, range, or latest)               │
  │  9. Enforce visibility access control                        │
  │  10. Write installation record (skill ID, version, project,  │
  │      actor, timestamp)                                       │
  │  11. Emit skill.installed event → Orchestration Bus          │
  └──────────────────────────┬───────────────────────────────────┘
                             │  skill.installed event
                             ▼
  ┌──────────────────────────────────────────────────────────────┐
  │  Orchestration Bus → Tool Adapter local agents               │
  │  12. Bus delivers skill.installed event to all adapter       │
  │      local agents registered for the project                 │
  │  13. Each adapter calls:                                     │
  │        adapter.render_skill(portable_skill) → native_format  │
  │        adapter.deliver_skill(native_format)                  │
  │        - Claude Code: write Markdown file to ~/.claude/skills│
  │        - Cursor: create Notepad entry via extension API      │
  │        - Continue.dev: append slash command to config.json   │
  │  14. Each adapter updates local graceful degradation cache   │
  └──────────────────────────┬───────────────────────────────────┘
                             │  Skill available in all tools
                             ▼
  Developer (in any registered tool)
        │
        │  /my-skill --language=Python --focus=security
        ▼
  ┌──────────────────────────────────────────────────────────────┐
  │  Tool Adapter — Skill Invocation Intercept                   │
  │  15. Adapter intercepts slash command invocation             │
  │  16. Resolves skill: check local cache first                 │
  │  17. Collects parameter values from invocation arguments     │
  │  18. Validates: all required parameters present              │
  │  19. Emits skill.invoked usage event → Cost Aggregator       │
  │  20. Substitutes parameters into promptBody                  │
  │  21. Submits expanded prompt to tool session                 │
  └──────────────────────────┬───────────────────────────────────┘
                             │  Prompt executed in tool
                             ▼
         Tool produces response using the fully rendered skill prompt
```

### 5.3 Permission Evaluation Flow

This flow describes how a tool action is intercepted, evaluated against the organization's policy, and either permitted or blocked before it reaches the external system.

```text
  Agent (in any registered tool) attempts an action
  Example: attempting to run "git push origin main"
        │
        ▼
  ┌──────────────────────────────────────────────────────────────┐
  │  Tool Adapter — PreToolUse Intercept                         │
  │  1. Adapter intercepts action before execution               │
  │  2. Package policy evaluation request:                       │
  │     {                                                        │
  │       actor: {identity, roles, scopes},                      │
  │       action: "git:push",                                    │
  │       resource: "repo:main-branch",                          │
  │       context: {project, team, org, timestamp}               │
  │     }                                                        │
  └──────────────────────────┬───────────────────────────────────┘
                             │  Policy evaluation request (in-process)
                             ▼
  ┌──────────────────────────────────────────────────────────────┐
  │  Policy Evaluation Engine (Cedar, in-process)                │
  │  3. Check kill-switch state: if active → DENY immediately    │
  │  4. Load policy rule set from in-memory cache                │
  │     (cache TTL: 5 seconds; if stale and store unreachable:   │
  │      → DENY with cache-stale reason logged)                  │
  │  5. Evaluate all applicable Cedar rules in priority order:   │
  │     a. Emergency deny rules (highest priority)               │
  │     b. Explicit deny rules matching action + resource        │
  │     c. Explicit allow rules matching action + resource       │
  │     d. Default effect (org-configured: fail-closed = DENY)   │
  │  6. Produce decision:                                        │
  │     {decision: ALLOW|DENY, rule_id: "...", reason: "..."}   │
  └──────────────────────────┬───────────────────────────────────┘
                             │  Structured decision (synchronous, < 10ms p99)
                             ▼
  ┌──────────────────────────────────────────────────────────────┐
  │  Tool Adapter — Decision Enforcement                         │
  │  7. Write audit log entry:                                   │
  │     {actor, action, resource, decision, rule_id, timestamp}  │
  │  8a. If ALLOW:                                               │
  │      - Permit action to proceed to external system           │
  │      - Return control to tool agent                          │
  │  8b. If DENY:                                                │
  │      - Block action: do not dispatch to external system      │
  │      - Return denial message to tool agent with reason       │
  │      - Emit policy.violation event → Orchestration Bus       │
  │        (triggers webhook notifications if configured)        │
  └──────────────────────────┬───────────────────────────────────┘
                             │
                  ALLOW ◄────┴────► DENY
                     │                │
                     ▼                ▼
               Action executed    Action blocked;
               normally           developer notified
```

**Cache staleness path:** If the policy rule cache is older than its configured TTL and the policy store is unreachable, the evaluation engine enters fail-closed mode: all requests return DENY with a `policy-cache-stale` reason code. The adapter logs the evaluation failure and surfaces a warning to the developer that LAUP connectivity is required for policy-governed actions.

### 5.4 Agent Handoff Flow

This flow describes how work is transferred from one AI agent tool to another using the Agent Handoff Packet (AHP) format.

```text
  Developer (in Source Tool, e.g., Claude Code)
        │
        │  /handoff --to=devin "Implement the auth module changes
        │                        we designed in this session"
        ▼
  ┌──────────────────────────────────────────────────────────────┐
  │  Source Tool Adapter — AHP Assembly                          │
  │  1. Adapter receives handoff command                         │
  │  2. Call adapter.package_ahp(session_context):               │
  │     {                                                        │
  │       source_tool: "claude-code",                            │
  │       target_tool: "devin",                                  │
  │       task_description: "Implement auth module changes",     │
  │       conversation_summary: [...],                           │
  │       referenced_files: ["src/auth/...", ...],               │
  │       pending_changes: [...],                                │
  │       active_skills: [...],                                  │
  │       ahp_schema_version: "1.0"                              │
  │     }                                                        │
  └──────────────────────────┬───────────────────────────────────┘
                             │  AHP (structured JSON envelope)
                             ▼
  ┌──────────────────────────────────────────────────────────────┐
  │  Memory/Context Store — Context Enrichment                   │
  │  3. AHP assembly queries Memory/Context Store:               │
  │     - Semantic search: "auth module changes" →               │
  │       retrieve top-10 relevant project-scope memories        │
  │     - Exact lookup: any session-scope entries tagged for      │
  │       handoff inclusion                                      │
  │  4. Memory entries appended to AHP context payload           │
  └──────────────────────────┬───────────────────────────────────┘
                             │  AHP enriched with memory context
                             ▼
  ┌──────────────────────────────────────────────────────────────┐
  │  Orchestration Bus — Handoff Routing                         │
  │  5. Source adapter submits AHP to Orchestration Bus          │
  │  6. Bus validates AHP schema version                         │
  │  7. Bus resolves target adapter: "devin"                     │
  │  8. Bus applies routing rules (if any operator-defined rules)│
  │  9. Bus delivers AHP to Devin adapter                        │
  │  10. Bus emits agent.handoff event to Audit Log pipeline     │
  └──────────────────────────┬───────────────────────────────────┘
                             │  AHP delivered to target adapter
                             ▼
  ┌──────────────────────────────────────────────────────────────┐
  │  Target Tool Adapter (Devin) — AHP Reception                 │
  │  11. Call adapter.receive_ahp(ahp):                          │
  │      - Translate task_description to Devin session prompt    │
  │      - Format conversation_summary for Devin context         │
  │      - Map referenced_files to Devin's file access model     │
  │      - Inject memory entries into Devin Knowledge Base       │
  │        entries (project scope, TTL: session lifetime)        │
  │      - Apply active_skills: install corresponding Devin      │
  │        Playbooks for the session                             │
  │  12. Initialize Devin session with assembled context         │
  │  13. Notify developer: handoff complete, Devin session ready │
  └──────────────────────────┬───────────────────────────────────┘
                             │
                             ▼
         Devin agent begins working with full context
         from the originating Claude Code session
```

---

## 6. Communication Patterns

This section documents the communication patterns used between LAUP components and between the platform and external systems. The choices here directly affect latency, reliability, and operational complexity; each choice is explained with its rationale.

### 6.1 Synchronous vs. Asynchronous Patterns

| Interaction                                         | Pattern        | Protocol       | Rationale                                                                 |
|-----------------------------------------------------|----------------|----------------|---------------------------------------------------------------------------|
| Developer API calls (CRUD on instructions, skills)  | Synchronous    | REST/HTTP      | Developer is waiting for confirmation; immediate feedback required        |
| Policy evaluation (per tool action)                 | Synchronous    | In-process call| p99 < 10ms requirement; any network hop would exceed latency budget       |
| Token validation (per API request)                  | Synchronous    | In-process/cache | p95 < 5ms for cache hits; blocking path on every request                |
| Instruction propagation to tool adapters            | Asynchronous push | WebSocket/SSE | Push avoids polling latency; async decouples platform from adapter health |
| Skill install propagation to tool adapters          | Asynchronous   | Orchestration Bus (Kafka/NATS) | Fan-out to multiple adapters; delivery ordering not critical  |
| Policy cache invalidation signals                   | Asynchronous   | Orchestration Bus | Delivery within 5 seconds; not in critical path                        |
| Agent Handoff Packet delivery                       | Asynchronous   | Orchestration Bus | Target tool session starts when ready; no synchronous dependency       |
| Usage event ingest (Cost Aggregator)                | Asynchronous   | Orchestration Bus | Must not add latency to LLM call path                                  |
| Memory write cross-propagation                      | Asynchronous   | Orchestration Bus | 5-second delivery window; acceptable for cross-tool sharing            |
| Audit log writes                                    | Synchronous (write-ahead) | Internal pipeline | Operations must not complete without an audit record (NFR-SEC-007) |
| Webhook delivery to external systems                | Asynchronous   | HTTPS POST     | External endpoints may be slow; must not block internal operations     |
| Health checks (MCP servers)                         | Asynchronous   | HTTP           | Periodic background operation; results reported via observability system|

### 6.2 REST vs. gRPC

**External (client-facing) APIs** use REST with OpenAPI 3.0 specifications. REST is used here because it is broadly compatible with the widest range of API clients (browsers, language SDKs, CLI tools, CI/CD systems) without requiring generated stubs, and because the throughput and latency requirements of external APIs (p95 < 200ms) are comfortably achievable with HTTP/1.1 or HTTP/2.

**Internal service-to-service communication** (where high throughput or schema evolution is a concern) uses gRPC over HTTP/2 with Protocol Buffers. Specifically, gRPC is used between the API Gateway and backend services, between the Policy Evaluation Engine and its policy store, and between the Config Sync Engine and the Orchestration Bus. gRPC offers bidirectional streaming (relevant for WebSocket-like push semantics in the sync path), lower serialization overhead than JSON, and schema-enforced contracts via .proto files.

**The Orchestration Bus** uses its own protocol (Kafka or NATS binary protocol) for internal event distribution. External subscribers (webhooks) receive JSON payloads over HTTPS.

### 6.3 File System Watch vs. Push

For file-based tool adapters (Claude Code, Gemini CLI, Aider, OpenCode), the delivery mechanism is a direct file write by the local adapter agent. The adapter does not rely on file system watching to detect changes; instead, the platform pushes changes to the adapter via its persistent WebSocket/SSE connection, and the adapter writes the file as part of the push handler. This avoids the polling latency that a pure watch-based approach would introduce and eliminates the dependency on OS-level file system event APIs (which vary across platforms).

### 6.4 Persistent Connections and Reconnection

Tool adapter local agents maintain persistent WebSocket or SSE connections to the LAUP platform. These connections are used for receiving instruction, skill, policy, and MCP updates from the platform. Connection management follows these rules:

- Adapters attempt reconnection using exponential backoff starting at 5 seconds, capping at 5 minutes
- During disconnection, the adapter operates in graceful degradation mode using its local cache
- Upon reconnection, the adapter immediately requests a full state sync to apply any missed updates
- The platform tracks connection state per adapter and per project in the session state store (Redis Cluster)

---

## 7. Technology Stack

This section documents the technology choices for each layer of the LAUP platform. Choices are expressed at the framework, protocol, and category level rather than at the specific library version level. Language-specific implementation choices are deferred to component design documents.

### 7.1 API Layer

**External REST APIs:** OpenAPI 3.0 specification, served over HTTPS with TLS 1.3. API Gateway handles routing, rate limiting, and token validation. JSON request and response bodies throughout. HAL or JSON:API response envelope conventions for paginated collections.

**Internal service APIs:** gRPC over HTTP/2 with Protocol Buffers. Service mesh (Istio or Linkerd) for mutual TLS between all internal services, service discovery, and circuit breaking.

**WebSocket / SSE:** WebSocket (RFC 6455) for bidirectional push to tool adapter local agents. SSE as a fallback for environments where WebSocket is blocked. The protocol choice is negotiated at adapter connection time.

### 7.2 Policy Engine

**Cedar** (Amazon Verified Permissions, open source). Cedar is integrated as a native library within the Policy Evaluation Engine process, not as a network service. This is required to satisfy the p99 < 10ms policy evaluation latency requirement. Cedar's policy language is structured, auditable, and formally typed, aligning with Principle 7 (standards-first) and Principle 4 (configuration as code).

Policy rules are stored in the LAUP canonical policy format (a superset of Cedar's native policy syntax) in the policy store. The Policy Evaluation Engine compiles rules to Cedar's internal representation on load and re-compiles on cache invalidation.

### 7.3 Memory Backend

**Primary:** Mem0 integration pattern, with LAUP providing a Mem0-compatible API surface. The underlying vector storage uses pgvector (PostgreSQL extension) for the managed cloud deployment or a dedicated vector database (Weaviate, Qdrant) for high-scale enterprise deployments. The vector embedding model is configurable (default: a hosted embedding service via an OpenAI-compatible API; pluggable for air-gapped deployments).

**Secondary (compatibility):** Zep-compatible API adapter for teams already using Zep's session-based memory model.

**Exact key-value store:** Redis for session-scope memories and hot-path exact lookups (p99 < 50ms requirement). Project-scope and org-scope exact lookups are served from the primary relational database with appropriate indexing.

The memory backend abstraction is defined as a pluggable interface. The platform ships with the Mem0/pgvector and Redis implementations, and the interface allows enterprise customers to substitute their own vector store or memory system.

### 7.4 Observability

**OpenTelemetry (OTEL)** for all distributed traces, metrics, and structured logs (NFR-INTER-002). All LAUP services instrument using the OTEL SDK for their implementation language. Traces propagate W3C Trace Context headers across all internal service boundaries.

**OTEL Collector:** A collector sidecar (or centralized collector tier) aggregates telemetry from all services and routes it to the configured backend. The collector backend is configurable: Jaeger or Tempo for traces, Prometheus or Mimir for metrics, Loki or OpenSearch for logs. In the cloud-managed deployment, LAUP operates the collector tier; in self-hosted deployments, the collector exports to the customer's existing observability stack.

**Custom metrics:** The Cost Aggregator emits custom OTEL metrics for usage and spend tracking. The Config Sync Engine emits propagation latency histograms. The Policy Evaluation Engine emits evaluation decision counters and latency distributions.

### 7.5 Secret Management

**Vault-pattern integration.** LAUP does not store credential values in its own data stores. Credentials are forwarded at registration time to an external secrets management system. Supported backends: HashiCorp Vault, AWS Secrets Manager, GCP Secret Manager, and Azure Key Vault.

The choice of secrets backend is configurable at the organization level (in the cloud-managed deployment, LAUP operates a shared Vault cluster with per-tenant secret namespaces; in self-hosted deployments, the customer provides their own secrets backend). The secrets integration is abstracted behind a single secrets manager interface, which the platform uses uniformly.

Secret reference IDs are tenant-scoped and generated with a minimum of 128 bits of randomness. Resolved credential values are never written to logs, API responses, or LAUP data stores (NFR-SEC-010).

### 7.6 Configuration Storage

**Primary option (cloud-managed):** Relational database (PostgreSQL) with a full version history table for each canonical object type. The version table is append-only; updates produce new rows rather than modifying existing ones. PostgreSQL's JSONB column type is used for canonical document content, with appropriate JSON Schema validation at the application layer. Cross-region replication provides RPO < 1 hour for configuration data (NFR-AVAIL-005).

**Alternative option (git-backed):** A LAUP-managed Git repository stores canonical instruction documents as files. This option provides native diff, branch, and merge semantics for instruction management, and is particularly well-suited for teams already accustomed to GitOps workflows. The git repository is the canonical store; the relational database serves as a materialized read cache. This option is under consideration in ADR DOC-209.

**Audit log storage:** Append-only distributed log (Apache Kafka or AWS Kinesis) for the ingest pipeline, with consumers writing to a time-series-optimized cold store (S3-compatible object storage with WORM settings for compliance tiers). The hot audit query tier uses a time-series database or a managed log analytics service.

### 7.7 Identity Store

A standards-compliant OAuth 2.0 authorization server (e.g., Keycloak, Auth0, or a custom implementation built on the OAuth 2.0 and OIDC specifications) backs the Identity and Auth Service. The authorization server is integrated with external IdPs via OIDC federation and SAML 2.0 proxying. User records, role assignments, and SCIM provisioning state are stored in the primary relational database, partitioned by organization.

---

## 8. Deployment Topology Options

LAUP supports three deployment topologies to accommodate the range of customer requirements, from fully managed SaaS to air-gapped enterprise deployments.

### 8.1 Option 1: Cloud-Managed (SaaS)

In the cloud-managed topology, LAUP operates both the control plane and the data plane. Customers interact with the platform entirely through the Developer CLI and Admin Web UI; they operate no LAUP infrastructure themselves. The only software installed on developer machines is the tool adapter local agents, which communicate outbound to the managed platform.

```text
  ┌─────────────────── CUSTOMER ───────────────────────────────────┐
  │                                                                │
  │  Developer machines:                                          │
  │  ┌─────────────────────────────────────────────────────────┐  │
  │  │  AI Tools (Claude Code, Cursor, etc.)                   │  │
  │  │  Tool Adapter Local Agents (lightweight sidecar)        │  │
  │  │  Local graceful degradation cache (encrypted on disk)   │  │
  │  └────────────────────────────┬────────────────────────────┘  │
  │                               │ HTTPS / WebSocket              │
  │  Admin Web UI ────────────────┤                               │
  │  Developer CLI ───────────────┘                               │
  └───────────────────────────────┼───────────────────────────────┘
                                  │
                                  ▼ (TLS 1.3)
  ┌─────────────────── LAUP CLOUD (Multi-region SaaS) ─────────────┐
  │                                                                │
  │  ┌─────────────────────────────────────────────────────────┐  │
  │  │                  API Gateway / CDN                       │  │
  │  └────────────────────────────┬────────────────────────────┘  │
  │                               │                               │
  │  ┌────────┐ ┌────────┐ ┌──────┴───┐ ┌─────────┐ ┌─────────┐  │
  │  │Config  │ │ Skill  │ │ Memory/  │ │ Policy  │ │  MCP    │  │
  │  │Sync    │ │Registry│ │ Context  │ │ Engine  │ │Registry │  │
  │  │Engine  │ │        │ │ Store    │ │ (Cedar) │ │         │  │
  │  └────────┘ └────────┘ └──────────┘ └─────────┘ └─────────┘  │
  │                                                                │
  │  ┌──────────────┐  ┌─────────────────┐  ┌───────────────────┐ │
  │  │Orchestration │  │ Identity & Auth  │  │ Cost Aggregator   │ │
  │  │Bus (Kafka)   │  │ Service          │  │                   │ │
  │  └──────────────┘  └─────────────────┘  └───────────────────┘ │
  │                                                                │
  │  ┌──────────────────────────────────────────────────────────┐  │
  │  │  Shared Infrastructure                                   │  │
  │  │  PostgreSQL (primary + replicas), Redis Cluster,        │  │
  │  │  S3-compatible object storage, OTEL Collector            │  │
  │  │  HashiCorp Vault (per-tenant namespaces)                │  │
  │  └──────────────────────────────────────────────────────────┘  │
  └────────────────────────────────────────────────────────────────┘
```

**Trade-offs:** Lowest operational burden for the customer; fastest time to value. Data residency is configurable (EU vs. US data planes). Suitable for most commercial enterprise customers.

### 8.2 Option 2: Self-Hosted (Kubernetes)

In the self-hosted topology, the enterprise operates the complete LAUP platform on their own infrastructure. LAUP provides a Helm chart and a Kubernetes operator for deployment. The enterprise operates both the control plane and the data plane within their own network.

```text
  ┌─────────── ENTERPRISE PRIVATE NETWORK ─────────────────────────────┐
  │                                                                     │
  │  Developer machines:                                               │
  │  ┌──────────────────────────────────────────────────────────────┐  │
  │  │  AI Tools + Tool Adapter Local Agents + Local Cache          │  │
  │  └────────────────────────────┬─────────────────────────────────┘  │
  │                               │ (private network)                   │
  │  ┌────────── KUBERNETES CLUSTER ─────────────────────────────────┐  │
  │  │                                                               │  │
  │  │  ┌──────────────────────────────────────────────────────┐    │  │
  │  │  │  Ingress Controller (NGINX / Envoy)                  │    │  │
  │  │  └──────────────────────┬───────────────────────────────┘    │  │
  │  │                         │                                     │  │
  │  │  ┌──────────┐ ┌─────────┴──┐ ┌──────────┐ ┌──────────────┐  │  │
  │  │  │Config    │ │Skill       │ │Memory /  │ │Policy Engine │  │  │
  │  │  │Sync Eng. │ │Registry    │ │Context   │ │(Cedar)       │  │  │
  │  │  │(N pods)  │ │(N pods)    │ │Store     │ │(N pods)      │  │  │
  │  │  └──────────┘ └────────────┘ └──────────┘ └──────────────┘  │  │
  │  │                                                               │  │
  │  │  ┌──────────┐ ┌────────────┐ ┌──────────┐ ┌──────────────┐  │  │
  │  │  │MCP       │ │Orchestr.   │ │Identity  │ │Cost          │  │  │
  │  │  │Registry  │ │Bus (Kafka) │ │& Auth    │ │Aggregator    │  │  │
  │  │  └──────────┘ └────────────┘ └──────────┘ └──────────────┘  │  │
  │  │                                                               │  │
  │  │  ┌──────────────────────────────────────────────────────┐    │  │
  │  │  │  Persistent Storage                                  │    │  │
  │  │  │  PostgreSQL (StatefulSet), Redis Cluster,            │    │  │
  │  │  │  S3-compatible (MinIO), OTEL Collector               │    │  │
  │  │  └──────────────────────────────────────────────────────┘    │  │
  │  └───────────────────────────────────────────────────────────────┘  │
  │                                                                     │
  │  Enterprise-operated:                                              │
  │  ┌──────────────────────┐  ┌──────────────────────┐               │
  │  │ HashiCorp Vault       │  │ Enterprise IdP        │               │
  │  │ (on-prem or K8s)     │  │ (Okta / AD / LDAP)   │               │
  │  └──────────────────────┘  └──────────────────────┘               │
  └─────────────────────────────────────────────────────────────────────┘
```

**Trade-offs:** Full data sovereignty; suitable for air-gapped environments (NFR-COMP-006); maximum customization. Requires Kubernetes operational expertise. Update management (LAUP platform version upgrades) is the customer's responsibility.

### 8.3 Option 3: Hybrid

In the hybrid topology, LAUP operates the control plane (policy, identity, skill registry, MCP registry, API gateway) while the customer runs the data plane (memory store, config sync engine, cost aggregator) within their own network. Sensitive data (memory entries, instruction files, usage metrics) never leaves the customer's infrastructure, but policy and identity management benefits from LAUP's managed service.

```text
  ┌─────── LAUP CONTROL PLANE (managed by LAUP) ───────────────────┐
  │                                                                 │
  │  ┌──────────────┐  ┌──────────┐  ┌──────────┐  ┌───────────┐  │
  │  │ Policy Engine│  │  Skill   │  │  MCP     │  │ Identity  │  │
  │  │ (Cedar)      │  │ Registry │  │ Registry │  │ & Auth    │  │
  │  └──────────────┘  └──────────┘  └──────────┘  └───────────┘  │
  │                                                                 │
  │  API Gateway  ←──────────── Admin Web UI                       │
  └─────────────────────────────┬───────────────────────────────────┘
                                │  Policy decisions / OIDC tokens
                                │  (encrypted, no raw data)
  ┌─────────────────────────────┼──── CUSTOMER DATA PLANE ──────────┐
  │                             │                                   │
  │  ┌──────────────────────────┘                                   │
  │  │                                                              │
  │  ┌──────────────┐  ┌──────────────┐  ┌────────────────────────┐ │
  │  │ Config Sync  │  │ Memory /     │  │  Cost Aggregator       │ │
  │  │ Engine       │  │ Context      │  │                        │ │
  │  │ (on-prem)    │  │ Store        │  │                        │ │
  │  └──────────────┘  └──────────────┘  └────────────────────────┘ │
  │                                                                  │
  │  ┌──────────────────────────────────────────────────────────┐   │
  │  │ Local Infrastructure                                     │   │
  │  │ PostgreSQL, Redis, S3-compatible, Vault                  │   │
  │  └──────────────────────────────────────────────────────────┘   │
  │                                                                  │
  │  Developer machines:                                            │
  │  ┌──────────────────────────────────────────────────────────┐   │
  │  │  AI Tools + Tool Adapter Local Agents + Local Cache      │   │
  │  └──────────────────────────────────────────────────────────┘   │
  └──────────────────────────────────────────────────────────────────┘
```

**Trade-offs:** Data sovereignty for sensitive content (memory, instructions) while retaining managed policy, identity, and marketplace services. Requires the customer to operate the data plane services (PostgreSQL, Redis, Config Sync Engine, Memory Store). Suitable for customers with strict data residency requirements who do not need full air-gapped isolation.

---

## 9. Cross-Cutting Concerns

This section documents how each of the following concerns is addressed across all LAUP components uniformly. These are not per-component design decisions; they are platform-wide behavioral contracts that all components must honor.

### 9.1 Authentication and Authorization

Every API request to any LAUP service — whether from an external client or from another internal service — must carry a valid authentication credential and pass authorization checks before any application logic executes.

**For external requests:** The API Gateway validates the bearer token on every request using the Identity and Auth Service's token validation path (p95 < 5ms for cache hits). Requests without valid tokens receive HTTP 401 with no data disclosure in the response. Following authentication, the gateway extracts the identity claims (user ID, organization, roles, scopes) and passes them as signed headers to the downstream service. The downstream service uses these headers for RBAC authorization without re-contacting the identity service.

**For internal service-to-service requests:** All internal calls use mTLS for transport authentication (provided by the service mesh). Service-level authorization is enforced via the service mesh's authorization policy: only explicitly declared service-to-service communication paths are permitted. An unrecognized service attempting to call any internal endpoint is rejected at the mesh layer.

**For tool adapter local agents:** Adapter local agents authenticate using OAuth 2.0 client credentials (M2M flow) with short-lived access tokens (1-hour TTL, rotated via refresh token rotation). The client credential for each adapter instance is provisioned at adapter installation time via the LAUP CLI.

### 9.2 Audit Logging

Audit logging is write-ahead: an operation is not considered complete until its audit log entry is durably written. This is a hard contract across all components (NFR-SEC-007). If the audit log write fails, the triggering operation fails; there is no path by which a state change can occur without an audit record.

**What is audited:** Every state mutation (create, update, delete) on any canonical object. Every authentication event (login, logout, token issuance, revocation). Every policy evaluation decision (allow and deny). Every RBAC role assignment or revocation. Every MCP server registration change. Every memory write, update, or delete. Every skill publish, install, or deprecation. Every emergency kill-switch activation or deactivation.

**Audit record structure:** All audit records share a common envelope: `{event_id, event_type, actor_id, actor_type, organization_id, project_id, timestamp_utc_ms, resource_id, resource_type, operation, diff_summary, decision, rule_id, correlation_id}`. Resource-type-specific fields are appended. Records are structured JSON.

**Tamper evidence:** Audit log entries are cryptographically chained: each entry's hash includes the hash of the previous entry in the same audit stream. Periodic integrity checks (daily minimum) verify the chain. Any modification or deletion of a historical audit record is detectable and triggers a P0 security incident.

**Retention:** Standard tier: 90 days hot, 1 year cold. Compliance tier: 90 days hot, 7 years cold (WORM object storage). Audit logs are exportable in JSON Lines and CSV formats at any time during the retention period (NFR-COMP-005).

### 9.3 Error Handling and Retry

**API error responses:** All error responses use a consistent JSON error envelope: `{error_code, message, detail, trace_id, documentation_url}`. Error codes are stable string identifiers (not HTTP status codes) so that clients can handle them programmatically. HTTP status codes are used correctly: 400 for client errors, 401 for authentication failures, 403 for authorization failures, 404 for resource not found, 409 for conflict (optimistic lock failure), 429 for rate limiting, 500 for internal server errors.

**Idempotency:** All write operations (create, update, delete) accept an optional `Idempotency-Key` header. Requests with the same idempotency key within a 24-hour window return the result of the original request rather than re-executing the operation. This enables safe retry for client-side failures.

**Retry behavior for internal async operations:** The Orchestration Bus uses at-least-once delivery semantics with consumer acknowledgment. Consumers that fail to acknowledge a message receive it again after a configurable visibility timeout. Dead-letter queues capture messages that fail delivery after a configured number of retries, triggering alerts to the platform operations team.

**Retry behavior for webhook delivery:** Exponential backoff starting at 10 seconds, maximum 5 retries over 12 hours, as required by NFR-INTER-004. Persistent delivery failures generate an alert to the platform administrator and are surfaced on the operator dashboard.

**Circuit breakers:** All outbound calls to external dependencies (identity providers, secrets management, MCP servers, webhook endpoints) pass through a circuit breaker (NFR-AVAIL-007). The circuit opens after 5 consecutive failures or a 50% error rate in a 10-second window. In the open state, calls fail fast with a degraded-mode response rather than waiting for a timeout.

### 9.4 Observability

All LAUP components emit telemetry in three signals using the OpenTelemetry SDK:

**Distributed traces:** Every inbound request creates a root span. All downstream calls (internal service calls, database queries, external API calls) are child spans within the same trace. Trace context is propagated using W3C `traceparent`/`tracestate` headers. Traces are sampled at 100% for error paths and at a configurable rate (default: 1%) for success paths. Trace data enables end-to-end request analysis, latency attribution, and dependency mapping.

**Metrics:** Each component emits a standard set of RED metrics (Rate, Errors, Duration) for all API endpoints and key internal operations, plus component-specific custom metrics (propagation latency histograms, policy evaluation decision counters, memory retrieval latency distributions, cost aggregation totals). All metrics are labeled with `organization_id`, `service`, `version`, and environment tags to support per-tenant alerting and dashboarding.

**Structured logs:** All log output is JSON-structured and includes at minimum: `timestamp`, `level`, `service`, `trace_id`, `span_id`, `message`, and any relevant resource identifiers. Log levels (DEBUG, INFO, WARN, ERROR) are configurable per service without restart. Log lines never contain secret values or full credential strings (enforced by log redaction middleware in each service's log pipeline).

**SLO alerting:** The platform monitors the following SLOs with alerting: instruction sync propagation latency (p95 < 30s), API response time (p95 < 200ms), policy evaluation latency (p99 < 10ms), memory semantic search latency (p95 < 300ms), and platform uptime (99.9%). Alerts fire when the 5-minute error budget burn rate exceeds a threshold that would exhaust the monthly budget within 1 hour.

### 9.5 Secret Handling

The following rules apply to every LAUP component without exception:

1. Credential values (API keys, passwords, tokens, certificates) are never written to any LAUP data store. They are forwarded to the secrets management system at registration time and thereafter referenced only by opaque secret reference ID.
2. Credential values are never included in API responses. If an API returns a resource that includes a credential field, the field contains the opaque reference ID, not the value.
3. Credential values are never included in log output. The logging framework in each service runs a redaction pass over all structured log fields before emission, replacing values that match common credential patterns (regex patterns for Anthropic, OpenAI, Google, GitHub, and AWS API key formats) with `[REDACTED]`.
4. Credential values are never included in audit log entries. Audit records reference secret IDs, not values.
5. Secret reference IDs are 128-bit random values, URL-safe base64-encoded, and prefixed with a type discriminator (e.g., `laup_sk_`, `laup_mcp_`) to make them recognizable and to enable targeted redaction.
6. Secret resolution (mapping a reference ID to its value) occurs only within the trust boundary of the service that needs the value, at the moment of use, via the secrets manager integration. Resolved values are held in memory only for the duration of the operation and are not cached.

### 9.6 Graceful Degradation

Every component that participates in the developer-facing path — Config Sync Engine, Policy Evaluation Engine, Skill Registry, MCP Registry, Memory/Context Store — must have a defined degraded-mode behavior that allows tool operation to continue when that component is unreachable.

**Config Sync Engine unreachable:** Tool adapters continue using the last successfully cached rendered instruction files. No instruction updates are applied during the outage. The adapter surfaces a non-blocking warning to the developer after 15 minutes (NFR-AVAIL-003).

**Policy Evaluation Engine unreachable / cache stale:** All policy evaluations default to deny (Principle 5). Tool adapters that call the policy engine receive a deny response with reason `policy-engine-unreachable`. Developers are notified that policy-governed actions are blocked until connectivity is restored.

**Skill Registry unreachable:** Installed skills continue to function using the locally cached skill definitions. Discovery and installation of new skills is unavailable during the outage. The developer CLI surfaces an error on skill install operations.

**MCP Registry unreachable:** Registered MCP servers continue operating as configured using the locally cached MCP configuration. New MCP server registrations are queued locally and submitted when connectivity is restored.

**Memory/Context Store unreachable:** Agent sessions proceed without memory retrieval. Memory writes are queued locally and submitted when connectivity is restored, with a configurable queue depth limit. The adapter notifies the developer that memory features are operating in degraded mode.

**Orchestration Bus unreachable:** Fan-out events (skill install propagation, policy cache invalidation) are queued at the producing service using a local buffer. When connectivity is restored, queued events are drained in order. Emergency kill-switch signals are handled out-of-band via a direct API call to each adapter's health endpoint, bypassing the bus to ensure reliable delivery even during bus outages.

---

## 10. Architectural Decision Summary

The following decisions have been identified during the development of this architecture as having significant long-term implications but insufficient information at this stage to resolve definitively. Each decision is captured in a dedicated Architectural Decision Record (ADR), referenced below. The table records the decision being deferred, the options under consideration, and the criteria that will drive the decision.

| Decision ID | Decision Being Deferred                                     | Options Under Consideration                                                                                   | Decision Criteria                                                                                                     | ADR Reference |
|-------------|-------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------|---------------|
| AD-01       | Canonical instruction storage backend: database vs. git-backed | (A) PostgreSQL with append-only versioning table. (B) LAUP-managed Git repository as canonical store with PostgreSQL as materialized read cache. | Developer familiarity with GitOps workflows; diff/branch/PR semantics for instruction management; operational complexity of git-backed store at scale; consistency guarantees under concurrent writes. | DOC-209       |
| AD-02       | Identity and Auth Service: build vs. integrate              | (A) Integrate Keycloak as the OAuth 2.0 / OIDC authorization server, operated by LAUP. (B) Build a custom OAuth 2.0 / OIDC server. (C) Delegate to a managed identity service (Auth0, Okta). | Operational burden; customization requirements for multi-tenant RBAC; cost at scale; enterprise SSO integration complexity; air-gapped deployment compatibility. | DOC-209       |
| AD-03       | Orchestration Bus technology: Kafka vs. NATS JetStream      | (A) Apache Kafka (Confluent or self-managed) for the event distribution backbone. (B) NATS JetStream for a lower-operational-overhead alternative. | Throughput requirements (100,000 audit events/second platform-wide); operational complexity; self-hosted deployment packaging; cross-region replication for audit log RPO < 15 minutes; ecosystem tooling. | DOC-210       |
| AD-04       | Tool Adapter deployment model: process vs. plugin vs. daemon | (A) Each adapter runs as a separate background daemon on the developer's machine. (B) Adapters are implemented as extensions or plugins within each target tool's extension framework. (C) A single unified local agent process hosts all adapters as modules. | Extension API availability and stability per tool; resource consumption on developer machine; update management complexity; graceful degradation cache architecture; cross-platform (macOS, Linux, Windows) support. | DOC-210       |
| AD-05       | Primary vector database for Memory/Context Store            | (A) pgvector (PostgreSQL extension) — consolidated with the primary relational store, lower operational overhead. (B) Weaviate — purpose-built vector database with richer query semantics. (C) Qdrant — high-performance vector search with on-disk indexing. | Semantic search latency at 1M+ entries (NFR-PERF-004: p95 < 300ms); 1TB per-organization storage (NFR-SCALE-005); operational complexity; pluggable abstraction compatibility; self-hosted deployment packaging. | DOC-211       |
| AD-06       | Skill rendering execution model: server-side vs. adapter-side | (A) Skill rendering (portable skill → native format) executes in the Skill Registry Service on the platform, with rendered output pushed to adapters. (B) Rendering executes within each tool adapter's local agent, with the portable skill schema pushed to adapters. | Impact on adapter update cadence (server-side rendering means new tool support without adapter updates); offline/graceful degradation behavior; rendering latency in the critical path of skill invocation; correctness of tool-specific rendering logic. | DOC-211       |
| AD-07       | Agent Handoff Packet versioning and backward compatibility   | (A) Strict semver with breaking changes requiring adapter version coordination. (B) Additive-only schema evolution (no breaking changes; fields are always optional). (C) Schema negotiation at handoff time (source and target adapters negotiate the highest compatible AHP version). | Ecosystem maturity; likelihood of breaking AHP schema changes in the first two years; operational complexity of schema negotiation; requirement to support mixed-version adapter deployments. | DOC-212       |
| AD-08       | Cedar policy rule storage: flat vs. hierarchical            | (A) Policy rules stored as a flat list, with org/team/project scope as a field; evaluation engine filters by scope. (B) Policy rules stored in a strict hierarchy (org → team → project), with inheritance and override semantics matching the instruction scope hierarchy. | Ease of authoring organization-wide policies; complexity of scope resolution at evaluation time; impact on the in-memory cache structure required for p99 < 10ms evaluation; alignment with the instruction scope hierarchy defined in CONF-004. | DOC-212       |

---

## 11. Component Interaction Matrix

The following table documents which LAUP components communicate with which other components, the protocol used for each interaction, the communication pattern (synchronous or asynchronous), and the nature of the coupling. This matrix serves as a reference for understanding the system's dependency graph and for identifying the blast radius of component failures.

| Calling Component             | Called Component              | Protocol                  | Pattern       | Nature of Coupling                                               |
|-------------------------------|-------------------------------|---------------------------|---------------|------------------------------------------------------------------|
| API Gateway                   | Identity & Auth Service       | gRPC                      | Synchronous   | Every inbound request; token validation on critical path         |
| API Gateway                   | Config Sync Engine            | gRPC                      | Synchronous   | Routes CRUD operations on canonical instruction documents        |
| API Gateway                   | Skill Registry Service        | gRPC                      | Synchronous   | Routes skill publish, install, search operations                 |
| API Gateway                   | Memory/Context Store          | gRPC                      | Synchronous   | Routes memory read/write/search operations                       |
| API Gateway                   | Policy Evaluation Engine      | gRPC                      | Synchronous   | Routes policy management (rule CRUD) operations                  |
| API Gateway                   | MCP Registry                  | gRPC                      | Synchronous   | Routes MCP server registration and management operations         |
| API Gateway                   | Cost Aggregator               | gRPC                      | Synchronous   | Routes budget queries and dashboard data requests                |
| Config Sync Engine            | Tool Adapter Layer (local)    | WebSocket / SSE           | Async push    | Instruction update delivery; primary sync path                   |
| Config Sync Engine            | Orchestration Bus             | Kafka / NATS              | Async publish | Emits document.updated events for downstream consumers           |
| Config Sync Engine            | Audit Log Pipeline            | Kafka / NATS              | Async (write-ahead) | Every canonical write must produce an audit record before ack |
| Config Sync Engine            | Policy Evaluation Engine      | In-process / gRPC         | Synchronous   | Validates that instruction updates are authorized                |
| Skill Registry Service        | Tool Adapter Layer (local)    | Orchestration Bus delivery | Async push   | Skill install propagation via bus fan-out                        |
| Skill Registry Service        | Orchestration Bus             | Kafka / NATS              | Async publish | Emits skill.installed, skill.deprecated events                   |
| Skill Registry Service        | Audit Log Pipeline            | Kafka / NATS              | Async (write-ahead) | Every publish, install, deprecation event                     |
| Skill Registry Service        | Cost Aggregator               | Kafka / NATS              | Async publish | Emits skill.invoked usage events                                 |
| Memory/Context Store          | Orchestration Bus             | Kafka / NATS              | Async publish | Emits memory.written events for cross-tool propagation           |
| Memory/Context Store          | Audit Log Pipeline            | Kafka / NATS              | Async (write-ahead) | Every memory write, update, delete                           |
| Memory/Context Store          | Identity & Auth Service       | gRPC                      | Synchronous   | Validates project/org membership for memory access control       |
| Policy Evaluation Engine      | Policy Rule Store (DB)        | Direct DB / gRPC          | Synchronous   | Cache population on startup and on invalidation signal           |
| Policy Evaluation Engine      | Orchestration Bus             | Kafka / NATS              | Async consume | Receives policy cache invalidation signals                       |
| Policy Evaluation Engine      | Audit Log Pipeline            | Kafka / NATS              | Async (write-ahead) | Every policy evaluation decision (allow and deny)            |
| Policy Evaluation Engine      | Tool Adapter Layer (local)    | Orchestration Bus delivery | Async push   | Emergency kill-switch state broadcast                            |
| Orchestration Bus             | Tool Adapter Layer (local)    | WebSocket / SSE           | Async push    | Delivers bus events (skill install, policy update, AHP)          |
| Orchestration Bus             | External webhook endpoints    | HTTPS POST                | Async push    | Delivers webhook notifications to customer-registered endpoints  |
| MCP Registry                  | Secrets Management (Vault)    | HTTPS / Vault API         | Synchronous   | Credential registration and opaque reference ID retrieval        |
| MCP Registry                  | Orchestration Bus             | Kafka / NATS              | Async publish | Emits MCP registration change events for adapter propagation     |
| MCP Registry                  | Audit Log Pipeline            | Kafka / NATS              | Async (write-ahead) | Every registration create, update, delete                    |
| Cost Aggregator               | Orchestration Bus             | Kafka / NATS              | Async consume | Ingests usage events from Tool Adapter Layer                     |
| Cost Aggregator               | Orchestration Bus             | Kafka / NATS              | Async publish | Emits budget threshold events for adapter notification           |
| Identity & Auth Service       | External Identity Providers   | OIDC / SAML 2.0 / HTTPS   | Synchronous   | Token introspection and SSO federation; circuit-broken           |
| Identity & Auth Service       | Audit Log Pipeline            | Kafka / NATS              | Async (write-ahead) | Authentication events, role changes, revocations             |
| Tool Adapter Layer (local)    | Config Sync Engine            | WebSocket / SSE           | Async (persistent conn) | Receives instruction updates; sends sync acknowledgments    |
| Tool Adapter Layer (local)    | Policy Evaluation Engine      | In-process (Cedar lib)    | Synchronous   | Per-action policy evaluation; p99 < 10ms requirement            |
| Tool Adapter Layer (local)    | Memory/Context Store          | REST / gRPC               | Synchronous   | Memory read/write during agent sessions                          |
| Tool Adapter Layer (local)    | Orchestration Bus             | WebSocket / SSE           | Async consume | Receives skill install, MCP update, AHP delivery events          |
| Tool Adapter Layer (local)    | Cost Aggregator               | Kafka / NATS              | Async publish | Emits usage events on each LLM API call                          |
| Tool Adapter Layer (local)    | Secrets Management (Vault)    | HTTPS / Vault API         | Synchronous   | Resolves credential values for MCP server connections            |
| Tool Adapter Layer (local)    | Target AI Tool                | File write / Extension API | Synchronous  | Delivers rendered config; intercepts actions                     |

---

*This document establishes the architectural baseline for LAUP Phase 2. All Phase 2 component design documents (DOC-202 through DOC-208) and Architectural Decision Records (DOC-209 through DOC-212) must be consistent with the principles, component boundaries, data flows, communication patterns, and cross-cutting behavioral contracts defined herein. Any proposed deviation from this baseline must be captured in an ADR with explicit analysis of the principle or contract being modified.*

---

| Document ID | DOC-201 |
|---|---|
| Version | 1.0.0 |
| Status | Draft |
| Supersedes | None |
| Superseded by | — |
| Review cycle | On any change to Phase 1 requirements or Phase 2 component designs that affects system-level structure |
