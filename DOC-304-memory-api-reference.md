# DOC-304: Memory & Context API Reference

# LAUP — LLM Agent Unification Provider

| Field          | Value                                              |
|----------------|----------------------------------------------------|
| Document ID    | DOC-304                                            |
| Version        | 1.0.0                                              |
| Status         | Draft                                              |
| Date           | 2026-02-25                                         |
| Authors        | Platform Engineering Team                          |
| Audience       | Tool Integrators, Skill Authors, Agent Developers  |
| Classification | Internal — Phase 3 Development                     |

---

## Table of Contents

1. [Overview](#1-overview)
2. [Authentication](#2-authentication)
3. [Memory Object Reference](#3-memory-object-reference)
4. [Write API](#4-write-api)
5. [Read API — Exact Lookup](#5-read-api--exact-lookup)
6. [Read API — Semantic Search](#6-read-api--semantic-search)
7. [Memory Lifecycle API](#7-memory-lifecycle-api)
8. [SDK Reference](#8-sdk-reference)
9. [Common Patterns](#9-common-patterns)
10. [Error Reference](#10-error-reference)

---

## 1. Overview

The LAUP Memory API is the programmatic interface to the cross-tool memory layer that underpins the entire LAUP platform. It allows any tool adapter, skill author, or agent application to read from and write to a persistent, semantically queryable store of knowledge that spans tool boundaries, session boundaries, and — at the organizational scope — team boundaries.

Without a shared memory layer, every agent tool that participates in a development workflow operates in isolation. A decision recorded in a Claude Code session is invisible to a Cursor session running on the same project. A constraint discovered during a debugging session with Aider evaporates at session end. The Memory API is what makes that isolation a solvable problem: by writing discoveries, decisions, and context to the Memory Layer through this API, any tool can contribute to and draw from a growing pool of shared knowledge that makes every subsequent session smarter than the last.

### Why You Would Use This API

Tool integrators implementing a new LAUP tool adapter use this API to read project memories at session start (pre-populating the tool's context with relevant knowledge) and to write new memories when the tool's session produces knowledge worth preserving. Skill authors use it to store the results of work performed by their skill so that later invocations — potentially in different tools or by different agents — can build on what has already been learned. Agent application developers use the semantic search endpoint to retrieve relevant context before beginning a task, eliminating the need to re-discover project-specific constraints and decisions on every run.

### The Three Memory Scopes

Every memory entry belongs to one of three primary scopes that determine its durability, its visibility, and its access control semantics.

**Session scope** (`scope: "session"`) holds ephemeral context that is relevant only for the duration of the current agent session. Session memories are stored in Redis with a TTL that matches the session lifetime, and are never visible outside the session that created them. Use this scope for intermediate reasoning steps, temporary working notes, and partial outputs that you do not intend to persist beyond the current conversation thread.

**Project scope** (`scope: "project"`) holds knowledge that persists across sessions and is shared with every tool operating on the same project. This is the scope you will use for the vast majority of memory writes: architectural decisions, discovered constraints, team conventions, debugging discoveries, and any other knowledge that should inform future work on this project regardless of which tool does that work. Project memories are stored durably in PostgreSQL with full-text and vector embedding indexes.

**Org scope** (`scope: "org"`) holds knowledge that applies across all projects within an organization: company-wide engineering standards, security requirements, cross-cutting architectural patterns, and institutional knowledge. Writing to org scope requires the `org-knowledge-curator` or `org-admin` role; reading is available to all members of the organization.

### Base URL

All Memory API endpoints are served under:

```text
https://api.laup.dev/v1/memory
```

For self-hosted LAUP deployments, replace `api.laup.dev` with your instance's API hostname. The path prefix `/v1/memory` remains consistent across all deployment configurations.

---

## 2. Authentication

All requests to the Memory API must be authenticated. The API supports two authentication mechanisms: Bearer token authentication for user-facing integrations and tool adapters, and mutual TLS (mTLS) client certificate authentication for tool adapters that require stronger identity guarantees.

### Bearer Token

The standard authentication mechanism is a Bearer token passed in the `Authorization` header:

```text
Authorization: Bearer <laup-api-key>
```

API keys are issued through the LAUP Admin Web UI or via the Platform Management API. An API key inherits the roles of the LAUP user or service account it is issued to. When an API key is used to write a memory entry, the `author_id` field of the resulting entry is set to the user ID or service account ID associated with the key; this value is derived from the key's JWT claims and cannot be overridden by the caller.

### Tool Adapter Identity: mTLS Client Certificate

Tool adapters that operate as daemons or background services — rather than making ad-hoc API calls on behalf of a user — authenticate using mutual TLS with a client certificate issued by the LAUP Certificate Authority. This authentication mechanism is stronger than API keys because the private key never leaves the adapter's secure storage, and certificate rotation is managed by the LAUP PKI infrastructure.

To configure mTLS, present a client certificate in the TLS handshake when connecting to `api.laup.dev`. The certificate's Common Name (CN) must match the adapter's registered `tool_id` in the LAUP Tool Registry (for example, `claude-code` or `cursor`). The platform validates the certificate chain against the LAUP CA and sets the authenticated `source_tool` claim accordingly in the request context.

```bash
curl --cert /path/to/adapter-cert.pem \
     --key /path/to/adapter-key.pem \
     https://api.laup.dev/v1/memory/mem_7f3a9c2e1b4d5e6f7a8b9c0d1e2f3a4b
```

### Scoped Tokens

For scenarios where you want to restrict a token's access to a specific project — for example, a CI/CD pipeline that should only be able to read and write memories for a single project — you can request a scoped token from the Token Service:

```bash
curl -X POST https://api.laup.dev/v1/tokens/scoped \
  -H "Authorization: Bearer <laup-api-key>" \
  -H "Content-Type: application/json" \
  -d '{
    "scope": "project",
    "scope_id": "proj_acme-checkout-service",
    "permissions": ["memory:read", "memory:write"],
    "ttl_seconds": 3600
  }'
```

The response includes a short-lived JWT that is valid only for memory operations against the specified project. Attempting to use a project-scoped token to access org-scope memories or to write to a different project returns HTTP 403 Forbidden.

### Rate Limits

The Memory API enforces the following default rate limits, applied per API key:

| Plan       | Requests per minute | Burst allowance |
|------------|--------------------:|----------------:|
| Standard   | 1,000               | 1,500 for 10s   |
| Enterprise | 10,000              | 15,000 for 10s  |

Rate limit status is communicated through response headers on every request:

```text
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 847
X-RateLimit-Reset: 1740492600
```

When the limit is exceeded, the API returns HTTP 429 Too Many Requests with a `Retry-After` header indicating the number of seconds to wait before retrying. See [Section 10](#10-error-reference) for the full error response structure.

---

## 3. Memory Object Reference

Every memory entry in the LAUP Memory Layer conforms to the following canonical schema. This schema is returned by all read endpoints and accepted (with server-assigned fields omitted) by all write endpoints.

### Field Documentation

**`memory_id`** — `string (UUID)`, server-assigned, immutable

A globally unique identifier assigned by the Memory Layer at write time. Clients must not specify this value; it is always server-generated. The format is the prefix `mem_` followed by a UUID v4 without dashes.

Example: `"mem_7f3a9c2e1b4d5e6f7a8b9c0d1e2f3a4b"`

**`scope`** — `enum: "session" | "project" | "org"`, required

The memory scope, as described in the Overview. Determines storage backend, TTL policy, access control, and retrieval behavior. Writes with `scope: "session"` are stored in Redis with TTL semantics. Writes with `scope: "project"` or `scope: "org"` are stored durably in PostgreSQL with vector embedding indexes.

**`scope_id`** — `string`, required

The identifier of the specific scope instance this memory belongs to. For `scope: "session"`, this is the LAUP session identifier. For `scope: "project"`, this is the LAUP project identifier. For `scope: "org"`, this is the LAUP organization identifier. All scope IDs follow the platform's identifier prefix convention: `sess_` for sessions, `proj_` for projects, `org_` for organizations.

**`content_type`** — `enum: "fact" | "decision" | "conversation" | "structured"`, required

A semantic classification of the memory content that affects how the entry is indexed, retrieved, and rendered by tool adapters.

- `"fact"`: A discrete factual statement about the project, codebase, or environment. For example: "The payment service cannot handle more than 50 concurrent gRPC requests — this limit was discovered in load testing."
- `"decision"`: A choice that was made, including what was decided, why it was decided that way, and any alternatives that were considered and rejected. Decisions are the highest-value memory type for long-running projects.
- `"conversation"`: A verbatim or summarized excerpt from an agent conversation, preserved because it contains context that would be valuable in a future session.
- `"structured"`: Machine-readable structured data stored as a JSON object rather than prose. Used for programmatic consumption by agents and tool adapters. Structured entries are not indexed for semantic search.

**`content`** — `string` (for fact, decision, conversation) or `object` (for structured), required

The actual memory content. For `content_type` values of `"fact"`, `"decision"`, and `"conversation"`, this must be a UTF-8 string, which may contain Markdown formatting. For `content_type: "structured"`, this must be a JSON object. The maximum size is 50 KB for session-scope entries and most project-scope entries in standard API use (the theoretical per-entry limit in the storage layer is higher, but the API enforces a 50 KB limit for writes through this endpoint to prevent abuse).

**`source_tool`** — `string`, required

The LAUP-registered tool identifier that is creating this memory entry. Must be one of the platform's canonical tool IDs: `"claude-code"`, `"cursor"`, `"windsurf"`, `"gemini-cli"`, `"github-copilot"`, `"opencode"`, `"aider"`, `"continue-dev"`, `"devin"`, or `"laup-system"` for entries created by system pipelines. Entries created by custom tool adapters use the adapter's registered `tool_id`.

**`tags`** — `string[]`, optional

Free-form labels for categorization and retrieval. Tags are case-insensitive and indexed for exact-match filtering. An entry may have up to 20 tags; each tag may be at most 64 characters. Tags support namespace prefixes for structured organization: `file:src/auth/jwt.ts` associates the entry with a specific file, `module:auth` associates it with a code module, `technology:jwt` tags it by technology, and `type:decision` provides a content classification hint. Tags passed to the list endpoint are matched with AND semantics: all specified tags must be present on an entry for it to be returned.

**`created_at`** — `string (ISO 8601)`, server-assigned

The timestamp at which the entry was created, assigned by the server at write time. Immutable after creation.

**`updated_at`** — `string (ISO 8601)`, server-assigned

The timestamp of the most recent content update to the entry. Equal to `created_at` for entries that have never been updated. Updated by `PUT /v1/memory/{memory_id}`.

**`expires_at`** — `string (ISO 8601)` or `null`, optional on write

The timestamp at which the entry will be automatically deleted. If `null`, the entry does not expire automatically (applicable only for project-scope and org-scope entries; session-scope entries always have a non-null expiration). If provided at write time, this value overrides the project-level default TTL configuration. After creation, the expiration can be extended using the lifecycle API (see [Section 7](#7-memory-lifecycle-api)).

**`last_accessed_at`** — `string (ISO 8601)`, server-assigned

Updated by the server every time the entry is retrieved, including retrieval as part of semantic search results. Used by the relevance decay function to down-weight entries that have not been accessed recently, and to identify candidates for summarization.

**`version`** — `integer`, server-assigned

An optimistic concurrency version counter that starts at 1 and is incremented on every content update. Update requests (`PUT /v1/memory/{memory_id}`) must include the current `version` value; a mismatch returns HTTP 409 Conflict, protecting against lost-update races in multi-agent scenarios.

**`author_id`** — `string`, server-assigned

The LAUP user ID of the human or service account responsible for creating this entry, derived from the authenticated token's claims. Never accepted from client input.

### Full Example Memory Object

The following JSON document is a complete, serialized memory entry of `content_type: "decision"` at project scope, created by a Claude Code session:

```json
{
  "memory_id": "mem_7f3a9c2e1b4d5e6f7a8b9c0d1e2f3a4b",
  "scope": "project",
  "scope_id": "proj_acme-checkout-service",
  "content_type": "decision",
  "content": "We decided to use JWT tokens with RS256 signing rather than HS256 for the checkout service authentication layer. The primary reason is that RS256 allows the public key to be distributed to downstream services without exposing the signing secret, enabling service-to-service verification without a central token introspection endpoint. The alternative (HS256 with a shared secret) was rejected because rotating the secret would require coordinated updates across all consuming services. The private signing key is managed by HashiCorp Vault at path 'secret/checkout/jwt-signing-key'. Decided during auth redesign session on 2026-02-14 with @alice and @bob.",
  "source_tool": "claude-code",
  "tags": [
    "module:auth",
    "type:decision",
    "technology:jwt",
    "file:src/auth/token.go",
    "participants:alice",
    "participants:bob"
  ],
  "created_at": "2026-02-14T15:42:11Z",
  "updated_at": "2026-02-14T15:42:11Z",
  "expires_at": null,
  "last_accessed_at": "2026-02-25T09:14:03Z",
  "version": 1,
  "author_id": "user_alice_northam"
}
```

---

## 4. Write API

### POST /v1/memory — Create a New Memory

Creates a new memory entry and stores it in the scope-appropriate backend. For project and org scope entries, embedding computation begins asynchronously after write acknowledgment; the entry is immediately available for exact-key and tag-based retrieval, and becomes available for semantic search within 2–5 seconds.

#### Request Body

```text
POST https://api.laup.dev/v1/memory
Content-Type: application/json
Authorization: Bearer <laup-api-key>
```

| Field          | Type                                              | Required | Description |
|----------------|---------------------------------------------------|----------|-------------|
| `scope`        | `"session" \| "project" \| "org"`                 | Yes      | The memory scope. |
| `scope_id`     | `string`                                          | Yes      | The session, project, or org identifier. |
| `content_type` | `"fact" \| "decision" \| "conversation" \| "structured"` | Yes | Semantic classification of the content. |
| `content`      | `string` or `object`                              | Yes      | The memory content. String for fact/decision/conversation; JSON object for structured. Maximum 50 KB. |
| `source_tool`  | `string`                                          | Yes      | The registered LAUP tool ID making this write. |
| `tags`         | `string[]`                                        | No       | Up to 20 tags, each up to 64 characters. |
| `expires_at`   | `string (ISO 8601)`                               | No       | Optional explicit expiration. Overrides project-level TTL default. |

The `source_session`, `author_id`, `memory_id`, `created_at`, `updated_at`, `last_accessed_at`, `version`, and `embedding` fields are all server-assigned and must not be included in the request body.

#### Response: 201 Created

On success, the API returns HTTP 201 with the complete memory object, including all server-assigned fields:

```json
{
  "memory_id": "mem_7f3a9c2e1b4d5e6f7a8b9c0d1e2f3a4b",
  "scope": "project",
  "scope_id": "proj_acme-checkout-service",
  "content_type": "decision",
  "content": "We decided to use JWT tokens with RS256 signing rather than HS256...",
  "source_tool": "claude-code",
  "tags": ["module:auth", "type:decision", "technology:jwt"],
  "created_at": "2026-02-25T10:30:00Z",
  "updated_at": "2026-02-25T10:30:00Z",
  "expires_at": null,
  "last_accessed_at": "2026-02-25T10:30:00Z",
  "version": 1,
  "author_id": "user_alice_northam"
}
```

#### Error Responses

| Status | Error Code                         | Condition |
|--------|------------------------------------|-----------|
| 400    | `INVALID_SCOPE`                    | `scope` is not one of the allowed enum values. |
| 400    | `MISSING_REQUIRED_FIELD`           | A required field (`scope`, `scope_id`, `content_type`, `content`, or `source_tool`) is absent. |
| 400    | `INVALID_SCOPE_ID`                 | The `scope_id` does not correspond to a known session, project, or org. |
| 401    | `UNAUTHORIZED`                     | No API key provided or the key is invalid. |
| 403    | `INSUFFICIENT_SCOPE`               | The authenticated actor does not have write access to the specified scope. For example, attempting to write org-scope memory without the `org-knowledge-curator` role. |
| 422    | `CONTENT_TOO_LARGE`                | The `content` field exceeds the 50 KB limit. |
| 422    | `TOO_MANY_TAGS`                    | More than 20 tags were provided. |
| 422    | `TAG_TOO_LONG`                     | One or more tags exceed 64 characters. |
| 422    | `CREDENTIAL_CONTENT_BLOCKED`       | The content field matches a credential pattern (API key, private key, connection string with password). Store credentials in the Secrets Management system instead. |
| 422    | `INVALID_STRUCTURED_CONTENT`       | `content_type` is `"structured"` but `content` is not a valid JSON object. |

#### curl Example

```bash
curl -X POST https://api.laup.dev/v1/memory \
  -H "Authorization: Bearer $LAUP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "scope": "project",
    "scope_id": "proj_acme-checkout-service",
    "content_type": "decision",
    "content": "We decided to use JWT tokens with RS256 signing rather than HS256 for the checkout service authentication layer. RS256 allows the public key to be distributed to downstream services without exposing the signing secret. The private signing key is managed by HashiCorp Vault at secret/checkout/jwt-signing-key.",
    "source_tool": "claude-code",
    "tags": ["module:auth", "type:decision", "technology:jwt", "file:src/auth/token.go"]
  }'
```

#### TypeScript SDK Example

```typescript
import { LaupClient } from '@laup/sdk';

const client = new LaupClient({ apiKey: process.env.LAUP_API_KEY });

const memory = await client.memory.store({
  scope: 'project',
  scopeId: 'proj_acme-checkout-service',
  contentType: 'decision',
  content:
    'We decided to use JWT tokens with RS256 signing rather than HS256 for the ' +
    'checkout service authentication layer. RS256 allows the public key to be ' +
    'distributed to downstream services without exposing the signing secret. The ' +
    'private signing key is managed by HashiCorp Vault at secret/checkout/jwt-signing-key.',
  sourceTool: 'claude-code',
  tags: ['module:auth', 'type:decision', 'technology:jwt', 'file:src/auth/token.go'],
});

console.log(`Stored memory: ${memory.memoryId}`);
```

#### Python SDK Example

```python
import os
from laup import LaupClient

client = LaupClient(api_key=os.environ['LAUP_API_KEY'])

memory = client.memory.store(
    scope='project',
    scope_id='proj_acme-checkout-service',
    content_type='decision',
    content=(
        'We decided to use JWT tokens with RS256 signing rather than HS256 for the '
        'checkout service authentication layer. RS256 allows the public key to be '
        'distributed to downstream services without exposing the signing secret. The '
        'private signing key is managed by HashiCorp Vault at secret/checkout/jwt-signing-key.'
    ),
    source_tool='claude-code',
    tags=['module:auth', 'type:decision', 'technology:jwt', 'file:src/auth/token.go'],
)

print(f'Stored memory: {memory.memory_id}')
```

---

### PUT /v1/memory/{memory_id} — Update an Existing Memory

Updates the `content` and/or `tags` of an existing memory entry. The update uses optimistic concurrency control: the request must include the current `version` of the entry. If the version in the request does not match the current version in the store (because another actor has updated the entry since you last read it), the request returns HTTP 409 Conflict.

On a successful update, `updated_at` is refreshed to the current server time, `version` is incremented by 1, and the embedding is recomputed asynchronously to reflect the new content.

#### Request Body

```text
PUT https://api.laup.dev/v1/memory/{memory_id}
Content-Type: application/json
Authorization: Bearer <laup-api-key>
```

```json
{
  "content": "Updated content reflecting new understanding...",
  "tags": ["module:auth", "type:decision", "technology:jwt", "updated:2026-02-25"],
  "version": 1
}
```

Only `content`, `tags`, and `version` may be included in the update request body. `scope`, `scope_id`, `content_type`, `source_tool`, and all server-assigned fields are immutable after creation.

#### Response: 200 OK

Returns the complete updated memory object with the new `version` and `updated_at` values.

#### Error Responses

| Status | Error Code              | Condition |
|--------|-------------------------|-----------|
| 400    | `MISSING_VERSION`       | The `version` field was not included in the request body. |
| 401    | `UNAUTHORIZED`          | Invalid or missing API key. |
| 403    | `FORBIDDEN`             | The authenticated actor is not the original author and does not hold the project-admin or org-admin role. |
| 404    | `NOT_FOUND`             | No memory entry with the specified `memory_id` exists. |
| 409    | `VERSION_CONFLICT`      | The provided `version` does not match the current version. Read the current entry, incorporate the latest state, and retry with the updated version. |
| 422    | `CONTENT_TOO_LARGE`     | Updated content exceeds the 50 KB limit. |

#### curl Example

```bash
curl -X PUT https://api.laup.dev/v1/memory/mem_7f3a9c2e1b4d5e6f7a8b9c0d1e2f3a4b \
  -H "Authorization: Bearer $LAUP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "content": "We use JWT with RS256 signing. The Vault path was migrated to secret/v2/checkout/jwt-signing-key as of 2026-02-20.",
    "tags": ["module:auth", "type:decision", "technology:jwt", "file:src/auth/token.go"],
    "version": 1
  }'
```

#### TypeScript SDK Example

```typescript
import { LaupClient } from '@laup/sdk';

const client = new LaupClient({ apiKey: process.env.LAUP_API_KEY });

const updated = await client.memory.update('mem_7f3a9c2e1b4d5e6f7a8b9c0d1e2f3a4b', {
  content:
    'We use JWT with RS256 signing. The Vault path was migrated to ' +
    'secret/v2/checkout/jwt-signing-key as of 2026-02-20.',
  tags: ['module:auth', 'type:decision', 'technology:jwt', 'file:src/auth/token.go'],
  version: 1,
});

console.log(`Updated to version ${updated.version}`);
```

#### Python SDK Example

```python
import os
from laup import LaupClient

client = LaupClient(api_key=os.environ['LAUP_API_KEY'])

updated = client.memory.update(
    'mem_7f3a9c2e1b4d5e6f7a8b9c0d1e2f3a4b',
    content=(
        'We use JWT with RS256 signing. The Vault path was migrated to '
        'secret/v2/checkout/jwt-signing-key as of 2026-02-20.'
    ),
    tags=['module:auth', 'type:decision', 'technology:jwt', 'file:src/auth/token.go'],
    version=1,
)

print(f'Updated to version {updated.version}')
```

---

### DELETE /v1/memory/{memory_id} — Delete a Memory

Permanently deletes a single memory entry. The deletion is recorded in the LAUP audit log before the entry is removed. Deletion rights follow the access control model in DOC-204, Section 7: the authenticated actor must be the original author, or must hold the `project-admin` role for the entry's project (or `org-admin` for org-scope entries).

```text
DELETE https://api.laup.dev/v1/memory/{memory_id}
Authorization: Bearer <laup-api-key>
```

An optional `reason` query parameter can be provided for audit trail purposes:

```text
DELETE https://api.laup.dev/v1/memory/mem_7f3a9c2e1b4d5e6f7a8b9c0d1e2f3a4b?reason=superseded+by+updated+decision
```

#### Response: 204 No Content

A successful deletion returns HTTP 204 with an empty body.

#### Error Responses

| Status | Error Code    | Condition |
|--------|---------------|-----------|
| 401    | `UNAUTHORIZED` | Invalid or missing API key. |
| 403    | `FORBIDDEN`    | The authenticated actor does not have deletion rights for this entry. |
| 404    | `NOT_FOUND`    | No memory entry with the specified `memory_id` exists. |

#### curl Example

```bash
curl -X DELETE \
  "https://api.laup.dev/v1/memory/mem_7f3a9c2e1b4d5e6f7a8b9c0d1e2f3a4b?reason=superseded+by+updated+decision" \
  -H "Authorization: Bearer $LAUP_API_KEY"
```

#### TypeScript SDK Example

```typescript
import { LaupClient } from '@laup/sdk';

const client = new LaupClient({ apiKey: process.env.LAUP_API_KEY });

await client.memory.delete('mem_7f3a9c2e1b4d5e6f7a8b9c0d1e2f3a4b', {
  reason: 'superseded by updated decision',
});
```

#### Python SDK Example

```python
import os
from laup import LaupClient

client = LaupClient(api_key=os.environ['LAUP_API_KEY'])

client.memory.delete(
    'mem_7f3a9c2e1b4d5e6f7a8b9c0d1e2f3a4b',
    reason='superseded by updated decision',
)
```

---

## 5. Read API — Exact Lookup

### GET /v1/memory/{memory_id} — Get a Specific Memory by ID

Retrieves a single memory entry by its `memory_id`. This is the fastest retrieval path: the Memory Layer checks the Redis secondary index first, returning the entry in under 5ms on a cache hit. On a cache miss, the query falls through to PostgreSQL, completing at p95 under 50ms. Reading an entry updates its `last_accessed_at` timestamp.

```text
GET https://api.laup.dev/v1/memory/{memory_id}
Authorization: Bearer <laup-api-key>
```

#### Response: 200 OK

Returns the complete memory object.

```json
{
  "memory_id": "mem_7f3a9c2e1b4d5e6f7a8b9c0d1e2f3a4b",
  "scope": "project",
  "scope_id": "proj_acme-checkout-service",
  "content_type": "decision",
  "content": "We decided to use JWT tokens with RS256 signing...",
  "source_tool": "claude-code",
  "tags": ["module:auth", "type:decision", "technology:jwt"],
  "created_at": "2026-02-14T15:42:11Z",
  "updated_at": "2026-02-14T15:42:11Z",
  "expires_at": null,
  "last_accessed_at": "2026-02-25T10:35:00Z",
  "version": 1,
  "author_id": "user_alice_northam"
}
```

#### Error Responses

| Status | Error Code    | Condition |
|--------|---------------|-----------|
| 401    | `UNAUTHORIZED` | Invalid or missing API key. |
| 403    | `FORBIDDEN`    | The authenticated actor does not have read access to this entry's scope. |
| 404    | `NOT_FOUND`    | No memory entry with the specified `memory_id` exists, or it has expired. |

#### curl Example

```bash
curl https://api.laup.dev/v1/memory/mem_7f3a9c2e1b4d5e6f7a8b9c0d1e2f3a4b \
  -H "Authorization: Bearer $LAUP_API_KEY"
```

#### TypeScript SDK Example

```typescript
import { LaupClient } from '@laup/sdk';

const client = new LaupClient({ apiKey: process.env.LAUP_API_KEY });

const memory = await client.memory.get('mem_7f3a9c2e1b4d5e6f7a8b9c0d1e2f3a4b');

console.log(memory.content);
```

#### Python SDK Example

```python
import os
from laup import LaupClient

client = LaupClient(api_key=os.environ['LAUP_API_KEY'])

memory = client.memory.get('mem_7f3a9c2e1b4d5e6f7a8b9c0d1e2f3a4b')

print(memory.content)
```

---

### GET /v1/memory — List Memories with Filters

Returns a paginated list of memory entries matching the specified filters. This endpoint is suited for tag-based discovery, browsing a project's memory catalog, and bulk export patterns. It does not perform semantic similarity ranking; use `POST /v1/memory/search` when you want relevance-ranked results for a natural language query.

```text
GET https://api.laup.dev/v1/memory?scope=project&scope_id={id}&tags=module:auth&content_type=decision
Authorization: Bearer <laup-api-key>
```

#### Query Parameters

| Parameter      | Type                                              | Required | Description |
|----------------|---------------------------------------------------|----------|-------------|
| `scope`        | `"session" \| "project" \| "org"`                 | Yes      | Filter by scope. |
| `scope_id`     | `string`                                          | Yes      | Filter by the scope instance identifier. |
| `tags`         | `string` (comma-separated)                        | No       | Return only entries that have ALL of the specified tags. Example: `tags=module:auth,type:decision`. |
| `content_type` | `"fact" \| "decision" \| "conversation" \| "structured"` | No | Filter by content type. |
| `source_tool`  | `string`                                          | No       | Filter by the tool that created the entry. |
| `created_after` | `string (ISO 8601)`                              | No       | Return only entries created after this timestamp. |
| `created_before` | `string (ISO 8601)`                             | No       | Return only entries created before this timestamp. |
| `order_by`     | `"created_at" \| "last_accessed_at"`              | No       | Sort order. Default: `"created_at"` descending (most recent first). |
| `limit`        | `integer (1–100)`                                 | No       | Number of results per page. Default: 20, maximum: 100. |
| `cursor`       | `string`                                          | No       | Pagination cursor from a previous response's `next_cursor` field. |

#### Response: 200 OK

```json
{
  "items": [
    {
      "memory_id": "mem_7f3a9c2e1b4d5e6f7a8b9c0d1e2f3a4b",
      "scope": "project",
      "scope_id": "proj_acme-checkout-service",
      "content_type": "decision",
      "content": "We decided to use JWT tokens with RS256 signing...",
      "source_tool": "claude-code",
      "tags": ["module:auth", "type:decision", "technology:jwt"],
      "created_at": "2026-02-14T15:42:11Z",
      "updated_at": "2026-02-14T15:42:11Z",
      "expires_at": null,
      "last_accessed_at": "2026-02-25T09:14:03Z",
      "version": 1,
      "author_id": "user_alice_northam"
    }
  ],
  "total_count": 47,
  "limit": 20,
  "next_cursor": "eyJsYXN0X2lkIjoibWVtXzNjNGQ1ZTZmN2E4YjljMGQifQ=="
}
```

The `next_cursor` field is present when there are more results beyond the current page. Pass this value as the `cursor` query parameter in your next request to retrieve the subsequent page. When `next_cursor` is absent or null, you have reached the last page of results.

#### Error Responses

| Status | Error Code              | Condition |
|--------|-------------------------|-----------|
| 400    | `MISSING_SCOPE`         | The `scope` or `scope_id` parameter is missing. |
| 400    | `INVALID_LIMIT`         | `limit` is not between 1 and 100. |
| 401    | `UNAUTHORIZED`          | Invalid or missing API key. |
| 403    | `FORBIDDEN`             | The authenticated actor does not have read access to the specified scope. |

#### curl Example

```bash
curl "https://api.laup.dev/v1/memory?scope=project&scope_id=proj_acme-checkout-service&tags=module:auth&content_type=decision&limit=50" \
  -H "Authorization: Bearer $LAUP_API_KEY"
```

#### TypeScript SDK Example

```typescript
import { LaupClient } from '@laup/sdk';

const client = new LaupClient({ apiKey: process.env.LAUP_API_KEY });

// Fetch all decisions tagged with module:auth, handling pagination
const allAuthDecisions = [];
let cursor: string | undefined;

do {
  const page = await client.memory.list({
    scope: 'project',
    scopeId: 'proj_acme-checkout-service',
    tags: ['module:auth'],
    contentType: 'decision',
    limit: 100,
    cursor,
  });

  allAuthDecisions.push(...page.items);
  cursor = page.nextCursor;
} while (cursor);

console.log(`Found ${allAuthDecisions.length} auth decisions`);
```

#### Python SDK Example

```python
import os
from laup import LaupClient

client = LaupClient(api_key=os.environ['LAUP_API_KEY'])

# Fetch all decisions tagged with module:auth, handling pagination
all_auth_decisions = []
cursor = None

while True:
    page = client.memory.list(
        scope='project',
        scope_id='proj_acme-checkout-service',
        tags=['module:auth'],
        content_type='decision',
        limit=100,
        cursor=cursor,
    )
    all_auth_decisions.extend(page.items)
    cursor = page.next_cursor
    if not cursor:
        break

print(f'Found {len(all_auth_decisions)} auth decisions')
```

---

## 6. Read API — Semantic Search

### POST /v1/memory/search — Semantic Search Over Memories

The semantic search endpoint retrieves memory entries whose content is semantically similar to a natural language query, using vector embedding cosine similarity over the memory store. This is the primary retrieval mechanism for agents that need to find relevant context before starting a task, and the approach used by tool adapters during session initialization.

When you ask "What have we decided about authentication?", semantic search finds the relevant JWT decision entry even if your query uses different words than the stored content. This is fundamentally different from the list endpoint, which performs exact tag matching. Use semantic search any time the goal is relevance rather than precise enumeration.

The retrieval latency target is p95 under 300ms. This budget covers embedding model API latency (typically 50–100ms) plus vector index scan latency. For self-hosted LAUP deployments using a local embedding model, total latency is typically under 150ms.

```text
POST https://api.laup.dev/v1/memory/search
Content-Type: application/json
Authorization: Bearer <laup-api-key>
```

#### Request Body

| Field           | Type                              | Required | Description |
|-----------------|-----------------------------------|----------|-------------|
| `query`         | `string`                          | Yes      | The natural language query to search for. The query is embedded using the same model used to embed stored memories. Maximum 2,000 characters. |
| `scope`         | `"session" \| "project" \| "org"` | Yes      | The scope to search within. Note: session-scope memories are not embedded and cannot be returned by semantic search. |
| `scope_id`      | `string`                          | Yes      | The scope instance identifier to search within. |
| `limit`         | `integer (1–50)`                  | No       | Maximum number of results to return. Default: 10, maximum: 50. |
| `min_relevance` | `float (0.0–1.0)`                 | No       | Minimum cosine similarity score for a result to be included. Default: 0.5. Increase to 0.7 or higher to receive only closely matching results; lower for broader recall. |
| `filters`       | `object`                          | No       | Optional hard filters applied before scoring. See filter fields below. |
| `mode`          | `"semantic" \| "hybrid"`          | No       | Search mode. Default: `"hybrid"`. Hybrid mode combines semantic similarity with recency and access frequency scores for better results on most queries. Use `"semantic"` for pure similarity without recency weighting. |

**Filter object fields:**

| Field            | Type                              | Description |
|------------------|-----------------------------------|-------------|
| `content_type`   | `string[]`                        | Include only entries with one of the specified content types. |
| `tags`           | `string[]`                        | Include only entries that have ALL of the specified tags. |
| `source_tool`    | `string`                          | Include only entries created by this tool. |
| `created_after`  | `string (ISO 8601)`               | Include only entries created after this timestamp. |
| `created_before` | `string (ISO 8601)`               | Include only entries created before this timestamp. |
| `exclude_sources`| `string[]`                        | Exclude entries created by any of these tools. |

#### Response: 200 OK

Returns an array of memory entries augmented with a `relevance_score` field indicating the cosine similarity (or hybrid score, for `mode: "hybrid"`) between the query and the entry. Results are sorted by descending score.

```json
{
  "results": [
    {
      "memory_id": "mem_7f3a9c2e1b4d5e6f7a8b9c0d1e2f3a4b",
      "scope": "project",
      "scope_id": "proj_acme-checkout-service",
      "content_type": "decision",
      "content": "We decided to use JWT tokens with RS256 signing rather than HS256...",
      "source_tool": "claude-code",
      "tags": ["module:auth", "type:decision", "technology:jwt"],
      "created_at": "2026-02-14T15:42:11Z",
      "updated_at": "2026-02-14T15:42:11Z",
      "expires_at": null,
      "last_accessed_at": "2026-02-25T09:14:03Z",
      "version": 1,
      "author_id": "user_alice_northam",
      "relevance_score": 0.924
    },
    {
      "memory_id": "mem_a9b8c7d6e5f4a3b2c1d0e9f8a7b6c5d4",
      "scope": "project",
      "scope_id": "proj_acme-checkout-service",
      "content_type": "fact",
      "content": "The auth middleware validates JWTs on every request to /api/v1/* routes. Tokens expire after 15 minutes. Refresh tokens are stored in Redis with a 7-day TTL.",
      "source_tool": "cursor",
      "tags": ["module:auth", "type:fact", "technology:jwt"],
      "created_at": "2026-02-18T11:20:44Z",
      "updated_at": "2026-02-18T11:20:44Z",
      "expires_at": null,
      "last_accessed_at": "2026-02-25T09:14:05Z",
      "version": 1,
      "author_id": "user_bob_chen",
      "relevance_score": 0.871
    }
  ],
  "query_embedding_model": "text-embedding-3-small",
  "search_mode": "hybrid",
  "latency_ms": 187
}
```

The `latency_ms` field in the response reports the total server-side processing time for the search request, which is useful for monitoring and debugging retrieval performance.

#### Error Responses

| Status | Error Code              | Condition |
|--------|-------------------------|-----------|
| 400    | `MISSING_QUERY`         | The `query` field is absent or empty. |
| 400    | `QUERY_TOO_LONG`        | The query exceeds 2,000 characters. |
| 400    | `INVALID_SCOPE`         | `scope: "session"` was specified; session-scope memories do not support semantic search. |
| 401    | `UNAUTHORIZED`          | Invalid or missing API key. |
| 403    | `FORBIDDEN`             | The authenticated actor does not have read access to the specified scope. |
| 503    | `EMBEDDING_UNAVAILABLE` | The embedding model API is temporarily unavailable. Retry using the `Retry-After` header guidance. |

#### curl Example

```bash
curl -X POST https://api.laup.dev/v1/memory/search \
  -H "Authorization: Bearer $LAUP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "How do we handle authentication token signing?",
    "scope": "project",
    "scope_id": "proj_acme-checkout-service",
    "limit": 10,
    "min_relevance": 0.7,
    "mode": "hybrid",
    "filters": {
      "content_type": ["fact", "decision"],
      "tags": ["module:auth"]
    }
  }'
```

#### TypeScript SDK Example

```typescript
import { LaupClient } from '@laup/sdk';

const client = new LaupClient({ apiKey: process.env.LAUP_API_KEY });

const results = await client.memory.search({
  query: 'How do we handle authentication token signing?',
  scope: 'project',
  scopeId: 'proj_acme-checkout-service',
  limit: 10,
  minRelevance: 0.7,
  mode: 'hybrid',
  filters: {
    contentType: ['fact', 'decision'],
    tags: ['module:auth'],
  },
});

for (const result of results.results) {
  console.log(`[${result.relevanceScore.toFixed(3)}] ${result.content.slice(0, 80)}...`);
}
```

#### Python SDK Example

```python
import os
from laup import LaupClient

client = LaupClient(api_key=os.environ['LAUP_API_KEY'])

results = client.memory.search(
    query='How do we handle authentication token signing?',
    scope='project',
    scope_id='proj_acme-checkout-service',
    limit=10,
    min_relevance=0.7,
    mode='hybrid',
    filters={
        'content_type': ['fact', 'decision'],
        'tags': ['module:auth'],
    },
)

for result in results.results:
    print(f'[{result.relevance_score:.3f}] {result.content[:80]}...')
```

---

## 7. Memory Lifecycle API

The lifecycle API provides operations for managing the durability and retention of memory entries beyond the standard CRUD operations: extending TTLs, exporting memory data for compliance purposes, and bulk deletion by scope.

### POST /v1/memory/{memory_id}/extend — Extend a Memory's TTL

Extends the expiration time of a memory entry that has a non-null `expires_at`. This is used primarily by long-running agent sessions to prevent session-scope memories from expiring mid-session, and by workflows that need to keep project-scope entries alive beyond their configured default TTL.

```text
POST https://api.laup.dev/v1/memory/{memory_id}/extend
Content-Type: application/json
Authorization: Bearer <laup-api-key>
```

#### Request Body

```json
{
  "extend_by_seconds": 86400
}
```

| Field               | Type      | Required | Description |
|---------------------|-----------|----------|-------------|
| `extend_by_seconds` | `integer` | Yes      | Number of seconds to add to the current `expires_at`. The new expiration is `current_expires_at + extend_by_seconds`. If `expires_at` has already passed (the entry is expired), this call returns 404. |

#### Response: 200 OK

```json
{
  "memory_id": "mem_7f3a9c2e1b4d5e6f7a8b9c0d1e2f3a4b",
  "expires_at": "2026-02-27T10:30:00Z",
  "extended_by_seconds": 86400
}
```

#### curl Example

```bash
curl -X POST "https://api.laup.dev/v1/memory/mem_7f3a9c2e1b4d5e6f7a8b9c0d1e2f3a4b/extend" \
  -H "Authorization: Bearer $LAUP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"extend_by_seconds": 86400}'
```

#### TypeScript SDK Example

```typescript
import { LaupClient } from '@laup/sdk';

const client = new LaupClient({ apiKey: process.env.LAUP_API_KEY });

// Extend the TTL of a session memory by 24 hours
const result = await client.memory.extendTtl('mem_7f3a9c2e1b4d5e6f7a8b9c0d1e2f3a4b', {
  extendBySeconds: 86400,
});

console.log(`New expiration: ${result.expiresAt}`);
```

#### Python SDK Example

```python
import os
from laup import LaupClient

client = LaupClient(api_key=os.environ['LAUP_API_KEY'])

result = client.memory.extend_ttl(
    'mem_7f3a9c2e1b4d5e6f7a8b9c0d1e2f3a4b',
    extend_by_seconds=86400,
)

print(f'New expiration: {result.expires_at}')
```

---

### GET /v1/memory/export — Export All Memories for GDPR Compliance

Exports all memory entries for a given scope and scope ID in newline-delimited JSON (JSON Lines) format. Each line in the response body is a complete JSON memory object. This endpoint is designed for GDPR data portability requests (Article 20) and for backup purposes.

```text
GET https://api.laup.dev/v1/memory/export?scope=project&scope_id={id}
Authorization: Bearer <laup-api-key>
```

The export includes all entries regardless of their `content_type`, `source_tool`, or tag values. For org-scope exports, the caller must hold the `org-admin` role. For project-scope exports, the caller must hold the `project-admin` role.

#### Query Parameters

| Parameter   | Type                              | Required | Description |
|-------------|-----------------------------------|----------|-------------|
| `scope`     | `"project" \| "org"`              | Yes      | Scope to export. Session-scope export is not supported; session data is ephemeral by design. |
| `scope_id`  | `string`                          | Yes      | The project or org identifier to export. |
| `format`    | `"jsonl" \| "json"`               | No       | Response format. Default: `"jsonl"` (JSON Lines). Use `"json"` for a single JSON array, which is less efficient for large exports but easier to parse in simple scripts. |

#### Response: 200 OK

For `format=jsonl` (default), the response is `Content-Type: application/x-ndjson` with one JSON object per line:

```text
{"memory_id":"mem_7f3a9c2e1b4d5e6f7a8b9c0d1e2f3a4b","scope":"project",...}
{"memory_id":"mem_a9b8c7d6e5f4a3b2c1d0e9f8a7b6c5d4","scope":"project",...}
```

For large projects, the response is streamed. The client should consume the response body as a stream rather than buffering it entirely in memory.

#### curl Example

```bash
# Export all project memories to a file
curl "https://api.laup.dev/v1/memory/export?scope=project&scope_id=proj_acme-checkout-service" \
  -H "Authorization: Bearer $LAUP_API_KEY" \
  -o checkout-service-memories.jsonl
```

#### TypeScript SDK Example

```typescript
import { LaupClient } from '@laup/sdk';
import { createWriteStream } from 'fs';

const client = new LaupClient({ apiKey: process.env.LAUP_API_KEY });

const stream = await client.memory.exportStream({
  scope: 'project',
  scopeId: 'proj_acme-checkout-service',
});

const outputFile = createWriteStream('./checkout-service-memories.jsonl');
stream.pipe(outputFile);

await new Promise((resolve, reject) => {
  outputFile.on('finish', resolve);
  outputFile.on('error', reject);
});

console.log('Export complete');
```

#### Python SDK Example

```python
import os
from laup import LaupClient

client = LaupClient(api_key=os.environ['LAUP_API_KEY'])

with open('checkout-service-memories.jsonl', 'w') as f:
    for memory in client.memory.export(
        scope='project',
        scope_id='proj_acme-checkout-service',
    ):
        import json
        f.write(json.dumps(memory.to_dict()) + '\n')

print('Export complete')
```

---

### DELETE /v1/memory — Bulk Delete by Scope

Deletes all memory entries matching the specified scope and optional filter criteria. This endpoint is used for bulk cleanup: removing all session memories when a session ends cleanly, clearing memories for a decommissioned project, or executing a GDPR right-to-erasure request.

```text
DELETE https://api.laup.dev/v1/memory?scope=session&scope_id={id}&confirm=true
Authorization: Bearer <laup-api-key>
```

The `confirm=true` query parameter is mandatory. Omitting it returns HTTP 400. This requirement prevents accidental mass deletion from a misconfigured script.

#### Query Parameters

| Parameter   | Type                              | Required | Description |
|-------------|-----------------------------------|----------|-------------|
| `scope`     | `"session" \| "project" \| "org"` | Yes      | Scope to delete from. |
| `scope_id`  | `string`                          | Yes      | The scope instance to delete from. |
| `tags`      | `string` (comma-separated)        | No       | Delete only entries with ALL of these tags. If omitted, all entries in the scope are deleted. |
| `author_id` | `string`                          | No       | Delete only entries authored by this user. Used for right-to-erasure requests. |
| `confirm`   | `true`                            | Yes      | Must be `true`. |
| `dry_run`   | `boolean`                         | No       | If `true`, returns the count of entries that would be deleted without actually deleting them. |

#### Response: 200 OK

```json
{
  "deleted_count": 42,
  "dry_run": false
}
```

For `dry_run: true`:

```json
{
  "would_delete_count": 42,
  "dry_run": true
}
```

#### curl Example

```bash
# Dry run first — see how many session memories would be deleted
curl -X DELETE \
  "https://api.laup.dev/v1/memory?scope=session&scope_id=sess_c1a2b3d4e5f6a7b8c9d0e1f2a3b4c5d6&confirm=true&dry_run=true" \
  -H "Authorization: Bearer $LAUP_API_KEY"

# Then execute the deletion
curl -X DELETE \
  "https://api.laup.dev/v1/memory?scope=session&scope_id=sess_c1a2b3d4e5f6a7b8c9d0e1f2a3b4c5d6&confirm=true" \
  -H "Authorization: Bearer $LAUP_API_KEY"
```

#### TypeScript SDK Example

```typescript
import { LaupClient } from '@laup/sdk';

const client = new LaupClient({ apiKey: process.env.LAUP_API_KEY });

// Clean up all session memories when a session ends
const result = await client.memory.bulkDelete({
  scope: 'session',
  scopeId: 'sess_c1a2b3d4e5f6a7b8c9d0e1f2a3b4c5d6',
  confirm: true,
});

console.log(`Deleted ${result.deletedCount} session memories`);
```

#### Python SDK Example

```python
import os
from laup import LaupClient

client = LaupClient(api_key=os.environ['LAUP_API_KEY'])

result = client.memory.bulk_delete(
    scope='session',
    scope_id='sess_c1a2b3d4e5f6a7b8c9d0e1f2a3b4c5d6',
    confirm=True,
)

print(f'Deleted {result.deleted_count} session memories')
```

---

## 8. SDK Reference

LAUP provides official SDKs for TypeScript and Python. Both SDKs expose a consistent `client.memory` namespace that wraps all Memory API endpoints with typed interfaces, automatic retry with exponential backoff, and built-in pagination helpers.

### Installation

**TypeScript / Node.js:**

```bash
npm install @laup/sdk
```

**Python:**

```bash
pip install laup
```

### TypeScript SDK Quick Start

```typescript
import { LaupClient } from '@laup/sdk';

const client = new LaupClient({ apiKey: process.env.LAUP_API_KEY });

// Store a decision made during this session
const memory = await client.memory.store({
  scope: 'project',
  scopeId: 'proj_acme-checkout-service',
  contentType: 'decision',
  content: 'We use JWT with RS256 for authentication. See Vault at secret/checkout/jwt-signing-key.',
  sourceTool: 'claude-code',
  tags: ['module:auth', 'type:decision', 'technology:jwt'],
});

console.log(`Stored: ${memory.memoryId}`);

// Retrieve project context before starting a task
const context = await client.memory.search({
  query: 'authentication approach for the checkout service',
  scope: 'project',
  scopeId: 'proj_acme-checkout-service',
  limit: 5,
  minRelevance: 0.7,
});

for (const result of context.results) {
  console.log(`[${result.relevanceScore.toFixed(2)}] ${result.content}`);
}

// List all auth-related memories
const authMemories = await client.memory.list({
  scope: 'project',
  scopeId: 'proj_acme-checkout-service',
  tags: ['module:auth'],
});

console.log(`Found ${authMemories.totalCount} auth-related memories`);

// Clean up a session after it ends
await client.memory.bulkDelete({
  scope: 'session',
  scopeId: 'sess_c1a2b3d4e5f6a7b8c9d0e1f2a3b4c5d6',
  confirm: true,
});
```

The TypeScript SDK uses camelCase field names for all request and response objects, mapping automatically to the snake_case field names used in the REST API. For example, `scope_id` in the REST API is `scopeId` in the SDK, and `content_type` becomes `contentType`.

### Python SDK Quick Start

```python
import os
from laup import LaupClient

client = LaupClient(api_key=os.environ['LAUP_API_KEY'])

# Store a decision made during this session
memory = client.memory.store(
    scope='project',
    scope_id='proj_acme-checkout-service',
    content_type='decision',
    content='We use JWT with RS256 for authentication. See Vault at secret/checkout/jwt-signing-key.',
    source_tool='claude-code',
    tags=['module:auth', 'type:decision', 'technology:jwt'],
)

print(f'Stored: {memory.memory_id}')

# Retrieve project context before starting a task
context = client.memory.search(
    query='authentication approach for the checkout service',
    scope='project',
    scope_id='proj_acme-checkout-service',
    limit=5,
    min_relevance=0.7,
)

for result in context.results:
    print(f'[{result.relevance_score:.2f}] {result.content}')

# List all auth-related memories
auth_memories = client.memory.list(
    scope='project',
    scope_id='proj_acme-checkout-service',
    tags=['module:auth'],
)

print(f'Found {auth_memories.total_count} auth-related memories')

# Clean up a session after it ends
client.memory.bulk_delete(
    scope='session',
    scope_id='sess_c1a2b3d4e5f6a7b8c9d0e1f2a3b4c5d6',
    confirm=True,
)
```

The Python SDK uses snake_case field names throughout, matching the REST API directly. All methods are available both synchronously (as shown above) and asynchronously via `asyncio` using the `AsyncLaupClient` class.

### SDK Configuration Options

Both SDKs accept the following configuration at client initialization:

| Option         | TypeScript default  | Python default     | Description |
|----------------|---------------------|--------------------|-------------|
| `apiKey`       | (required)          | (required)         | Your LAUP API key. |
| `baseUrl`      | `https://api.laup.dev` | `https://api.laup.dev` | Override for self-hosted LAUP deployments. |
| `timeout`      | `30000` (ms)        | `30.0` (seconds)   | Request timeout. |
| `maxRetries`   | `3`                 | `3`                | Number of retries on 5xx errors and 429s. |
| `retryDelay`   | `1000` (ms)         | `1.0` (seconds)    | Initial retry backoff. Doubles on each retry (exponential). |

---

## 9. Common Patterns

This section provides complete, runnable code examples for the most common memory operations that tool integrators and skill authors need to implement.

### Store a Decision Made During This Session

When an agent session arrives at a significant architectural or implementation decision, store it immediately so that future sessions — in this tool or any other — can benefit from the reasoning.

```bash
curl -X POST https://api.laup.dev/v1/memory \
  -H "Authorization: Bearer $LAUP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "scope": "project",
    "scope_id": "proj_acme-checkout-service",
    "content_type": "decision",
    "content": "After evaluating three options for cart state persistence (Redis, PostgreSQL JSONB, and DynamoDB), we chose Redis with a 24-hour TTL. Rationale: cart data is highly volatile (reads >> writes), the 24-hour TTL aligns with our session lifetime, and we already operate a Redis cluster. DynamoDB was ruled out due to additional operational overhead and latency at our current scale. PostgreSQL JSONB was ruled out because it would block the payments write path under load.",
    "source_tool": "claude-code",
    "tags": ["module:cart", "type:decision", "technology:redis", "file:src/cart/store.go"]
  }'
```

```typescript
import { LaupClient } from '@laup/sdk';

const client = new LaupClient({ apiKey: process.env.LAUP_API_KEY });

async function storeDecision(
  projectId: string,
  content: string,
  tags: string[],
): Promise<string> {
  const memory = await client.memory.store({
    scope: 'project',
    scopeId: projectId,
    contentType: 'decision',
    content,
    sourceTool: 'my-tool',
    tags,
  });
  return memory.memoryId;
}

const memoryId = await storeDecision(
  'proj_acme-checkout-service',
  'After evaluating three options for cart state persistence (Redis, PostgreSQL JSONB, and DynamoDB), we chose Redis with a 24-hour TTL. Rationale: cart data is highly volatile, the TTL aligns with session lifetime, and we already operate Redis. DynamoDB ruled out due to operational overhead. PostgreSQL ruled out due to write path contention under load.',
  ['module:cart', 'type:decision', 'technology:redis', 'file:src/cart/store.go'],
);

console.log(`Decision stored as ${memoryId}`);
```

```python
import os
from laup import LaupClient

client = LaupClient(api_key=os.environ['LAUP_API_KEY'])

def store_decision(project_id: str, content: str, tags: list[str]) -> str:
    memory = client.memory.store(
        scope='project',
        scope_id=project_id,
        content_type='decision',
        content=content,
        source_tool='my-tool',
        tags=tags,
    )
    return memory.memory_id

memory_id = store_decision(
    'proj_acme-checkout-service',
    (
        'After evaluating three options for cart state persistence (Redis, PostgreSQL JSONB, '
        'and DynamoDB), we chose Redis with a 24-hour TTL. Rationale: cart data is highly '
        'volatile, the TTL aligns with session lifetime, and we already operate Redis. '
        'DynamoDB ruled out due to operational overhead. PostgreSQL ruled out due to write '
        'path contention under load.'
    ),
    ['module:cart', 'type:decision', 'technology:redis', 'file:src/cart/store.go'],
)

print(f'Decision stored as {memory_id}')
```

---

### Retrieve Relevant Project Context Before Starting a Task

Before beginning work on a task, fetch memories that are semantically relevant to the work area. This gives the agent the accumulated project knowledge it needs to avoid re-discovering constraints and to apply established conventions.

```bash
curl -X POST https://api.laup.dev/v1/memory/search \
  -H "Authorization: Bearer $LAUP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "cart and checkout service architecture, state management, persistence layer",
    "scope": "project",
    "scope_id": "proj_acme-checkout-service",
    "limit": 10,
    "min_relevance": 0.65,
    "mode": "hybrid"
  }'
```

```typescript
import { LaupClient } from '@laup/sdk';

const client = new LaupClient({ apiKey: process.env.LAUP_API_KEY });

async function getTaskContext(
  projectId: string,
  taskDescription: string,
): Promise<string> {
  const results = await client.memory.search({
    query: taskDescription,
    scope: 'project',
    scopeId: projectId,
    limit: 10,
    minRelevance: 0.65,
    mode: 'hybrid',
  });

  if (results.results.length === 0) {
    return 'No relevant project context found.';
  }

  const sections = results.results.map(
    (r) => `[${r.contentType.toUpperCase()} | score: ${r.relevanceScore.toFixed(2)}]\n${r.content}`,
  );

  return `## Relevant Project Context\n\n${sections.join('\n\n---\n\n')}`;
}

const context = await getTaskContext(
  'proj_acme-checkout-service',
  'Implement cart expiration and cleanup for abandoned carts',
);

console.log(context);
```

```python
import os
from laup import LaupClient

client = LaupClient(api_key=os.environ['LAUP_API_KEY'])

def get_task_context(project_id: str, task_description: str) -> str:
    results = client.memory.search(
        query=task_description,
        scope='project',
        scope_id=project_id,
        limit=10,
        min_relevance=0.65,
        mode='hybrid',
    )

    if not results.results:
        return 'No relevant project context found.'

    sections = [
        f'[{r.content_type.upper()} | score: {r.relevance_score:.2f}]\n{r.content}'
        for r in results.results
    ]

    return '## Relevant Project Context\n\n' + '\n\n---\n\n'.join(sections)

context = get_task_context(
    'proj_acme-checkout-service',
    'Implement cart expiration and cleanup for abandoned carts',
)

print(context)
```

---

### Pass Working Memory to Another Agent

When handing off work from one agent to another, you can store the current session's working state as a session-scope memory and pass the `memory_id` along with the handoff payload. The receiving agent reads the memory to resume context seamlessly.

For the complete Agent Handoff Packet protocol — including how the Orchestration Bus automatically enriches handoff packets with relevant project memories — see DOC-306 (Agent Handoff Protocol API Reference). The pattern below covers the manual case where a skill author explicitly packages working state.

```typescript
import { LaupClient } from '@laup/sdk';

const client = new LaupClient({ apiKey: process.env.LAUP_API_KEY });

// Source agent: store working state before handoff
async function packageWorkingMemoryForHandoff(
  sessionId: string,
  workingSummary: string,
  pendingFiles: string[],
): Promise<string> {
  const memory = await client.memory.store({
    scope: 'session',
    scopeId: sessionId,
    contentType: 'structured',
    content: {
      schema_type: 'handoff_working_state',
      summary: workingSummary,
      pending_modifications: pendingFiles,
      timestamp: new Date().toISOString(),
    },
    sourceTool: 'my-tool',
    tags: ['type:handoff', 'schema:handoff_working_state'],
    expiresAt: new Date(Date.now() + 72 * 60 * 60 * 1000).toISOString(), // 72 hours
  });
  return memory.memoryId;
}

// Target agent: read the working state on session start
async function resumeFromHandoff(memoryId: string): Promise<object> {
  const memory = await client.memory.get(memoryId);
  return memory.content as object;
}

const handoffMemoryId = await packageWorkingMemoryForHandoff(
  'sess_c1a2b3d4e5f6a7b8c9d0e1f2a3b4c5d6',
  'Implemented cart TTL logic. Pending: unit tests for edge cases in store.go and handler.go.',
  ['src/cart/store.go', 'src/cart/handler.go'],
);

console.log(`Pass this ID to the target agent: ${handoffMemoryId}`);
```

```python
import os
from datetime import datetime, timedelta, timezone
from laup import LaupClient

client = LaupClient(api_key=os.environ['LAUP_API_KEY'])

def package_working_memory_for_handoff(
    session_id: str,
    working_summary: str,
    pending_files: list[str],
) -> str:
    expires_at = (datetime.now(timezone.utc) + timedelta(hours=72)).isoformat()
    memory = client.memory.store(
        scope='session',
        scope_id=session_id,
        content_type='structured',
        content={
            'schema_type': 'handoff_working_state',
            'summary': working_summary,
            'pending_modifications': pending_files,
            'timestamp': datetime.now(timezone.utc).isoformat(),
        },
        source_tool='my-tool',
        tags=['type:handoff', 'schema:handoff_working_state'],
        expires_at=expires_at,
    )
    return memory.memory_id

handoff_memory_id = package_working_memory_for_handoff(
    'sess_c1a2b3d4e5f6a7b8c9d0e1f2a3b4c5d6',
    'Implemented cart TTL logic. Pending: unit tests for edge cases in store.go and handler.go.',
    ['src/cart/store.go', 'src/cart/handler.go'],
)

print(f'Pass this ID to the target agent: {handoff_memory_id}')
```

---

### List All Memories About Authentication in This Project

Use the list endpoint with tag filtering to enumerate all memories related to a specific module or topic, regardless of how they were worded.

```bash
curl "https://api.laup.dev/v1/memory?scope=project&scope_id=proj_acme-checkout-service&tags=module:auth&limit=100" \
  -H "Authorization: Bearer $LAUP_API_KEY"
```

```typescript
import { LaupClient } from '@laup/sdk';

const client = new LaupClient({ apiKey: process.env.LAUP_API_KEY });

async function getAllAuthMemories(projectId: string) {
  const allMemories = [];
  let cursor: string | undefined;

  do {
    const page = await client.memory.list({
      scope: 'project',
      scopeId: projectId,
      tags: ['module:auth'],
      limit: 100,
      cursor,
    });
    allMemories.push(...page.items);
    cursor = page.nextCursor;
  } while (cursor);

  // Separate by content type for structured output
  const decisions = allMemories.filter((m) => m.contentType === 'decision');
  const facts = allMemories.filter((m) => m.contentType === 'fact');

  console.log(`Auth knowledge base: ${decisions.length} decisions, ${facts.length} facts`);
  return allMemories;
}

await getAllAuthMemories('proj_acme-checkout-service');
```

```python
import os
from laup import LaupClient

client = LaupClient(api_key=os.environ['LAUP_API_KEY'])

def get_all_auth_memories(project_id: str) -> list:
    all_memories = []
    cursor = None

    while True:
        page = client.memory.list(
            scope='project',
            scope_id=project_id,
            tags=['module:auth'],
            limit=100,
            cursor=cursor,
        )
        all_memories.extend(page.items)
        cursor = page.next_cursor
        if not cursor:
            break

    decisions = [m for m in all_memories if m.content_type == 'decision']
    facts = [m for m in all_memories if m.content_type == 'fact']

    print(f'Auth knowledge base: {len(decisions)} decisions, {len(facts)} facts')
    return all_memories

get_all_auth_memories('proj_acme-checkout-service')
```

---

### Clean Up Expired Session Memories

When an agent session ends cleanly, delete all session-scope memories to free Redis capacity and remove transient working state that is no longer needed.

```bash
# Check how many would be deleted (dry run)
curl -X DELETE \
  "https://api.laup.dev/v1/memory?scope=session&scope_id=sess_c1a2b3d4e5f6a7b8c9d0e1f2a3b4c5d6&confirm=true&dry_run=true" \
  -H "Authorization: Bearer $LAUP_API_KEY"

# Execute the cleanup
curl -X DELETE \
  "https://api.laup.dev/v1/memory?scope=session&scope_id=sess_c1a2b3d4e5f6a7b8c9d0e1f2a3b4c5d6&confirm=true" \
  -H "Authorization: Bearer $LAUP_API_KEY"
```

```typescript
import { LaupClient } from '@laup/sdk';

const client = new LaupClient({ apiKey: process.env.LAUP_API_KEY });

async function cleanUpSession(sessionId: string): Promise<void> {
  // Dry run first to confirm scope
  const dryRun = await client.memory.bulkDelete({
    scope: 'session',
    scopeId: sessionId,
    confirm: true,
    dryRun: true,
  });

  console.log(`Session cleanup: ${dryRun.wouldDeleteCount} memories to be removed`);

  if (dryRun.wouldDeleteCount > 0) {
    const result = await client.memory.bulkDelete({
      scope: 'session',
      scopeId: sessionId,
      confirm: true,
    });
    console.log(`Cleaned up ${result.deletedCount} session memories`);
  }
}

await cleanUpSession('sess_c1a2b3d4e5f6a7b8c9d0e1f2a3b4c5d6');
```

```python
import os
from laup import LaupClient

client = LaupClient(api_key=os.environ['LAUP_API_KEY'])

def clean_up_session(session_id: str) -> None:
    # Dry run first to confirm scope
    dry_run = client.memory.bulk_delete(
        scope='session',
        scope_id=session_id,
        confirm=True,
        dry_run=True,
    )

    print(f'Session cleanup: {dry_run.would_delete_count} memories to be removed')

    if dry_run.would_delete_count > 0:
        result = client.memory.bulk_delete(
            scope='session',
            scope_id=session_id,
            confirm=True,
        )
        print(f'Cleaned up {result.deleted_count} session memories')

clean_up_session('sess_c1a2b3d4e5f6a7b8c9d0e1f2a3b4c5d6')
```

---

### Export Project Memories for GDPR Right-to-Erasure Request

When a user exercises their GDPR right-to-erasure rights, use the export endpoint to retrieve all memories authored by the user before deletion (for your own compliance records), then use the bulk delete endpoint with `author_id` to remove all their contributed memories.

```bash
# Step 1: Export the user's contributed memories for your records
curl "https://api.laup.dev/v1/memory/export?scope=project&scope_id=proj_acme-checkout-service" \
  -H "Authorization: Bearer $LAUP_API_KEY" \
  | grep '"author_id":"user_alice_northam"' \
  > alice-memories-backup.jsonl

# Step 2: Delete all memories authored by the user across all projects
# (Repeat for each project_id, or use the org-level erasure endpoint)
curl -X DELETE \
  "https://api.laup.dev/v1/memory?scope=project&scope_id=proj_acme-checkout-service&author_id=user_alice_northam&confirm=true" \
  -H "Authorization: Bearer $LAUP_API_KEY"
```

```typescript
import { LaupClient } from '@laup/sdk';
import { createWriteStream } from 'fs';

const client = new LaupClient({ apiKey: process.env.LAUP_API_KEY });

async function executeGdprErasure(
  projectId: string,
  userId: string,
  backupPath: string,
): Promise<void> {
  console.log(`Starting GDPR erasure for user ${userId} in project ${projectId}`);

  // Step 1: Export the project's memories and filter to this user for archival
  const allMemories = [];
  for await (const memory of client.memory.exportIterable({ scope: 'project', scopeId: projectId })) {
    if (memory.authorId === userId) {
      allMemories.push(memory);
    }
  }

  const backup = createWriteStream(backupPath);
  for (const memory of allMemories) {
    backup.write(JSON.stringify(memory) + '\n');
  }
  backup.end();
  console.log(`Archived ${allMemories.length} memories to ${backupPath}`);

  // Step 2: Delete this user's memories from the project
  const result = await client.memory.bulkDelete({
    scope: 'project',
    scopeId: projectId,
    authorId: userId,
    confirm: true,
  });

  console.log(`Erased ${result.deletedCount} memories authored by ${userId}`);
}

await executeGdprErasure(
  'proj_acme-checkout-service',
  'user_alice_northam',
  './gdpr-erasure-backup-alice.jsonl',
);
```

```python
import os
import json
from laup import LaupClient

client = LaupClient(api_key=os.environ['LAUP_API_KEY'])

def execute_gdpr_erasure(project_id: str, user_id: str, backup_path: str) -> None:
    print(f'Starting GDPR erasure for user {user_id} in project {project_id}')

    # Step 1: Export the user's authored memories for archival
    archived_count = 0
    with open(backup_path, 'w') as backup_file:
        for memory in client.memory.export(scope='project', scope_id=project_id):
            if memory.author_id == user_id:
                backup_file.write(json.dumps(memory.to_dict()) + '\n')
                archived_count += 1

    print(f'Archived {archived_count} memories to {backup_path}')

    # Step 2: Delete this user's memories from the project
    result = client.memory.bulk_delete(
        scope='project',
        scope_id=project_id,
        author_id=user_id,
        confirm=True,
    )

    print(f'Erased {result.deleted_count} memories authored by {user_id}')

execute_gdpr_erasure(
    'proj_acme-checkout-service',
    'user_alice_northam',
    './gdpr-erasure-backup-alice.jsonl',
)
```

---

## 10. Error Reference

All Memory API errors follow a consistent JSON response structure:

```json
{
  "error": {
    "code": "CONTENT_TOO_LARGE",
    "message": "The content field exceeds the maximum allowed size of 50 KB. Received 73,412 bytes.",
    "request_id": "req_8a9b0c1d2e3f4a5b6c7d8e9f0a1b2c3d",
    "documentation_url": "https://docs.laup.dev/api/memory/errors#content-too-large"
  }
}
```

The `request_id` field is present on all error responses and should be included when contacting LAUP support. The `documentation_url` links directly to this document's error reference section.

### Error Code Reference

---

#### 400 Bad Request

HTTP 400 errors indicate that the request body or query parameters contained invalid or missing values that the server cannot process. These are client errors; the request should be corrected before retrying.

| Error Code                  | Description |
|-----------------------------|-------------|
| `MISSING_REQUIRED_FIELD`    | A required field in the request body is absent. The error message specifies which field. |
| `INVALID_SCOPE`             | The `scope` field contains a value other than `"session"`, `"project"`, or `"org"`. |
| `INVALID_SCOPE_ID`          | The `scope_id` value does not correspond to any known session, project, or organization in the LAUP registry. Verify the identifier in the LAUP Admin Web UI. |
| `INVALID_CONTENT_TYPE`      | The `content_type` field contains a value other than `"fact"`, `"decision"`, `"conversation"`, or `"structured"`. |
| `MISSING_SCOPE`             | Both `scope` and `scope_id` are required but at least one is absent. |
| `MISSING_QUERY`             | The `query` field is absent or empty on a search request. |
| `QUERY_TOO_LONG`            | The `query` string in a search request exceeds 2,000 characters. |
| `MISSING_VERSION`           | An update request (`PUT /v1/memory/{id}`) was submitted without the required `version` field. |
| `INVALID_LIMIT`             | The `limit` parameter is not an integer between 1 and the endpoint-specific maximum. |
| `CONFIRM_REQUIRED`          | The `confirm=true` parameter is required for bulk delete operations but was not provided. |

---

#### 401 Unauthorized

```json
{
  "error": {
    "code": "UNAUTHORIZED",
    "message": "No valid API key was provided. Include your LAUP API key in the Authorization header as: Authorization: Bearer <laup-api-key>",
    "request_id": "req_0a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d"
  }
}
```

HTTP 401 is returned when no API key is provided or when the provided key is invalid (revoked, expired, or not recognized). Check that:

1. The `Authorization` header is present and uses the format `Bearer <key>`.
2. The API key has not been revoked in the LAUP Admin Web UI.
3. You are using the correct key for the environment (production keys do not work against staging deployments).

---

#### 403 Forbidden

```json
{
  "error": {
    "code": "INSUFFICIENT_SCOPE",
    "message": "Writing to org-scope memory requires the org-knowledge-curator or org-admin role. Your token has the project-contributor role on proj_acme-checkout-service.",
    "request_id": "req_1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e"
  }
}
```

HTTP 403 is returned when the authenticated actor's identity is valid but lacks the permissions required for the requested operation. Common causes:

| Error Code          | Cause |
|---------------------|-------|
| `INSUFFICIENT_SCOPE` | Attempting to write to org-scope memory without the `org-knowledge-curator` or `org-admin` role. |
| `FORBIDDEN`         | Attempting to update or delete a memory entry without being the original author and without holding the relevant admin role. |
| `SESSION_ISOLATION` | Attempting to read or write a session-scope memory for a session other than the one the token is scoped to. Session memory is strictly isolated to the creating session; this restriction is not configurable. |

---

#### 404 Not Found

```json
{
  "error": {
    "code": "NOT_FOUND",
    "message": "No memory entry with ID mem_7f3a9c2e1b4d5e6f7a8b9c0d1e2f3a4b was found. It may have been deleted or expired.",
    "request_id": "req_2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f"
  }
}
```

HTTP 404 is returned when the requested `memory_id` does not exist in the store. This can occur because the ID was mistyped, the entry was explicitly deleted, or the entry expired and was purged by the TTL expiration worker. Expired entries are not distinguished from non-existent entries in the 404 response — this is intentional to avoid leaking information about expired content.

---

#### 409 Conflict

```json
{
  "error": {
    "code": "VERSION_CONFLICT",
    "message": "The provided version (1) does not match the current version (2). Read the current entry, incorporate the latest state, and retry with version: 2.",
    "request_id": "req_3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a",
    "current_version": 2
  }
}
```

HTTP 409 is returned when an update request (`PUT /v1/memory/{id}`) fails optimistic concurrency validation. The `current_version` field in the error response tells you the version you should use in your retry. To resolve: fetch the current entry with `GET /v1/memory/{id}`, merge your intended changes with the current content, and resubmit the update with the version number from the fetched entry.

---

#### 422 Unprocessable Entity

HTTP 422 errors indicate that the request was well-formed and authenticated but could not be processed due to semantic constraints on the content.

| Error Code                    | Description |
|-------------------------------|-------------|
| `CONTENT_TOO_LARGE`           | The `content` field exceeds the 50 KB limit for this API. For larger content, consider splitting across multiple entries or storing a summary with a reference. |
| `TOO_MANY_TAGS`               | More than 20 tags were provided. The maximum is 20 tags per entry. |
| `TAG_TOO_LONG`                | One or more tags exceed the 64-character limit per tag. |
| `INVALID_TAG_FORMAT`          | A tag contains a character that is not permitted. Tags may contain alphanumeric characters, colons (`:`), hyphens (`-`), underscores (`_`), and forward slashes (`/`). |
| `INVALID_STRUCTURED_CONTENT`  | `content_type` is `"structured"` but the `content` field is not a valid JSON object. |
| `CREDENTIAL_CONTENT_BLOCKED`  | The `content` field matches a credential pattern (API key, private key PEM block, connection string with embedded password, or cloud provider credential format). Remove the credential and store it in the LAUP Secrets Management system instead. The specific pattern matched is not disclosed in the error message to avoid revealing detection logic. |
| `INVALID_EXPIRES_AT`          | The `expires_at` value is a timestamp in the past, or is not a valid ISO 8601 datetime string. |
| `SESSION_ENTRY_LIMIT_EXCEEDED`| A session has reached its maximum of 2,000 Session Memory entries. Evict old entries before writing new ones. |

---

#### 429 Too Many Requests

```json
{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Rate limit exceeded. Your plan allows 1,000 requests per minute. Retry after 23 seconds.",
    "request_id": "req_4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b",
    "retry_after_seconds": 23
  }
}
```

HTTP 429 is returned when the request rate for the authenticated API key exceeds the plan limit. The response includes a `Retry-After` HTTP header as well as the `retry_after_seconds` field in the error body. The LAUP SDKs handle 429 responses automatically using exponential backoff; if you are using the raw REST API, wait the specified number of seconds before retrying.

If you consistently hit the standard rate limit (1,000 requests/minute), contact your LAUP account representative to discuss upgrading to an Enterprise plan (10,000 requests/minute).

---

#### 503 Service Unavailable

```json
{
  "error": {
    "code": "MEMORY_STORE_UNAVAILABLE",
    "message": "The memory store is temporarily unavailable. This is typically a transient condition. Retry with exponential backoff. If this persists for more than 5 minutes, check the LAUP status page at https://status.laup.dev.",
    "request_id": "req_5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0c"
  }
}
```

HTTP 503 is returned when the Memory Layer's storage backend is temporarily unavailable due to a service disruption, maintenance window, or transient infrastructure failure. The `Retry-After` header is included when the expected downtime is known. If the 503 persists beyond 5 minutes, consult the LAUP platform status page.

Specific 503 error codes:

| Error Code                     | Description |
|--------------------------------|-------------|
| `MEMORY_STORE_UNAVAILABLE`     | The primary PostgreSQL store is temporarily unreachable. Affects project-scope and org-scope writes and reads. |
| `EMBEDDING_UNAVAILABLE`        | The embedding model API is temporarily unavailable. Affects semantic search requests. Exact-key lookup and tag-based listing continue to function during embedding outages. |
| `CACHE_UNAVAILABLE`            | The Redis cluster is temporarily unavailable. Exact-key lookups fall back to PostgreSQL with higher latency; session-scope memory operations are unavailable until Redis recovers. |

---

*This document is the authoritative API reference for the LAUP Memory & Context Layer. For the underlying storage design, memory taxonomy, and tool integration protocols, see DOC-204 (Context & Memory Layer Technical Design Document). For the Agent Handoff Packet protocol and how memory is incorporated into agent handoffs, see DOC-306 (Agent Handoff Protocol API Reference).*

*Related documents: DOC-204 (Memory Layer Design), DOC-201 (System Architecture), DOC-206 (Agent Handoff Protocol), DOC-209 (Identity and Auth ADR), DOC-306 (Agent Handoff Protocol API Reference).*
