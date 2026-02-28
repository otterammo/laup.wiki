# DOC-204: Context & Memory Layer Technical Design Document

# LAUP — LLM Agent Unification Provider

| Field          | Value                                            |
|----------------|--------------------------------------------------|
| Document ID    | DOC-204                                          |
| Version        | 1.0.0                                            |
| Status         | Draft                                            |
| Date           | 2026-02-25                                       |
| Authors        | Platform Architecture Team                       |
| Audience       | Engineering, Platform Operations, Security       |
| Classification | Internal — Phase 2 Architecture                  |

---

## Table of Contents

1. [Overview](#1-overview)
2. [Memory Taxonomy](#2-memory-taxonomy)
3. [Memory Schema](#3-memory-schema)
4. [Storage Backend Design](#4-storage-backend-design)
5. [Tool Integration Protocol](#5-tool-integration-protocol)
6. [Retrieval Design](#6-retrieval-design)
7. [Memory Scope and Access Control](#7-memory-scope-and-access-control)
8. [Memory Lifecycle](#8-memory-lifecycle)
9. [Auto-Memory Extraction](#9-auto-memory-extraction)
10. [Observability](#10-observability)

---

## 1. Overview

### 1.1 The Problem: Context Silos Across the Agent Ecosystem

Every AI agent tool in use today treats memory as a private concern. The result is a fragmentation of knowledge that mirrors — and in many respects exceeds — the instruction file fragmentation described in section 2.2 of the ecosystem analysis document. Knowledge accumulated over hours of productive sessions evaporates at session boundaries, and what survives within one tool is invisible to every other tool in the developer's stack.

The nine major coding tools analyzed in `llm-agent-ecosystem.md` fall into three distinct categories when it comes to memory and context persistence:

**Tools with no persistent memory at all.** GitHub Copilot, Gemini CLI, OpenCode, Aider, and Continue.dev treat every session as a blank slate. Architectural decisions made Monday, debugging discoveries from last week, team conventions refined over months — none of it is accessible to the agent unless the developer manually reintroduces it in each new session. The knowledge exists only in the developer's head or in scattered notes outside the tool.

**Tools with partial or manually maintained persistence.** Cursor offers Notepads — reusable prompt blocks that a developer can reference via `@NotepadName` — but these are manually curated text blocks, not a dynamic memory system. The burden of deciding what to remember and keeping it current falls entirely on the developer. Windsurf's Memories feature provides genuine cross-session persistence, but it is scoped exclusively to Windsurf and is not accessible to any other tool.

**Tools with active memory systems, but isolated ones.** Claude Code's auto-memory system writes discovered facts to `~/.claude/projects/*/memory/MEMORY.md`. The first 200 lines of this file are loaded into context at each session start, and additional topic files can supplement it with detailed notes. This is a meaningfully useful system, but it is physically stored on the developer's local machine and is entirely invisible to Cursor, Aider, or any other tool. Devin maintains a semantic Knowledge Base that accumulates project knowledge across sessions, making each session more effective than the last — but that knowledge is locked inside the Devin platform and cannot benefit a session in Claude Code.

The consequence is that a developer using multiple tools simultaneously — a common pattern in a sophisticated engineering team — must either manually duplicate context across tools or accept that each tool operates in ignorance of what the others have learned. There is no mechanism by which a fact stored by Claude Code becomes available to a Cursor session, even when both tools are working on the same project.

This is not a problem of tool quality. Each tool's memory implementation is reasonable within its scope. The problem is architectural: there is no shared memory layer to which multiple tools can all contribute and from which all can read.

### 1.2 The Solution: A Unified, Persistent, Cross-Tool Memory Store

The LAUP Memory/Context Store — referred to throughout this document as the Memory Layer — is a centralized, semantically queryable memory service that all LAUP-registered tools can read from and write to. It is the canonical implementation of the Memory/Context Store component described at a high level in section 4.3 of DOC-201.

The Memory Layer's design rests on four commitments:

**Universality.** Every tool in the LAUP ecosystem — regardless of whether it natively supports memory, and regardless of how it represents memory internally — participates in the shared memory store. File-based tools like Claude Code and Aider get relevant memories injected into their native formats before each session starts. MCP-capable tools query memory as an MCP resource during live sessions. UI-driven tools like Devin receive memory exports in their expected formats.

**Cross-tool propagation.** A fact written to the Memory Layer by any one tool becomes available to all other tools operating in the same scope within five seconds of the write being acknowledged. The constraint that a fact stored by Claude Code must be readable by Cursor for the same project is an absolute requirement of this design, not an aspirational goal.

**Semantic findability.** Memories are not useful if they cannot be found at the right moment. The Memory Layer provides both exact key lookup for deterministic retrieval and vector-embedding-based semantic search for natural language queries. A tool asking "what have we decided about authentication?" should retrieve the relevant decisions regardless of how they were originally worded.

**Lifecycle awareness.** Not all memories have the same longevity. Session notes should not persist forever. Organizational architecture standards should not disappear. The Memory Layer enforces a four-level taxonomy of memory types with different persistence policies, access controls, and TTL semantics, described in Section 2.

### 1.3 Relationship to Other Documents

This document is the detailed design for the Memory/Context Store component introduced in DOC-201, Section 4.3. It operates within the architectural constraints established in that document, particularly:

- Principle 1 (Tool Continuity): tool adapters cache relevant memory locally so that session startup does not depend on a live connection to the Memory Layer.
- Principle 2 (No Tool Vendor Lock-In): the Memory Layer's canonical schema and API are tool-neutral; tool-specific formatting is handled by the Tool Adapter Layer (DOC-210).
- Principle 4 (Configuration as Code / Auditability): all memory writes are recorded in the audit log pipeline.

The Memory Layer also provides the context enrichment step in the Agent Handoff Flow described in DOC-201, Section 5.4. When an Agent Handoff Packet is assembled, the Orchestration Bus queries the Memory Layer to attach relevant project-scope memories to the packet before it is dispatched to the target tool. The Agent Working Memory type defined in Section 2.4 of this document is the direct mechanism by which that enrichment operates. The full Agent Handoff Packet protocol is specified in DOC-206.

---

## 2. Memory Taxonomy

The Memory Layer defines four distinct memory types. These types differ in their durability, scope, access model, size limits, and the actors responsible for managing them. Choosing the wrong type for a memory entry results in either premature expiration or inappropriate persistence, so the taxonomy is enforced at write time: a write request must declare its memory type, and the type determines all subsequent behavior.

### 2.1 Session Memory

Session Memory is ephemeral context generated within a single agent session and relevant only for the duration of that session. It is the lowest-durability memory type and requires the least access control overhead because it is never visible outside the session that created it.

**What belongs here.** Intermediate reasoning steps that have not yet solidified into decisions. Temporary variables and file paths referenced during a debugging workflow. Partial outputs from sub-agents that will be synthesized before session end. Any information that is specific to the current conversation thread and would be meaningless or misleading to a future session.

**Storage characteristics.** Session Memory is stored in Redis, not PostgreSQL. Redis is chosen because Redis supports automatic key expiration (TTL), provides the sub-50ms lookup latency required for hot-path access during a live session, and avoids writing ephemeral data to the durable relational store. Session Memory entries are keyed by `session_id:memory_id` for exact lookup, and are not embedded for vector search — semantic search over session-scoped entries is not supported, since the session is typically small enough to hold in an agent's context window directly.

**TTL defaults.** Session Memory expires at session end. If the session terminates abnormally (without an explicit session-close event), the Memory Layer applies a default hard expiration of 24 hours from the last write. Sessions that run for more than 24 hours (legitimate for long-horizon autonomous agents) must explicitly renew session memory entries. The renewal mechanism is a heartbeat extension: the session sends a `POST /v1/memory/sessions/{session_id}/extend` call, which resets the TTL for all active session-scope entries.

**Access control defaults.** Only the creating session may read or write its own Session Memory. No other session, tool, or user may read Session Memory entries, even with elevated permissions. This restriction is absolute and is not configurable — the design intention is that Session Memory has no sharing semantics whatsoever.

**Size limits.** A single session may hold a maximum of 2,000 Session Memory entries, each with a maximum content size of 100 KB. The aggregate Session Memory footprint per session is capped at 50 MB. These limits are enforced at write time; writes that would exceed them return a `MEM_SESSION_CAPACITY_EXCEEDED` error, and the writing tool or agent is expected to evict old entries before writing new ones.

### 2.2 Project Memory

Project Memory persists across sessions for a specific project, and is accessible to any tool or user operating on that project within LAUP. It represents the accumulated working knowledge of a project: decisions made, conventions established, discoveries that future contributors should know.

**What belongs here.** Architectural decisions and their rationale. Discovered constraints ("the payment service cannot handle concurrent requests above 50/s — we hit this in load testing on 2026-02-14"). Debugging discoveries that may recur. Agreed-upon naming conventions or file organization patterns. Notes from one agent session that future sessions should not have to re-discover.

**Storage characteristics.** Project Memory is stored in PostgreSQL with a full-text and vector embedding index. Each entry's `content` field is embedded using the configured embedding model and the resulting vector is stored in a pgvector column. This enables semantic search over project memories with cosine similarity scoring. Project Memory entries are also indexed by `tags`, `source_tool`, and `created_at` for non-semantic retrieval paths.

**TTL defaults.** Project Memory does not expire automatically unless explicitly configured. The platform-level default is no TTL (indefinite persistence), but organizations may configure a project-level default TTL of up to 365 days. Teams working on short-lived projects (feature branches, one-off analysis) may configure shorter TTLs. Individual entries may specify their own `expires_at` value at write time, overriding the project default.

For entries without an explicit `expires_at`, the Memory Layer applies a relevance decay function during retrieval (described in Section 6.5) that down-weights old entries in ranked results, even when they are not expired. This means that stale project memories become progressively less likely to surface in semantic search results without requiring active deletion.

**Access control defaults.** Any LAUP user with project contributor access may read Project Memory for their project. Writing new entries requires project contributor role. Editing or deleting an existing entry requires that the actor either be the original author or hold the project administrator role. Cross-tool sharing is unconditional: a memory entry written by Claude Code is immediately available to a Cursor session operating on the same project.

**Size limits.** A project may hold up to 100,000 Project Memory entries. Each entry may contain up to 500 KB of content. The embedding field adds a fixed overhead per entry (approximately 6 KB for a 1536-dimension float32 vector). Storage utilization is monitored by the observability pipeline (Section 10) and org admins are alerted when a project approaches 80% of its entry limit.

### 2.3 Organizational Memory

Organizational Memory is the broadest and most durable memory type. It represents shared knowledge that applies across all projects and teams in an organization: company-wide engineering standards, cross-cutting architectural patterns, regulatory constraints, institutional conventions, and any other knowledge that should inform all agent activity within the organization regardless of which project is in scope.

**What belongs here.** Company-wide API design guidelines. Standard error handling conventions. Security requirements that apply to all code the organization produces. The organization's preferred testing approach and coverage standards. Known integrations or constraints with third-party systems that all teams share. Cross-project lessons learned from incidents.

**Storage characteristics.** Organizational Memory uses the same PostgreSQL and pgvector backend as Project Memory, but is partitioned by `org_id` and served from a separate query path to avoid the Project Memory indexes being polluted by organizational entries (which often have different cardinality and retrieval patterns). Org-scope memories are cached more aggressively: because they change infrequently and are read by every session in the organization, the Memory Layer maintains a warm in-memory cache of the N most recently accessed org-scope entries (configurable N, default 500) in Redis. Cache invalidation is triggered by any write to org-scope memory.

**TTL defaults.** Organizational Memory never expires automatically. Entries persist until explicitly deleted by an authorized actor. This reflects the reality that organizational standards and conventions do not have natural expiration dates. Explicit deletion and the authorization model for deletion are described in Section 8.2.

**Access control defaults.** All LAUP users within an organization may read Organizational Memory. Writing new entries requires the `org-knowledge-curator` role or the `org-admin` role. Editing or deleting entries requires the same elevated roles. This restriction is intentional: Organizational Memory represents authoritative, curated knowledge, and allowing any contributor to write or modify it would undermine its reliability as a source of truth for all agents across the organization.

**Size limits.** An organization may hold up to 50,000 Organizational Memory entries, each with a maximum content size of 1 MB. The higher per-entry size limit reflects the fact that org-level entries often represent detailed standards documents, policy summaries, or reference materials that require more space than a typical project-level fact. Org admins are alerted at 80% of the entry limit.

### 2.4 Agent Working Memory

Agent Working Memory is a specialized memory type used to carry structured context between agents during a handoff. Unlike the other three types, Agent Working Memory is not primarily a knowledge store — it is a communication channel between a source agent and a target agent, structured to carry exactly the context the receiving agent needs to continue work seamlessly.

**What belongs here.** Agent Working Memory entries are not written by users or by the auto-extraction pipeline. They are assembled by the source tool adapter as part of the Agent Handoff Packet (AHP) assembly process described in DOC-201, Section 5.4, and in the full specification in DOC-206. The contents of an Agent Working Memory entry include: selected Project Memory entries retrieved via semantic search for the handoff task, a summary of the session conversation, the list of referenced files, pending code modifications, and any session-scope facts the source agent has flagged for inclusion. The structure of an Agent Working Memory entry is defined in DOC-206.

**Storage characteristics.** Agent Working Memory entries are stored in Redis with the AHP identifier as the key. They are not embedded or indexed for search — they are accessed exclusively by exact key lookup by the receiving tool adapter.

**TTL defaults.** Agent Working Memory expires 72 hours after the handoff is created. If the receiving tool has not consumed the handoff within 72 hours, the entry expires and the handoff must be re-initiated. This prevents handoff packets from accumulating indefinitely in the system.

**Access control defaults.** An Agent Working Memory entry is readable only by the specific target tool adapter for which it was created, identified by the `target_session_id` field in the AHP. The source session may read back its own handoff entries. No other actor may read Agent Working Memory entries.

**Size limits.** A single Agent Working Memory entry may not exceed 20 MB. This limit reflects the practical upper bound of context that a receiving agent can usefully consume at session initialization, and prevents the handoff mechanism from being used to transfer arbitrarily large data payloads between tools.

---

## 3. Memory Schema

### 3.1 Core Schema Fields

Every memory entry stored in the Memory Layer, regardless of type, conforms to the following canonical schema. This schema is the source of truth for all storage backends, all retrieval APIs, and all tool adapter memory renderers.

```text
memory_id       (string, UUID v4)
                A globally unique, immutable identifier assigned by the Memory Layer at
                write time. Clients may not specify this value; it is always server-generated.
                Format: "mem_" + UUID v4 without dashes.
                Example: "mem_7f3a9c2e1b4d5e6f7a8b9c0d1e2f3a4b"

scope           (enum: "session" | "project" | "org" | "agent_working")
                The memory type, as defined in Section 2. Determines storage backend,
                TTL policy, access control, and retrieval behavior.

scope_id        (string)
                The identifier of the scope instance this memory belongs to.
                - scope="session"        → session_id (LAUP session identifier)
                - scope="project"        → project_id (LAUP project identifier)
                - scope="org"            → org_id (LAUP organization identifier)
                - scope="agent_working"  → ahp_id (Agent Handoff Packet identifier)

content_type    (enum: "fact" | "decision" | "conversation" | "structured")
                A semantic classification of the memory content.
                - "fact"         → A discrete factual statement: a discovered property of the
                                   codebase, system, or environment.
                - "decision"     → A choice that was made: what was decided, why, and any
                                   alternatives considered.
                - "conversation" → A verbatim or summarized excerpt from an agent conversation,
                                   preserved because it contains useful context.
                - "structured"   → Machine-readable structured data (JSON) rather than prose.
                                   Used for programmatic consumption by agents and adapters.

content         (string or object)
                The actual memory content. For content_type "fact", "decision", and
                "conversation", this is a UTF-8 string (prose). For content_type
                "structured", this is a JSON object (stored as JSONB in PostgreSQL).
                Maximum size varies by scope type (see Section 2).

source_tool     (string)
                The LAUP-registered tool identifier that created this memory entry.
                Values match the canonical tool IDs used throughout the platform:
                "claude-code", "cursor", "windsurf", "gemini-cli", "github-copilot",
                "opencode", "aider", "continue-dev", "devin", or "laup-system" for
                entries created by the Memory Layer's auto-extraction pipeline.

source_session  (string)
                The LAUP session identifier of the session that created this entry.
                Used for auditability and for explicit session-scope entries.
                May be null for org-scope entries created by admin tooling rather than
                a live agent session.

created_at      (string, ISO 8601)
                Server-assigned timestamp of entry creation. Immutable after write.

updated_at      (string, ISO 8601)
                Server-assigned timestamp of the most recent content update.
                Equal to created_at for entries that have never been updated.

expires_at      (string, ISO 8601, nullable)
                The timestamp at which this entry will be automatically deleted.
                Null means no automatic expiration (applicable only for project-scope
                and org-scope entries). Session-scope entries always have a non-null
                expires_at. See Section 2 for TTL defaults per scope.

last_accessed_at (string, ISO 8601)
                Server-updated timestamp of the most recent read access to this entry.
                Updated on every retrieval, including retrieval as part of semantic search
                results. Used by the relevance decay function (Section 6.5) and by
                summarization candidates selection (Section 8.4).

tags            (array of strings)
                Free-form labels for categorization and retrieval. Tags are case-insensitive
                and indexed for exact-match filtering. An entry may have up to 20 tags;
                each tag may be up to 64 characters. Tags support namespace prefixes
                (e.g., "file:src/auth/jwt.ts", "module:auth", "type:constraint").

embedding       (array of float32, length 1536, nullable)
                The vector embedding of the content field, produced by the configured
                embedding model at write time. Used for semantic search retrieval
                (Section 6.2). Null for session-scope entries and agent_working entries,
                which do not participate in semantic search.

version         (integer)
                Optimistic concurrency version counter. Starts at 1; incremented on
                each content update. Update requests must include the current version
                to succeed; mismatched versions return HTTP 409 Conflict.

author_id       (string)
                The LAUP user ID of the human or service account responsible for creating
                this entry. For entries created by the auto-extraction pipeline, this is
                set to the session owner's user ID (the developer who ran the session).
```

### 3.2 Full Example Memory Entry

The following JSON document represents a complete, serialized memory entry of content_type "decision", stored at project scope, created by a Claude Code session.

```json
{
  "memory_id": "mem_7f3a9c2e1b4d5e6f7a8b9c0d1e2f3a4b",
  "scope": "project",
  "scope_id": "proj_acme-checkout-service",
  "content_type": "decision",
  "content": "We decided to use JWT tokens with RS256 signing rather than HS256 for the checkout service authentication layer. The primary reason is that RS256 allows the public key to be distributed to downstream services without exposing the signing secret, enabling service-to-service verification without a central token introspection endpoint. The alternative (HS256 with a shared secret) was rejected because rotating the secret would require coordinated updates across all consuming services. The private signing key is managed by HashiCorp Vault at path 'secret/checkout/jwt-signing-key'. Decided during auth redesign session on 2026-02-14 with @alice and @bob.",
  "source_tool": "claude-code",
  "source_session": "sess_c1a2b3d4e5f6a7b8c9d0e1f2a3b4c5d6",
  "created_at": "2026-02-14T15:42:11Z",
  "updated_at": "2026-02-14T15:42:11Z",
  "expires_at": null,
  "last_accessed_at": "2026-02-25T09:14:03Z",
  "tags": [
    "module:auth",
    "type:decision",
    "technology:jwt",
    "file:src/auth/token.go",
    "participants:alice",
    "participants:bob"
  ],
  "embedding": [0.0231, -0.1847, 0.0992, "...1533 additional values..."],
  "version": 1,
  "author_id": "user_alice_northam"
}
```

The following example shows a content_type "structured" entry, used to store machine-readable project metadata that agents can query programmatically:

```json
{
  "memory_id": "mem_a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6",
  "scope": "project",
  "scope_id": "proj_acme-checkout-service",
  "content_type": "structured",
  "content": {
    "schema_type": "service_dependency_map",
    "version": "1.0",
    "service": "checkout-service",
    "dependencies": [
      {
        "service": "payment-service",
        "transport": "grpc",
        "endpoint": "payment.internal:9090",
        "known_constraint": "max_concurrent_requests: 50",
        "constraint_discovered": "2026-02-14"
      },
      {
        "service": "inventory-service",
        "transport": "http",
        "endpoint": "inventory.internal:8080",
        "known_constraint": null
      }
    ]
  },
  "source_tool": "laup-system",
  "source_session": "sess_c1a2b3d4e5f6a7b8c9d0e1f2a3b4c5d6",
  "created_at": "2026-02-14T16:05:00Z",
  "updated_at": "2026-02-20T11:22:34Z",
  "expires_at": null,
  "last_accessed_at": "2026-02-25T09:14:03Z",
  "tags": [
    "type:structured",
    "schema:service_dependency_map",
    "module:infrastructure"
  ],
  "embedding": null,
  "version": 3,
  "author_id": "user_alice_northam"
}
```

Note that `embedding` is null for structured entries that represent machine-readable data not intended for natural language semantic search. The `content_type: "structured"` convention signals to the retrieval layer that this entry should only be returned via tag-based or exact-key lookup, not via semantic similarity queries.

### 3.3 Write Request Schema

Write requests to the Memory Layer do not include `memory_id`, `created_at`, `updated_at`, `last_accessed_at`, `version`, or `embedding` — these are all server-assigned. A minimal write request body contains:

```json
{
  "scope": "project",
  "scope_id": "proj_acme-checkout-service",
  "content_type": "decision",
  "content": "...",
  "source_tool": "claude-code",
  "source_session": "sess_c1a2b3d4e5f6a7b8c9d0e1f2a3b4c5d6",
  "tags": ["module:auth", "type:decision"]
}
```

The `expires_at` field may optionally be included to override the scope default TTL. The `author_id` field is derived from the authenticated actor's JWT claims by the API Gateway and is never accepted from client input.

---

## 4. Storage Backend Design

The Memory Layer uses a layered storage architecture: a hot cache tier for exact-key lookups and session-scope data, a primary durable store for project and org-scope memories with vector search capabilities, and a pluggable abstraction layer that allows enterprise customers to substitute alternative backends.

### 4.1 Architecture Overview

```text
  ┌─────────────────────────────────────────────────────────────────────────┐
  │                         MEMORY LAYER SERVICE                            │
  │                                                                         │
  │  ┌───────────────────────────────────────────────────────────────────┐  │
  │  │                    Memory API (REST / gRPC)                       │  │
  │  │  POST /v1/memory          GET /v1/memory/{id}                    │  │
  │  │  POST /v1/memory/search   DELETE /v1/memory/{id}                 │  │
  │  │  GET /v1/memory/session/{session_id}  PATCH /v1/memory/{id}      │  │
  │  └───────────────────────┬───────────────────────────────────────────┘  │
  │                          │                                              │
  │  ┌───────────────────────▼───────────────────────────────────────────┐  │
  │  │                  MemoryBackend Abstraction Layer                  │  │
  │  │                  (pluggable interface — see 4.5)                  │  │
  │  └──────┬──────────────────────────────────────────────┬────────────┘  │
  │         │                                              │               │
  │         │  (session + exact-key lookups)               │  (project/org │
  │         │                                              │   durable     │
  │  ┌──────▼────────────────────┐              ┌──────────▼──────────────┐ │
  │  │     Redis Cluster          │              │  PostgreSQL + pgvector  │ │
  │  │  ────────────────────────  │              │  ────────────────────── │ │
  │  │  Session Memory (TTL)     │              │  Project Memory         │ │
  │  │  Agent Working Memory     │              │  Organizational Memory  │ │
  │  │  Org cache (hot entries)  │              │  Version history table  │ │
  │  │  Exact-key index          │              │  Tag index (B-tree)     │ │
  │  │  p99 < 50ms               │              │  Vector index (IVFFlat) │ │
  │  └───────────────────────────┘              │  Full-text index (GIN)  │ │
  │                                             └─────────────────────────┘ │
  │                                                                         │
  │  ┌───────────────────────────────────────────────────────────────────┐  │
  │  │                 Embedding Pipeline                                │  │
  │  │  content → tokenize → embed (configurable model) → float32[]     │  │
  │  │  Async write path: embedding computed after write acknowledgment  │  │
  │  └───────────────────────────────────────────────────────────────────┘  │
  │                                                                         │
  │  ┌───────────────────────────────────────────────────────────────────┐  │
  │  │                 Alternative Backend Adapters                      │  │
  │  │  ┌──────────────────┐  ┌──────────────────┐  ┌───────────────┐   │  │
  │  │  │  Mem0 Adapter    │  │   Zep Adapter     │  │  Custom       │   │  │
  │  │  │  (Mem0 SDK       │  │   (Zep session    │  │  (implements  │   │  │
  │  │  │   compatible)    │  │    memory model)  │  │  MemoryBackend│   │  │
  │  │  └──────────────────┘  └──────────────────┘  │  interface)   │   │  │
  │  │                                               └───────────────┘   │  │
  │  └───────────────────────────────────────────────────────────────────┘  │
  └─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Primary Storage: PostgreSQL with pgvector

PostgreSQL serves as the durable primary store for all project-scope and org-scope memory entries. The choice of PostgreSQL is consistent with the broader LAUP platform storage architecture established in DOC-201, Section 7.6, which uses PostgreSQL as the primary relational store across all components.

The `pgvector` extension adds native vector storage and similarity search to PostgreSQL, eliminating the need for a separate vector database deployment. This significantly reduces operational complexity: the Memory Layer does not require teams to operate Weaviate, Qdrant, Pinecone, or any other dedicated vector store for standard deployments. All vector operations are transactionally consistent with the relational data they accompany.

The core schema for the `memories` table is:

```sql
CREATE TABLE memories (
    memory_id        TEXT PRIMARY KEY,
    scope            TEXT NOT NULL CHECK (scope IN ('project', 'org', 'agent_working')),
    scope_id         TEXT NOT NULL,
    content_type     TEXT NOT NULL CHECK (content_type IN ('fact', 'decision', 'conversation', 'structured')),
    content          TEXT,
    content_json     JSONB,
    source_tool      TEXT NOT NULL,
    source_session   TEXT,
    author_id        TEXT NOT NULL,
    created_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    expires_at       TIMESTAMPTZ,
    last_accessed_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    tags             TEXT[] NOT NULL DEFAULT '{}',
    embedding        vector(1536),
    version          INTEGER NOT NULL DEFAULT 1
);

CREATE INDEX memories_scope_scopeid ON memories (scope, scope_id);
CREATE INDEX memories_tags ON memories USING GIN (tags);
CREATE INDEX memories_created_at ON memories (scope_id, created_at DESC);
CREATE INDEX memories_embedding ON memories
    USING ivfflat (embedding vector_cosine_ops)
    WITH (lists = 100);
```

The `content` and `content_json` columns are mutually exclusive: prose entries (fact, decision, conversation) populate `content`; structured entries populate `content_json`. A check constraint enforces this.

The `embedding` column uses the `ivfflat` index type from pgvector. IVFFlat is chosen over HNSW for its lower memory footprint at the cost of slightly higher query latency; for high-scale enterprise deployments requiring sub-100ms p95 semantic search over millions of entries, the `MemoryBackend` abstraction layer (Section 4.5) allows substitution of a dedicated vector database.

**Write path.** When a memory entry is written, the API layer persists the core fields to PostgreSQL immediately and returns a write acknowledgment to the caller. The embedding computation is performed asynchronously: a background worker reads the new entry, calls the configured embedding model API, and writes the resulting vector back to the `embedding` column. The write acknowledgment is not delayed by embedding computation. Entries without embeddings are immediately available for exact-key and tag-based retrieval; they become available for semantic search when the embedding worker completes (typically within 2–5 seconds of write acknowledgment, depending on embedding model latency).

**Version history.** The Memory Layer maintains an append-only `memory_versions` table that records every content update to a memory entry:

```sql
CREATE TABLE memory_versions (
    version_id    TEXT PRIMARY KEY,
    memory_id     TEXT NOT NULL REFERENCES memories(memory_id),
    version       INTEGER NOT NULL,
    content       TEXT,
    content_json  JSONB,
    updated_at    TIMESTAMPTZ NOT NULL,
    updated_by    TEXT NOT NULL
);
```

This table is never mutated; rows are only inserted. It provides the immutable audit trail required by DOC-201's Principle 4 (Configuration as Code / Auditability), and supports the ability to restore a previous version of a memory entry if needed.

### 4.3 Cache Layer: Redis

Redis serves two roles in the Memory Layer's storage architecture: it is the primary and only store for session-scope and agent_working-scope memories, and it acts as a hot cache for frequently accessed project-scope and org-scope entries.

**Session Memory storage.** Session Memory entries are written exclusively to Redis, never to PostgreSQL. The Redis key format is `mem:session:{session_id}:{memory_id}`. TTL is set to the session's configured expiration window at write time. When the session ends, all session-scope keys for that session are purged using a Redis SCAN + DEL batch (not a single DEL, to avoid blocking the Redis event loop).

**Agent Working Memory storage.** Agent Working Memory entries are stored in Redis under `mem:ahp:{ahp_id}`, with a TTL of 72 hours. The value is the full serialized AHP context payload, not a reference to a PostgreSQL row.

**Org-scope hot cache.** The Memory Layer maintains a Redis hash at `mem:org:{org_id}:hot` containing the 500 most recently accessed org-scope memory entries. This cache is populated on first access and invalidated on any write to org-scope memory for that organization. Cache miss falls through to PostgreSQL, warms the cache, and returns the result. The warm cache ensures that the common case — reading frequently accessed org standards during session initialization — operates at Redis latency rather than PostgreSQL latency.

**Exact-key lookup index.** For project-scope entries that are frequently accessed by exact `memory_id`, the Memory Layer writes a secondary Redis key `mem:id:{memory_id}` pointing to the serialized entry. This secondary index is maintained on every write and invalidated on every update or delete. Callers who use exact-key lookup consistently (e.g., tool adapters fetching a known set of memories for session pre-loading) benefit from Redis latency on all lookups without PostgreSQL involvement.

The Redis cluster is deployed with a minimum of 3 primary nodes and 3 replicas, using Redis Cluster sharding by key hash slot. The Memory Layer uses Redis Sentinel for automatic failover rather than manual promotion, consistent with the operational requirements for the cloud-managed deployment topology in DOC-201, Section 8.1.

### 4.4 Mem0 Compatibility

Mem0 is an open-source intelligent memory layer that extracts, stores, and retrieves facts across sessions. Teams that are already using the Mem0 SDK in their agent code can migrate to LAUP's Memory Layer as the backend without changing their agent application code.

The Memory Layer exposes a Mem0-compatible API surface at `/v1/compat/mem0/`. The endpoint mapping is:

| Mem0 SDK Method          | LAUP Endpoint                          | Notes                                                               |
|--------------------------|----------------------------------------|---------------------------------------------------------------------|
| `memory.add()`           | `POST /v1/compat/mem0/memories`        | LAUP determines scope from session context; defaults to project.    |
| `memory.search()`        | `POST /v1/compat/mem0/memories/search` | Translated to LAUP hybrid semantic + recency search.                |
| `memory.get_all()`       | `GET /v1/compat/mem0/memories`         | Returns all project-scope entries for the current session's project. |
| `memory.update()`        | `PUT /v1/compat/mem0/memories/{id}`    | Translates Mem0's `data` field to LAUP's `content` field.           |
| `memory.delete()`        | `DELETE /v1/compat/mem0/memories/{id}` | Direct pass-through.                                                |

Mem0's user and agent entity model maps to LAUP's scope model as follows: Mem0's `user_id` maps to LAUP's `author_id`; Mem0's `agent_id` maps to LAUP's `source_tool`; Mem0's `run_id` maps to LAUP's `source_session`. These mappings are performed transparently by the Mem0 compatibility adapter.

Teams wishing to point the Mem0 SDK at LAUP's endpoint configure the SDK's base URL:

```python
from mem0 import MemoryClient

client = MemoryClient(
    api_key="laup-api-key",
    api_base_url="https://laup.yourdomain.com/v1/compat/mem0"
)
```

No other code changes are required.

### 4.5 Zep Compatibility

Zep is an enterprise-grade long-term memory service for LLM applications, offering semantic search over conversation history and fact extraction. Zep's session-based memory model maps naturally onto LAUP's taxonomy: Zep sessions correspond to LAUP sessions, and Zep's "facts" extracted from conversation history correspond to LAUP's `content_type: "fact"` entries.

The Memory Layer exposes a Zep-compatible API surface at `/v1/compat/zep/`. The mapping:

| Zep API Method                      | LAUP Endpoint                               | Notes                                                        |
|-------------------------------------|---------------------------------------------|--------------------------------------------------------------|
| `PUT /sessions/{session_id}`        | Maps to LAUP session registration.          | LAUP creates a LAUP session for the provided Zep session ID. |
| `POST /sessions/{session_id}/memory`| `POST /v1/memory` (scope=session)           | Zep messages stored as conversation-type session memories.   |
| `GET /sessions/{session_id}/memory` | `GET /v1/memory/session/{session_id}`       | Returns session-scope memories for the session.              |
| `GET /sessions/{session_id}/facts`  | `GET /v1/memory` (scope=project, content_type=fact, source_session=session_id) | Returns facts extracted from the session. |
| `POST /graph/search`                | `POST /v1/memory/search` (semantic mode)    | LAUP semantic search over project + org scope.               |

Zep's concept of a "knowledge graph" of entities and relationships is partially supported: structured memory entries with `content_type: "structured"` and a `schema_type` tag can represent entity-relationship data that Zep's graph model would encode. Full graph traversal semantics are not emulated; teams requiring graph-native retrieval should evaluate whether LAUP's semantic search provides adequate coverage before migrating.

### 4.6 Pluggable MemoryBackend Interface

The storage implementations described above are encapsulated behind a `MemoryBackend` interface that enterprise customers may implement to substitute alternative storage systems. This satisfies the requirement for enterprise customers to maintain data sovereignty while participating in LAUP's cross-tool memory sharing.

The interface is defined in pseudo-code:

```text
interface MemoryBackend {
    // Write a new memory entry. Returns the assigned memory_id.
    write(entry: MemoryWriteRequest): Promise<string>

    // Read a specific memory entry by ID. Returns null if not found.
    read(memory_id: string, actor_context: ActorContext): Promise<MemoryEntry | null>

    // Delete a memory entry by ID. Returns true if deleted, false if not found.
    delete(memory_id: string, actor_context: ActorContext): Promise<boolean>

    // Update the content of an existing entry (optimistic lock via version).
    update(memory_id: string, content: string | object, version: number, actor_context: ActorContext): Promise<MemoryEntry>

    // Semantic search: return up to max_results entries ranked by similarity.
    semantic_search(
        query_embedding: float32[],
        scope: Scope,
        scope_id: string,
        filters: MemoryFilter,
        max_results: number,
        actor_context: ActorContext
    ): Promise<MemorySearchResult[]>

    // Tag-based listing: return entries matching all provided tags.
    list_by_tags(
        tags: string[],
        scope: Scope,
        scope_id: string,
        pagination: PaginationParams,
        actor_context: ActorContext
    ): Promise<MemoryEntry[]>

    // List by recency: return the N most recently created or accessed entries.
    list_recent(
        scope: Scope,
        scope_id: string,
        limit: number,
        order_by: "created_at" | "last_accessed_at",
        actor_context: ActorContext
    ): Promise<MemoryEntry[]>

    // Health check for the backend.
    health(): Promise<HealthStatus>
}
```

LAUP ships two implementations: `PostgresMemoryBackend` (the primary implementation described in Section 4.2, with Redis caching as described in Section 4.3) and `RedisOnlyMemoryBackend` (for session-scope and agent_working-scope entries). Alternative implementations — for example, a `WeaviateMemoryBackend` or a `PineconeMemoryBackend` for high-scale vector deployments — can be registered in the platform configuration:

```yaml
memory:
  backend: custom
  custom_backend_class: "com.acme.laup.AcmeVectorBackend"
  custom_backend_config:
    endpoint: "https://weaviate.acme.internal:8080"
    api_key_secret_ref: "secret/laup/weaviate-api-key"
```

The `ActorContext` parameter passed to every backend method carries the authenticated actor's identity and resolved roles, enabling the backend implementation to enforce access control natively if required by the backend's own security model.

---

## 5. Tool Integration Protocol

Each tool in the LAUP ecosystem integrates with the Memory Layer through one of four protocols, determined by the tool's native architecture: file-based injection, MCP resource exposure, direct REST API calls, or UI-based export. This section specifies the exact protocol for each of the nine supported tools.

### 5.1 Protocol Overview

```text
  ┌────────────────────────────────────────────────────────────────────────────┐
  │                         MEMORY LAYER                                       │
  │                                                                            │
  │   ┌──────────────────────────────────────────────────────────────────────┐ │
  │   │              Tool Integration Gateway                                │ │
  │   │                                                                      │ │
  │   │  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐   │ │
  │   │  │  File Injection   │  │  MCP Resource    │  │  REST API        │   │ │
  │   │  │  Protocol         │  │  Protocol        │  │  Protocol        │   │ │
  │   │  │                   │  │                  │  │                  │   │ │
  │   │  │  Pre-session      │  │  Live query      │  │  Direct write    │   │ │
  │   │  │  population of    │  │  during session  │  │  and read for    │   │ │
  │   │  │  native memory    │  │  via MCP tool    │  │  API-capable     │   │ │
  │   │  │  file formats     │  │  calls           │  │  tools           │   │ │
  │   │  └──────────────────┘  └──────────────────┘  └──────────────────┘   │ │
  │   │                                                                      │ │
  │   │  ┌──────────────────────────────────────────────────────────────┐   │ │
  │   │  │                  UI Export Protocol                          │   │ │
  │   │  │     Batch export in tool-native knowledge base format        │   │ │
  │   │  └──────────────────────────────────────────────────────────────┘   │ │
  │   └──────────────────────────────────────────────────────────────────────┘ │
  └────────────────────────────────────────────────────────────────────────────┘
          │               │                │                │
          │               │                │                │
  ┌───────┴──────┐ ┌───────┴──────┐ ┌──────┴───────┐ ┌────┴──────────────┐
  │ Claude Code  │ │    Cursor    │ │  Gemini CLI  │ │      Devin        │
  │ Aider        │ │  Windsurf    │ │  OpenCode    │ │                   │
  │ OpenCode     │ │ GitHub Copilot│ │ Continue.dev│ │                   │
  └──────────────┘ └──────────────┘ └──────────────┘ └───────────────────┘
  File-based        MCP-capable       API-capable       UI-based
```

### 5.2 File-Based Tools: Claude Code, Aider, OpenCode

For tools that load their context from local files at session start, the Memory Layer uses a pre-session injection protocol. Before a new session begins for a file-based tool, the tool's local adapter agent retrieves relevant memories from the Memory Layer and populates the tool's native memory file format.

**Claude Code.** Claude Code's auto-memory system uses `~/.claude/projects/*/memory/MEMORY.md` as its primary memory file, with additional topic files in the same directory for categorized notes. The LAUP adapter for Claude Code performs the following steps at session initialization:

1. The adapter queries the Memory Layer's semantic search endpoint with the project's recent file paths and session description as the query, retrieving the top 30 project-scope and top 10 org-scope memories ranked by hybrid score (semantic + recency, as described in Section 6.4).
2. The adapter renders these memories into LAUP-enhanced `MEMORY.md` format. Org-scope entries are rendered into a dedicated `## Organization Standards` section at the top. Project-scope fact and decision entries are rendered chronologically under `## Project Knowledge`. Entries tagged by module are rendered into separate topic files (e.g., `MEMORY-auth.md`, `MEMORY-payment.md`) if more than 10 entries share a module tag.
3. The adapter writes the rendered file to `~/.claude/projects/{project_hash}/memory/MEMORY.md`, overwriting any previous version. The original content of the Claude Code-native `MEMORY.md` is preserved under a `## Claude Code Native Memory` section, immediately following the LAUP-injected sections.
4. The adapter registers a write-back hook: when Claude Code's auto-memory system appends a new fact to `MEMORY.md`, the adapter detects the write (via file system watch), parses the new content, and writes it as a new project-scope memory entry in the Memory Layer with `source_tool: "claude-code"`.

This bidirectional sync ensures that memories created by Claude Code's own auto-memory hooks flow into the shared store, and that memories created by other tools flow into Claude Code's native format.

**Aider.** Aider has no native memory file. The adapter creates a conventions file at `.laup-context/CONTEXT.md` in the project root (this path is outside Aider's default read scope and therefore does not accidentally enter the chat context). The adapter then injects this file into Aider's session via the `--read .laup-context/CONTEXT.md` flag, which Aider supports for supplementary context files. The file format is plain Markdown, with the same sectioning as the Claude Code injection. Write-back for Aider is not supported automatically (Aider does not have an auto-memory hook); users may manually flag conversation excerpts for memory via the LAUP CLI (see Section 9.3).

**OpenCode.** OpenCode supports a `--context-file` flag for injecting supplementary context into sessions. The adapter writes relevant memories to `.laup-context/CONTEXT.md` (same format as Aider) and configures OpenCode's session startup to include this file. OpenCode's TOML configuration (`~/.config/opencode/config.toml`) is updated by the adapter to include the context file path in the `session.context_files` array.

### 5.3 MCP-Capable Tools: Cursor, Windsurf, GitHub Copilot (Preview)

For tools that support MCP, the Memory Layer is exposed as an MCP resource server. This enables live, dynamic memory queries during sessions — not just pre-session injection — allowing tools to retrieve additional memories as the conversation evolves.

The Memory Layer exposes the following MCP tools through the LAUP MCP server, which is registered in the tool's MCP configuration by the LAUP MCP Registry (DOC-207):

```text
Tool: laup_memory_search
  Description: Search project and organizational memories for relevant context.
  Parameters:
    query     (string, required) — Natural language description of what to find.
    scope     (enum: "project" | "org" | "both", default: "both")
    max_results (integer, default: 10, max: 50)
    tags      (array of strings, optional) — Filter to entries with all specified tags.
  Returns: Array of memory entries with memory_id, content, content_type, source_tool,
           created_at, tags, and relevance_score.

Tool: laup_memory_write
  Description: Store a new memory entry in the project memory store.
  Parameters:
    content       (string, required) — The memory content to store.
    content_type  (enum: "fact" | "decision" | "conversation", default: "fact")
    tags          (array of strings, optional)
  Returns: memory_id of the newly created entry.

Tool: laup_memory_get
  Description: Retrieve a specific memory entry by ID.
  Parameters:
    memory_id (string, required)
  Returns: Full memory entry.
```

**Cursor.** Cursor supports MCP in its Composer agent. With the LAUP MCP server registered, Cursor's agent can call `laup_memory_search` to retrieve context about the project mid-session, and call `laup_memory_write` to store decisions as they are made. The LAUP adapter also performs pre-session injection by writing a Cursor Notepad entry named "LAUP Project Memory" with the top-20 retrieved memories; this Notepad entry is referenced as `@LAUP Project Memory` in the Cursor session system prompt, providing a static memory baseline that supplements the dynamic MCP calls.

**Windsurf.** Windsurf's Cascade agent supports MCP. The LAUP adapter registers the Memory Layer MCP server in Windsurf's MCP configuration. Because Windsurf already has its own Memories feature, the adapter must reconcile the two memory systems: Windsurf native memories continue to operate normally; the LAUP adapter subscribes to Windsurf's memory write events (via Windsurf's extension API) and mirrors new Windsurf-native memories into the LAUP Memory Layer as project-scope entries with `source_tool: "windsurf"`.

**GitHub Copilot.** GitHub Copilot's MCP support is in preview. The LAUP adapter registers the Memory Layer MCP server in the Copilot MCP configuration. The integration is limited to read access for project and org memories during Copilot sessions; Copilot does not expose a hook that would allow the adapter to capture Copilot-generated facts for write-back to the memory store.

### 5.4 API-Capable Tools: Gemini CLI, Continue.dev

These tools do not support MCP but do expose APIs or hook systems through which memory integration is possible.

**Gemini CLI.** Gemini CLI loads `GEMINI.md` from the project root and `~/.gemini/GEMINI.md` as global instructions. The LAUP adapter uses pre-session injection: it writes relevant memories to a `LAUP_MEMORY` section within `GEMINI.md` before each session. The adapter manages this section carefully — it appends the section if absent, replaces it if present, and does not touch any user-authored sections. Gemini CLI does not have a post-session hook for write-back; memories are extracted from session transcripts by the auto-extraction pipeline (Section 9.2) after the session completes.

**Continue.dev.** Continue.dev's TypeScript slash command system can be extended to interact with external APIs. The LAUP adapter installs a Continue.dev slash command definition, `/laup`, that enables direct memory operations from within a Continue.dev session:

```text
/laup search  <query>      — Search memories and display results in chat.
/laup save    <excerpt>    — Manually flag the current conversation excerpt as a memory.
/laup context              — Display the top-10 memories for the current project.
```

The slash command definition calls the LAUP Memory Layer REST API directly, using an API key stored in the LAUP adapter's local secure credential store. For pre-session injection, the adapter writes a `.continue/context/laup-memory.md` file (populated with relevant memories) and adds it to the `contextProviders` configuration in `.continue/config.json` as a file context provider.

### 5.5 UI-Based Tools: Devin

Devin's architecture is entirely UI-driven; it has no file-based configuration and no programmatic extension API beyond what its platform exposes. Memory integration with Devin operates through a periodic export mechanism.

The LAUP adapter for Devin uses Devin's Knowledge Base import API (available to enterprise Devin customers) to synchronize relevant project memories into Devin's Knowledge Base before each session. The export format is Devin's native Knowledge Base entry format:

```json
{
  "title": "[LAUP] JWT Algorithm Decision - auth module",
  "content": "We decided to use JWT tokens with RS256 signing rather than HS256...",
  "category": "Architecture Decisions",
  "tags": ["module:auth", "technology:jwt"],
  "source": "LAUP Memory Layer",
  "created_at": "2026-02-14T15:42:11Z"
}
```

Each relevant project memory is exported as a separate Knowledge Base entry. The adapter uses the same retrieval strategy as the file-based tools: top-30 project-scope and top-10 org-scope memories by hybrid score, plus any entries explicitly tagged with `tool:devin`.

Devin does not provide a write-back API for Knowledge Base entries created during a session. New knowledge generated by a Devin session is captured via the auto-extraction pipeline (Section 9), which processes Devin session transcripts (available via Devin's audit log API) after session end.

---

## 6. Retrieval Design

Finding the right memory at the right moment is as important as storing it correctly. The Memory Layer provides four retrieval modes, each optimized for a different access pattern, and a configurable relevance decay function that ensures retrieved results reflect current relevance rather than simply historical volume.

### 6.1 Exact Key Lookup

Exact key lookup retrieves a specific memory entry by its `memory_id`. This mode is used when the caller knows precisely which entry it needs — for example, a tool adapter loading a previously cached set of project memory IDs, or an agent referencing a specific decision by ID that it noted earlier in the session.

**Lookup path.** The Memory Layer checks the Redis secondary index (`mem:id:{memory_id}`) first. A Redis hit returns the entry in under 5ms. On a Redis miss, the query falls through to PostgreSQL by primary key, which is served by PostgreSQL's buffer pool for hot entries at under 15ms. Cold PostgreSQL lookups (entries not recently accessed) complete at p95 under 50ms, satisfying NFR-PERF-005 from DOC-104.

**API endpoint.** `GET /v1/memory/{memory_id}`

**Performance target.** p95 < 50ms (Redis hit path p99 < 10ms; PostgreSQL path p95 < 50ms).

### 6.2 Semantic Search

Semantic search retrieves memory entries whose content is semantically similar to a natural language query, using vector cosine similarity over the `embedding` column. This is the primary retrieval mode for agent tools that need to find memories relevant to the current task without knowing specific memory IDs or tags.

**Retrieval path.** The query string is embedded using the same model used at write time, producing a query vector. The Memory Layer executes a cosine similarity search over the pgvector index, filtered to the specified scope and scope_id. The top-K candidates are returned sorted by descending similarity score.

**API endpoint.** `POST /v1/memory/search`

```json
{
  "query": "How did we decide to handle authentication token signing?",
  "scope": "project",
  "scope_id": "proj_acme-checkout-service",
  "max_results": 10,
  "filters": {
    "content_type": ["fact", "decision"],
    "tags": ["module:auth"],
    "created_after": "2026-01-01T00:00:00Z"
  }
}
```

**Performance target.** p95 < 300ms. This budget includes embedding model API latency (typically 50–100ms for a remote embedding API) plus pgvector index scan latency. For self-hosted deployments using a local embedding model, total latency is typically under 150ms.

**Embedding model configuration.** The embedding model is configurable at the organization level. The default is a hosted embedding API (OpenAI-compatible endpoint, supporting models such as `text-embedding-3-small` or `text-embedding-3-large`). For air-gapped deployments, a locally hosted embedding model can be configured. All embeddings for entries in a given scope must use the same model; changing the embedding model for a scope requires re-embedding all existing entries (a background migration job provided by the platform).

### 6.3 Recency-Based Retrieval

Recency-based retrieval returns the N most recently created or most recently accessed memory entries for a scope, without any query vector. This mode is used for two patterns: loading a project's most recent decisions at session start (where the assumption is that the most recent knowledge is most relevant), and surfacing the most actively referenced memories (frequent accesses indicate high relevance).

**API endpoint.** `GET /v1/memory?scope=project&scope_id={id}&limit=20&order_by=created_at`

The `order_by` parameter accepts `created_at` (most recently created first) or `last_accessed_at` (most recently accessed first). Both are served from PostgreSQL using the `memories_created_at` composite index.

**Performance target.** p95 < 100ms.

### 6.4 Hybrid Retrieval

Hybrid retrieval combines semantic similarity with recency scoring into a single ranked result set. This is the default retrieval mode used by tool adapters during session initialization and by the AHP assembly step in agent handoffs.

The hybrid score for a candidate memory entry is computed as:

```text
hybrid_score = (α × cosine_similarity) + (β × recency_score) + (γ × access_frequency_score)
```

Where:

- `cosine_similarity` is the raw cosine similarity between the query embedding and the entry's embedding, in range [0, 1].
- `recency_score` is a normalized score derived from `created_at` and `last_accessed_at`, described in Section 6.5.
- `access_frequency_score` is a normalized score based on the number of accesses to the entry in the last 30 days.
- `α`, `β`, and `γ` are configurable weights (defaults: α=0.6, β=0.3, γ=0.1).

The weights are configurable per-org or per-project, allowing teams to tune the retrieval behavior. A research-oriented team working with a large codebase may want higher α (semantic similarity matters more). A team that frequently needs to recall very recent decisions may want higher β (recency matters more).

**API endpoint.** `POST /v1/memory/search` with `mode: "hybrid"` in the request body.

### 6.5 Relevance Decay

Relevance decay prevents the Memory Layer from surfacing outdated information in semantic search results. Without decay, entries written months ago for a different version of the codebase would continue to compete equally with recent, current entries. Decay applies a time-based penalty that progressively reduces the effective similarity score of entries that have not been recently created or accessed.

The decay function applied to the `recency_score` component of the hybrid score is a configurable exponential decay:

```text
recency_score = exp(-λ × days_since_last_activity)
```

Where `days_since_last_activity = max(days_since_created, days_since_last_accessed)` and `λ` is the decay rate (default: `λ = 0.01`, producing a half-life of approximately 69 days — an entry unreferenced for 69 days has its recency contribution halved; after 180 days it is approximately one-sixth of its original weight).

The decay rate is configurable per-org and per-project. Projects with rapidly evolving codebases may prefer a faster decay rate (λ = 0.02, ~35-day half-life). Projects with stable architectural foundations where decisions are long-lived may prefer a slower decay rate (λ = 0.005, ~139-day half-life). Setting λ = 0 disables decay entirely (recency score is always 1.0).

Entries that have been explicitly accessed (retrieved and used) within the last 7 days are exempted from decay entirely — frequent access is taken as a strong signal of current relevance, regardless of creation date.

### 6.6 Retrieval Context: Specifying What to Find

Tool adapters and agent applications express retrieval intent through a structured `RetrievalContext` parameter that can be attached to any search request. The `RetrievalContext` allows the caller to constrain results in ways that are semantically meaningful for the current task:

```json
{
  "query": "authentication design decisions",
  "retrieval_context": {
    "active_file_paths": [
      "src/auth/token.go",
      "src/auth/middleware.go"
    ],
    "active_modules": ["auth", "session"],
    "created_within_days": 90,
    "content_types": ["decision", "fact"],
    "exclude_sources": ["devin"]
  }
}
```

The `active_file_paths` and `active_modules` fields cause the retrieval layer to apply a soft boost to entries that have tags matching these paths or module names. This ensures that memories specifically tagged for files or modules currently in context are weighted more highly, even if their semantic similarity to the query is lower than other entries.

The `created_within_days` filter is applied as a hard cutoff: entries older than the specified window are excluded from results entirely, bypassing the decay function for use cases where the caller needs guaranteed currency of results.

---

## 7. Memory Scope and Access Control

The Memory Layer's access control model is integrated with LAUP's Identity and Auth Service (DOC-209) and enforces scope-specific access policies at every read and write operation. This section specifies the complete access control rules for each scope and address the cross-tool sharing guarantee.

### 7.1 Access Control Matrix

| Operation            | Session Memory         | Project Memory                   | Org Memory                          | Agent Working Memory                      |
|----------------------|------------------------|----------------------------------|-------------------------------------|-------------------------------------------|
| Read                 | Creating session only  | Any project contributor (read)   | Any org member                      | Target session only + source session      |
| Write (create)       | Creating session only  | Any project contributor          | `org-knowledge-curator` or `org-admin` | Source tool adapter (system)           |
| Write (update)       | Creating session only  | Author or project admin          | `org-knowledge-curator` or `org-admin` | Not permitted after AHP delivery        |
| Delete               | Creating session only  | Author or project admin          | `org-knowledge-curator` or `org-admin` | Auto-expires only                       |
| Admin delete (all)   | Not applicable         | `project-admin`                  | `org-admin`                         | Not applicable                            |

### 7.2 Session Memory Access

Session Memory access is enforced by matching the `session_id` in the JWT claim against the `scope_id` of the memory entry. The Identity and Auth Service issues session-scoped JWT tokens that embed the LAUP `session_id` as a claim. Any request to read, write, update, or delete a Session Memory entry that presents a token with a different `session_id` than the entry's `scope_id` is rejected with HTTP 403, regardless of the actor's role.

There are no role-based exceptions to session memory isolation. Even `org-admin` cannot read another session's Session Memory. This is by design: Session Memory is intended to hold intermediate working state that has not yet been reviewed or curated, and cross-session visibility would represent a potential privacy exposure.

### 7.3 Project Memory Access

Project Memory access is enforced through LAUP's RBAC model. A user or tool adapter with the `project-contributor` role on a project may read any Project Memory entry for that project, regardless of which tool created it. This is the cross-tool sharing guarantee: the fact that an entry was created by Claude Code does not restrict its readability to Claude Code sessions; Cursor, Aider, Gemini CLI, and every other registered tool operating on the same project has read access.

Write access (creating new entries) requires the `project-contributor` role. Update and delete access requires either authorship (the actor's `user_id` matches the entry's `author_id`) or the `project-admin` role.

The policy evaluation for Project Memory access is performed inline by the Memory Layer service using the same Cedar policy engine used across the rest of the platform (DOC-201, Section 4.4 and DOC-205). For the vast majority of memory read operations — where the user clearly has project access — the evaluation hits the Cedar in-process cache and completes in under 1ms, adding negligible overhead to the retrieval path.

### 7.4 Organizational Memory Access

All LAUP users within an organization have read access to the organization's Org Memory. This is an intentional design choice: Org Memory represents the organization's shared knowledge base, analogous to an internal wiki or standards library. Making it universally readable without per-user permission checks eliminates the overhead of evaluating fine-grained permissions for every org memory read — which would be expensive given that org memories are queried at every session start for every tool.

Write access is restricted to the `org-knowledge-curator` and `org-admin` roles. The `org-knowledge-curator` role is a purpose-built role introduced by the Memory Layer to enable delegated management of the organizational knowledge base without granting full administrative access. Org admins may designate any org member as a knowledge curator. This role can create, update, and delete org-scope memories but cannot modify RBAC assignments or other platform settings.

### 7.5 Cross-Tool Memory Sharing Guarantee

The cross-tool sharing guarantee states: a memory entry written to the project scope by any LAUP-registered tool must be readable by any other LAUP-registered tool operating on the same project, within 5 seconds of the write acknowledgment.

This guarantee is implemented through two mechanisms:

**Unified storage.** All project-scope memories, regardless of which tool created them, are stored in the same PostgreSQL table, partitioned by `scope_id` (project ID). There is no per-tool storage silo. A memory written by Claude Code and a memory written by Cursor with the same `scope_id` are physically co-located and equally indexed.

**Propagation notifications.** When a memory entry is written, the Memory Layer publishes a `memory.written` event to the Orchestration Bus, identified by `scope: project`, `scope_id`, and `memory_id`. All tool adapter local agents subscribed to memory events for that project receive this event within the 5-second delivery window. Adapters that use pre-session injection (file-based tools) schedule a memory refresh for the next session start; adapters that use live MCP access receive the event as a real-time notification that new context is available.

### 7.6 Privacy Considerations

Memory entries may capture content that is sensitive: proprietary code, architectural decisions that reveal security boundaries, API credentials discussed in conversation, or personally identifiable information mentioned incidentally in debugging sessions. The Memory Layer treats this risk seriously:

**No credential storage.** The auto-extraction pipeline (Section 9) includes a credential pattern filter that detects and suppresses memory entries whose content matches patterns for API keys, tokens, passwords, and other secret material. Content matching these patterns is refused at write time with a `MEM_CREDENTIAL_CONTENT_BLOCKED` error and a recommendation to use the Secrets Management system instead.

**Audit logging.** Every read access to project-scope and org-scope memories is recorded in the audit log (Section 10.1). This creates a complete audit trail of who accessed what organizational knowledge and when, satisfying GDPR Article 30 record-keeping requirements for data access logs.

**Data classification tags.** Teams may tag memory entries with a `classification:` tag (e.g., `classification:confidential`, `classification:internal`) to signal sensitivity level. The Policy Evaluation Engine can be configured with Cedar rules that restrict access to entries with specific classification tags to users with corresponding security clearance levels.

**Memory export and portability.** LAUP provides a `GET /v1/memory/export?scope=project&scope_id={id}` endpoint that returns all project memories in JSON Lines format. This endpoint is accessible to `project-admin` users and satisfies GDPR data portability requirements for memory data associated with a project's contributors.

---

## 8. Memory Lifecycle

Memory entries do not live forever unchanged. The Memory Layer manages the full lifecycle of entries from creation through expiration, deletion, summarization, and compliance-governed retention. This section specifies each phase of the lifecycle.

### 8.1 TTL Policies

The Time-to-Live policy for each scope is enforced by the Memory Layer's expiration worker, which runs on a 60-second polling interval and purges entries whose `expires_at` has passed.

| Scope           | Default TTL            | Configurable?            | Override method                                      |
|-----------------|------------------------|--------------------------|------------------------------------------------------|
| Session         | Session end (hard max: 24 hours) | TTL only; hard max is fixed | `POST /v1/memory/sessions/{id}/extend` for renewal |
| Project         | No expiration          | Yes, at project level    | Set `project.memory_default_ttl_days` (1–365) in project config |
| Org             | No expiration          | No automatic expiration  | Explicit delete only                                 |
| Agent Working   | 72 hours from creation | Not configurable         | N/A                                                  |

For project-scope entries, the TTL may be set at three granularities, applied in priority order:

1. **Entry-level `expires_at`:** An explicit expiration timestamp set on the individual entry at write time. Highest priority.
2. **Project-level default TTL:** If `project.memory_default_ttl_days` is configured, entries without an explicit `expires_at` expire on this schedule.
3. **Platform default:** No expiration.

The expiration worker deletes expired entries from both PostgreSQL and the Redis secondary index. Deletion is permanent; expired entries are not archived. If auditability of expired content is required, teams should configure a longer TTL or use the manual deletion path (Section 8.2), which writes to the audit log before deletion.

### 8.2 Explicit Deletion

Users may explicitly delete memory entries they authored, regardless of TTL status. Project admins may delete any entry within their project. Org knowledge curators and org admins may delete any org-scope entry.

**User-initiated deletion.** `DELETE /v1/memory/{memory_id}`. The actor must have deletion rights under Section 7.1. The API writes an audit log entry before deleting the record:

```json
{
  "event_type": "memory.deleted",
  "memory_id": "mem_7f3a9c2e1b4d5e6f7a8b9c0d1e2f3a4b",
  "actor_id": "user_alice_northam",
  "scope": "project",
  "scope_id": "proj_acme-checkout-service",
  "reason": "entry superseded by updated decision",
  "timestamp": "2026-02-25T14:30:00Z"
}
```

**Bulk deletion.** `DELETE /v1/memory?scope=project&scope_id={id}&tags=module:auth` deletes all entries matching the filter. Only `project-admin` may execute bulk deletion. The API requires the request to include `confirm: true` to prevent accidental deletion. A dry-run mode (`dry_run: true`) returns the count of entries that would be deleted without actually deleting them.

**Right to Erasure (GDPR Article 17).** The Memory Layer supports Right to Erasure requests via the `DELETE /v1/memory?author_id={user_id}` endpoint, available to `org-admin` only. This endpoint deletes all memory entries authored by the specified user across all scopes. The operation is irreversible and is recorded in the audit log as a `memory.erasure_requested` event.

### 8.3 Retention for Compliance

Organizations subject to data retention regulations may need to retain memory entries beyond the point where they would otherwise expire, or may need to purge them after a specific period regardless of TTL settings. The Memory Layer supports both requirements through configurable retention policies.

**Minimum retention period.** If `org.memory_minimum_retention_days` is set, the Memory Layer will not honor explicit deletion requests (Section 8.2) for entries younger than the minimum retention age, even for org-admin actors. Entries can only be soft-deleted (flagged as deleted, hidden from retrieval) during the retention period; hard deletion occurs at the retention period boundary.

**Maximum retention period.** If `org.memory_maximum_retention_days` is set, all project-scope and org-scope memory entries will be automatically purged upon reaching the maximum age, regardless of their TTL settings or explicit `expires_at`. This implements a data lifecycle policy that ensures LAUP does not hold organizational data indefinitely.

**Retention hold.** Legal hold functionality is provided via `POST /v1/admin/memory/holds`, which creates a hold that prevents deletion of entries matching a specified filter (by scope, tag, author, or time range) regardless of other lifecycle policies. Holds are managed by `org-admin` only and are used for litigation hold and regulatory investigation scenarios.

### 8.4 Memory Summarization

As a project accumulates entries over months of development, the total memory footprint may grow beyond what can be effectively injected into agent sessions (pre-session injection is typically limited to 30–50 entries to avoid overwhelming context windows). The Memory Layer provides automatic summarization to manage this growth.

**Summarization trigger.** Summarization is triggered when a project's entry count exceeds a configurable threshold (default: 1,000 entries). At that point, the summarization pipeline selects entries for consolidation using the following criteria: entries not accessed in the last 90 days, entries whose semantic similarity is above 0.85 (near-duplicates from different sessions), and entries tagged with content types that have natural grouping (e.g., multiple "fact" entries about the same module).

**Summarization process.** The selected entries are passed to an LLM summarization call via the LAUP Cost Aggregator (using the org's configured model, billed against the `laup-system` actor). The LLM produces a single consolidated entry that captures the key content of the group. The consolidated entry is written with:

```json
{
  "content_type": "fact",
  "source_tool": "laup-system",
  "tags": ["type:summarized", "summarized_entry_count:12", "original_date_range:2026-01-01/2026-02-15"],
  "content": "Summary of 12 entries about authentication module: ..."
}
```

The original entries are moved to an archive table (`memory_archive`) where they remain available for audit purposes and can be restored if needed. They are removed from the live retrieval index. The summarization operation and the list of summarized entry IDs are recorded in the audit log.

**Manual summarization.** Project admins may initiate summarization at any time via `POST /v1/memory/summarize?scope_id={project_id}`. This is useful when a project has undergone a major refactor and significant portions of its memory are no longer current.

---

## 9. Auto-Memory Extraction

The Memory Layer does not require users to manually decide what to remember. The auto-extraction pipeline analyzes agent sessions as they occur and identifies content that should be promoted to persistent memory, applying quality filters to ensure only durable, useful information is stored.

### 9.1 Claude Code Auto-Memory Integration

Claude Code has an existing auto-memory system that writes discovered facts to `~/.claude/projects/*/memory/MEMORY.md`. This represents a significant amount of already-useful machine-generated memory that the LAUP Memory Layer wants to incorporate rather than displace.

The Claude Code tool adapter installs a file system watch on the Claude Code memory file path. When Claude Code's auto-memory hooks append new content to `MEMORY.md`, the adapter:

1. Detects the new content via the file watch event.
2. Parses the appended content to extract individual fact or decision entries. Claude Code's auto-memory format uses Markdown headings and bullet points; the parser identifies discrete facts as bullet list items and decisions as sections introduced with keywords like "decided", "agreed", "convention", or "we will".
3. Runs the quality filter (Section 9.4) over each candidate entry.
4. For entries that pass the quality filter, calls `POST /v1/memory` with `source_tool: "claude-code"`, `content_type: "fact"` or `"decision"` as appropriate, and `scope: "project"` with the current project's `scope_id`.

This integration ensures that Claude Code's auto-memory output — which represents proven value for Claude Code users — is automatically shared with all other tools working on the same project.

### 9.2 Pattern-Based Extraction from Transcripts

For tools that do not have Claude Code's auto-memory hooks (Gemini CLI, Aider, Devin, GitHub Copilot, OpenCode), the Memory Layer extracts memories from session transcripts after the session ends. This extraction runs asynchronously and does not affect session performance.

The extraction pipeline uses a combination of rule-based pattern matching and LLM-assisted extraction:

**Rule-based patterns.** The following patterns are detected and automatically elevated to memory candidates:

- **Decision markers.** Phrases matching the pattern `(we decided|I'll use|let's go with|we agreed|the convention is|we should always|going forward)` followed by non-trivial content (more than 15 words). Content type: "decision".
- **Discovery markers.** Phrases matching `(discovered|found that|turns out|note that|important:|warning:|constraint:)` followed by non-trivial content. Content type: "fact".
- **Error/fix pairs.** A pattern where an error message is followed by a successful resolution, indicating a debugging discovery worth recording. Content type: "fact".

**LLM-assisted extraction.** For sessions that produce more than 500 tokens of conversation, the pipeline sends the session transcript to an LLM with the following system prompt:

```text
You are analyzing an AI agent session transcript to extract memories worth preserving
for future sessions. Extract at most 5 memories. For each memory, identify:
- The content (what was learned, decided, or discovered)
- The content type (fact, decision, or conversation)
- Suggested tags (module, file path, technology, type)

Only extract memories that represent durable, project-relevant knowledge:
- Architectural decisions and their rationale
- Discovered constraints or properties of the codebase
- Team conventions and standards
- Debugging discoveries that might recur

Do NOT extract: questions, hypotheticals, temporary workarounds explicitly noted as
temporary, user interface text, or general programming knowledge not specific to this project.
```

The LLM's output is parsed into memory candidates and passed through the quality filter.

### 9.3 Manual Memory Flagging

Users may explicitly flag any portion of a conversation as a memory using the LAUP CLI:

```text
laup memory save --content "We decided to use RS256 for JWT signing" \
                 --type decision \
                 --tags "module:auth,technology:jwt" \
                 --project proj_acme-checkout-service
```

The `laup` CLI also provides an interactive mode for post-session memory capture:

```text
laup memory review --session sess_c1a2b3d4e5f6a7b8c9d0e1f2a3b4c5d6
```

This command displays the session transcript and allows the user to highlight excerpts and classify them as memories, with the CLI handling tag suggestion and content type classification.

For tools that support MCP, users can invoke the `laup_memory_write` MCP tool directly from within a session (Section 5.3), providing the most immediate and contextually aware path for in-session memory creation.

### 9.4 Quality Filtering

The quality filter prevents low-value, ephemeral, or dangerous content from being stored as persistent memories. The filter runs on all memory candidates regardless of source (Claude Code auto-memory, pattern extraction, LLM extraction, or manual input).

**Credential detection.** Content matching any of the following patterns is rejected:

- API key patterns: `sk-[a-zA-Z0-9]{20,}`, `Bearer [a-zA-Z0-9._-]{20,}`, `ghp_[a-zA-Z0-9]{36}`
- Private key PEM blocks: `-----BEGIN (RSA |EC |OPENSSH )?PRIVATE KEY-----`
- Connection string patterns with embedded passwords: `://[^:]+:[^@]+@`
- AWS/GCP/Azure credential patterns (access key IDs, service account JSON fragments)

Rejected candidates return `MEM_CREDENTIAL_CONTENT_BLOCKED` and the extraction pipeline logs the rejection without recording the matched content in any log (to avoid inadvertently logging the secret in the rejection record).

**Ephemeral content filter.** Candidates shorter than 20 words or flagged with keywords suggesting temporary status (`temporary`, `for now`, `just this once`, `as a quick fix`, `TODO: remove`) are classified as ephemeral and not stored by the pipeline. They may still be stored via explicit manual flagging if the user deliberately overrides the filter.

**Duplicate detection.** Before writing a new entry, the extraction pipeline queries the Memory Layer with the candidate's embedding and rejects candidates with cosine similarity above 0.92 to any existing entry in the same project scope. Near-duplicate entries waste storage and create confusion during retrieval; the existing entry is preferred unless the user explicitly provides a `force: true` flag.

**Confidence threshold.** LLM-extracted candidates are scored by the extraction LLM on a 0–1 confidence scale (included in the LLM's structured output). Candidates with confidence below 0.7 are placed in a review queue rather than written directly. The review queue is surfaced to the session owner via the LAUP CLI and Admin Web UI. Users can approve, edit, or reject queued candidates. The review queue is optional and off by default; organizations that want higher-quality curation may enable it.

---

## 10. Observability

The Memory Layer emits metrics, traces, and audit events to the LAUP observability pipeline (OTEL Collector, described in DOC-201, Section 7.4). This section specifies the metrics, traces, and audit events produced by the Memory Layer and their intended use.

### 10.1 Audit Events

All state-mutating operations on memory entries are recorded in the LAUP audit log pipeline before the operation is acknowledged to the caller (write-ahead audit logging, consistent with DOC-201's Principle 4). The following events are produced:

| Event Type                  | Trigger                                    | Fields Recorded                                                    |
|-----------------------------|--------------------------------------------|--------------------------------------------------------------------|
| `memory.written`            | New memory entry created                   | memory_id, scope, scope_id, content_type, source_tool, actor_id, session_id, tags, timestamp |
| `memory.updated`            | Memory entry content updated               | memory_id, scope, scope_id, actor_id, previous_version, new_version, timestamp |
| `memory.deleted`            | Memory entry deleted (explicit)            | memory_id, scope, scope_id, actor_id, reason (if provided), timestamp |
| `memory.expired`            | Memory entry deleted by TTL expiration     | memory_id, scope, scope_id, expired_at, timestamp                  |
| `memory.accessed`           | Memory entry read (sampled at 10%)         | memory_id, scope, scope_id, actor_id, source_tool, retrieval_mode, timestamp |
| `memory.search`             | Semantic or hybrid search executed         | scope, scope_id, actor_id, mode, result_count, relevance_scores_p50_p95, latency_ms, timestamp |
| `memory.extraction.created` | Auto-extraction writes a new memory        | memory_id, source_session, extraction_method (pattern/llm/claude-native), confidence, timestamp |
| `memory.extraction.rejected`| Auto-extraction candidate rejected         | reason (credential/ephemeral/duplicate/below_confidence), source_session, timestamp |
| `memory.summarization`      | Summarization job runs                     | project_id, entries_summarized, summary_memory_id, actor_id, timestamp |
| `memory.erasure_requested`  | GDPR erasure request executed              | author_id, entries_deleted, actor_id (requester), timestamp        |

Note: `memory.accessed` events are sampled at 10% to reduce audit log volume. The sample rate is configurable. Access events for sensitive entries (tagged `classification:confidential`) are always recorded at 100% sample rate.

### 10.2 Metrics

The following OTEL metrics are emitted by the Memory Layer service. All histograms use the standard OTEL latency bucket boundaries unless noted otherwise.

**Latency histograms:**

| Metric Name                              | Type      | Description                                                    |
|------------------------------------------|-----------|----------------------------------------------------------------|
| `laup_memory_write_duration_ms`          | Histogram | Write operation latency, from API receipt to write acknowledgment. Labeled by `scope`. |
| `laup_memory_read_duration_ms`           | Histogram | Exact-key read latency. Labeled by `scope`, `cache_hit` (boolean). |
| `laup_memory_search_duration_ms`         | Histogram | Semantic and hybrid search total latency, from API receipt to result return. Labeled by `mode`, `scope`. |
| `laup_memory_embedding_duration_ms`      | Histogram | Embedding computation latency per entry. Labeled by `embedding_model`. |
| `laup_memory_extraction_duration_ms`     | Histogram | Auto-extraction pipeline latency per session. Labeled by `extraction_method`. |

**Cache metrics:**

| Metric Name                              | Type    | Description                                                       |
|------------------------------------------|---------|-------------------------------------------------------------------|
| `laup_memory_cache_hit_total`            | Counter | Count of Redis cache hits on the exact-key lookup path.           |
| `laup_memory_cache_miss_total`           | Counter | Count of Redis cache misses falling through to PostgreSQL.        |
| `laup_memory_cache_hit_rate`             | Gauge   | Rolling 5-minute cache hit rate (cache_hits / total_lookups).     |

**Volume metrics:**

| Metric Name                              | Type  | Description                                                          |
|------------------------------------------|-------|----------------------------------------------------------------------|
| `laup_memory_entry_count`                | Gauge | Current count of memory entries by `scope` and `scope_id`. Sampled every 60 seconds. |
| `laup_memory_storage_bytes`              | Gauge | Storage utilization in bytes per `scope_id`. Includes embedding storage. |
| `laup_memory_entry_count_percent_of_limit` | Gauge | Entry count as a percentage of the scope-level limit. Alert threshold: 80%. |

**Retrieval quality metrics:**

| Metric Name                                | Type      | Description                                                     |
|--------------------------------------------|-----------|------------------------------------------------------------------|
| `laup_memory_search_relevance_score_p50`   | Gauge     | Median top-result relevance score across all searches in the last 5 minutes. Sampled at 5% of search requests. |
| `laup_memory_search_relevance_score_p95`   | Gauge     | 95th percentile top-result relevance score. Sampled at 5%.      |
| `laup_memory_search_zero_result_rate`      | Gauge     | Fraction of search requests returning zero results. High values indicate poor memory coverage or over-restrictive filters. |

**Extraction quality metrics:**

| Metric Name                                  | Type    | Description                                                   |
|----------------------------------------------|---------|---------------------------------------------------------------|
| `laup_memory_extraction_accept_rate`         | Gauge   | Fraction of auto-extracted candidates accepted (not rejected by quality filter). |
| `laup_memory_extraction_credential_block_total` | Counter | Count of write attempts blocked due to credential content detection. |
| `laup_memory_extraction_review_queue_depth`  | Gauge   | Current number of entries awaiting human review in the extraction review queue. |

### 10.3 Distributed Traces

All Memory Layer API operations emit OpenTelemetry traces with the following span attributes. Traces propagate the W3C `traceparent` header to/from all downstream calls (PostgreSQL, Redis, embedding model API, Orchestration Bus).

Top-level spans are created for every API request and carry:

- `laup.component`: `"memory-layer"`
- `laup.memory.scope`: the request scope
- `laup.memory.scope_id`: the scope ID (anonymized in traces exported to external collectors, unless the operator opts in to full scope ID tracing)
- `laup.memory.operation`: `"write"` | `"read"` | `"search"` | `"delete"` | `"search.semantic"` | `"search.hybrid"`

Child spans are created for each downstream operation:

- `"postgres.query"` for PostgreSQL reads and writes (with `db.statement` attribute sanitized to remove content values)
- `"redis.command"` for Redis operations
- `"embedding.compute"` for embedding model API calls (with `laup.embedding.model` attribute)
- `"bus.publish"` for Orchestration Bus event publications

### 10.4 Alerting Recommendations

The following alerting rules are recommended for platform operations teams:

| Alert                                | Condition                                                    | Severity | Runbook     |
|--------------------------------------|--------------------------------------------------------------|----------|-------------|
| Write latency elevated               | p95 `laup_memory_write_duration_ms` > 500ms for 5 minutes   | Warning  | See ops docs |
| Semantic search latency elevated     | p95 `laup_memory_search_duration_ms` > 1000ms for 5 minutes | Warning  | See ops docs |
| Cache hit rate degraded              | `laup_memory_cache_hit_rate` < 0.6 for 10 minutes           | Warning  | Check Redis cluster health |
| Storage limit approaching            | `laup_memory_entry_count_percent_of_limit` > 0.8            | Warning  | Trigger summarization or raise limit |
| Credential block rate elevated       | `laup_memory_extraction_credential_block_total` rate > 5/min | Critical | Investigate potential credential leakage in agent sessions |
| Zero result rate elevated            | `laup_memory_search_zero_result_rate` > 0.3 for 30 minutes  | Info     | Review memory coverage for affected projects |
| Review queue backed up               | `laup_memory_extraction_review_queue_depth` > 100            | Warning  | Notify session owners to review queued memories |

---

*This document is the authoritative design specification for the LAUP Memory/Context Store. All implementation work on the Memory Layer must be consistent with this specification. Changes to this specification require an Architecture Decision Record (ADR) and approval from the Platform Architecture Team.*

*Related documents: DOC-201 (System Architecture), DOC-205 (Policy Evaluation Engine), DOC-206 (Agent Handoff Protocol), DOC-209 (Identity and Auth ADR), DOC-210 (Tool Adapter Layer ADR).*
