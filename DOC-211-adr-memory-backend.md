# DOC-211 — ADR: Memory Backend Architecture

| Field       | Value                                      |
|-------------|--------------------------------------------|
| **ID**      | DOC-211                                    |
| **Title**   | Memory Backend Architecture                |
| **Status**  | Proposed                                   |
| **Date**    | 2026-02-25                                 |
| **Authors** | LAUP Platform Team                         |
| **Related** | DOC-204 (Memory Layer Design), DOC-304 (Embedding Strategy), DOC-104 (Data Residency NFRs) |

---

## Table of Contents

1. [Context](#1-context)
2. [Decision Drivers](#2-decision-drivers)
3. [Options Considered](#3-options-considered)
4. [Comparison Summary](#4-comparison-summary)
5. [Decision](#5-decision)
6. [Consequences](#6-consequences)
7. [Implementation Notes](#7-implementation-notes)
8. [References](#8-references)

---

## 1. Context

LAUP (LLM Agent Unification Provider) is being built to solve the cross-tool fragmentation problem documented in the LLM Agent Ecosystem survey (February 2026). One of the four unsolved gaps identified in that survey is the absence of a shared, cross-tool memory layer: knowledge accumulated while working in Claude Code does not flow into Windsurf, Devin's Knowledge Base is invisible to Cursor Notepads, and every tool treats sessions as episodic silos.

LAUP's Phase 2 architecture introduces a **Memory Layer** as a first-class platform component. This ADR records the decision about which storage technology and integration approach should underpin that layer.

### 1.1 Memory Layer Requirements

The following requirements were established in DOC-204 (Memory Layer Design) and confirmed by stakeholder review.

**Scope Model**

LAUP must support three distinct memory scopes, each with different lifecycle and access semantics:

| Scope          | Lifecycle                     | Access              | Example Contents                              |
|----------------|-------------------------------|---------------------|-----------------------------------------------|
| `session`      | Ephemeral; expires at session end | Current agent only  | In-progress reasoning, scratch notes          |
| `project`      | Persists indefinitely         | All agents on project | Architectural decisions, coding conventions, debugging discoveries |
| `organization` | Persists indefinitely         | All agents in org   | Shared standards, compliance rules, approved libraries |

**Performance Requirements**

| Operation         | Target (p95) | Notes                                                    |
|-------------------|-------------|----------------------------------------------------------|
| Semantic search   | < 300 ms    | Approximate nearest-neighbor over embedding vectors      |
| Exact key lookup  | < 50 ms     | Retrieve a specific memory record by ID or stable key    |

**Scale Requirements**

- Must handle 1 TB+ of memory data per organization without query performance degradation.
- Must support tens of millions of memory records within a single organization scope.
- Horizontal scaling must be achievable without architectural re-work.

**Integration Requirements**

The memory layer must interoperate with the existing memory mechanisms already in use by the tools LAUP unifies:

- **Claude Code** `MEMORY.md` pattern — facts written to `~/.claude/projects/*/memory/MEMORY.md` and loaded at session start
- **Windsurf Memories** — cross-session persistence feature that stores and retrieves facts between sessions
- **Devin Knowledge Base** — semantic, project-level knowledge store updated through the Devin UI

LAUP does not replace these tool-native mechanisms. It reads from and writes to them via adapters, while providing its own unified store as the authoritative cross-tool record.

**Data Residency and Compliance Requirements**

- GDPR compliance is mandatory: data belonging to EU-resident users or EU-based organizations must remain within EU infrastructure boundaries at rest and in transit.
- Enterprise deployments must be self-hostable with no mandatory dependency on any external SaaS service.
- Data residency must be enforceable at the scope level (an organization configured for EU residency must not have any memory data leave EU infrastructure).

**Positioning Statement**

LAUP's novel contribution is the **cross-tool integration layer** — the adapters, sync protocols, scope model, and access control rules that unify otherwise-siloed tool memories. LAUP is not building a new vector database. The storage backend is infrastructure; the intelligence is in the integration.

---

## 2. Decision Drivers

The following drivers are listed in descending order of weight for this decision.

| # | Driver                         | Rationale                                                                                                          |
|---|--------------------------------|--------------------------------------------------------------------------------------------------------------------|
| 1 | Data residency control         | GDPR and enterprise self-hosting requirements are non-negotiable. Any option that cannot be fully self-hosted is disqualified from being the default. |
| 2 | Operational complexity         | LAUP is a platform team, not a database company. Adding operational complexity multiplies the burden on early adopters and slows deployment. |
| 3 | Integration ease               | The faster LAUP can expose a working memory API to its adapter layer, the sooner tool integrations can be completed. |
| 4 | Retrieval quality              | Semantic search relevance is a user-visible quality signal. Poor retrieval breaks the core value proposition.        |
| 5 | Performance at scale           | 1 TB+ per organization is a hard requirement. Options that degrade at this scale need remediation plans.            |
| 6 | Open source license compatibility | LAUP must be distributable without commercial license obligations from its dependencies by default.               |
| 7 | Maturity and community support | Underpinning production infrastructure on an immature project increases maintenance risk.                           |

---

## 3. Options Considered

### Option A: Integrate Mem0

Mem0 is a purpose-built intelligent memory layer for LLM applications. It extracts facts from conversations, stores them with associated embeddings, and surfaces them through semantic and key-based retrieval APIs. It is available as a managed cloud service and as a self-hosted open source deployment.

**How it would work in LAUP:**
LAUP's Memory Service calls the Mem0 REST API or SDK. LAUP is responsible for enforcing scope semantics (session/project/org) and access control on top of Mem0's fact store. Mem0 handles embedding, deduplication, and retrieval internally.

**Capabilities provided out of the box:**

- Automatic memory extraction from conversation history
- Semantic retrieval (cosine similarity over stored embeddings)
- Exact key lookup by memory ID
- Memory update and delete
- Python SDK and Node.js SDK
- Self-hostable under Apache 2.0 license

**Strengths:**

- Purpose-built for the exact use case LAUP needs — no impedance mismatch
- Memory extraction logic (converting raw conversation to structured facts) is handled by Mem0, saving significant engineering effort
- Actively maintained with growing community traction in early 2026
- Open source license (Apache 2.0) is compatible with LAUP distribution

**Weaknesses:**

- Introduces an external service dependency that operators must deploy and manage
- Self-hosting Mem0 requires running additional infrastructure (Mem0 server, its backing vector store, its embedding pipeline) beyond what LAUP already needs
- Enterprise features (RBAC, audit logs, advanced data residency controls) are concentrated in the commercial edition; the open source edition has a narrower feature set
- LAUP's scope model (session/project/org) does not map directly to Mem0's user/agent scoping model; LAUP would need a mapping layer

---

### Option B: Integrate Zep

Zep is a long-term memory service for LLM applications with a focus on enterprise readiness. It stores conversation history, extracts entities and facts, and enables semantic retrieval. It is available as Zep Cloud and as an open source self-hosted deployment.

**How it would work in LAUP:**
Identical to Option A in structure — LAUP calls the Zep API; LAUP handles scope enforcement and access control on top.

**Capabilities provided out of the box:**

- Session-scoped memory with conversation threading
- Semantic retrieval over stored facts and conversation history
- Temporal reasoning (recency-weighted retrieval)
- Entity extraction and fact summarization
- TypeScript and Python SDKs
- Self-hostable under Apache 2.0 license

**Strengths:**

- Enterprise-grade positioning with strong TypeScript SDK support
- Temporal reasoning and recency weighting can improve retrieval relevance in long-lived project memories
- Active development and strong investor backing as of 2026

**Weaknesses:**

- Zep's data model is session-centric: memories are anchored to a `session_id`. LAUP's `project` and `organization` scopes do not map cleanly to Zep sessions; a synthetic session-per-scope workaround would be fragile
- Self-hosting Zep requires additional infrastructure investment comparable to Option A
- Enterprise features (multi-tenancy, RBAC, data residency controls) are in Zep Cloud rather than the open source edition
- Less community momentum than Mem0 as of the decision date

---

### Option C: Build on pgvector (PostgreSQL)

PostgreSQL with the `pgvector` extension provides vector storage (for semantic search) alongside standard relational storage (for metadata, scoping, and key-based lookup). LAUP's platform already requires PostgreSQL for relational data (users, organizations, projects, access control records). Adding `pgvector` extends the existing database rather than adding a new service.

**How it would work in LAUP:**
LAUP's Memory Service writes directly to a `memories` table in PostgreSQL. The service generates embeddings using a configurable embedding model (OpenAI API or self-hosted `nomic-embed-text`). Retrieval uses pgvector's `<=>` cosine distance operator with HNSW indexing.

**Capabilities provided out of the box (from PostgreSQL + pgvector):**

- Vector storage and approximate nearest-neighbor search (HNSW, IVFFlat indexes)
- Standard SQL for exact key lookup, filtering by scope, range queries on timestamps
- JSONB for flexible metadata storage without schema migrations for each new attribute
- Row-level security for data residency and access control enforcement
- Mature replication, backup, and high-availability ecosystem
- No additional license cost; fully self-hostable

**Capabilities NOT provided (LAUP must build):**

- Memory extraction logic (converting raw conversation or tool output into discrete memory records)
- Embedding generation pipeline and embedding model lifecycle management
- Memory deduplication and conflict resolution
- Memory summarization for large scopes

**Strengths:**

- No new service dependencies for operators already running PostgreSQL (which LAUP requires for all other platform data)
- Excellent operational maturity — PostgreSQL is the most widely operated open source database in the enterprise
- True self-hosting with strong data residency controls at the infrastructure level
- pgvector performance at moderate scale (tens of millions of vectors, sub-100 GB) is competitive with specialized vector databases
- Single database for all platform data simplifies backups, monitoring, and disaster recovery

**Weaknesses:**

- LAUP must implement memory extraction, summarization, and deduplication logic that Mem0 and Zep provide out of the box — a significant engineering investment
- pgvector performance at extreme scale (billions of vectors, TB-range) requires more careful tuning (index parameters, partitioning) than a purpose-built vector database
- Embedding model selection and update strategy becomes an ongoing LAUP responsibility; stale embeddings degrade retrieval quality over time

---

### Option D: Hybrid — pgvector as Default with Mem0 and Zep as Optional Backends

LAUP ships with pgvector as the default and mandatory-available storage backend. The Memory Service is built around a `MemoryBackend` interface (described in Section 7). Mem0 and Zep are implemented as optional adapter backends behind the same interface.

**How it would work in LAUP:**

```text
┌─────────────────────────────────────────────────────┐
│                  LAUP Memory Service                │
│                                                     │
│  ┌─────────────────────────────────────────────┐   │
│  │           MemoryBackend Interface            │   │
│  │  store / retrieve_semantic / retrieve_by_id  │   │
│  │  delete / update / list                      │   │
│  └──────┬──────────────────┬──────────┬────────┘   │
│         │                  │          │             │
│  ┌──────▼───┐    ┌─────────▼──┐  ┌───▼──────┐     │
│  │ pgvector │    │    Mem0    │  │   Zep    │     │
│  │ (default)│    │  (adapter) │  │ (adapter)│     │
│  └──────────┘    └────────────┘  └──────────┘     │
└─────────────────────────────────────────────────────┘
          │
  ┌───────▼───────┐
  │  Redis Cache  │  ← exact key lookup caching (< 50 ms p95)
  └───────────────┘
```

The backend is selected via a configuration field on the Organization record (`memory_backend: pgvector | mem0 | zep`). Enterprise customers that already operate a Mem0 or Zep deployment can configure LAUP to route memory operations to it. All other customers use pgvector.

**Strengths:**

- Combines the operational simplicity of pgvector (no new services for most deployments) with compatibility for customers who already run Mem0 or Zep
- `MemoryBackend` interface is part of LAUP's plugin architecture, so third-party backends (Pinecone, Weaviate, Chroma, Qdrant) can be contributed without forking LAUP
- No mandatory external dependency; LAUP remains fully self-hostable by default
- Data residency is enforced at the pgvector level (database server location) for default deployments, and delegated to the customer's own Mem0/Zep deployment for adapter deployments

**Weaknesses:**

- LAUP must maintain and test multiple backend adapter implementations, increasing the ongoing testing surface
- The memory extraction, deduplication, and summarization logic that LAUP must build for the pgvector backend also needs to be tested against Mem0 and Zep adapters to ensure semantic equivalence of results
- Slightly more complex initial architecture than Option C

---

## 4. Comparison Summary

### 4.1 Capability Comparison

| Criterion                          | Option A (Mem0)       | Option B (Zep)        | Option C (pgvector)   | Option D (Hybrid)     |
|------------------------------------|-----------------------|-----------------------|-----------------------|-----------------------|
| Self-hostable (no SaaS dependency) | Yes (but adds service)| Yes (but adds service)| Yes (extends existing DB) | Yes (pgvector default) |
| LAUP scope model fit               | Partial (needs mapping) | Poor (session-centric) | Full (LAUP controls schema) | Full (pgvector default) |
| Memory extraction built-in         | Yes                   | Yes                   | No — LAUP builds      | No — LAUP builds      |
| Semantic search quality            | High                  | High                  | Competitive           | Competitive           |
| Exact key lookup < 50 ms p95       | Yes (with infra tuning) | Yes (with infra tuning) | Yes (PostgreSQL B-tree + Redis) | Yes (Redis cache layer) |
| 1 TB+ scale                        | Requires Mem0 infra tuning | Requires Zep infra tuning | Requires pgvector tuning + partitioning | Same as pgvector |
| Operational complexity (default)   | High (new service)    | High (new service)    | Low (extends existing DB) | Low (default = pgvector) |
| Open source license                | Apache 2.0            | Apache 2.0            | PostgreSQL License    | Mixed (all compatible) |
| Enterprise feature maturity        | Commercial edition    | Commercial edition    | Fully open            | Depends on backend    |
| Customer flexibility               | Low                   | Low                   | Low                   | High                  |
| Data residency enforcement         | Depends on deployment | Depends on deployment | Database server location | Backend-dependent     |

### 4.2 Decision Driver Scorecard

Scores: 3 = strong fit, 2 = acceptable, 1 = weak fit, 0 = disqualified.

| Decision Driver              | Weight | Option A (Mem0) | Option B (Zep) | Option C (pgvector) | Option D (Hybrid) |
|------------------------------|--------|-----------------|----------------|---------------------|-------------------|
| Data residency control       | 5      | 2 (10)          | 2 (10)         | 3 (15)              | 3 (15)            |
| Operational complexity       | 4      | 1 (4)           | 1 (4)          | 3 (12)              | 3 (12)            |
| Integration ease             | 3      | 3 (9)           | 2 (6)          | 2 (6)               | 2 (6)             |
| Retrieval quality            | 3      | 3 (9)           | 3 (9)          | 2 (6)               | 2 (6)             |
| Performance at scale         | 3      | 2 (6)           | 2 (6)          | 2 (6)               | 2 (6)             |
| OSS license compatibility    | 2      | 3 (6)           | 3 (6)          | 3 (6)               | 3 (6)             |
| Maturity and community       | 2      | 2 (4)           | 2 (4)          | 3 (6)               | 3 (6)             |
| **Weighted Total**           |        | **48**          | **45**         | **57**              | **57**            |
| Customer flexibility bonus   |        | 0               | 0              | 0                   | +5                |
| **Adjusted Total**           |        | **48**          | **45**         | **57**              | **62**            |

Option D (Hybrid) and Option C (pgvector-only) score equivalently on the primary drivers. Option D is preferred because it adds customer flexibility with no change to the default deployment footprint, while enabling enterprises that already operate Mem0 or Zep to use LAUP without abandoning their existing investment.

---

## 5. Decision

**Decision: Option D — Hybrid backend with pgvector as the default, Mem0 and Zep as optional adapters behind a `MemoryBackend` interface.**

### 5.1 Decision Summary

1. **pgvector is the mandatory default backend.** All LAUP deployments ship with pgvector support. Operators who do not configure an alternative backend use pgvector automatically. This imposes no new service dependencies beyond what LAUP already requires (PostgreSQL).

2. **Redis is added as a caching layer for exact key lookups.** Redis serves as the cache for `memory_id` → content lookups and is required to meet the 50 ms p95 exact key lookup requirement. Redis is already a common dependency in LAUP's target deployment environments.

3. **Mem0 compatibility adapter is provided.** Enterprise customers running a self-hosted or cloud Mem0 deployment can configure LAUP to route all memory operations to their Mem0 instance. LAUP's scope and access control rules are applied at the LAUP layer, not delegated to Mem0.

4. **Zep adapter is provided.** Enterprise customers with existing Zep deployments can use it as their LAUP memory backend. A synthetic scope mapping (LAUP `project` and `org` scopes mapped to Zep sessions with stable synthetic session IDs) is implemented in the adapter.

5. **`MemoryBackend` is a public plugin interface.** Third parties may implement additional backend adapters (e.g., Pinecone, Qdrant, Weaviate, Chroma) without modifying LAUP's core. The interface contract is versioned as part of LAUP's plugin API.

6. **Memory extraction is LAUP's responsibility.** Unlike Mem0 and Zep, which provide extraction pipelines, LAUP must implement the logic that converts raw tool outputs and conversation history into discrete, structured memory records. This is a deliberate investment: LAUP's extraction layer is the component that understands LAUP's cross-tool context model and scope semantics.

### 5.2 What This Decision Does Not Cover

- Selection of the default embedding model (addressed in DOC-304)
- The adapter protocol for reading from and writing to tool-native memory stores (Claude Code `MEMORY.md`, Windsurf Memories, Devin Knowledge Base) — these are covered in DOC-204
- Long-term migration strategy if pgvector proves insufficient at extreme scale — to be addressed when scale thresholds are approached

---

## 6. Consequences

### 6.1 Positive Consequences

**No mandatory external dependency.** Operators deploying LAUP in air-gapped or tightly controlled enterprise environments do not need to bring up Mem0 or Zep. The default deployment uses only PostgreSQL (with pgvector) and Redis.

**Data residency is straightforwardly enforced.** For default deployments, data residency is controlled by the location of the PostgreSQL instance. For EU-residency deployments, operators deploy PostgreSQL in an EU region. There is no data plane traffic to an external SaaS service to audit.

**Single database for platform data reduces operational surface.** LAUP already requires PostgreSQL for all relational platform data (organizations, projects, users, permissions, audit logs). Adding memory storage to the same database cluster means a single backup strategy, single monitoring configuration, and single operational runbook covers both.

**Maximum enterprise flexibility.** Enterprises that have already invested in Mem0 or Zep deployments can configure LAUP to use their existing infrastructure, reducing the cost and risk of adopting LAUP.

**Plugin interface enables community extension.** Publishing `MemoryBackend` as a versioned plugin interface invites the community to contribute adapters, reducing long-term maintenance burden on the LAUP team.

### 6.2 Negative Consequences

**LAUP must build memory extraction logic.** Mem0 and Zep provide extraction pipelines that convert conversations and agent outputs into structured memory records. LAUP must build and maintain equivalent logic — a meaningful engineering investment. This is the primary cost of Option D relative to Options A or B.

**Embedding model lifecycle becomes an ongoing operational concern.** The pgvector backend stores embeddings generated by a specific model. If the embedding model is updated or replaced, all stored embeddings become semantically stale and must be re-embedded. LAUP must implement an embedding versioning strategy (storing the model ID alongside each embedding) and a background re-embedding pipeline.

**Multiple adapter implementations increase testing surface.** Each backend adapter must be tested for semantic equivalence: the same memory query routed to pgvector, Mem0, and Zep adapters must return equivalently relevant results. This requires a cross-adapter integration test suite.

**Redis adds an operational dependency.** Redis is widely deployed and adds minimal operational burden in practice, but it is a new required service for teams adopting LAUP who do not already run Redis.

### 6.3 Risks and Mitigations

| Risk                                       | Likelihood | Impact | Mitigation                                                                                  |
|--------------------------------------------|------------|--------|---------------------------------------------------------------------------------------------|
| pgvector performance degrades above 500 GB | Medium     | High   | Implement table partitioning by `scope_id` from the start; establish performance benchmarks at 100 GB, 500 GB, 1 TB; document migration path to Qdrant adapter |
| Embedding model deprecation breaks retrieval | High      | Medium | Store `embedding_model_id` on every record; implement background re-embedding pipeline before initial GA release |
| Memory extraction quality is poor at launch | Medium    | High   | Scope Phase 2 launch to `project` scope only; `organization` scope requires demonstrated extraction quality bar |
| Mem0 or Zep breaking API changes             | Low       | Low    | Adapters are isolated; pin dependency versions; monitor upstream changelogs |

---

## 7. Implementation Notes

### 7.1 pgvector Schema

The `memories` table is the core persistence structure for the default backend.

```sql
-- Enable pgvector extension (run once per database)
CREATE EXTENSION IF NOT EXISTS vector;

-- Core memory table
CREATE TABLE memories (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    scope           TEXT NOT NULL CHECK (scope IN ('session', 'project', 'organization')),
    scope_id        UUID NOT NULL,         -- session_id | project_id | org_id
    content         TEXT NOT NULL,         -- human-readable memory content
    embedding       VECTOR(1536),          -- dimension matches text-embedding-3-small / nomic-embed-text
    embedding_model TEXT NOT NULL,         -- e.g. 'text-embedding-3-small:2024-11-01'
    metadata        JSONB NOT NULL DEFAULT '{}',
    source_tool     TEXT,                  -- 'claude_code' | 'windsurf' | 'devin' | 'laup_native'
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    expires_at      TIMESTAMPTZ,           -- NULL = no expiry; set for 'session' scope
    deleted_at      TIMESTAMPTZ            -- soft delete; NULL = active
);

-- HNSW index for approximate nearest-neighbor semantic search
-- m=16, ef_construction=64 is a reasonable default; tune for recall vs. build time
CREATE INDEX memories_embedding_hnsw_idx
    ON memories
    USING hnsw (embedding vector_cosine_ops)
    WITH (m = 16, ef_construction = 64);

-- Composite index for scope-filtered queries (the most common access pattern)
CREATE INDEX memories_scope_lookup_idx
    ON memories (scope, scope_id)
    WHERE deleted_at IS NULL;

-- Index for TTL expiry job
CREATE INDEX memories_expires_at_idx
    ON memories (expires_at)
    WHERE expires_at IS NOT NULL AND deleted_at IS NULL;
```

**Scope partitioning (recommended for organizations exceeding 100 GB):**

Partition the `memories` table by `scope` to keep index sizes manageable as data grows:

```sql
CREATE TABLE memories (
    -- same column definitions as above
) PARTITION BY LIST (scope);

CREATE TABLE memories_session      PARTITION OF memories FOR VALUES IN ('session');
CREATE TABLE memories_project      PARTITION OF memories FOR VALUES IN ('project');
CREATE TABLE memories_organization PARTITION OF memories FOR VALUES IN ('organization');
```

### 7.2 MemoryBackend Interface

The interface contract is defined in TypeScript and implemented by all backend adapters.

```typescript
// packages/memory/src/backend/interface.ts

export type MemoryScope = 'session' | 'project' | 'organization';

export interface Memory {
  id: string;
  scope: MemoryScope;
  scopeId: string;
  content: string;
  metadata: Record<string, unknown>;
  sourceTool?: string;
  createdAt: Date;
  updatedAt: Date;
  expiresAt?: Date;
}

export interface MemoryStoreInput {
  scope: MemoryScope;
  scopeId: string;
  content: string;
  metadata?: Record<string, unknown>;
  sourceTool?: string;
  ttlSeconds?: number;  // for session-scoped memories; omit for persistent
}

export interface SemanticRetrievalOptions {
  scope: MemoryScope;
  scopeId: string;
  limit?: number;        // default: 10
  minScore?: number;     // cosine similarity threshold, e.g. 0.75
  filter?: Record<string, unknown>;  // metadata filter expressions
}

export interface SemanticRetrievalResult {
  memory: Memory;
  score: number;  // cosine similarity [0, 1]
}

/**
 * MemoryBackend — the versioned plugin interface for LAUP memory storage adapters.
 *
 * All methods MUST be idempotent where applicable.
 * All methods MUST throw a MemoryBackendError (not raw DB errors) on failure.
 *
 * Interface version: 1.0
 */
export interface MemoryBackend {
  /**
   * Store a new memory record. Returns the stored Memory including its generated ID.
   */
  store(input: MemoryStoreInput): Promise<Memory>;

  /**
   * Retrieve memories by semantic similarity to a natural-language query string.
   * Results are ordered by descending similarity score.
   */
  retrieveSemantic(
    query: string,
    options: SemanticRetrievalOptions,
  ): Promise<SemanticRetrievalResult[]>;

  /**
   * Retrieve a single memory record by its stable ID.
   * Returns null if not found or soft-deleted.
   */
  retrieveById(id: string): Promise<Memory | null>;

  /**
   * Update the content and/or metadata of an existing memory record.
   * The embedding is re-generated if content changes.
   */
  update(id: string, patch: Partial<Pick<MemoryStoreInput, 'content' | 'metadata'>>): Promise<Memory>;

  /**
   * Soft-delete a memory record by ID.
   * Deleted records are excluded from all retrieval operations.
   */
  delete(id: string): Promise<void>;

  /**
   * List memory records for a given scope, ordered by recency.
   * Intended for administrative/inspection use, not agent retrieval hot paths.
   */
  list(scope: MemoryScope, scopeId: string, options?: { limit?: number; offset?: number }): Promise<Memory[]>;

  /**
   * Health check. Returns true if the backend is reachable and accepting writes.
   */
  healthCheck(): Promise<boolean>;
}
```

### 7.3 pgvector Backend Implementation Notes

```typescript
// packages/memory/src/backend/pgvector.ts (outline)

export class PgvectorMemoryBackend implements MemoryBackend {
  constructor(
    private readonly db: DatabaseConnection,      // existing LAUP PostgreSQL pool
    private readonly embedder: EmbeddingService,  // see Section 7.4
    private readonly cache: RedisCache,            // see Section 7.5
  ) {}

  async store(input: MemoryStoreInput): Promise<Memory> {
    const embedding = await this.embedder.embed(input.content);
    const memory = await this.db.queryOne<Memory>(`
      INSERT INTO memories
        (scope, scope_id, content, embedding, embedding_model, metadata, source_tool, expires_at)
      VALUES
        ($1, $2, $3, $4, $5, $6, $7,
         CASE WHEN $8::int IS NULL THEN NULL
              ELSE now() + ($8 * interval '1 second')
         END)
      RETURNING *
    `, [
      input.scope,
      input.scopeId,
      input.content,
      embedding.vector,
      embedding.modelId,
      JSON.stringify(input.metadata ?? {}),
      input.sourceTool ?? null,
      input.ttlSeconds ?? null,
    ]);
    return memory;
  }

  async retrieveSemantic(query: string, options: SemanticRetrievalOptions): Promise<SemanticRetrievalResult[]> {
    const embedding = await this.embedder.embed(query);
    const rows = await this.db.query<Memory & { score: number }>(`
      SELECT *, 1 - (embedding <=> $1::vector) AS score
      FROM memories
      WHERE scope = $2
        AND scope_id = $3
        AND deleted_at IS NULL
        AND (expires_at IS NULL OR expires_at > now())
        AND 1 - (embedding <=> $1::vector) >= $4
      ORDER BY score DESC
      LIMIT $5
    `, [
      embedding.vector,
      options.scope,
      options.scopeId,
      options.minScore ?? 0.0,
      options.limit ?? 10,
    ]);
    return rows.map(row => ({ memory: row, score: row.score }));
  }

  async retrieveById(id: string): Promise<Memory | null> {
    const cached = await this.cache.get<Memory>(`memory:${id}`);
    if (cached) return cached;

    const memory = await this.db.queryOne<Memory | null>(`
      SELECT * FROM memories
      WHERE id = $1 AND deleted_at IS NULL
    `, [id]);

    if (memory) {
      await this.cache.set(`memory:${id}`, memory, { ttlSeconds: 900 }); // 15-minute TTL
    }
    return memory;
  }

  // update, delete, list, healthCheck implementations follow the same pattern
}
```

### 7.4 Embedding Model Selection

The default embedding model and the self-hostable alternative are:

| Model                       | Provider        | Dimensions | Self-hostable | Notes                                                              |
|-----------------------------|-----------------|------------|---------------|--------------------------------------------------------------------|
| `text-embedding-3-small`    | OpenAI          | 1536       | No            | Default for cloud deployments; strong multilingual performance     |
| `nomic-embed-text`          | Nomic AI        | 768        | Yes (Ollama)  | Default for self-hosted/air-gapped deployments; MIT licensed       |

The embedding model is configured per-deployment via the LAUP configuration file:

```yaml
# laup.config.yaml
memory:
  backend: pgvector          # pgvector | mem0 | zep
  embedding:
    provider: openai          # openai | nomic | custom
    model: text-embedding-3-small
    # For nomic/self-hosted:
    # provider: nomic
    # model: nomic-embed-text
    # endpoint: http://ollama.internal:11434
```

All embedding records store their `embedding_model_id` (e.g., `text-embedding-3-small:2024-11-01`) to enable future re-embedding operations when models are updated.

### 7.5 Redis Cache Configuration

Redis is used exclusively for the exact key lookup path (`retrieveById`). It is not used for semantic search results (query-level caching of semantic results introduces stale result risks as new memories are added).

```text
Key pattern:   memory:{uuid}
Value:         JSON-serialized Memory object
TTL:           900 seconds (15 minutes)
Eviction:      allkeys-lru (Redis maxmemory-policy)
Max memory:    Sized to hold the working set of hot memories; typically 4–16 GB per cluster
```

Cache invalidation: when a memory is updated or soft-deleted, the corresponding cache key is explicitly deleted before the database write is committed to prevent a cache-DB inconsistency window.

### 7.6 Mem0 Adapter Notes

The Mem0 adapter maps LAUP's scope model to Mem0's user/agent model as follows:

| LAUP Scope      | Mem0 Concept         | Mem0 Field Value                    |
|-----------------|----------------------|-------------------------------------|
| `session`       | Agent-level memory   | `agent_id = "laup_session_{id}"`    |
| `project`       | User-level memory    | `user_id = "laup_project_{id}"`     |
| `organization`  | User-level memory    | `user_id = "laup_org_{id}"`         |

LAUP's access control and scope enforcement are applied in the LAUP Memory Service layer before any call reaches the Mem0 adapter. Mem0 is treated as a dumb storage backend; LAUP does not rely on Mem0's access control.

### 7.7 Zep Adapter Notes

Zep's session-centric data model requires a synthetic session mapping:

| LAUP Scope      | Zep Construct        | Session ID Convention               |
|-----------------|----------------------|-------------------------------------|
| `session`       | Zep Session          | `laup-session-{session_uuid}`       |
| `project`       | Zep Session          | `laup-project-{project_uuid}`       |
| `organization`  | Zep Session          | `laup-org-{org_uuid}`               |

Project and organization scope "sessions" in Zep are long-lived and never explicitly closed. Temporal reasoning features in Zep are disabled for project/org scopes to prevent recency bias from distorting cross-tool organizational memory.

### 7.8 Background Jobs Required

| Job                        | Frequency    | Description                                                                 |
|----------------------------|--------------|-----------------------------------------------------------------------------|
| `memory_ttl_expiry`        | Every 5 min  | Soft-deletes session-scope memories where `expires_at < now()`              |
| `memory_reembedding`       | On demand    | Re-embeds records with deprecated `embedding_model_id` after model updates  |
| `memory_deduplication`     | Daily        | Identifies and merges near-duplicate memories within a scope (cosine similarity > 0.97) |
| `memory_cache_warm`        | On deployment| Pre-warms Redis with most-recently-accessed memory records per project      |

---

## 8. References

| Reference | Title                                         | Notes                                                          |
|-----------|-----------------------------------------------|----------------------------------------------------------------|
| DOC-204   | Memory Layer Design                           | Defines the scope model, adapter protocol for tool-native memory stores, and cross-tool sync design |
| DOC-304   | Embedding Strategy                            | Embedding model selection criteria, update policy, and re-embedding pipeline design |
| DOC-104   | Non-Functional Requirements — Data Residency  | GDPR compliance requirements, EU data boundary enforcement, self-hosting mandates |
| External  | LLM Agent Ecosystem: Fragmentation, Tooling & Configuration Patterns (Feb 2026) | Source analysis for tool-native memory mechanism inventory (Section 4.4, 5.2) |
| External  | Mem0 Documentation — Self-hosted Deployment   | https://docs.mem0.ai/open-source/quickstart                    |
| External  | Zep Documentation — Open Source               | https://docs.getzep.com/deployment/quickstart                  |
| External  | pgvector GitHub — HNSW Indexing               | https://github.com/pgvector/pgvector#hnsw                      |

---

*This ADR was prepared by the LAUP Platform Team. Status: Proposed. Requires review by: Platform Architecture Review Board, Security & Compliance, Infrastructure Operations.*
