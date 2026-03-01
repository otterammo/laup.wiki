# DOC-213: Persistence Layer Design

## Overview

This document defines the persistence layer requirements for LAUP, covering data storage, retrieval, and management for all stateful components.

## Scope

The persistence layer supports:
- Usage and cost tracking data (COST-001 to COST-012)
- Audit trails (MCP-006, HAND-008, PERM-005)
- Skill installation and usage history (SKILL-011)
- Credential storage (MCP-002)
- Configuration history and versioning

## Requirements

### INFRA-001: Database Adapter Interface

**Priority:** MUST

Define a database adapter interface supporting pluggable backends.

**Acceptance Criteria:**
- [ ] Abstract adapter interface with CRUD operations
- [ ] SQLite adapter for single-node deployments
- [ ] PostgreSQL adapter for production deployments
- [ ] Connection pooling and health checks
- [ ] Transaction support

### INFRA-002: Schema Migration System

**Priority:** MUST

Implement forward-only schema migrations.

**Acceptance Criteria:**
- [ ] Migration files with version numbering
- [ ] `laup db migrate` CLI command
- [ ] Migration status tracking
- [ ] Rollback support (where possible)
- [ ] Migration dry-run mode

### INFRA-003: Usage Event Storage

**Priority:** MUST

Persist usage events for cost tracking and analytics.

**Acceptance Criteria:**
- [ ] Store UsageEvent records (LLM, MCP, skill, memory)
- [ ] Indexed by timestamp, type, and attribution dimensions
- [ ] Retention policy support (configurable TTL)
- [ ] Batch insert for high-throughput collection
- [ ] Query interface for aggregations

### INFRA-004: Audit Trail Storage

**Priority:** MUST

Persist immutable audit records for compliance.

**Acceptance Criteria:**
- [ ] Append-only audit log tables
- [ ] Cryptographic integrity (hash chaining optional)
- [ ] Query by entity, actor, operation, time range
- [ ] Export to external SIEM systems
- [ ] Retention policy compliance

### INFRA-005: Credential Store

**Priority:** MUST

Secure storage for MCP server credentials and API keys.

**Acceptance Criteria:**
- [ ] Encryption at rest (AES-256-GCM or similar)
- [ ] Key derivation from master secret
- [ ] Credential rotation support
- [ ] Access logging
- [ ] Integration with system keychain (optional)

### INFRA-006: Skill Registry Persistence

**Priority:** MUST

Store installed skills and usage history.

**Acceptance Criteria:**
- [ ] Skill metadata storage (version, source, install date)
- [ ] Usage counters per skill
- [ ] Installation history with timestamps
- [ ] Dependency tracking between skills

### INFRA-007: Query Builder

**Priority:** SHOULD

Provide type-safe query building for common operations.

**Acceptance Criteria:**
- [ ] Fluent API for filtering and sorting
- [ ] Pagination support (offset/cursor)
- [ ] Aggregation helpers (sum, count, avg, group by)
- [ ] Time-series bucketing for dashboards

### INFRA-008: Data Export

**Priority:** MUST

Support data export for reporting and compliance.

**Acceptance Criteria:**
- [ ] Export to CSV format (COST-007)
- [ ] Export to JSON format (COST-007)
- [ ] Streaming export for large datasets
- [ ] Date range and filter support

### INFRA-009: Cache Layer

**Priority:** SHOULD

Optional caching for frequently accessed data.

**Acceptance Criteria:**
- [ ] In-memory cache with TTL
- [ ] Cache invalidation on writes
- [ ] Cache statistics/monitoring
- [ ] Redis adapter (optional)

### INFRA-010: Background Job Queue

**Priority:** SHOULD

Async job processing for heavy operations.

**Acceptance Criteria:**
- [ ] Job queue with retry support
- [ ] Priority levels
- [ ] Dead letter queue for failures
- [ ] Job status tracking

## Database Schema (Reference)

### usage_events
```sql
CREATE TABLE usage_events (
  id TEXT PRIMARY KEY,
  type TEXT NOT NULL,  -- llm-call, mcp-invocation, skill-invocation, memory-operation
  timestamp TEXT NOT NULL,
  user_id TEXT,
  team_id TEXT,
  project_id TEXT,
  org_id TEXT,
  skill_id TEXT,
  session_id TEXT,
  cost_center TEXT,
  data JSON NOT NULL,
  created_at TEXT DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_usage_events_timestamp ON usage_events(timestamp);
CREATE INDEX idx_usage_events_type ON usage_events(type);
CREATE INDEX idx_usage_events_user ON usage_events(user_id);
```

### audit_log
```sql
CREATE TABLE audit_log (
  id TEXT PRIMARY KEY,
  entity_type TEXT NOT NULL,  -- mcp-server, skill, permission, handoff
  entity_id TEXT NOT NULL,
  operation TEXT NOT NULL,
  actor TEXT NOT NULL,
  timestamp TEXT NOT NULL,
  previous_state JSON,
  new_state JSON,
  reason TEXT,
  created_at TEXT DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_audit_log_entity ON audit_log(entity_type, entity_id);
CREATE INDEX idx_audit_log_timestamp ON audit_log(timestamp);
```

### credentials
```sql
CREATE TABLE credentials (
  id TEXT PRIMARY KEY,
  key TEXT UNIQUE NOT NULL,
  type TEXT NOT NULL,
  encrypted_value BLOB NOT NULL,
  metadata JSON,
  created_at TEXT DEFAULT CURRENT_TIMESTAMP,
  updated_at TEXT DEFAULT CURRENT_TIMESTAMP,
  expires_at TEXT
);
```

### installed_skills
```sql
CREATE TABLE installed_skills (
  id TEXT PRIMARY KEY,
  skill_id TEXT NOT NULL,
  version TEXT NOT NULL,
  source TEXT,
  scope TEXT NOT NULL,  -- org, team, project
  scope_id TEXT,
  installed_by TEXT,
  installed_at TEXT DEFAULT CURRENT_TIMESTAMP,
  usage_count INTEGER DEFAULT 0,
  last_used_at TEXT
);

CREATE INDEX idx_installed_skills_skill ON installed_skills(skill_id);
```

## Implementation Notes

1. **SQLite for Development**: Default to SQLite for single-node and development use
2. **PostgreSQL for Production**: Production deployments should use PostgreSQL
3. **No ORM**: Use raw SQL with type-safe query builders for performance
4. **Transactions**: All multi-table operations must be transactional
5. **Encryption**: Credentials encrypted before storage, decrypted on read

## Related Documents

- DOC-208: Cost and Observability Design
- DOC-207: MCP Registry Design
- DOC-205: Permission Framework Design
- DOC-206: Handoff Protocol Design
