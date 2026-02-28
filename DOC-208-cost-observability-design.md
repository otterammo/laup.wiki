# DOC-208: Cost & Observability System Design

# LAUP — LLM Agent Unification Provider

| Field          | Value                                           |
|----------------|-------------------------------------------------|
| Document ID    | DOC-208                                         |
| Version        | 1.0.0                                           |
| Status         | Draft                                           |
| Date           | 2026-02-25                                      |
| Authors        | Platform Architecture Team                      |
| Audience       | Engineering, Platform Operations, Finance       |
| Classification | Internal — Phase 2 Architecture                 |

---

## Table of Contents

1. [Overview](#1-overview)
2. [Cost Event Schema](#2-cost-event-schema)
3. [Data Ingestion Architecture](#3-data-ingestion-architecture)
4. [Attribution Model](#4-attribution-model)
5. [Cost Dashboard Design](#5-cost-dashboard-design)
6. [Budget Enforcement Integration](#6-budget-enforcement-integration)
7. [Cost Anomaly Detection](#7-cost-anomaly-detection)
8. [API Key Inventory and Cost Reduction](#8-api-key-inventory-and-cost-reduction)
9. [OpenTelemetry Integration](#9-opentelemetry-integration)
10. [Chargeback and Reporting](#10-chargeback-and-reporting)

---

## 1. Overview

### 1.1 The Economic Overhead Problem

The multi-tool AI developer stack in early 2026 carries a significant and growing economic cost that is almost entirely invisible to the organizations paying it. As documented in the source analysis (`llm-agent-ecosystem.md`, section 2.6), a developer using three to four premium AI tools faces recurring monthly expenditure of **$150–$350+** in subscription fees alone, before accounting for any direct API usage costs. At team scale, this aggregate becomes substantial; at organization scale, it frequently represents the largest untracked software expense category.

The problem has four distinct dimensions that compound each other:

**Subscription sprawl.** Each tool in the stack (Claude Code, Cursor, Windsurf, GitHub Copilot, Devin, and others) carries its own subscription tier. There is no discount mechanism, no consolidated billing view, and no analytical framework to determine whether the per-tool cost is justified by actual usage. Subscriptions frequently continue on autopilot long after a developer has stopped using a tool.

**API key sprawl.** Developers who use tools in API key mode — providing their own Anthropic, OpenAI, or Google API keys to configure tools rather than using a subscription — scatter credentials across dotfiles, per-tool configuration files, environment variables, and shell profiles. A developer running Claude Code, Aider, and OpenCode simultaneously may have the same Anthropic API key stored in three locations with no centralized inventory. This creates both a security exposure and an accounting problem: which tool generated which API charges is not deterministic from the billing statement alone.

**No cross-tool cost visibility.** Each tool that provides any usage reporting does so in isolation. Anthropic's console reports Claude Code usage; Cursor reports Cursor usage; the developer's Anthropic billing page shows raw token consumption with no tool attribution. There is no system that aggregates spend across all tools and all providers into a single view, let alone one that can answer questions such as "what did our team spend on AI-assisted development last quarter, broken down by project and by tool?"

**Duplicate API calls.** When a developer uses multiple tools simultaneously on the same project, semantically identical or highly similar model calls may be issued by multiple tools independently. A context-loading operation in Cursor and a related context-loading operation in Claude Code may both hit the same model endpoint with overlapping prompts. Without a unified proxy layer, these duplicates are invisible and unaddressable.

### 1.2 LAUP's Solution

The Cost & Observability system within LAUP addresses all four dimensions through a unified cost aggregation architecture with attribution. Rather than replacing any tool's billing relationship, LAUP operates as the observation and analysis layer above those relationships: intercepting usage events where possible, polling provider billing APIs for reconciliation, maintaining up-to-date pricing tables, and attributing every cost event to meaningful organizational dimensions — developer, team, project, and skill.

The architectural approach has three goals:

**Visibility.** Produce a unified cost picture that spans all tools, all model providers, and all developers within an organization. Make that picture queryable at any granularity, from individual API calls to organization-wide quarterly totals.

**Attribution.** Associate every cost event with the organizational context that generated it — which project it served, which developer triggered it, which LAUP skill (if any) initiated the model call, and which tool mediated the request. Attribution enables cost-justified decision-making about tool subscriptions, skill usage, and project investment.

**Control.** Integrate cost enforcement with the Permission Framework (DOC-205) so that budget policies are expressible as Cedar rules and are enforced with the same fail-closed semantics as security policies. Alert early, block at hard limits, and provide administrators with the levers to respond — budget increases, scope restrictions, or spend reallocation.

### 1.3 Relationship to Other Documents

The Cost & Observability system is the component referred to as the **Cost Aggregator** in DOC-201 (Section 4.7). This document provides the detailed internal design for that component. Key cross-document dependencies:

| Dependency                               | Document     |
|------------------------------------------|--------------|
| System architecture and component inventory | DOC-201   |
| Permission Framework and Cedar policy integration | DOC-205 |
| Orchestration Bus (event distribution)  | DOC-206      |
| MCP Registry (key inventory integration)| DOC-207      |
| Tool Adapter Layer (usage event emission)| DOC-210     |

---

## 2. Cost Event Schema

### 2.1 Design Goals

The cost event is the atomic unit of the Cost & Observability system. Every billable LLM operation — a model inference call, a cached token read, a tool call that incurs provider charges — produces exactly one cost event. The schema must satisfy four competing constraints:

- **Completeness:** The event must carry enough information to attribute the cost to all four attribution dimensions (developer, team, project, skill) without requiring downstream joins against external systems.
- **Neutrality:** The schema must accommodate all major providers and model families without provider-specific fields. Provider-specific data belongs in the `metadata` extension bag.
- **Deduplication safety:** The event must carry enough identifying information to detect and discard duplicate events when multiple ingestion paths report the same API call.
- **Observability alignment:** The schema must map cleanly to OpenTelemetry metric attributes so that cost events can be emitted as OTEL metrics without lossy translation.

### 2.2 Field Definitions

| Field                  | Type            | Required | Description |
|------------------------|-----------------|----------|-------------|
| `event_id`             | string (UUID v4) | Yes     | Globally unique identifier for this cost event. Used for deduplication across ingestion paths. |
| `timestamp`            | string (ISO 8601) | Yes    | UTC timestamp of the model call completion, to millisecond precision. Format: `YYYY-MM-DDTHH:mm:ss.sssZ`. |
| `ingestion_method`     | enum            | Yes      | How this event was collected: `litellm_proxy`, `tool_adapter`, `billing_api`, `estimated`. Determines confidence score. |
| `tool_id`              | string          | Yes      | Identifier of the tool that made the call. Canonical values: `claude-code`, `cursor`, `windsurf`, `gemini-cli`, `github-copilot`, `opencode`, `aider`, `continue-dev`, `devin`, `unknown`. |
| `developer_id`         | string (LAUP UUID) | Yes   | LAUP-assigned identifier for the developer who initiated the request. Resolved from the API key, session token, or proxy authentication. |
| `team_id`              | string (LAUP UUID) | No    | LAUP team identifier. Resolved from the developer's current team membership at event time. Null if the developer belongs to no team or team membership is ambiguous. |
| `project_id`           | string (LAUP UUID) | No    | LAUP project identifier. Resolved from the active project context at event time. Null if no project context is active. |
| `skill_id`             | string          | No       | Fully qualified LAUP skill identifier in the form `org-id/skill-name@version`. Present only when the model call was initiated by a LAUP-managed skill invocation. Null for direct model calls. |
| `model_provider`       | string          | Yes      | Canonical provider identifier: `anthropic`, `openai`, `google`, `mistral`, `cohere`, `meta`, `groq`, `together`, `aws-bedrock`, `azure-openai`, `gcp-vertex`, `other`. |
| `model_id`             | string          | Yes      | Provider-canonical model identifier as used in the API request. Examples: `claude-sonnet-4-6`, `gpt-4o`, `gemini-2.5-pro`, `llama-3.3-70b-instruct`. |
| `model_tier`           | enum            | No       | Derived field: `frontier`, `standard`, `economy`. Populated from pricing table lookup. |
| `input_tokens`         | integer         | Yes      | Number of input tokens in the model call, as reported by the provider. |
| `output_tokens`        | integer         | Yes      | Number of output tokens in the model call, as reported by the provider. |
| `cache_read_tokens`    | integer         | No       | Number of tokens read from the provider's prompt cache (applicable to Anthropic prompt caching). Zero if not applicable. |
| `cache_write_tokens`   | integer         | No       | Number of tokens written to the provider's prompt cache. Zero if not applicable. |
| `total_tokens`         | integer         | Yes      | Sum of input_tokens + output_tokens + cache_read_tokens + cache_write_tokens. Denormalized for query efficiency. |
| `estimated_cost_usd`   | number (decimal) | Yes     | Calculated cost in USD using current pricing from the LAUP pricing table. Precision: 8 decimal places. Labeled "estimated" because provider pricing may include volume discounts, negotiated rates, or credits not visible to LAUP. |
| `pricing_table_version`| string          | Yes      | Version identifier of the pricing table used for cost calculation. Enables cost recalculation when pricing tables are updated retroactively. |
| `session_id`           | string (UUID v4) | No      | Identifier for the tool session in which this call occurred. Used for session-level rollups. Populated by tool adapters that support session tracking. |
| `agent_id`             | string          | No       | Identifier for the specific agent instance (relevant for multi-agent or sub-agent scenarios). For Claude Code, this is the sub-agent Task identifier when applicable. |
| `mcp_server_id`        | string          | No       | LAUP MCP Registry identifier for the MCP server involved in this call, if the call was made in the context of an MCP tool operation. Enables tracking of third-party API costs mediated through MCP. Null if no MCP server was involved. |
| `request_id`           | string          | No       | The provider-assigned request ID returned in the API response. Used for cross-referencing with provider billing records. |
| `latency_ms`           | integer         | No       | End-to-end latency of the model call in milliseconds, from request dispatch to response receipt. |
| `attribution_confidence` | number (0.0–1.0) | Yes   | Confidence score for the attribution of this event to its stated dimensions. Derived from ingestion method and attribution resolution path. See Section 4.4. |
| `dedup_key`            | string          | Yes      | Deterministic deduplication key used to identify duplicate events from multiple ingestion paths. Computed as a hash of `(model_provider, model_id, request_id, input_tokens, output_tokens, timestamp)`. |
| `metadata`             | object          | No       | Extension bag for provider-specific or tool-specific data that does not fit the standard schema. Not indexed for queries; stored as opaque JSON. |

### 2.3 Complete JSON Example

The following example represents a cost event for a model call made through Claude Code while working on the `auth-service` project, triggered by the `org-acme/code-review@1.2.0` LAUP skill:

```json
{
  "event_id": "7f3a1b2c-4d5e-6f7a-8b9c-0d1e2f3a4b5c",
  "timestamp": "2026-02-25T14:32:07.441Z",
  "ingestion_method": "litellm_proxy",
  "tool_id": "claude-code",
  "developer_id": "dev-9a8b7c6d-5e4f-3a2b-1c0d-e9f8a7b6c5d4",
  "team_id": "team-1234abcd-ef56-7890-abcd-ef1234567890",
  "project_id": "proj-abcdef01-2345-6789-abcd-ef0123456789",
  "skill_id": "org-acme/code-review@1.2.0",
  "model_provider": "anthropic",
  "model_id": "claude-sonnet-4-6",
  "model_tier": "standard",
  "input_tokens": 12847,
  "output_tokens": 2341,
  "cache_read_tokens": 8200,
  "cache_write_tokens": 0,
  "total_tokens": 23388,
  "estimated_cost_usd": 0.02847600,
  "pricing_table_version": "anthropic-2026-02-01",
  "session_id": "sess-f1e2d3c4-b5a6-9788-cdef-012345678901",
  "agent_id": "subagent-0a1b2c3d-4e5f-6789-abcd-ef0123456789",
  "mcp_server_id": null,
  "request_id": "req_01XyzAbcDef123456789012",
  "latency_ms": 3847,
  "attribution_confidence": 0.97,
  "dedup_key": "a3f7b2c1d4e5f6a7b8c9d0e1f2a3b4c5",
  "metadata": {
    "anthropic_stop_reason": "end_turn",
    "claude_code_version": "1.12.3",
    "tool_call_count": 4,
    "prompt_cache_hit_ratio": 0.639
  }
}
```

The following example represents a model call made directly through Cursor (not via a LAUP skill), collected via the Anthropic Billing API polling path:

```json
{
  "event_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "timestamp": "2026-02-25T11:14:33.000Z",
  "ingestion_method": "billing_api",
  "tool_id": "cursor",
  "developer_id": "dev-1a2b3c4d-5e6f-7890-abcd-ef1234567890",
  "team_id": "team-1234abcd-ef56-7890-abcd-ef1234567890",
  "project_id": null,
  "skill_id": null,
  "model_provider": "anthropic",
  "model_id": "claude-sonnet-4-6",
  "model_tier": "standard",
  "input_tokens": 5120,
  "output_tokens": 873,
  "cache_read_tokens": 0,
  "cache_write_tokens": 0,
  "total_tokens": 5993,
  "estimated_cost_usd": 0.00726300,
  "pricing_table_version": "anthropic-2026-02-01",
  "session_id": null,
  "agent_id": null,
  "mcp_server_id": null,
  "request_id": null,
  "latency_ms": null,
  "attribution_confidence": 0.62,
  "dedup_key": "b4c5d6e7f8a9b0c1d2e3f4a5b6c7d8e9",
  "metadata": {
    "billing_api_workspace_id": "ws_anthropic_acme_main",
    "billing_period": "2026-02",
    "approximate_timestamp": true
  }
}
```

Note the lower `attribution_confidence` of 0.62 on the billing API event: the provider's billing records do not include developer-level attribution, so project_id is null and the developer attribution was resolved by matching the API key to a registered key in LAUP's key registry, which is a probabilistic rather than deterministic association.

### 2.4 Schema Versioning

The cost event schema is versioned using the `schema_version` field (implicit `"1.0"` for all events conforming to this document). When breaking changes are required, the schema version will be incremented and backward-compatibility processing will be provided for a deprecation window of no less than 90 days. Non-breaking additions (new optional fields) do not increment the schema version.

---

## 3. Data Ingestion Architecture

### 3.1 Ingestion Architecture Overview

Cost event collection operates across four distinct ingestion paths, ordered by data quality and attribution fidelity. Multiple paths may report the same API call; the deduplication subsystem ensures that each call is counted exactly once.

```text
  ┌─────────────────────────────────────────────────────────────────────────┐
  │                         LLM API PROVIDERS                               │
  │   Anthropic API     OpenAI API     Google AI API    Others (100+)        │
  └────────┬───────────────────┬──────────────────┬─────────────────────────┘
           │                   │                  │
           │ (all calls routed │                  │ (provider billing APIs
           │  through proxy)   │                  │  polled for reconcile)
           │                   │                  │
  ─────────┼───────────────────┼──────────────────┼─────────────────────────
           │                   │                  │
  ┌────────▼────────┐  ┌───────▼──────────┐  ┌───▼──────────────────────┐
  │  PATH 1         │  │  PATH 2           │  │  PATH 3                  │
  │  LiteLLM Proxy  │  │  Tool Adapter     │  │  Billing API Polling     │
  │  Integration    │  │  Hooks            │  │  (Anthropic, OpenAI,     │
  │                 │  │                   │  │   Google, etc.)          │
  │  Highest        │  │  Medium           │  │  Lower                   │
  │  fidelity       │  │  fidelity         │  │  fidelity                │
  │  confidence:    │  │  confidence:      │  │  confidence:             │
  │  0.95–1.00      │  │  0.75–0.92        │  │  0.50–0.72               │
  └────────┬────────┘  └───────┬──────────┘  └───┬──────────────────────┘
           │                   │                  │
           │                   │                  │
  ┌────────▼───────────────────▼──────────────────▼──────────────────────┐
  │                       PATH 4: Estimated Cost Modeling                 │
  │    (applied when token counts are available but cost data is not)     │
  │    confidence: 0.40–0.65                                              │
  └───────────────────────────────────────────────────────────────────────┘
           │                   │                  │               │
           │                   │                  │               │
  ┌────────▼───────────────────▼──────────────────▼───────────────▼──────┐
  │                        COST EVENT INGEST BUS                          │
  │         (Kafka / NATS JetStream topic: laup.cost.events.raw)          │
  └─────────────────────────────────┬─────────────────────────────────────┘
                                    │
  ┌─────────────────────────────────▼─────────────────────────────────────┐
  │                      DEDUPLICATION PROCESSOR                          │
  │   - Bloom filter pre-check on dedup_key (in-memory, O(1) lookup)      │
  │   - Confirmed duplicate: discard, increment dedup_discards metric     │
  │   - Not a duplicate: forward to enrichment pipeline                  │
  └─────────────────────────────────┬─────────────────────────────────────┘
                                    │
  ┌─────────────────────────────────▼─────────────────────────────────────┐
  │                       ENRICHMENT PIPELINE                             │
  │   1. Resolve developer_id from API key registry or session token      │
  │   2. Resolve team_id and project_id from developer's active context   │
  │   3. Look up pricing table → compute estimated_cost_usd               │
  │   4. Compute attribution_confidence score                             │
  │   5. Assign dedup_key if not already present                          │
  └─────────────────────────────────┬─────────────────────────────────────┘
                                    │
  ┌─────────────────────────────────▼─────────────────────────────────────┐
  │                         COST EVENT STORE                              │
  │   - Primary: time-series database (TimescaleDB or ClickHouse)         │
  │   - Raw events retained: 12 months                                    │
  │   - Pre-aggregated rollups: hourly, daily, monthly (materialized)     │
  │   - OTEL metric export: cost counters emitted as OTLP                 │
  └────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Path 1: LiteLLM Proxy Integration (Primary)

The highest-fidelity and most reliable ingestion path operates through a LiteLLM proxy layer. LiteLLM is an open-source, OpenAI-compatible proxy supporting 100+ model endpoints (documented in the source analysis, section 4.1). LAUP's Cost Aggregator can operate in two modes with respect to LiteLLM:

**Mode A: LAUP operates its own LiteLLM proxy instance.** LAUP deploys and manages a LiteLLM proxy as an internal service. Tool adapters are configured to route all model calls through this proxy endpoint. The proxy authenticates each request, forwards it to the appropriate provider, and emits a cost event for each completed call before returning the response. In this mode, every model call transits LAUP's infrastructure, providing complete visibility but requiring that the proxy be in the critical path of developer interactions.

**Mode B: LAUP integrates with a customer-operated LiteLLM proxy.** For organizations that already operate a LiteLLM proxy for unified model access, LAUP integrates with the proxy's callback system. LiteLLM's `success_callback` mechanism can POST completed call records to LAUP's ingest endpoint. This mode provides equivalent data quality without requiring LAUP to be in the call path, and it respects existing proxy infrastructure.

In both modes, LiteLLM emits per-request records that include: model provider, model identifier, input tokens, output tokens, cost (using LiteLLM's built-in cost calculation), latency, and request identifier. The LAUP ingest adapter normalizes these records into cost events, enriches them with LAUP-specific attribution fields, and emits them to the cost event bus.

The LiteLLM path achieves attribution confidence of 0.95–1.00 because the proxy sits directly in the call path and has access to the authenticated caller identity, the exact token counts from the provider response, and the provider-assigned request ID.

### 3.3 Path 2: Tool Adapter Hooks (Secondary)

Where LiteLLM proxy integration is not available or not configured, LAUP tool adapters intercept usage data emitted by the tools themselves. Each tool that exposes usage information in its response payloads or event hooks provides a data surface for this path.

The mechanism varies by tool:

**Claude Code.** Claude Code's `PostToolUse` hook receives the result of each tool execution. For model calls, the result includes the token usage object from the Anthropic API response. The adapter's PostToolUse hook extracts the token counts and emits a cost event with ingestion_method `tool_adapter`. The adapter has access to the authenticated LAUP session, providing reliable developer attribution.

**LiteLLM-backed tools (OpenCode, Aider in OpenAI-compatible mode).** Tools that accept an OpenAI-compatible endpoint can be pointed at LAUP's proxy, collapsing Path 2 into Path 1 for those tools.

**Cursor and Windsurf.** These IDE tools do not expose per-call usage data via a hook or event API accessible to external processes. The adapter for these tools falls back to Path 3 (billing API polling) for actual cost data, but may provide call-level data for session-level rollups if the tool's extension API exposes usage summaries.

**GitHub Copilot.** Copilot's subscription model means most usage is not attributable to individual API calls from the outside. The adapter records subscription cost as a fixed monthly allocation event rather than per-call events. Token-level data is unavailable.

Attribution confidence for tool adapter hooks ranges from 0.75 to 0.92. Developer attribution is reliable (the session is authenticated), but token counts may be approximate for tools that round or estimate usage in their exposed data.

### 3.4 Path 3: Billing API Integration (Tertiary)

LAUP maintains integrations with the billing and usage APIs of major model providers. These integrations poll for usage data on a configurable schedule (default: hourly) and serve two purposes: reconciliation against Paths 1 and 2, and coverage for tools not supported by those paths.

**Anthropic Billing API.** The Anthropic API exposes workspace-level usage data aggregated by model, workspace, and time period. LAUP polls this endpoint and uses the data to reconcile against proxy-collected events, detecting gaps where proxy coverage is incomplete. Attribution to individual developers requires correlating the workspace usage with the API keys registered in LAUP's key registry.

**OpenAI Usage API.** OpenAI's usage dashboard API provides organization-level token consumption by model and by date. LAUP polls this API and disaggregates the data using the key registry to attribute usage to the developer whose key generated the charges.

**Google Cloud Billing API.** For Gemini API usage, LAUP integrates with the Google Cloud Billing API to retrieve line items for Vertex AI / Gemini API charges, attributing them to the developer whose service account or API key generated the usage.

**Azure OpenAI Service.** LAUP integrates with the Azure Cost Management API for organizations using Azure-hosted OpenAI endpoints.

The billing API path achieves attribution confidence of 0.50–0.72. Attribution is probabilistic rather than deterministic: LAUP knows which API key generated the charges, and can use the key registry to identify the key's owner, but cannot reliably attribute usage to a specific project or skill without additional context.

### 3.5 Path 4: Estimated Cost Modeling (Fallback)

When token counts are available from tool adapters but cost data is not (for example, when a tool reports token usage without identifying the model precisely, or when using a provider whose billing API is not integrated), LAUP applies its pricing table to estimate cost.

The estimation path uses the following inputs:

- Token counts (input, output, cache)
- Model identifier (if available) or model tier (if only tier is known)
- Provider pricing table for the applicable billing period

Estimates are labeled with `ingestion_method: "estimated"` and an `attribution_confidence` of 0.40–0.65. The cost event store preserves the raw token counts alongside the estimated cost, enabling retroactive cost recalculation if a more accurate pricing figure becomes available.

### 3.6 Pricing Table Management

LAUP maintains an internal pricing table covering all supported model providers and their current published pricing per million input and output tokens. The table is structured as follows:

```json
{
  "provider": "anthropic",
  "model_id": "claude-sonnet-4-6",
  "effective_from": "2026-01-01T00:00:00Z",
  "effective_until": null,
  "input_cost_per_million_tokens": 3.00,
  "output_cost_per_million_tokens": 15.00,
  "cache_read_cost_per_million_tokens": 0.30,
  "cache_write_cost_per_million_tokens": 3.75,
  "currency": "USD",
  "source_url": "https://www.anthropic.com/pricing",
  "table_version": "anthropic-2026-02-01",
  "notes": "Standard API pricing. Volume discounts not reflected."
}
```

Pricing tables are updated by a scheduled job that polls provider pricing pages and compares against the current table. When a change is detected, the job creates a new pricing table entry with an `effective_from` date matching the announced change date, and notifies the platform operations team for manual review before the new entry becomes active in cost calculations. This human-in-the-loop gate prevents pricing errors from silently corrupting historical cost data.

The `pricing_table_version` field on every cost event allows retroactive recalculation: if a pricing table entry is corrected, the Cost Aggregator can identify all affected events and recompute their `estimated_cost_usd` values.

### 3.7 Deduplication

Because multiple ingestion paths may report the same API call — most commonly when both LiteLLM proxy events and billing API records cover the same call — the deduplication subsystem prevents double-counting.

Deduplication uses a two-stage approach:

**Stage 1: Bloom filter pre-check.** An in-memory Bloom filter is maintained for all `dedup_key` values seen in the current and prior rolling window (72 hours). The Bloom filter provides O(1) probabilistic membership testing: if the key is definitely not in the filter, the event is new and is forwarded immediately. If the key may be in the filter, Stage 2 is triggered.

**Stage 2: Exact lookup.** A confirmed duplicate check queries the cost event store for an event with a matching `dedup_key` within a ±5 minute window of the event's timestamp. If an exact match is found, the incoming event is discarded and a `dedup_discards` counter metric is incremented. If no match is found (Bloom filter false positive), the event is new and is forwarded.

The `dedup_key` is computed as a deterministic SHA-256 hash of the tuple `(model_provider, model_id, request_id, input_tokens, output_tokens, timestamp_truncated_to_minute)`. When `request_id` is null (common for billing API events), the key is computed without it, which reduces deduplication precision but is preferable to omitting deduplication entirely.

---

## 4. Attribution Model

### 4.1 Attribution Dimensions

Every cost event is attributed to up to four dimensions. Attribution is hierarchical: a cost event may have high-confidence attribution on the developer dimension and null attribution on the project dimension, and both cases are valid and handled gracefully.

| Dimension     | Identifier Type       | Description |
|---------------|-----------------------|-------------|
| Developer     | `developer_id`        | The LAUP-registered developer who made or triggered the model call. The most granular attribution dimension. |
| Team          | `team_id`             | The LAUP team to which the developer belongs at the time of the call. Resolved from the developer's active team membership. Where a developer belongs to multiple teams, the team associated with the active project context is used; if no project context is active, the developer's primary team is used. |
| Project       | `project_id`          | The LAUP project context active at the time of the call. Resolved from the tool adapter's active project context (typically, the repository or workspace the developer has open). |
| Skill         | `skill_id`            | The LAUP skill that triggered the model call, if any. Populated only when the call originated from a LAUP-managed skill invocation. |

### 4.2 Attribution Resolution Rules

Attribution is resolved at event enrichment time, using the following sources in priority order for each dimension:

**Developer attribution.** The enrichment pipeline attempts developer resolution in this order:

1. Authenticated LAUP session token (from LiteLLM proxy or tool adapter hook) — highest confidence
2. API key lookup in the LAUP key registry — the key is matched to its registered owner
3. IP address or machine fingerprint from the tool adapter's local agent — fallback when key registry lookup fails
4. Unresolved: event is attributed to the `unattributed` developer bucket

**Team attribution.** Once developer_id is resolved, team attribution is derived from the developer's team membership in the LAUP identity service. If the developer belongs to multiple teams, the active project context is used to select the correct team. If no project context is available and the developer has multiple teams, team_id is set to null and the event appears in all teams' unattributed buckets pending manual resolution.

**Project attribution.** The tool adapter's local agent reports the active project context (the repository root or workspace identifier) to LAUP as a session metadata field. The enrichment pipeline resolves this to a LAUP project_id using the project registry. If the active workspace does not correspond to any registered LAUP project, project_id is null.

**Skill attribution.** Skill attribution is injected at the source: when the Tool Adapter Layer intercepts a LAUP skill invocation, it tags the model call with the skill_id before the call reaches the model provider. This tagging occurs whether the call flows through LiteLLM (as a request header that is stripped before forwarding to the provider) or through a direct API call (as metadata passed to the cost event emitter).

### 4.3 Shared API Keys and Cost Allocation

When multiple developers or tools share a single API key — a common pattern in team settings where a single Anthropic workspace key is used by all developers — developer-level attribution from billing API data is not possible without additional context. LAUP handles this case as follows:

When the LAUP key registry records a key as shared (type: `team-shared`), billing API events using that key are attributed to the team rather than to an individual developer. Within the team's cost view, these events appear in an `unattributed (shared key)` line item. The Cost Dashboard surfaces these events with a recommendation to migrate to per-developer keys or to route all calls through the LiteLLM proxy (which provides developer-level attribution via authenticated sessions rather than API keys).

For proxy-mediated calls, developer attribution is always available regardless of how the underlying API key is configured, because the proxy authenticates each caller via their LAUP session token independently of the provider API key used for the upstream call.

### 4.4 Attribution Confidence Scoring

Each cost event carries an `attribution_confidence` score in the range 0.0–1.0 reflecting how reliably the event's attribution fields were determined. This score is used in the dashboard to indicate data quality and in anomaly detection to weight alerts.

| Attribution Confidence Range | Meaning |
|------------------------------|---------|
| 0.90–1.00 | Full attribution: all four dimensions resolved via authenticated session or proxy. |
| 0.75–0.89 | High confidence: developer resolved via key registry; team and project resolved from context. Skill attribution may be absent (direct call). |
| 0.50–0.74 | Medium confidence: developer resolved via key registry; project or team attribution is inferred or absent. Billing API source with key-to-developer mapping. |
| 0.25–0.49 | Low confidence: developer attribution is estimated (IP/machine fingerprint); project/team attribution absent. Estimated cost model applied. |
| 0.00–0.24 | Unattributed: no reliable mapping to any developer. Event placed in the `unattributed` bucket. |

The overall attribution confidence of a reporting period — the organization-wide percentage of cost dollars attributed with confidence >= 0.75 — is surfaced as a data quality metric in the admin dashboard. Organizations using the LiteLLM proxy for all model traffic will typically see attribution confidence above 0.92 across all events.

### 4.5 Unattributed Cost Bucket

Cost events that cannot be attributed to a specific developer (confidence < 0.25) are placed in an `unattributed` bucket at the organization level. The admin dashboard exposes investigation tools for this bucket:

- **Key fingerprinting:** Match the API key used to the set of registered keys, narrowing the attribution to a subset of developers.
- **Temporal correlation:** Correlate the unattributed call timestamps with tool adapter session data to identify which developer was active at the time.
- **Manual assignment:** Administrators can manually assign unattributed costs to a developer, team, or project. Manual assignments are audit-logged.
- **Bulk rules:** Administrators can define attribution rules such as "all calls from API key `sk-ant-xxx` made between 09:00–18:00 on weekdays assign to developer Alice" — useful for shared workstation scenarios.

---

## 5. Cost Dashboard Design

### 5.1 Data Freshness and Availability

The Cost Dashboard operates with the following freshness guarantees:

- **Real-time view:** 5-minute maximum lag. The dashboard's real-time views reflect all events ingested through LiteLLM proxy and tool adapter hooks within 5 minutes of the underlying API call completing.
- **Daily aggregates:** Available by 06:00 local time (configurable per organization timezone). Daily aggregates are pre-computed materialized views over the previous calendar day's events, including any billing API reconciliation events processed overnight.
- **Monthly summaries:** Available by the 2nd of each month, reflecting the prior month's complete data including final billing API reconciliation.
- **Historical range:** 12 months of queryable history. Events older than 12 months are moved to cold storage (accessible via export API but not through the interactive dashboard).

### 5.2 Developer View

The Developer View is the primary view for individual developers. It answers the question: "what am I spending on AI tools, and on what?"

**My Costs This Month.** A summary card showing the developer's total estimated API spend in the current calendar month, broken down by:

- By tool (Claude Code vs. Cursor vs. Aider, etc.)
- By model provider (Anthropic vs. OpenAI vs. Google)
- By project (which projects drove the most usage)
- By skill (which LAUP skills drove the most usage)

**Daily Spend Trend.** A time-series chart showing daily spend for the current month alongside the same period from the prior month, enabling the developer to identify days with unusually high activity and correlate them with the work they were doing.

**Session Breakdown.** A table of the developer's individual sessions (where session-level tracking is available), showing tokens consumed, cost, duration, and the top model calls within each session. Sessions are linked to the project and skill context that was active.

**Model Efficiency Metrics.** A derived view showing the developer's average cost per unit of output: cost per commit (using git event data from the tool adapters), cost per PR, and cost per skill invocation. These metrics help developers understand the efficiency of their AI usage and identify workflows that are unusually expensive relative to their output.

**Subscription vs. API Cost.** A breakdown comparing the developer's subscription costs (fixed monthly fees for tools like Cursor Pro, GitHub Copilot, etc.) against their direct API costs. This helps developers and their managers assess whether subscription tiers are appropriately sized.

**vs. Last Month.** Every summary metric includes a month-over-month comparison indicator (absolute delta and percentage change), enabling immediate identification of meaningful changes in spending patterns.

### 5.3 Team View

The Team View is designed for team leads and engineering managers. It answers: "how is my team spending on AI, and is the investment proportionate?"

**Team Cost Summary.** Total team spend for the current month, with a breakdown by:

- By developer: ranked from highest to lowest spend, with per-developer totals
- By project: which projects consumed the most AI budget
- By tool: distribution of spend across the tools the team uses
- By model: which models the team is predominantly using

**Top Cost Drivers.** A ranked list of the team's ten highest-cost events or sessions, with drill-down capability to inspect the specific model calls within each. This view is particularly useful for identifying runaway loops or unusually expensive one-off operations.

**Budget Status.** Visual budget utilization indicators for each configured budget: current period spend vs. budget limit, with color-coded status (green < 60%, yellow 60–80%, red > 80%, gray = over limit). Budget policies are configured in the Permission Framework (see Section 6).

**Skill ROI.** A view showing the team's cost per skill invocation across all installed LAUP skills, alongside qualitative productivity signals where available (PR merge rate, commit frequency on days with high skill usage). This helps team leads identify which skills are delivering value relative to their cost.

**Subscription Optimization.** A recommendation panel identifying team members with low utilization of subscribed tools, suggesting subscription tier downgrades or tool consolidation opportunities.

### 5.4 Organization View

The Organization View is designed for engineering leadership and finance teams. It provides the complete AI spend picture across all teams and developers.

**Total AI Spend.** Organization-wide totals for the current period, with trend lines covering the last 12 months. Separate tracking for:

- API costs (pay-per-token, directly attributable to model calls)
- Subscription costs (fixed fees, allocated per-developer based on license assignments)
- Infrastructure costs (LiteLLM proxy operating costs, LAUP platform costs, if applicable)

**By Team.** A heat map or ranked list of team-level spend, enabling comparison across teams of similar size and identifying teams with disproportionately high AI spend relative to their headcount or output metrics.

**By Tool Subscription vs. API Costs.** A stacked breakdown illustrating what fraction of total AI spend is in fixed subscription costs versus variable API costs. This ratio directly informs decisions about tool procurement and whether the organization should negotiate enterprise subscription deals versus maximizing API-first usage.

**Cost per Developer.** The organization's average and median AI cost per developer per month. Trend over time. Comparison against industry benchmarks where available.

**YoY Trend.** Year-over-year cost trend with annotations for significant events: new tool adoptions, team expansions, model pricing changes, skill library additions.

### 5.5 Project View

The Project View is designed for project managers and technical leads who want to understand the AI investment in a specific project.

**Total AI Investment.** Cumulative AI spend attributed to the project since its registration with LAUP, with a time-series breakdown by week or month.

**Cost per Commit.** Derived from the git event feed provided by tool adapters. For each commit merged to the project's default branch, the AI spend in the preceding session activity is attributed to that commit. This produces a cost-per-commit metric that can be tracked over the project lifecycle.

**Cost per PR.** Similar to cost per commit, but aggregated to the pull request level. Enables comparison of AI investment across PRs of similar scope.

**Cost by Phase.** If the project uses LAUP skill categories to label work phases (planning, implementation, review, testing), the dashboard displays a phase-by-phase cost breakdown. This is derived from the `skill_id` field on cost events: skills categorized as `phase:planning` contribute to the planning phase bucket, and so on.

**Developer Contribution Breakdown.** Within the project, which developers are generating the AI spend? This cross-references developer_id attribution with project_id attribution, producing a contributor-level breakdown of project AI investment.

### 5.6 Skill View

The Skill View is designed for skill authors and the team or organization administrators who manage the LAUP skill library.

**Cost per Invocation.** For each installed skill, the average, median, and 95th percentile cost per invocation. Computed from cost events where `skill_id` is non-null.

**Most Cost-Efficient Skills.** A ranked list of skills by cost per invocation, identifying the skills that deliver the most work relative to their token cost. This ranking is most meaningful in context of the skill's purpose: a cheap planning skill and a cheap implementation skill are both valuable but non-comparable.

**Skills with Anomalous Cost Patterns.** Skills whose cost per invocation has spiked significantly relative to their historical baseline. A skill whose prompt was recently edited to include much larger context may show an anomalous cost pattern that warrants review.

**Invocation Volume.** For each skill, the number of invocations per day/week/month, identifying the most-used skills and correlating usage volume with overall cost impact.

**Unused Skills.** Skills installed on a project but not invoked in the last 30 days, flagged for potential uninstallation to reduce skill registry clutter.

---

## 6. Budget Enforcement Integration

### 6.1 Architecture Overview

Budget enforcement in LAUP is not a separate system but an integration between the Cost Aggregator and the Permission Framework (DOC-205). Budget policies are expressed as Cedar policy rules that the Policy Evaluation Engine evaluates as part of its normal per-action decision flow. This integration means budget enforcement benefits from all the properties of the permission system: fail-closed behavior, audit logging, and emergency override capability.

The integration works as follows: the Cost Aggregator maintains real-time budget utilization state in Redis. Before each model call that transits the LiteLLM proxy or a LAUP-aware tool adapter, the adapter queries the budget state as an attribute in the Cedar policy evaluation request. The policy engine evaluates the budget-conditioned rule and returns allow or deny accordingly.

### 6.2 Budget Policy Structure

Budget policies are Cedar rules defined at the organization, team, project, or developer scope. The following example illustrates a team-level monthly budget policy:

```text
// Soft limit: warn at 80% of $500/month team budget
permit (
  principal in LAUP::Team::"team-1234abcd",
  action == LAUP::Action::"model:call",
  resource
)
when {
  context.budget.team_monthly_utilization_pct < 80
};

// Hard limit: deny when budget exhausted
forbid (
  principal in LAUP::Team::"team-1234abcd",
  action == LAUP::Action::"model:call",
  resource
)
when {
  context.budget.team_monthly_utilization_pct >= 100
  && !context.budget.grace_period_active
};
```

Budget policies support the following configurable parameters:

| Parameter | Description | Default |
|-----------|-------------|---------|
| `budget_limit_usd` | Maximum spend for the budget period | None (required) |
| `budget_period` | Billing period: `monthly`, `weekly`, `custom` | `monthly` |
| `soft_limit_pct` | Percentage of budget that triggers a soft limit alert | 80 |
| `hard_limit_pct` | Percentage of budget that triggers enforcement | 100 |
| `grace_period_minutes` | Time after hard limit before enforcement activates | 0 |
| `scope` | Budget scope: `org`, `team`, `project`, `developer` | `team` |

### 6.3 Soft Limit Behavior

When a developer's cumulative spend for the current period reaches the soft limit threshold (default: 80% of budget), the Cost Aggregator emits a `budget.soft_limit_reached` event to the Orchestration Bus. This event triggers:

1. A notification to the developer via the tool adapter (displayed as an in-tool warning message if the adapter supports it, and as an email/Slack notification if configured)
2. A notification to the team lead or budget owner
3. An updated budget utilization indicator on the Cost Dashboard for the affected developer, team, or project

The soft limit does not block any model calls. It serves as an early warning to allow budget owners to take action before the hard limit is reached.

### 6.4 Hard Limit Behavior

When the hard limit is reached (default: 100% of budget), budget-conditioned Cedar policies begin returning deny for new model calls through the LiteLLM proxy and LAUP-aware tool adapters. The developer receives a denial message explaining that their budget for the current period has been exhausted and providing contact information for requesting a budget increase.

Hard limit enforcement is applied per the standard policy evaluation semantics from DOC-205: denials are logged to the audit trail, and the developer's tool receives a structured denial response that it can display in a context-appropriate way.

Model calls that are already in flight at the moment the hard limit is reached are not interrupted. The hard limit applies to new calls initiated after the budget state transitions to exhausted.

### 6.5 Grace Period

The grace period parameter allows organizations to configure a window after the hard limit is crossed before enforcement activates. This is useful for teams that operate near their budget limits and want to avoid abrupt interruptions at end-of-month. During the grace period, model calls continue to be permitted, but every call triggers a notification to the developer and budget owner indicating that enforcement will activate at the end of the grace period.

A grace period of 0 (the default) means enforcement activates immediately when the hard limit is reached.

### 6.6 Budget Reset

At the end of each budget period, the Cost Aggregator resets the period's utilization counters and transitions all active hard-limit enforcement policies back to permit state. Budget resets for monthly periods occur at 00:00 UTC on the first day of each month. Budget reset events are written to the audit log.

For custom periods, the reset timestamp is configurable at the policy level. Organizations that align their AI budgets with a non-calendar-month fiscal cycle can set `budget_period: custom` with explicit `period_start` and `period_end` dates.

### 6.7 Emergency Budget Increase

Budget owners and platform administrators can issue an emergency budget increase via the Admin Web UI or the `laup budget extend` CLI command. An emergency increase takes effect within 60 seconds of being issued, as the updated budget limit is propagated to the Cedar policy context via the Orchestration Bus. Emergency increases are audit-logged with the issuing administrator's identity, the original limit, the new limit, the duration of the extension, and the stated justification.

---

## 7. Cost Anomaly Detection

### 7.1 Design Philosophy

Cost anomaly detection in LAUP is defensive: it is designed to catch scenarios that indicate a problem — a runaway agent loop, an accidentally misconfigured skill, an unexpected new tool accessing the organization's API keys — rather than to police normal usage variation. The detection subsystem operates asynchronously and does not participate in the real-time policy enforcement path, ensuring that anomaly detection latency and false positives do not affect developer experience.

All anomaly alerts are advisory. They are surfaced in the Cost Dashboard, delivered via the configured notification channel (email, Slack, webhook), and recorded in the audit log. Anomaly alerts do not trigger automatic enforcement actions unless the organization has explicitly configured budget policies that reference anomaly detection state.

### 7.2 Baseline Computation

The anomaly detection subsystem maintains a rolling 30-day baseline for each detection dimension. The baseline is computed as the exponentially weighted moving average (EWMA) of daily costs, with recent days weighted more heavily than older days. This approach adapts to genuine trend changes (a developer starting a high-intensity project) while still identifying outlier spikes.

Baselines are maintained at the following granularities:

- Per developer per tool (daily cost)
- Per developer overall (daily cost)
- Per team (daily cost)
- Per project (daily cost)
- Per skill (cost per invocation)

A developer who has been a LAUP user for fewer than 30 days has a partial baseline. For these users, the team's per-tool baseline is used as a proxy until the developer's individual baseline has 14 days of data.

### 7.3 Spike Detection

The spike detector triggers an alert when a developer's total daily cost across all tools exceeds five times their 30-day EWMA baseline in a single calendar day. This threshold is configurable at the organization level. The alert includes:

- The developer and tool involved
- The current day's cost vs. the baseline
- The magnitude of the spike (as a multiplier)
- A breakdown of the calls that contributed to the spike, sorted by cost
- A link to the developer's session details for the day in question

The five-times threshold is intentionally conservative to minimize false positives. In practice, a 5x spike typically indicates something genuinely unusual: a very long agentic session, an accidentally infinite loop, or a skill that was invoked in a context that caused it to generate unexpectedly large prompts.

### 7.4 New Tool Alert

The new tool detector triggers an alert when a cost event with a `tool_id` value not previously seen for the organization (within the last 90 days) arrives in the ingest pipeline. This serves as an early warning for shadow AI usage: a developer who starts using a new tool that accesses a shared API key will generate cost events attributed to an unknown tool, triggering a review.

The alert includes the tool identifier, the first event timestamp, the developer (if attributable), and the estimated cost of events from that tool in the current period.

New tool alerts are suppressed for 24 hours after a new tool adapter is registered in LAUP, to avoid alert noise during normal tool onboarding.

### 7.5 Duplicate Call Detection

The duplicate call detector identifies statistically improbable patterns of identical or near-identical API calls within short time windows. While the deduplication subsystem (Section 3.7) addresses the case where multiple ingestion paths report the same call, the duplicate call detector addresses the separate case of an agent or skill that is generating many legitimate-but-redundant calls due to a loop or misconfiguration.

The detector uses the following heuristic: if a developer generates more than N model calls with identical or highly similar input_token counts and the same model_id within a sliding M-minute window, a runaway loop alert is triggered. Default thresholds: N=10 calls, M=5 minutes, similarity threshold: input_token count within ±2%. These thresholds are configurable.

A runaway loop alert includes the call pattern details, the total cost accrued during the window, and a recommendation to check the active agent session. If budget policies are configured, the alert also indicates how much of the developer's budget has been consumed by the suspected loop.

---

## 8. API Key Inventory and Cost Reduction

### 8.1 The Key Sprawl Problem

The source analysis (`llm-agent-ecosystem.md`, section 2.6) documents API key sprawl as a compound problem: separate credentials per provider scattered across multiple tool configuration files. A developer running Claude Code, Aider, and OpenCode simultaneously may store their Anthropic API key in three separate configuration files, each managed independently. When the key needs to be rotated, all three locations must be updated. When the key is leaked, the blast radius is difficult to assess. When billing charges appear, there is no deterministic way to attribute which tool generated which calls.

LAUP's API Key Inventory system addresses all three aspects of this problem through the key registry, consolidation recommendations, usage analytics, and lifecycle management.

### 8.2 Key Registry

LAUP's key registry is a catalog of all API keys that are registered across all tools managed by LAUP. Keys are registered in two ways:

**Explicit registration.** A developer registers a key directly with LAUP via the CLI (`laup keys register --provider anthropic --key-name "my-anthropic-key"`) or the Admin Web UI. The key value is immediately forwarded to the secrets management system (HashiCorp Vault, AWS Secrets Manager, or equivalent) per Principle 3 of the system architecture (DOC-201), and only the opaque secret reference ID is stored in the registry. The registry record stores: provider, key name, owning developer, team, registered date, last-used date, and scope (personal, team-shared, or org-shared).

**Adapter-discovered registration.** When LAUP tool adapters are first connected to a tool, they inspect the tool's configuration file for API key references. Discovered keys are surfaced in the Admin Web UI with a prompt to register them with LAUP's secrets manager. Discovered but unregistered keys appear in a "pending registration" list and contribute to the unregistered key alert.

The registry does not store key values. The secrets management integration means that key values are never present in LAUP's data plane, consistent with Principle 3 (DOC-201: secrets never transit the platform in plaintext).

### 8.3 Key Consolidation Recommendations

When the key registry identifies that three or more registered tools share the same API key (identified by matching the opaque secret reference ID across tool configurations), LAUP generates a consolidation recommendation:

**Recommendation: Route all calls through the LiteLLM proxy.** Rather than configuring the same API key in three separate tools, configure each tool to use the LAUP LiteLLM proxy endpoint as its model API endpoint. The proxy holds the actual credential (via the secrets manager) and authenticates each tool's requests via per-tool LAUP tokens rather than raw API keys. Benefits of this consolidation:

- A single credential to rotate (the proxy's secrets manager reference), rather than three tool-specific configurations
- Developer-level attribution for all model calls, regardless of tool
- Unified rate limiting and cost tracking across all calls on the key
- A single audit trail for all API usage

Consolidation recommendations are surfaced in the Admin Web UI with a guided setup flow. They are advisory: LAUP presents the recommendation and the mechanism, but the developer or administrator decides whether to implement it.

### 8.4 Usage Analytics per Key

For each registered key, the key registry provides:

- **Total calls this period:** Number of model calls attributed to this key in the current billing period
- **Total cost this period:** Estimated USD cost of all calls on this key
- **Active tools:** Which tools are currently using this key
- **First use / last use:** Registration and most recent activity timestamps
- **Cost trend:** 30-day daily cost time series

These analytics are available in the Admin Web UI under the Key Inventory section, and are exportable via the REST API.

### 8.5 Unused Key Detection

Keys with no recorded activity for 30 consecutive days are flagged in the key registry as "inactive." Inactive keys are surfaced in the Admin Web UI with recommendations:

- **Rotate if the key may have been exposed:** If the key was stored in multiple locations (as identified by adapter discovery), rotation is recommended even if the key is simply inactive.
- **Revoke if the tool is no longer used:** If the tool that used the key is no longer registered with LAUP, and the key has no other registered tools, key revocation is recommended.
- **Investigate:** If the key shows no activity but was recently active, this may indicate a tool has changed how it accesses the API (for example, switching from API key mode to subscription mode), which would represent untracked usage.

The 30-day threshold is configurable per organization. Security-sensitive organizations may prefer a 14-day threshold; organizations with infrequently-used automation keys may prefer 90 days.

---

## 9. OpenTelemetry Integration

### 9.1 OTEL as the Observability Substrate

LAUP adopts OpenTelemetry (OTEL) as the universal observability standard for all instrumentation, consistent with Principle 7 (Standards-First) from the system architecture (DOC-201). All LAUP platform services — the Cost Aggregator, the LiteLLM proxy integration, the ingest pipeline, the enrichment pipeline, the deduplication processor, and the anomaly detection subsystem — emit OTEL traces, metrics, and logs. Operators can route this telemetry to any OTEL-compatible backend: Datadog, Grafana/Mimir, New Relic, Honeycomb, AWS X-Ray, Google Cloud Trace, or a self-hosted collector.

Cost events are not merely stored in the cost event database; they are also emitted as OTEL metrics so that operators who have invested in an existing observability platform can use that platform for cost monitoring and alerting without LAUP's native dashboard.

### 9.2 LAUP-Specific OTEL Attributes

All spans, metrics, and log records emitted by LAUP services carry a standard set of LAUP-specific attributes in addition to the standard OTEL semantic conventions:

| Attribute                    | Type   | Description |
|------------------------------|--------|-------------|
| `laup.tool_id`               | string | The tool identifier (e.g., `claude-code`, `cursor`) |
| `laup.developer_id`          | string | The LAUP developer UUID |
| `laup.team_id`               | string | The LAUP team UUID |
| `laup.project_id`            | string | The LAUP project UUID |
| `laup.skill_id`              | string | The LAUP skill identifier, if applicable |
| `laup.model_provider`        | string | The model provider (e.g., `anthropic`, `openai`) |
| `laup.model_id`              | string | The model identifier (e.g., `claude-sonnet-4-6`) |
| `laup.cost_event_id`         | string | The cost event UUID for spans associated with a specific cost event |
| `laup.session_id`            | string | The tool session UUID |
| `laup.budget.utilization_pct`| double | The developer's budget utilization percentage at the time of the call |
| `laup.attribution_confidence`| double | The attribution confidence score for the associated cost event |

These attributes are propagated on all spans through the W3C Trace Context headers (`traceparent`/`tracestate`) and are available as custom dimensions in any OTEL-compatible backend.

### 9.3 Cost Event Metrics

Cost events are emitted as OTEL metrics using the following metric definitions:

| Metric Name                         | Instrument Type | Unit    | Description |
|-------------------------------------|-----------------|---------|-------------|
| `laup.cost.tokens.input`            | Counter         | tokens  | Cumulative input tokens consumed |
| `laup.cost.tokens.output`           | Counter         | tokens  | Cumulative output tokens consumed |
| `laup.cost.tokens.cache_read`       | Counter         | tokens  | Cumulative cache-read tokens |
| `laup.cost.tokens.cache_write`      | Counter         | tokens  | Cumulative cache-write tokens |
| `laup.cost.usd`                     | Counter         | USD     | Cumulative estimated cost in USD |
| `laup.cost.events.total`            | Counter         | events  | Total cost events ingested |
| `laup.cost.events.deduplicated`     | Counter         | events  | Cost events discarded as duplicates |
| `laup.cost.budget.utilization`      | Gauge           | percent | Current budget utilization (0–100+) |
| `laup.cost.api_calls.latency`       | Histogram       | ms      | Model API call latency distribution |
| `laup.cost.anomalies.detected`      | Counter         | anomalies | Total anomalies detected by type |

All counter metrics carry the LAUP-specific attributes as dimensions, enabling arbitrary slicing in the backend (for example: `laup.cost.usd{laup.tool_id="cursor", laup.model_provider="anthropic", laup.team_id="..."}`).

### 9.4 Distributed Tracing

Every model call that transits the LiteLLM proxy generates an OTEL trace with the following span hierarchy:

```text
laup.proxy.model_call (root span)
  ├── laup.proxy.auth_validate
  ├── laup.proxy.policy_check
  ├── laup.proxy.provider_request (to Anthropic/OpenAI/etc.)
  ├── laup.proxy.cost_event_emit
  └── laup.proxy.response_return
```

All spans in the trace carry the full set of LAUP-specific attributes. The `laup.proxy.provider_request` span includes standard HTTP client span attributes per OTEL semantic conventions (HTTP method, URL scheme, status code) in addition to the LAUP attributes.

For tool adapter-mediated calls (not through the proxy), the tool adapter's local agent emits a synthetic span representing the model call with the LAUP attributes populated from the adapter's session context. This enables end-to-end trace correlation even for calls not transiting the proxy.

### 9.5 Helicone and LangSmith Compatibility

LAUP's OTEL attribute schema is designed to be compatible with the attribute conventions used by Helicone and LangSmith, two widely-used LLM observability platforms (documented in the source analysis, section 4.2). Organizations that use these platforms alongside LAUP can consume LAUP's OTEL output in their existing Helicone or LangSmith deployments without attribute schema conflicts.

The compatibility mapping is as follows:

| LAUP Attribute         | Helicone Equivalent       | LangSmith Equivalent     |
|------------------------|---------------------------|--------------------------|
| `laup.developer_id`    | `Helicone-User-Id`        | `langsmith.user_id`      |
| `laup.project_id`      | `Helicone-Property-*`     | `langsmith.project_name` |
| `laup.session_id`      | `Helicone-Session-Id`     | `langsmith.run_id`       |
| `laup.model_id`        | model (inferred)          | model (inferred)         |
| `laup.cost.usd`        | cost (computed by Helicone) | cost (computed by LS)  |

### 9.6 OTLP Exporter Configuration

LAUP's OTEL configuration is set at the organization level and specifies:

- **OTLP endpoint:** The URL of the customer's OTEL collector or a managed backend's ingest endpoint
- **Transport:** gRPC (default) or HTTP
- **Authentication:** Bearer token or API key passed as an OTLP exporter header
- **Export interval:** Metric export interval (default: 60 seconds)
- **Trace sampling rate:** Fraction of traces to export (default: 1.0 for all cost-related traces; configurable for high-volume deployments)
- **Attribute filtering:** Optional list of LAUP attributes to suppress from export (for example, omitting `laup.developer_id` from traces exported to a third-party backend for privacy reasons)

The OTEL exporter configuration is stored in LAUP's platform configuration store (not in the secrets manager, unless the exporter authentication token is a secret, in which case only the opaque reference is stored).

---

## 10. Chargeback and Reporting

### 10.1 Purpose and Audience

Chargeback reporting serves enterprise finance and IT governance use cases where AI infrastructure costs must be allocated to internal cost centers, business units, or client projects. The chargeback system transforms the Cost Aggregator's raw attribution data into reports suitable for internal accounting workflows.

The primary audience for chargeback reports is:

- **Finance teams** performing internal cost allocation at the end of each billing period
- **IT governance** teams tracking AI spend against approved budgets
- **Engineering leadership** building business cases for AI tooling investment
- **Client-facing teams** that need to attribute AI-assisted work to client engagements

### 10.2 Chargeback Report Structure

A chargeback report covers a defined billing period and breaks down AI spend by team, project, and (optionally) individual developer. The report includes both variable API costs and allocated fixed subscription costs. Fixed subscription costs are allocated pro-rata to teams based on their proportion of total API token consumption during the period, unless a different allocation rule is configured.

A standard chargeback report record has the following structure:

```json
{
  "report_id": "chargeback-2026-02-acme-engineering",
  "organization_id": "org-acme",
  "billing_period": {
    "start": "2026-02-01T00:00:00Z",
    "end": "2026-02-28T23:59:59Z"
  },
  "generated_at": "2026-03-01T06:14:22Z",
  "currency": "USD",
  "line_items": [
    {
      "team_id": "team-platform-eng",
      "team_name": "Platform Engineering",
      "project_id": "proj-auth-service",
      "project_name": "Auth Service",
      "cost_type": "api_usage",
      "model_provider": "anthropic",
      "model_id": "claude-sonnet-4-6",
      "input_tokens": 48291047,
      "output_tokens": 8372819,
      "estimated_cost_usd": 288.47,
      "allocated_subscription_cost_usd": 42.00,
      "total_allocated_cost_usd": 330.47,
      "cost_center_code": "CC-4421",
      "developer_count": 3
    }
  ],
  "totals": {
    "api_cost_usd": 1847.22,
    "subscription_cost_usd": 620.00,
    "total_cost_usd": 2467.22,
    "unattributed_cost_usd": 48.33,
    "unattributed_pct": 1.96
  },
  "data_quality": {
    "attribution_coverage_pct": 98.04,
    "events_with_confidence_gte_0_75_pct": 91.2
  }
}
```

### 10.3 Export Formats

Chargeback reports are available in the following export formats:

**CSV.** A flat line-item export suitable for import into spreadsheet tools (Excel, Google Sheets) or internal accounting systems. Column headers match the JSON line item field names. One row per (team, project, model_provider, model_id) combination.

**JSON API.** The REST API endpoint `GET /v1/orgs/{org}/reports/chargeback?period=2026-02&format=json` returns the full chargeback report as structured JSON. The API supports filtering by team, project, or cost_center_code. Pagination is supported for reports with large numbers of line items.

**Cost Center Summary.** A condensed variant that groups line items by cost center code rather than by team and project, suitable for organizations that map AI spend to finance's cost center taxonomy.

All exports include the `data_quality` block documenting attribution coverage and confidence levels, ensuring that finance teams are aware of any unattributed spend included in the report totals.

### 10.4 Integration with Cloud Billing APIs

For organizations that manage their AI API spend through cloud provider accounts (Anthropic on AWS Marketplace, OpenAI on Azure, Google Gemini on GCP Billing), LAUP integrates with the corresponding cloud billing APIs to ingest authoritative billing data for reconciliation:

**AWS Cost Explorer.** LAUP queries the AWS Cost Explorer API for line items tagged with the organization's AI tooling cost allocation tags. The Cost Explorer integration provides the authoritative billed amount (including any committed use discounts or Savings Plan coverage) rather than LAUP's estimated cost.

**GCP Cloud Billing.** LAUP queries the GCP Billing API for BigQuery billing exports associated with the organization's GCP project. Vertex AI and Gemini API charges are ingested and reconciled against LAUP's estimated costs.

**Azure Cost Management.** LAUP queries the Azure Cost Management API for usage details associated with the organization's Azure subscription. Azure OpenAI Service charges are ingested for reconciliation.

When cloud billing API data is available, it is used to produce **reconciled chargeback reports** that show both LAUP's estimated cost and the provider-confirmed billed amount side by side. Discrepancies above a configurable threshold (default: 5%) trigger a reconciliation alert.

### 10.5 Automated Report Scheduling

Chargeback reports can be scheduled for automatic generation and delivery. The scheduler supports:

- **Monthly reports:** Generated on the 1st business day of each month, covering the prior calendar month
- **Custom period reports:** One-time or recurring reports for non-standard periods (quarterly, project-lifecycle-aligned, etc.)
- **Delivery channels:** Email (PDF or CSV attachment), Slack (summary notification with download link), or webhook POST to an internal system endpoint

Report schedules are configured in the Admin Web UI under Finance > Chargeback Reports. Access to chargeback report configuration requires the `finance-admin` role in LAUP's RBAC system.

All scheduled report delivery events are recorded in the audit log, including the recipients, the delivery timestamp, and the report_id.

---

*This document is part of the LAUP Phase 2 Architecture Series. The Cost & Observability System described herein is designed to be implemented in concert with the Policy Evaluation Engine (DOC-205), the Orchestration Bus (DOC-206), the MCP Registry (DOC-207), and the Tool Adapter Layer (DOC-210). All architectural decisions deferred in this document will be resolved in the corresponding ADR documents (DOC-209 through DOC-212).*
