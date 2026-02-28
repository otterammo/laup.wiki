# DOC-308: Cost & Observability Integration Guide

# LAUP — LLM Agent Unification Provider

| Field          | Value                                              |
|----------------|----------------------------------------------------|
| Document ID    | DOC-308                                            |
| Version        | 1.0.0                                              |
| Status         | Draft                                              |
| Date           | 2026-02-25                                         |
| Authors        | Platform Engineering Team                          |
| Audience       | Tool Integration Engineers, Org Admins, FinOps     |
| Classification | Internal — Phase 3 Development                     |
| Depends On     | DOC-208 (Cost & Observability System Design)       |

---

## Table of Contents

1. [Overview](#1-overview)
2. [Cost Event Schema](#2-cost-event-schema)
3. [Instrumentation Guide for Adapter Authors](#3-instrumentation-guide-for-adapter-authors)
4. [LiteLLM Proxy Integration](#4-litellm-proxy-integration)
5. [Pricing API](#5-pricing-api)
6. [OpenTelemetry Integration](#6-opentelemetry-integration)
7. [Cost Dashboard Usage](#7-cost-dashboard-usage)
8. [Budget Alert Configuration](#8-budget-alert-configuration)
9. [API Key Inventory](#9-api-key-inventory)
10. [Chargeback Reports](#10-chargeback-reports)

---

## 1. Overview

### 1.1 The Economic Overhead Problem

A developer running three to four AI tools in 2026 — a code assistant, an IDE copilot, a CLI agent, and a reasoning tool — accumulates $150 to $350 or more per month in subscription fees before a single token is billed. That figure does not include direct API usage costs, which compound on top of subscriptions for developers who operate tools in API key mode. At team scale, the unchecked aggregate of these costs becomes the largest untracked line item in many engineering budgets. At organization scale, it routinely exceeds what the same organizations spend on their entire SaaS observability stack.

The economic overhead problem has four compounding dimensions.

**Subscription sprawl.** Each AI tool in the developer stack carries its own pricing tier and billing relationship. Claude Code, Cursor, Windsurf, GitHub Copilot, Devin, and OpenCode each bill independently. There is no cross-tool discount mechanism, no consolidated billing view, and no analytical framework to answer the question: is this subscription justified by the usage it generates? Subscriptions continue on autopilot long after tools are abandoned, because no system surfaces their ongoing cost against zero measurable activity.

**API key sprawl.** Developers who operate tools in API key mode — providing their own Anthropic, OpenAI, or Google credentials to configure tools rather than paying a subscription — scatter those credentials across dotfiles, per-tool configuration files, shell environment exports, and CI secrets. A developer running Claude Code, Aider, and OpenCode simultaneously may have the same Anthropic API key stored in three separate files, each managed independently. When a key must be rotated, all three locations must be updated. When charges appear on the Anthropic billing statement, there is no deterministic way to determine which tool generated which calls.

**No cross-tool cost visibility.** Every tool that surfaces any usage data does so in isolation. Anthropic's console reports token consumption within its workspace; Cursor's dashboard reports Cursor-specific usage; the developer's billing statement shows aggregate charges. No system aggregates this information across all tools and all providers into a unified view, and none can answer questions such as "what did the platform team spend on AI-assisted development last quarter, by project?" without manual reconciliation spreadsheets.

**Duplicate API calls.** When a developer uses multiple tools simultaneously on the same project, semantically identical model calls may be issued independently by different tools. Context-loading operations in Cursor and related context-loading operations in Claude Code may overlap substantially. Without a unified proxy layer, this duplication is invisible and impossible to measure, let alone eliminate.

### 1.2 LAUP's Cost and Observability System

LAUP's Cost & Observability system unifies all four dimensions through a single architecture built on three goals: visibility, attribution, and control.

**Visibility** means a unified cost picture that spans all tools, all model providers, and all developers within an organization, queryable at any granularity from individual API calls to organization-wide quarterly totals.

**Attribution** means associating every cost event with the organizational context that generated it: which developer triggered it, which team that developer belongs to, which project the work served, and which LAUP skill initiated the call. Attribution at this resolution enables cost-justified decision-making about tool subscriptions, project investment, and skill library composition.

**Control** means integrating cost enforcement with LAUP's Permission Framework (DOC-205) so that budget policies are expressible as Cedar rules and are enforced with the same fail-closed semantics as security policies. Alert early, block at hard limits, and give administrators the tools to respond.

The architecture achieves these goals through four ingestion paths — LiteLLM proxy integration (highest fidelity), tool adapter hooks, provider billing API polling, and estimated cost modeling — that collectively cover all tools in the ecosystem regardless of whether they can be instrumented directly. The LiteLLM proxy path is preferred because it provides attribution confidence of 0.95–1.00 by sitting directly in the call path with an authenticated session identity for every request.

### 1.3 Audiences for This Guide

This guide addresses two audiences with distinct responsibilities.

**Tool adapter authors** are engineers who build or maintain LAUP adapters for specific AI tools. Sections 3, 4, 5, and 6 are primarily for this audience. They describe how to instrument a tool adapter to emit cost events, how to configure tools to route through the LiteLLM proxy (which handles emission automatically), how to call the Pricing API to calculate costs, and how to emit properly attributed OpenTelemetry spans.

**Organization administrators and FinOps teams** are the people who configure budgets, review the cost dashboard, produce chargeback reports, and manage API key hygiene. Sections 7, 8, 9, and 10 are primarily for this audience. They describe how to navigate and use the cost dashboard, how to configure budget alerts and hard limits, how to audit and consolidate API keys, and how to generate and schedule chargeback reports for finance.

Both audiences benefit from understanding the cost event schema in Section 2, which is the data structure that the entire system is built around.

### 1.4 Relationship to the Design Document

This guide is the developer-facing integration companion to DOC-208 (Cost & Observability System Design). DOC-208 describes the internal architecture — the ingestion pipeline, the deduplication subsystem, the enrichment pipeline, the anomaly detection engine, and the data store. This guide describes what you, as an adapter author or organization administrator, need to do to participate in that architecture. When this guide refers to a design decision, the canonical source is DOC-208.

---

## 2. Cost Event Schema

### 2.1 The Cost Event as the Atomic Unit

Every billable LLM operation produces exactly one cost event. A cost event is a structured JSON record that carries enough information to attribute the cost to all four organizational dimensions (developer, team, project, skill), to calculate the USD cost from token counts using the current pricing table, to deduplicate against events from other ingestion paths, and to map cleanly to OpenTelemetry metric attributes.

Cost events flow through the LAUP ingest pipeline — through deduplication, enrichment, and storage — and ultimately power the Cost Dashboard, the budget enforcement system, and the chargeback reporting system. If you are building a tool adapter, every model call your adapter intercepts should produce one cost event. If you are configuring the LiteLLM proxy, the proxy handles event production automatically.

### 2.2 Field Reference

The following table documents every field in the cost event schema. Fields marked Required must be present for the event to be accepted by the ingest API. Fields marked Optional may be null or omitted; the enrichment pipeline will attempt to resolve them from LAUP context when possible.

| Field | Type | Required | Description |
|---|---|---|---|
| `event_id` | string (ULID) | Yes | Globally unique identifier for this cost event. Generated by the emitting adapter using a ULID generator (`evt_` prefix recommended). Used for deduplication across ingestion paths and as the primary key in the cost event store. |
| `timestamp` | string (ISO 8601) | Yes | UTC timestamp of the model call completion, to millisecond precision. Format: `YYYY-MM-DDTHH:mm:ss.sssZ`. Use the completion timestamp, not the initiation timestamp. |
| `ingestion_method` | enum | Yes | How this event was collected. Accepted values: `litellm_proxy` (event produced by the LiteLLM proxy integration), `tool_adapter` (event produced by a LAUP tool adapter hook), `billing_api` (event produced by provider billing API polling), `estimated` (cost estimated from token counts without direct billing data). This field determines the base attribution confidence score assigned by the enrichment pipeline. |
| `tool_id` | string | Yes | Canonical LAUP identifier for the tool that made the call. Canonical values include: `claude-code`, `cursor`, `windsurf`, `gemini-cli`, `github-copilot`, `opencode`, `aider`, `continue-dev`, `devin`. Use `unknown` only when the tool cannot be identified. The tool_id registry is maintained in the LAUP platform configuration; contact the platform team to register a new tool identifier. |
| `developer_id` | string (LAUP UUID) | Yes | LAUP-assigned identifier for the developer who initiated the request. Resolved from the authenticated LAUP session token, the API key registry, or IP/machine fingerprint in that priority order. Adapter authors should populate this from the current LAUP session context; the enrichment pipeline will validate and may override the value. |
| `team_id` | string (LAUP UUID) | No | LAUP team identifier for the team to which the developer belongs at the time of the call. When a developer belongs to multiple teams, the team associated with the active project context is used. When no project context is active, the developer's primary team is used. Null if the developer belongs to no team. |
| `project_id` | string (LAUP UUID) | No | LAUP project identifier for the project context active at the time of the call. Resolved from the tool adapter's active project context (the repository root or workspace identifier). Null if no project context is registered with LAUP for the active workspace. |
| `skill_id` | string | No | Fully qualified LAUP skill identifier in the form `org-id/skill-name@version`. Present only when the model call was initiated by a LAUP-managed skill invocation. Null for direct model calls. Skill attribution is injected by the Tool Adapter Layer at invocation time and should not be inferred by the adapter. |
| `model_provider` | string | Yes | Canonical provider identifier. Accepted values: `anthropic`, `openai`, `google`, `mistral`, `cohere`, `meta`, `groq`, `together`, `aws-bedrock`, `azure-openai`, `gcp-vertex`, `other`. |
| `model_id` | string | Yes | Provider-canonical model identifier exactly as it appears in the API request. Examples: `claude-sonnet-4-6`, `claude-opus-4-6`, `gpt-4o`, `gpt-4o-mini`, `gemini-2.5-pro`, `llama-3.3-70b-instruct`. Do not normalize or abbreviate. |
| `model_tier` | enum | No | Derived classification: `frontier`, `standard`, `economy`. Populated by the enrichment pipeline from the pricing table. Adapter authors do not need to populate this field. |
| `input_tokens` | integer | Yes | Number of input tokens in the model call, as reported by the provider in the API response's usage object. |
| `output_tokens` | integer | Yes | Number of output tokens in the model call, as reported by the provider in the API response's usage object. |
| `cache_read_tokens` | integer | No | Number of tokens read from the provider's prompt cache (applicable to Anthropic prompt caching). Omit or set to zero if not applicable. |
| `cache_write_tokens` | integer | No | Number of tokens written to the provider's prompt cache. Omit or set to zero if not applicable. |
| `total_tokens` | integer | Yes | Sum of `input_tokens + output_tokens + cache_read_tokens + cache_write_tokens`. Include as a denormalized field for query efficiency. |
| `estimated_cost_usd` | number | Yes | Calculated cost in USD using current pricing from the LAUP Pricing API. Use 8 decimal places of precision. This value is labeled "estimated" because provider pricing may include volume discounts or credits not visible to LAUP. See Section 5 for how to calculate this value. |
| `pricing_table_version` | string | Yes | The version identifier of the pricing table used for cost calculation, returned by the Pricing API alongside the per-token rates. This enables retroactive cost recalculation if the pricing table is corrected. |
| `session_id` | string (UUID) | No | Identifier for the tool session in which this call occurred. Used for session-level rollups in the dashboard. Populate from the adapter's active session context if available. |
| `agent_id` | string | No | Identifier for the specific agent instance within the session. Relevant for multi-agent or sub-agent scenarios. For Claude Code, this is the Task sub-agent identifier when a tool call occurs within a sub-agent invocation. |
| `mcp_server_id` | string | No | LAUP MCP Registry identifier for the MCP server involved in this call, if the call was made in the context of an MCP tool operation. Enables tracking of third-party API costs mediated through MCP. Null if no MCP server was involved. |
| `request_id` | string | No | The provider-assigned request ID returned in the API response. Used for cross-referencing with provider billing records during reconciliation. For Anthropic API calls, this is the `x-request-id` response header value. |
| `latency_ms` | integer | No | End-to-end latency of the model call in milliseconds, from the moment the adapter dispatches the request to when the full response is received. |
| `attribution_confidence` | number (0.0–1.0) | Yes | Confidence score for the attribution of this event to its stated developer, team, and project dimensions. Set this to the appropriate base value for your ingestion method: `1.0` for authenticated proxy calls, `0.85` for tool adapter calls with a verified LAUP session, `0.65` for calls where developer attribution was resolved from the key registry. The enrichment pipeline may adjust this value. |
| `dedup_key` | string | Yes | Deterministic deduplication key. Compute as the lowercase hex-encoded SHA-256 of the string `{model_provider}:{model_id}:{request_id}:{input_tokens}:{output_tokens}:{timestamp_minute}`, where `timestamp_minute` is the ISO 8601 timestamp truncated to the minute (e.g., `2026-02-25T14:30`). When `request_id` is null, omit that segment from the hash input. |
| `metadata` | object | No | Extension bag for provider-specific or tool-specific data that does not fit the standard schema. Stored as opaque JSON; not indexed for queries. Common uses: Anthropic stop reason, tool call counts, model version tags. |

### 2.3 Complete JSON Examples

The following example represents a cost event produced by the Claude Code tool adapter during a session where the `org-acme/code-review@1.2.0` LAUP skill was active, with the call transiting the LiteLLM proxy.

```json
{
  "event_id": "evt_01ABCDEFGHJKMNPQRSTVWXYZ",
  "timestamp": "2026-02-25T14:30:00.000Z",
  "ingestion_method": "litellm_proxy",
  "tool_id": "claude-code",
  "developer_id": "usr_example_developer",
  "team_id": "team_platform",
  "project_id": "proj_laup",
  "skill_id": "org-acme/code-review@1.2.0",
  "model_provider": "anthropic",
  "model_id": "claude-sonnet-4-6",
  "model_tier": "standard",
  "input_tokens": 8500,
  "output_tokens": 1200,
  "cache_read_tokens": 4000,
  "cache_write_tokens": 1000,
  "total_tokens": 14700,
  "estimated_cost_usd": 0.02850000,
  "pricing_table_version": "anthropic-2026-02-01",
  "session_id": "sess_xyz",
  "agent_id": null,
  "mcp_server_id": null,
  "request_id": "req_01XyzAbcDef1234567890",
  "latency_ms": 2847,
  "attribution_confidence": 0.95,
  "dedup_key": "a3f7b2c1d4e5f6a7b8c9d0e1f2a3b4c5",
  "metadata": {
    "anthropic_stop_reason": "end_turn",
    "claude_code_version": "1.12.3",
    "tool_call_count": 3,
    "prompt_cache_hit_ratio": 0.585
  }
}
```

The following example represents a cost event produced by a tool adapter for an Aider session where no project context was registered with LAUP for the active workspace, and developer attribution was resolved from the API key registry rather than from an authenticated session.

```json
{
  "event_id": "evt_01BCDEFGHJKMNPQRSTVWXYZ0",
  "timestamp": "2026-02-25T09:14:55.441Z",
  "ingestion_method": "tool_adapter",
  "tool_id": "aider",
  "developer_id": "usr_alicechen",
  "team_id": "team_backend",
  "project_id": null,
  "skill_id": null,
  "model_provider": "openai",
  "model_id": "gpt-4o",
  "model_tier": "frontier",
  "input_tokens": 12041,
  "output_tokens": 3887,
  "cache_read_tokens": 0,
  "cache_write_tokens": 0,
  "total_tokens": 15928,
  "estimated_cost_usd": 0.11797500,
  "pricing_table_version": "openai-2026-01-15",
  "session_id": "sess_aider_20260225_091322",
  "agent_id": null,
  "mcp_server_id": null,
  "request_id": "chatcmpl-AbCdEfGhIjKlMnOpQrStUvWx",
  "latency_ms": 6210,
  "attribution_confidence": 0.78,
  "dedup_key": "b9f1c2d3e4a5b6c7d8e9f0a1b2c3d4e5",
  "metadata": {
    "aider_version": "0.71.0",
    "edit_format": "diff",
    "files_in_context": 7
  }
}
```

Note the lower `attribution_confidence` of 0.78 on the Aider event. Developer attribution was resolved from the API key registry (key-to-developer mapping is reliable), but `project_id` is null because the active directory was not registered as a LAUP project. When your adapter emits events with null project attribution, you should use a confidence value in the 0.75–0.85 range.

### 2.4 Attribution Fields in Depth

The four attribution fields — `developer_id`, `team_id`, `project_id`, and `skill_id` — are the fields that make LAUP's cost data queryable and actionable. It is worth understanding their semantics precisely.

**`developer_id`** identifies the human who initiated the model call, not the process. When a LAUP skill runs a sub-agent that issues a model call, the developer_id is still the human who invoked the skill, not the skill itself. Adapter authors should resolve developer_id from the LAUP session context object (see Section 3.4), which carries the authenticated identity of the current user regardless of how many layers of agents are active.

**`team_id`** is derived from the developer's team membership at the time of the call. Team membership is managed in LAUP's identity service. When a developer belongs to multiple teams, the team_id is resolved by examining the active project context: the team that owns the active project is used. When no project context is active and team membership is ambiguous, team_id is null. Adapters should not attempt to resolve team_id independently; the enrichment pipeline handles this derivation from developer_id.

**`project_id`** identifies the LAUP-registered project that was active at the time of the call. The adapter's local agent is responsible for reporting the active project context (the repository root, workspace identifier, or project slug) to LAUP as a session metadata field. The enrichment pipeline resolves this context to a project_id using the project registry. If the active workspace is not registered as a LAUP project, project_id is null. Adapter authors can register a project using `laup project register --path /path/to/repo`.

**`skill_id`** is populated only when the model call was initiated by a LAUP-managed skill invocation. The Tool Adapter Layer injects the skill_id as a tagged header or session metadata field when a skill is being executed. Adapters should not attempt to infer or synthesize a skill_id; they should propagate the value from the session context if present, and leave it null otherwise.

### 2.5 Confidence Score Guidelines

Setting an appropriate `attribution_confidence` value tells downstream systems how much to trust the attribution fields in your event. Use the following guidelines when populating this field from a tool adapter.

| Scenario | Recommended Confidence |
|---|---|
| Call transited the LiteLLM proxy; all fields populated from authenticated session | 0.95–1.00 |
| Adapter has a verified LAUP session token; all four attribution dimensions populated | 0.85–0.92 |
| Adapter has a verified LAUP session token; project_id is null | 0.78–0.84 |
| Developer_id resolved from API key registry; project_id null | 0.65–0.77 |
| Developer_id resolved from machine fingerprint or IP; project_id null | 0.40–0.64 |
| Developer_id not resolvable | 0.00–0.39 |

The enrichment pipeline may adjust the confidence score upward or downward based on what it can independently verify. Emitting an artificially high confidence value on a weakly attributed event does not improve the event's quality; it only degrades the organization's data quality metrics.

---

## 3. Instrumentation Guide for Adapter Authors

### 3.1 Overview

If you are building or maintaining a LAUP tool adapter and your tool makes direct model API calls (rather than routing through the LiteLLM proxy), you need to instrument those calls to emit cost events. This section walks through the complete process: importing the SDK, intercepting model calls, calculating cost, emitting events, propagating attribution, and batching for efficiency.

If your tool can be configured to point at the LiteLLM proxy endpoint, you should do that instead of hand-instrumenting the adapter (see Section 4). The proxy path requires no adapter code changes and delivers higher attribution confidence. Direct adapter instrumentation is appropriate when proxy routing is architecturally incompatible with the tool, when the organization requires zero-latency additions (the proxy adds a small network hop), or when you are building an adapter for a tool that does not use a standard OpenAI-compatible model API.

### 3.2 Step 1 — Install and Import the SDK

The LAUP Adapter SDK is available as an npm package for TypeScript and JavaScript adapters, and as a Python package for Python adapters. This guide uses TypeScript throughout.

```bash
npm install @laup/adapter-sdk
```

Import the relevant modules at the top of your adapter:

```typescript
import {
  LaunCostClient,
  CostEvent,
  SessionContext,
  buildDedupKey,
} from "@laup/adapter-sdk/cost";
```

The `LaunCostClient` is the primary interface for cost event emission. It manages authentication, batching, retry logic, and the connection to LAUP's ingest API. Initialize it once at adapter startup.

```typescript
const costClient = new LaunCostClient({
  // The LAUP API base URL. Defaults to https://api.laup.dev.
  apiBase: process.env.LAUP_API_BASE ?? "https://api.laup.dev",

  // Your adapter's LAUP API token. This is distinct from any model provider
  // API keys. Obtain via: laup adapter token create --adapter my-tool-adapter
  apiToken: process.env.LAUP_ADAPTER_TOKEN,

  // Batch configuration. Events are flushed when the batch reaches 100 events
  // or 10 seconds have elapsed, whichever comes first.
  batchSize: 100,
  batchIntervalMs: 10_000,

  // Tool identifier. Must match a registered tool_id in the LAUP platform.
  toolId: "my-tool-name",
});
```

At adapter shutdown, flush any pending batches:

```typescript
process.on("SIGTERM", async () => {
  await costClient.flush();
  process.exit(0);
});
```

### 3.3 Step 2 — Intercept Model API Calls

The interception point depends on how your tool makes model API calls. The goal is to capture the token usage object from the provider's API response, which contains the exact input and output token counts for the call.

For tools built on the Anthropic TypeScript SDK, intercept at the response level using the SDK's message streaming hooks or by wrapping the `anthropic.messages.create` call:

```typescript
import Anthropic from "@anthropic-ai/sdk";

const anthropic = new Anthropic({
  apiKey: process.env.ANTHROPIC_API_KEY,
});

async function callModelWithCostTracking(
  params: Anthropic.MessageCreateParamsNonStreaming,
  sessionContext: SessionContext
): Promise<Anthropic.Message> {
  const startTime = Date.now();

  const response = await anthropic.messages.create(params);

  const latencyMs = Date.now() - startTime;

  // Extract usage from the Anthropic response object.
  const { input_tokens, output_tokens } = response.usage;

  // Anthropic prompt caching fields (present when caching is active).
  const cacheReadTokens =
    (response.usage as any).cache_read_input_tokens ?? 0;
  const cacheWriteTokens =
    (response.usage as any).cache_creation_input_tokens ?? 0;

  await emitCostEvent({
    response,
    params,
    sessionContext,
    latencyMs,
    inputTokens: input_tokens,
    outputTokens: output_tokens,
    cacheReadTokens,
    cacheWriteTokens,
  });

  return response;
}
```

For tools built on the OpenAI TypeScript SDK (including tools using Aider, OpenCode, or other OpenAI-compatible clients), the pattern is analogous:

```typescript
import OpenAI from "openai";

const openai = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY,
});

async function callOpenAIWithCostTracking(
  params: OpenAI.Chat.ChatCompletionCreateParamsNonStreaming,
  sessionContext: SessionContext
): Promise<OpenAI.Chat.ChatCompletion> {
  const startTime = Date.now();
  const response = await openai.chat.completions.create(params);
  const latencyMs = Date.now() - startTime;

  const usage = response.usage!;

  await emitCostEvent({
    modelId: params.model,
    provider: "openai",
    sessionContext,
    latencyMs,
    inputTokens: usage.prompt_tokens,
    outputTokens: usage.completion_tokens,
    cacheReadTokens: 0,
    cacheWriteTokens: 0,
    requestId: response.id,
  });

  return response;
}
```

**Streaming responses.** When the tool uses streaming (the `stream: true` parameter), token counts are typically available in the final `message_delta` event or in a `usage` field on the stream's final chunk. Buffer the token counts from the stream's terminal event and emit the cost event after the stream closes. Do not attempt to emit a cost event mid-stream.

### 3.4 Step 3 — Fetch Cost From the Pricing API

Before emitting the cost event, calculate the `estimated_cost_usd` value by calling LAUP's Pricing API. The API returns per-token rates for the specific provider and model. Cache the response for one hour to avoid redundant API calls (see Section 5 for full Pricing API documentation).

```typescript
import { PricingClient, PricingEntry } from "@laup/adapter-sdk/pricing";

const pricingClient = new PricingClient({
  apiBase: process.env.LAUP_API_BASE ?? "https://api.laup.dev",
  apiToken: process.env.LAUP_ADAPTER_TOKEN,
  // Cache pricing data in memory for 1 hour.
  cacheTtlMs: 60 * 60 * 1_000,
});

function calculateCost(
  pricing: PricingEntry,
  inputTokens: number,
  outputTokens: number,
  cacheReadTokens: number,
  cacheWriteTokens: number
): number {
  const inputCost = (inputTokens / 1_000_000) * pricing.input_per_1m_tokens;
  const outputCost =
    (outputTokens / 1_000_000) * pricing.output_per_1m_tokens;
  const cacheReadCost =
    (cacheReadTokens / 1_000_000) * (pricing.cache_read_per_1m_tokens ?? 0);
  const cacheWriteCost =
    (cacheWriteTokens / 1_000_000) *
    (pricing.cache_write_per_1m_tokens ?? 0);

  return inputCost + outputCost + cacheReadCost + cacheWriteCost;
}
```

### 3.5 Step 4 — Emit the Cost Event

With token counts, pricing data, and session context in hand, construct and emit the cost event:

```typescript
import { ulid } from "ulid";
import { createHash } from "crypto";

function buildDedupKey(
  provider: string,
  modelId: string,
  requestId: string | null,
  inputTokens: number,
  outputTokens: number,
  timestamp: Date
): string {
  const minuteTs = timestamp.toISOString().substring(0, 16); // "2026-02-25T14:30"
  const parts = [
    provider,
    modelId,
    requestId ?? "",
    String(inputTokens),
    String(outputTokens),
    minuteTs,
  ];
  return createHash("sha256").update(parts.join(":")).digest("hex");
}

async function emitCostEvent(args: {
  provider: string;
  modelId: string;
  sessionContext: SessionContext;
  latencyMs: number;
  inputTokens: number;
  outputTokens: number;
  cacheReadTokens: number;
  cacheWriteTokens: number;
  requestId?: string;
}): Promise<void> {
  const {
    provider,
    modelId,
    sessionContext,
    latencyMs,
    inputTokens,
    outputTokens,
    cacheReadTokens,
    cacheWriteTokens,
    requestId,
  } = args;

  const pricing = await pricingClient.get(provider, modelId);
  const estimatedCostUsd = calculateCost(
    pricing,
    inputTokens,
    outputTokens,
    cacheReadTokens,
    cacheWriteTokens
  );

  const now = new Date();
  const totalTokens =
    inputTokens + outputTokens + cacheReadTokens + cacheWriteTokens;

  const event: CostEvent = {
    event_id: `evt_${ulid()}`,
    timestamp: now.toISOString(),
    ingestion_method: "tool_adapter",
    tool_id: costClient.toolId,
    developer_id: sessionContext.developerId,
    team_id: sessionContext.teamId ?? null,
    project_id: sessionContext.projectId ?? null,
    skill_id: sessionContext.skillId ?? null,
    model_provider: provider,
    model_id: modelId,
    input_tokens: inputTokens,
    output_tokens: outputTokens,
    cache_read_tokens: cacheReadTokens,
    cache_write_tokens: cacheWriteTokens,
    total_tokens: totalTokens,
    estimated_cost_usd: parseFloat(estimatedCostUsd.toFixed(8)),
    pricing_table_version: pricing.table_version,
    session_id: sessionContext.sessionId ?? null,
    agent_id: sessionContext.agentId ?? null,
    mcp_server_id: sessionContext.mcpServerId ?? null,
    request_id: requestId ?? null,
    latency_ms: latencyMs,
    attribution_confidence: sessionContext.attributionConfidence,
    dedup_key: buildDedupKey(
      provider,
      modelId,
      requestId ?? null,
      inputTokens,
      outputTokens,
      now
    ),
    metadata: {
      tool_version: process.env.TOOL_VERSION ?? "unknown",
    },
  };

  // Enqueue for batched delivery. The SDK handles flush timing internally.
  costClient.cost.enqueue(event);
}
```

### 3.6 Attribution Tagging — Populating Session Context

The `SessionContext` object is your adapter's view into the LAUP session, providing the attribution fields needed for cost events. Obtain it from the LAUP session service at adapter startup or at session open time:

```typescript
import { SessionService } from "@laup/adapter-sdk/session";

const sessionService = new SessionService({
  apiBase: process.env.LAUP_API_BASE ?? "https://api.laup.dev",
  apiToken: process.env.LAUP_ADAPTER_TOKEN,
});

// Call once when the adapter's tool session starts.
// Pass the path of the user's active workspace so LAUP can resolve project_id.
const sessionContext: SessionContext = await sessionService.openSession({
  toolId: "my-tool-name",
  workspacePath: process.cwd(),
});

// sessionContext now carries:
// {
//   sessionId: "sess_01ABCDEF...",
//   developerId: "usr_example_developer",
//   teamId: "team_platform",         // null if not resolvable
//   projectId: "proj_laup",          // null if workspace not registered
//   skillId: null,                   // set by Tool Adapter Layer during skill invocations
//   agentId: null,                   // set when running in a sub-agent context
//   mcpServerId: null,               // set when an MCP server initiated the call
//   attributionConfidence: 0.87,     // computed from resolution path
// }
```

The session service handles developer identity resolution automatically. When the adapter runs in a context where the user is authenticated to LAUP (via `laup auth login`), the session opens with the authenticated user's developer_id and the confidence score reflects a verified session. When no LAUP authentication is present, the session service falls back to API key lookup and adjusts the confidence score accordingly.

Keep the session context alive for the duration of the tool session and close it when the session ends:

```typescript
process.on("SIGTERM", async () => {
  await sessionService.closeSession(sessionContext.sessionId);
  await costClient.flush();
  process.exit(0);
});
```

### 3.7 Batching Strategy

The SDK batches cost events internally and flushes them under two conditions: when the batch accumulates 100 events, or when 10 seconds have elapsed since the last flush, whichever comes first. This default configuration balances network efficiency against data freshness — the cost dashboard reflects events within 15 seconds of the underlying model call under normal conditions.

You should not attempt to implement your own batching on top of the SDK's internal batching. The SDK handles exponential-backoff retry on transient network failures, deduplication of flush attempts on shutdown, and graceful degradation (events are buffered in memory when the LAUP ingest API is unavailable, up to a configurable memory limit of 10,000 events).

If your adapter operates in a high-throughput environment — for example, a tool that issues hundreds of model calls per minute on behalf of many developers — you can tune the batch parameters at initialization:

```typescript
const costClient = new LaunCostClient({
  apiToken: process.env.LAUP_ADAPTER_TOKEN,
  toolId: "my-high-volume-tool",
  batchSize: 500,         // larger batches for high volume
  batchIntervalMs: 5_000, // flush every 5 seconds instead of 10
  maxQueueSize: 50_000,   // increase in-memory buffer limit
});
```

When the ingest API is unavailable and the in-memory queue reaches `maxQueueSize`, the SDK begins dropping the oldest events in the queue (FIFO drop). A `queue.overflow` log entry is emitted at the WARN level for each dropped event. Monitor this metric in your adapter's operational dashboard; sustained overflow indicates that the ingest API is unreachable and cost data is being lost.

---

## 4. LiteLLM Proxy Integration

### 4.1 The Preferred Integration Path

Routing your tool's model API calls through LAUP's LiteLLM proxy is the highest-confidence, lowest-effort integration path available. When a call transits the proxy, LAUP handles cost event emission automatically — no adapter code changes are required. The proxy authenticates each request, forwards it to the appropriate provider, captures the full provider response including token usage, and emits a cost event with attribution confidence of 0.95–1.00 before returning the response to the tool.

The proxy supports 100+ model endpoints across all major providers including Anthropic, OpenAI, Google, Mistral, Cohere, Groq, Together AI, AWS Bedrock, Azure OpenAI Service, and GCP Vertex AI. It presents an OpenAI-compatible API surface, meaning any tool that supports an `OPENAI_BASE_URL` or equivalent configuration override can be pointed at the proxy with a single configuration change.

The practical trade-off is that all model calls become network requests to `https://proxy.laup.dev` rather than directly to the provider's API. The proxy adds a median latency overhead of 12–25ms depending on the target provider. For interactive developer tools, this overhead is imperceptible. For automated batch workloads running thousands of requests per hour, the overhead should be measured against the attribution quality gain.

### 4.2 Attribution Headers

When using the proxy, set the following HTTP headers on each request to provide attribution context. These headers are stripped by the proxy before the request is forwarded to the provider — they are never transmitted to the model provider. They are consumed entirely by the proxy's cost event emitter.

| Header | Required | Description |
|---|---|---|
| `X-LAUP-Developer-ID` | Recommended | The LAUP developer ID of the user making the request. When not provided, the proxy resolves the developer from the authenticated LAUP session or API key registry. |
| `X-LAUP-Project-ID` | Recommended | The LAUP project ID for the active project context. Enables project-level cost attribution. |
| `X-LAUP-Team-ID` | Optional | The LAUP team ID. Typically resolved automatically from the developer's team membership; include when you need to override the default resolution. |
| `X-LAUP-Session-ID` | Optional | A session identifier for grouping calls within a single interactive session. Allows session-level rollups in the cost dashboard. |
| `X-LAUP-Skill-ID` | Optional | Set automatically by the Tool Adapter Layer when a skill is being executed. Do not set manually. |

### 4.3 Tool Configuration Reference

The following subsections show the exact configuration change required to route each supported tool through the LAUP LiteLLM proxy. After making the configuration change, no additional adapter instrumentation is needed for cost tracking.

#### 4.3.1 Claude Code

Set the `ANTHROPIC_BASE_URL` environment variable to point to the LAUP proxy. Claude Code reads this variable to override the default Anthropic API endpoint.

```bash
# Add to ~/.zshrc, ~/.bashrc, or your shell's profile file.
export ANTHROPIC_BASE_URL=https://proxy.laup.dev
export ANTHROPIC_API_KEY=sk-ant-api03-...  # Your Anthropic API key, unchanged.

# Attribution headers can be set as environment variables that Claude Code
# passes through as request headers when using a custom base URL.
export LAUP_DEVELOPER_ID=usr_example_developer
export LAUP_PROJECT_ID=proj_laup
```

Alternatively, configure Claude Code's settings file directly:

```json
// ~/.claude/settings.json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://proxy.laup.dev",
    "LAUP_DEVELOPER_ID": "usr_example_developer",
    "LAUP_PROJECT_ID": "proj_laup"
  }
}
```

#### 4.3.2 Cursor

Cursor supports a model endpoint override in its settings. Navigate to **Cursor Settings > Models > Advanced** and override the API base URL:

```text
API Base URL: https://proxy.laup.dev/v1
API Key: (your existing Anthropic or OpenAI API key, unchanged)
```

To include attribution headers, use Cursor's custom headers configuration (available in Cursor 0.48+):

```json
// Cursor settings.json (accessible via Cursor Settings > Open JSON)
{
  "cursor.modelOverride.baseUrl": "https://proxy.laup.dev/v1",
  "cursor.modelOverride.headers": {
    "X-LAUP-Developer-ID": "usr_example_developer",
    "X-LAUP-Project-ID": "proj_laup"
  }
}
```

#### 4.3.3 OpenCode

OpenCode uses a `config.toml` file located at `~/.config/opencode/config.toml`. Override the base URL for any provider:

```toml
# ~/.config/opencode/config.toml

[provider.anthropic]
base_url = "https://proxy.laup.dev"
api_key = "sk-ant-api03-..."  # Your Anthropic API key, unchanged.

[provider.openai]
base_url = "https://proxy.laup.dev/v1"
api_key = "sk-..."            # Your OpenAI API key, unchanged.

[laup]
developer_id = "usr_example_developer"
project_id = "proj_laup"
```

OpenCode reads the `[laup]` section and injects the values as `X-LAUP-*` headers automatically when a base URL override is present.

#### 4.3.4 Aider

Aider supports the `--openai-api-base` flag for OpenAI-compatible endpoints and the `--anthropic-api-url` flag for Anthropic:

```bash
# For Anthropic models:
aider \
  --anthropic-api-url https://proxy.laup.dev \
  --model claude-sonnet-4-6 \
  --extra-header "X-LAUP-Developer-ID: usr_example_developer" \
  --extra-header "X-LAUP-Project-ID: proj_laup"

# For OpenAI models:
aider \
  --openai-api-base https://proxy.laup.dev/v1 \
  --model gpt-4o \
  --extra-header "X-LAUP-Developer-ID: usr_example_developer" \
  --extra-header "X-LAUP-Project-ID: proj_laup"
```

To avoid repeating these flags, configure them in Aider's `.aider.conf.yml`:

```yaml
# .aider.conf.yml (place in the project root or $HOME directory)
anthropic-api-url: https://proxy.laup.dev
model: claude-sonnet-4-6
extra-header:
  - "X-LAUP-Developer-ID: usr_example_developer"
  - "X-LAUP-Project-ID: proj_laup"
```

### 4.4 Authenticating to the Proxy

The LAUP LiteLLM proxy authenticates requests using the same `LAUP_ADAPTER_TOKEN` used by tool adapters, or via a per-developer LAUP access token issued by `laup auth login`. The proxy uses the authentication token to resolve the developer's LAUP identity and applies it as the `developer_id` on cost events, independent of any `X-LAUP-Developer-ID` header.

When both a `LAUP_ADAPTER_TOKEN` and `X-LAUP-Developer-ID` are present, the developer_id from the `X-LAUP-Developer-ID` header is used, provided the adapter token has permission to emit cost events on behalf of that developer. This allows a shared proxy deployment to emit properly attributed events for multiple developers.

For interactive developer tools, use the per-developer LAUP access token:

```bash
laup auth login
# Authenticates the developer and stores a session token in ~/.laup/credentials.

# The proxy reads the session token from the LAUP_SESSION_TOKEN environment variable.
export LAUP_SESSION_TOKEN=$(laup auth token)
```

For shared or CI deployments, use an adapter token with a specific developer identity scoped to a service account:

```bash
laup adapter token create \
  --adapter aider-ci \
  --developer usr_ci_platform \
  --scope cost:emit
```

### 4.5 Verifying Proxy-Mediated Cost Events

After configuring a tool to use the proxy, verify that cost events are being received by querying the cost API:

```bash
# List the most recent cost events for your developer ID.
laup cost events list \
  --developer=usr_example_developer \
  --since=1h \
  --limit=10
```

Expected output:

```text
EVENT ID                           TOOL         MODEL                TOKENS  COST (USD)  CONFIDENCE  AGE
evt_01ABCDEFGHJKMNPQRSTVWXYZ       claude-code  claude-sonnet-4-6   14,700  $0.02850    0.97        2m ago
evt_01ABCDEFGHJKMNPQRSTVWXY1       claude-code  claude-sonnet-4-6    9,210  $0.01843    0.97        8m ago
evt_01ABCDEFGHJKMNPQRSTVWXY2       aider        gpt-4o              15,928  $0.11797    0.95        12m ago
```

If no events appear after making model calls through the configured proxy endpoint, check the proxy connectivity and authentication using:

```bash
laup proxy status
# Outputs the proxy endpoint, authentication status, and last-seen timestamp.
```

---

## 5. Pricing API

### 5.1 Purpose

The Pricing API provides the per-token rates needed to calculate `estimated_cost_usd` in your cost events. LAUP maintains a pricing table for all supported model providers and model identifiers, updated automatically when provider pricing changes are announced. Rather than hardcoding prices in your adapter (which would require a code update every time a provider changes pricing), your adapter should fetch prices from this API and cache them locally.

### 5.2 Endpoint

```text
GET /api/v1/pricing
```

**Query parameters:**

| Parameter | Required | Description |
|---|---|---|
| `provider` | Yes | The canonical provider identifier (e.g., `anthropic`, `openai`, `google`). |
| `model` | Yes | The provider-canonical model identifier (e.g., `claude-sonnet-4-6`, `gpt-4o`). |
| `effective_at` | No | ISO 8601 timestamp. Returns pricing that was effective at the given time. Defaults to the current time. Useful for retroactive cost recalculation. |

**Example request:**

```bash
curl -s \
  -H "Authorization: Bearer $LAUP_ADAPTER_TOKEN" \
  "https://api.laup.dev/api/v1/pricing?provider=anthropic&model=claude-sonnet-4-6"
```

**Example response:**

```json
{
  "provider": "anthropic",
  "model_id": "claude-sonnet-4-6",
  "model_tier": "standard",
  "input_per_1m_tokens": 3.00,
  "output_per_1m_tokens": 15.00,
  "cache_read_per_1m_tokens": 0.30,
  "cache_write_per_1m_tokens": 3.75,
  "currency": "USD",
  "effective_from": "2026-01-01T00:00:00Z",
  "effective_until": null,
  "table_version": "anthropic-2026-02-01",
  "source_url": "https://www.anthropic.com/pricing",
  "notes": "Standard API pricing. Volume discounts not reflected."
}
```

The `table_version` field is the value you should store as `pricing_table_version` in your cost event. This allows LAUP to retroactively recalculate events if the pricing table is corrected.

### 5.3 Cost Calculation

Using the response above, calculate `estimated_cost_usd` as follows:

```typescript
function calculateEstimatedCost(
  pricing: PricingResponse,
  inputTokens: number,
  outputTokens: number,
  cacheReadTokens: number = 0,
  cacheWriteTokens: number = 0
): number {
  const inputCost = (inputTokens / 1_000_000) * pricing.input_per_1m_tokens;
  const outputCost = (outputTokens / 1_000_000) * pricing.output_per_1m_tokens;
  const cacheReadCost =
    (cacheReadTokens / 1_000_000) * (pricing.cache_read_per_1m_tokens ?? 0);
  const cacheWriteCost =
    (cacheWriteTokens / 1_000_000) * (pricing.cache_write_per_1m_tokens ?? 0);

  // Sum and round to 8 decimal places to preserve precision for small calls.
  return (
    Math.round((inputCost + outputCost + cacheReadCost + cacheWriteCost) * 1e8) /
    1e8
  );
}

// Example: the call from Section 2.3
const cost = calculateEstimatedCost(
  pricing,
  8500,  // input_tokens
  1200,  // output_tokens
  4000,  // cache_read_tokens
  1000   // cache_write_tokens
);
// cost = (8500/1e6 * 3.00) + (1200/1e6 * 15.00) + (4000/1e6 * 0.30) + (1000/1e6 * 3.75)
// cost = 0.0255 + 0.018 + 0.0012 + 0.00375
// cost = 0.04845 USD
```

### 5.4 Caching Strategy

Provider pricing changes infrequently — typically a few times per year with advance notice. Cache pricing responses in memory with a TTL of one hour. This reduces Pricing API calls from one-per-model-call to approximately once per hour per model, regardless of how many model calls are made.

```typescript
class PricingCache {
  private cache = new Map<string, { entry: PricingResponse; expiresAt: number }>();
  private readonly ttlMs: number;

  constructor(ttlMs: number = 60 * 60 * 1_000) {
    this.ttlMs = ttlMs;
  }

  get(provider: string, modelId: string): PricingResponse | null {
    const key = `${provider}:${modelId}`;
    const cached = this.cache.get(key);
    if (!cached || Date.now() > cached.expiresAt) {
      return null;
    }
    return cached.entry;
  }

  set(provider: string, modelId: string, entry: PricingResponse): void {
    const key = `${provider}:${modelId}`;
    this.cache.set(key, { entry, expiresAt: Date.now() + this.ttlMs });
  }
}
```

### 5.5 Pricing API Unavailability and Fallback

If the Pricing API is unavailable when a cost event needs to be emitted, use the last-known-good cached pricing entry. Do not fail the model call or block event emission because pricing is temporarily unavailable. Instead, log a warning and proceed with the cached price.

If no cached entry is available (for example, on the adapter's very first start before any pricing data has been fetched), use the following emergency fallback values and set `ingestion_method` to `"estimated"` with an `attribution_confidence` at the lower end of your normal range to signal reduced cost accuracy:

| Provider | Fallback Input (per 1M tokens) | Fallback Output (per 1M tokens) |
|---|---|---|
| anthropic | 3.00 | 15.00 |
| openai | 2.50 | 10.00 |
| google | 1.25 | 5.00 |
| other | 5.00 | 20.00 |

These fallback values are intentionally conservative (slightly above the actual prices for most models) to ensure that cost estimates err toward overstatement rather than understatement during an outage. Once the Pricing API recovers, the next fetch will restore accurate pricing for subsequent events. Events emitted with fallback pricing are flagged in the dashboard with a data quality indicator.

```typescript
async function getPricingWithFallback(
  provider: string,
  modelId: string
): Promise<PricingResponse> {
  // Try the cache first.
  const cached = pricingCache.get(provider, modelId);
  if (cached) return cached;

  try {
    const fresh = await pricingClient.fetch(provider, modelId);
    pricingCache.set(provider, modelId, fresh);
    return fresh;
  } catch (err) {
    logger.warn({ provider, modelId, err }, "Pricing API unavailable; using fallback");
    return buildFallbackPricing(provider);
  }
}
```

---

## 6. OpenTelemetry Integration

### 6.1 Why OTEL for Cost Data

LAUP adopts OpenTelemetry as the universal observability substrate for all platform instrumentation. This means cost data is not siloed in a proprietary format accessible only through LAUP's dashboard. Every cost event is also emitted as OTEL metrics and traces, so organizations with existing Datadog, Grafana, New Relic, Honeycomb, or self-hosted collector deployments can consume LAUP cost data in their current observability platform without replacing their existing workflow.

For tool adapter authors, OTEL integration means that when your adapter creates a trace span for a model call, that span can carry LAUP-specific attributes that will be routed to both the LAUP cost system and to your organization's existing observability backend. The span hierarchy created by your adapter appears in traces alongside the spans from the rest of your organization's services.

### 6.2 Required LAUP Span Attributes

All spans associated with model calls must carry the following LAUP-specific attributes. These attributes are what the LAUP cost system uses to join OTEL traces with cost events, and they are what the OTEL backend uses to provide LAUP-specific filtering and dashboarding.

| Attribute | Type | Required | Description |
|---|---|---|---|
| `laup.tool_id` | string | Yes | The tool identifier. Same value as `tool_id` in the cost event. |
| `laup.developer_id` | string | Yes | The LAUP developer identifier. Same value as `developer_id` in the cost event. |
| `laup.team_id` | string | No | The LAUP team identifier. Same value as `team_id` in the cost event. |
| `laup.project_id` | string | No | The LAUP project identifier. Same value as `project_id` in the cost event. |
| `laup.skill_id` | string | No | The LAUP skill identifier, if applicable. Same value as `skill_id` in the cost event. |
| `laup.session_id` | string | No | The tool session identifier. Same value as `session_id` in the cost event. |
| `laup.model_provider` | string | Yes | The canonical provider identifier. |
| `laup.model_id` | string | Yes | The provider-canonical model identifier. |
| `laup.cost_event_id` | string | Yes | The `event_id` of the associated cost event. Links the trace span to the cost record. |
| `laup.attribution_confidence` | double | Yes | The attribution confidence score for this cost event. |
| `laup.budget.utilization_pct` | double | No | The developer's budget utilization percentage at the time of the call, if known. |

### 6.3 Emitting Cost Metrics

In addition to trace spans, cost events should be emitted as OTEL metrics so they are available for dashboarding and alerting in OTEL-compatible backends. Use the following metric definitions:

```typescript
import { metrics } from "@opentelemetry/api";

const meter = metrics.getMeter("laup.cost", "1.0.0");

// Counters for token consumption.
const inputTokenCounter = meter.createCounter("laup.cost.tokens.input", {
  unit: "tokens",
  description: "Cumulative input tokens consumed",
});
const outputTokenCounter = meter.createCounter("laup.cost.tokens.output", {
  unit: "tokens",
  description: "Cumulative output tokens consumed",
});
const cacheReadTokenCounter = meter.createCounter("laup.cost.tokens.cache_read", {
  unit: "tokens",
  description: "Cumulative cache-read tokens",
});
const cacheWriteTokenCounter = meter.createCounter("laup.cost.tokens.cache_write", {
  unit: "tokens",
  description: "Cumulative cache-write tokens",
});

// Cost counter in USD.
const costCounter = meter.createCounter("laup.cost.usd", {
  unit: "USD",
  description: "Cumulative estimated cost in USD",
});

// Latency histogram.
const latencyHistogram = meter.createHistogram("laup.cost.api_calls.latency", {
  unit: "ms",
  description: "Model API call latency distribution",
});

// Record metrics when a cost event is emitted.
function recordCostMetrics(event: CostEvent): void {
  const attributes = {
    "laup.tool_id": event.tool_id,
    "laup.model_provider": event.model_provider,
    "laup.model_id": event.model_id,
    "laup.project_id": event.project_id ?? "unattributed",
    "laup.team_id": event.team_id ?? "unattributed",
    "laup.developer_id": event.developer_id,
  };

  inputTokenCounter.add(event.input_tokens, attributes);
  outputTokenCounter.add(event.output_tokens, attributes);
  cacheReadTokenCounter.add(event.cache_read_tokens ?? 0, attributes);
  cacheWriteTokenCounter.add(event.cache_write_tokens ?? 0, attributes);
  costCounter.add(event.estimated_cost_usd, attributes);

  if (event.latency_ms != null) {
    latencyHistogram.record(event.latency_ms, attributes);
  }
}
```

The metric name `laup.cost.tokens_used` is also supported as an alias for the combined input + output counter when you need a single token volume counter for dashboarding. Record it alongside the granular counters:

```typescript
const tokensUsedCounter = meter.createCounter("laup.cost.tokens_used", {
  unit: "tokens",
  description: "Total tokens consumed (input + output + cache)",
});

// In your recordCostMetrics function:
tokensUsedCounter.add(event.total_tokens, attributes);
```

### 6.4 Trace Span Structure

Wrap each model call in an OTEL span with the LAUP attributes. The recommended span hierarchy for an instrumented adapter call is:

```text
my-tool.session (root span for the tool session)
  └── laup.model.call (span for each individual model call)
        ├── laup.cost.price_lookup (span for the Pricing API fetch, if not cached)
        └── laup.cost.event_emit (span for the cost event submission to LAUP)
```

```typescript
import { trace, SpanStatusCode } from "@opentelemetry/api";

const tracer = trace.getTracer("laup.adapter.my-tool", "1.0.0");

async function callModelWithTracing(
  params: ModelCallParams,
  sessionContext: SessionContext
): Promise<ModelResponse> {
  return tracer.startActiveSpan("laup.model.call", async (span) => {
    span.setAttributes({
      "laup.tool_id": sessionContext.toolId,
      "laup.developer_id": sessionContext.developerId,
      "laup.team_id": sessionContext.teamId ?? "",
      "laup.project_id": sessionContext.projectId ?? "",
      "laup.skill_id": sessionContext.skillId ?? "",
      "laup.session_id": sessionContext.sessionId ?? "",
      "laup.model_provider": params.provider,
      "laup.model_id": params.modelId,
      // laup.cost_event_id is set after the event is emitted below.
    });

    try {
      const response = await callModel(params);

      const event = await buildAndEmitCostEvent(response, params, sessionContext);
      span.setAttribute("laup.cost_event_id", event.event_id);
      span.setAttribute("laup.attribution_confidence", event.attribution_confidence);
      span.setStatus({ code: SpanStatusCode.OK });

      return response;
    } catch (err) {
      span.recordException(err as Error);
      span.setStatus({ code: SpanStatusCode.ERROR });
      throw err;
    } finally {
      span.end();
    }
  });
}
```

### 6.5 Configuring the OTLP Exporter

Configure the OTEL exporter to send telemetry to LAUP's collector endpoint. LAUP's collector receives OTEL data and forwards it to both LAUP's internal cost processing pipeline and to your organization's configured external observability backend (Datadog, Grafana, etc.).

Set the following environment variables in your tool adapter's runtime environment:

```bash
# LAUP's OTEL collector endpoint.
export OTEL_EXPORTER_OTLP_ENDPOINT=https://otel.laup.dev

# Authentication for the LAUP OTEL collector.
export OTEL_EXPORTER_OTLP_HEADERS="Authorization=Bearer ${LAUP_ADAPTER_TOKEN}"

# Service identification.
export OTEL_SERVICE_NAME=my-tool-adapter
export OTEL_SERVICE_VERSION=1.0.0

# Resource attributes for LAUP context.
export OTEL_RESOURCE_ATTRIBUTES="laup.tool_id=my-tool-name"
```

Or configure the exporter programmatically in TypeScript:

```typescript
import { OTLPTraceExporter } from "@opentelemetry/exporter-trace-otlp-http";
import { OTLPMetricExporter } from "@opentelemetry/exporter-metrics-otlp-http";
import { NodeSDK } from "@opentelemetry/sdk-node";

const sdk = new NodeSDK({
  traceExporter: new OTLPTraceExporter({
    url: "https://otel.laup.dev/v1/traces",
    headers: {
      Authorization: `Bearer ${process.env.LAUP_ADAPTER_TOKEN}`,
    },
  }),
  metricReader: new PeriodicExportingMetricReader({
    exporter: new OTLPMetricExporter({
      url: "https://otel.laup.dev/v1/metrics",
      headers: {
        Authorization: `Bearer ${process.env.LAUP_ADAPTER_TOKEN}`,
      },
    }),
    exportIntervalMillis: 60_000,
  }),
});

sdk.start();
```

### 6.6 Forwarding to Existing Observability Backends

LAUP forwards all received OTEL telemetry to the organization's configured external observability backend. This means you do not need to configure a separate OTEL exporter for your existing backend when using LAUP — a single exporter pointed at LAUP's collector reaches both destinations.

Configure your external backend destination in the LAUP Admin Web UI under **Settings > Observability > OTEL Export**, or via the CLI:

```bash
# Configure Datadog as the external OTEL destination.
laup otel export configure \
  --backend datadog \
  --endpoint https://api.datadoghq.com/api/intake/otlp \
  --header "DD-API-KEY=${DD_API_KEY}"

# Configure Grafana Cloud as the external OTEL destination.
laup otel export configure \
  --backend grafana \
  --endpoint https://otlp-gateway-prod-us-east-0.grafana.net/otlp \
  --header "Authorization=Basic ${GRAFANA_OTLP_TOKEN}"
```

After configuring the external destination, all OTEL telemetry received by LAUP's collector is forwarded to that endpoint in addition to being processed by LAUP's internal pipeline. LAUP-specific attributes are preserved in the forwarded telemetry, making LAUP cost dimensions available as custom dimensions in your Datadog or Grafana dashboards.

---

## 7. Cost Dashboard Usage

### 7.1 Accessing the Dashboard

The Cost Dashboard is available via two access methods: the LAUP web application and the LAUP CLI.

**Web application:** Navigate to `https://app.laup.dev/costs`. Authentication uses your organization's configured SSO provider or LAUP username and password. The dashboard is responsive and usable on both desktop and mobile, though the data-dense team and organization views are optimized for a widescreen display.

**CLI:** The `laup cost dashboard` command opens the dashboard in your default browser, pre-authenticated with your current CLI session:

```bash
laup cost dashboard
# Opens https://app.laup.dev/costs in the default browser.

laup cost dashboard --team platform-team
# Opens the team view for the specified team directly.

laup cost dashboard --project proj_laup --since 2026-01-01
# Opens the project view filtered to the specified date range.
```

### 7.2 Developer View

The Developer View is your personal cost ledger. It is the default view when you access the dashboard without any scope parameters, showing costs attributed to your developer_id.

**This Month Summary.** The top card shows your total estimated API spend for the current calendar month. Below the total, a breakdown by dimension shows how your spending is distributed:

- By tool: Claude Code, Cursor, Aider, etc.
- By model provider: Anthropic, OpenAI, Google, etc.
- By project: which projects drove the most usage this month
- By skill: which LAUP skills drove the most token consumption

**Daily Spend Trend.** A time-series bar chart shows your daily spend for the current month alongside the equivalent period of the prior month. Each bar is interactive: clicking a day opens a session breakdown for that day showing the individual model calls that contributed to the cost.

**Top Expensive Sessions.** A table of your most expensive sessions this month, with columns for session duration, total tokens, estimated cost, the tool used, and the project and skill context. Clicking a session row expands it to show the individual model calls within the session.

**Subscription vs. API Cost.** A side-by-side panel comparing your subscription costs (fixed monthly fees for subscribed tools) against your direct API costs. Subscription costs are allocated to your developer record based on your active tool subscriptions registered with LAUP. This view helps answer the question of whether your subscription tiers are appropriately sized relative to your actual usage.

**Month-over-Month.** Every summary card shows a month-over-month delta: the absolute dollar change and the percentage change compared to the same period last month. A green indicator means your spend decreased or stayed flat; an amber indicator means a modest increase (10–30%); a red indicator means a significant increase (more than 30%) that warrants review.

### 7.3 Team View

The Team View is accessible to team members and requires team admin role to see per-developer breakdowns.

**Accessing the Team View:**

```bash
laup cost dashboard --team platform-team
```

Or navigate to **Dashboard > Teams > [Team Name]** in the web UI.

**Team Cost Summary.** Total team spend for the current month with breakdowns by:

- Developer: ranked by spend, with each developer's total and their month-over-month trend
- Project: which projects the team's spending is attributed to
- Tool: distribution of spend across tools
- Model: which models the team predominantly uses

**Budget Status.** Visual utilization indicators for each configured team budget. Color coding: green below 60%, amber at 60–80%, red above 80%, gray with a lock icon when the hard limit is enforced. The budget status panel includes a "Request Budget Increase" button that sends a pre-filled request to the team's designated budget approver.

**Top Cost Drivers.** A ranked list of the team's 10 highest-cost events or sessions this month, with drill-down into individual model calls. This view is particularly useful for identifying runaway agent loops or unexpectedly expensive one-off operations. Each entry includes the developer who generated the cost, the tool and model, the token counts, and the estimated cost.

### 7.4 Understanding Data Freshness

The Cost Dashboard operates with clearly defined data freshness guarantees. The freshness level of any data point is indicated by a small icon in the upper-right corner of each dashboard panel:

- **Real-time (5-min lag):** Data from LiteLLM proxy and tool adapter hooks is available within 5 minutes of the underlying model call completing. The vast majority of the dashboard data operates at this freshness level when the LiteLLM proxy integration is in use.
- **Daily aggregates:** Pre-aggregated daily rollups are available by 6:00 AM in your organization's configured timezone. Daily aggregates incorporate overnight billing API reconciliation events, so the previous day's totals may differ slightly from the real-time running total shown during the day.
- **Monthly summaries:** Available by the 2nd of each month, reflecting the prior month's complete data including final billing API reconciliation against provider statements. Monthly summaries are used for chargeback reports.
- **Historical:** 12 months of history is queryable through the interactive dashboard. Data older than 12 months is moved to cold storage; access it via the export API.

### 7.5 Exporting Cost Data

Export cost data to CSV or JSON for use in external tools, spreadsheets, or data warehouse pipelines:

```bash
# Export your personal costs for the current year as CSV.
laup cost export \
  --format csv \
  --since 2026-01-01 \
  --developer usr_example_developer \
  --output costs-2026-example.csv

# Export team costs for a specific month.
laup cost export \
  --format csv \
  --since 2026-02-01 \
  --until 2026-02-28 \
  --team platform-team \
  --output team-platform-feb-2026.csv

# Export all costs for a project as JSON.
laup cost export \
  --format json \
  --since 2026-01-01 \
  --project proj_laup \
  --output project-laup-costs.json
```

The CSV export includes all cost event fields as columns, with one row per cost event. The JSON export includes the same data as a JSON array of cost event objects. Both formats include the `attribution_confidence` field so downstream consumers can filter for high-confidence events.

For large date ranges, the export is paginated and streamed to the output file. Exports with more than 100,000 events are delivered asynchronously: the CLI submits the export job and provides a job ID, and you retrieve the completed file when the job finishes:

```bash
laup cost export \
  --format csv \
  --since 2025-01-01 \
  --org \
  --async
# Output: Export job submitted: job_01ABCDEFGHJK. Run 'laup cost export status job_01ABCDEFGHJK' to check.

laup cost export status job_01ABCDEFGHJK
# Output: Status: complete. Download: laup cost export download job_01ABCDEFGHJK

laup cost export download job_01ABCDEFGHJK --output org-costs-2025.csv
```

---

## 8. Budget Alert Configuration

### 8.1 Budget Scopes

LAUP budget policies can be defined at four scopes: organization, team, project, and developer. Budget policies at higher scopes do not automatically flow down to lower scopes — each scope is configured independently. However, a hard limit at the organization scope blocks all model calls once exhausted, regardless of the status of team or developer budgets.

Budget alerts and limits are enforced through LAUP's Permission Framework (DOC-205). When a hard limit is reached, the Cedar policy engine begins returning deny for new model calls through the LiteLLM proxy and LAUP-aware tool adapters. This enforcement is fail-closed: calls that cannot be policy-evaluated because the policy evaluation service is unavailable are denied rather than permitted.

### 8.2 Setting Budget Alerts Via CLI

```bash
# Set a $100/month soft+hard limit for a specific developer.
# Soft alert fires at 80% ($80). Hard limit enforces at 100% ($100).
laup cost budget set \
  --amount 100 \
  --period monthly \
  --developer usr_example_developer \
  --soft-pct 80

# Set a $500/month limit for a team.
laup cost budget set \
  --amount 500 \
  --period monthly \
  --team platform-team \
  --soft-pct 75 \
  --notify slack:#cost-alerts

# Set a $50/day limit for a specific developer (useful for CI environments).
laup cost budget set \
  --amount 50 \
  --period daily \
  --developer usr_example_developer

# Set an organization-wide monthly limit of $5,000.
laup cost budget set \
  --amount 5000 \
  --period monthly \
  --org \
  --soft-pct 80 \
  --notify email:eng-leadership@company.com
```

After setting a budget, verify its configuration:

```bash
laup cost budget list --team platform-team
```

Expected output:

```text
SCOPE         ID              PERIOD    AMOUNT     SOFT PCT  CURRENT SPEND  UTILIZATION  STATUS
team          team_platform   monthly   $500.00    75%       $312.44        62.5%        OK
developer     usr_example_developer   monthly   $100.00    80%       $87.21         87.2%        WARNING
developer     usr_example_developer   daily     $50.00     80%       $12.33         24.7%        OK
org           org_acme        monthly   $5,000.00  80%       $3,841.19      76.8%        WARNING
```

### 8.3 Soft Alert Behavior

When a developer's, team's, or organization's cumulative spend reaches the soft limit threshold, LAUP emits a budget warning. The soft limit does not block any model calls. It is an early warning designed to give budget owners time to act before the hard limit is reached.

Soft limit notifications are delivered through the configured notification channels. Multiple channels can be configured for the same budget:

```bash
laup cost budget notify configure \
  --budget-scope team \
  --budget-id team_platform \
  --channel slack \
  --webhook-url https://hooks.slack.com/services/T00/B00/XXXX

laup cost budget notify configure \
  --budget-scope team \
  --budget-id team_platform \
  --channel email \
  --recipients alice@company.com,bob@company.com

laup cost budget notify configure \
  --budget-scope developer \
  --budget-id usr_example_developer \
  --channel webhook \
  --url https://internal.company.com/budget-alerts
```

In-tool warnings are also displayed when a tool adapter is connected. If the developer's tool uses the LiteLLM proxy or a LAUP-aware adapter, a warning is surfaced in the tool's UI at the soft limit threshold.

### 8.4 Hard Limit Behavior

When the hard limit is reached, new model calls are denied. The developer's tool receives a structured denial response from the proxy or adapter that includes the reason (budget exhausted), the current period's spend, the budget limit, and the reset date. LAUP-aware adapters display this information in the tool's UI.

Hard limits are implemented as Cedar forbid rules that the Permission Framework evaluates before each model call. The auto-generated Cedar policy for a team-level hard limit at $500/month looks like this:

```text
// Auto-generated by LAUP budget enforcement system.
// Budget: team_platform, period: monthly, limit: $500.00 USD
// Generated: 2026-02-25T00:00:00Z

// Soft limit: warn at 75% of budget ($375.00).
// (Implemented via notification, not Cedar — no permit change at soft limit.)

// Hard limit: deny when budget is exhausted (100%).
forbid (
  principal in LAUP::Team::"team_platform",
  action == LAUP::Action::"model:call",
  resource
)
when {
  context.budget.team_monthly_spend_usd >= 500.00
  && !context.budget.grace_period_active
};

// Emergency budget increase permit (supersedes the forbid above when active).
// Issued by: (none active)
// Expires: (none active)
```

You can inspect the auto-generated Cedar policy for any budget:

```bash
laup cost budget policy view \
  --budget-scope team \
  --budget-id team_platform
```

### 8.5 Grace Period Configuration

A grace period prevents abrupt enforcement cutoffs at end-of-month for teams that work close to their budget limits. During the grace period, model calls continue to be permitted, but every call triggers a notification to the developer and budget owner.

```bash
laup cost budget set \
  --amount 500 \
  --period monthly \
  --team platform-team \
  --grace-period 120  # 120 minutes grace period after hard limit is reached
```

A grace period of 0 (the default) means enforcement activates immediately when the hard limit is crossed. Grace periods longer than 4 hours are not recommended because they can allow significant overspend before enforcement activates.

### 8.6 Budget Reset and Emergency Increase

Monthly budgets reset at 00:00 UTC on the first of each month. When a budget resets, any active hard limit enforcement is lifted automatically. Budget reset events are recorded in the audit log.

For situations where a team needs an emergency increase before the end of the month, budget owners and platform administrators can extend a budget immediately:

```bash
laup cost budget extend \
  --budget-scope team \
  --budget-id team_platform \
  --additional-amount 200 \
  --reason "Q1 project crunch — approved by eng-director 2026-02-24" \
  --expires "2026-02-29T23:59:59Z"
```

Emergency extensions take effect within 60 seconds. They are time-bounded: the extension expires at the specified timestamp and the original limit is restored. If an extension expires while spend is above the original limit, enforcement activates immediately. Plan extensions to expire at or after the current period's reset date.

---

## 9. API Key Inventory

### 9.1 The Key Sprawl Problem in Practice

A typical developer in a multi-tool AI stack has their Anthropic API key stored in three or four separate locations: the `~/.claude/` configuration directory for Claude Code, the `.env` file in their home directory sourced by Aider, the `~/.config/opencode/config.toml` for OpenCode, and possibly a shell profile export. When the key is compromised or must be rotated for policy reasons, every location must be found and updated. When billing charges appear, it is impossible to determine from the Anthropic statement alone which tool generated which calls.

LAUP's API Key Inventory system makes this sprawl visible, recommends consolidation, and provides lifecycle management so that key hygiene becomes a routine operational practice rather than a crisis-driven scramble.

### 9.2 Listing Detected Keys

The `laup cost keys list` command shows all API keys detected across your registered tools, along with their usage statistics:

```bash
laup cost keys list
```

Expected output:

```text
PROVIDER    KEY NAME              OWNER           STATUS    TOOLS USING         LAST USED    COST (30d)
anthropic   personal-api-key      usr_example_developer   active    claude-code, aider  2h ago       $47.32
anthropic   personal-api-key      usr_example_developer   active    opencode            5h ago       (same key)
openai      openai-personal       usr_example_developer   active    aider               3d ago       $12.88
openai      team-shared-key       team_platform   shared    cursor (team-wide)  1h ago       $284.11
google      gcp-service-acct      usr_example_developer   active    gemini-cli          14d ago      $3.42
anthropic   old-laptop-key        usr_example_developer   inactive  (none detected)     38d ago      $0.00

CONSOLIDATION RECOMMENDATION:
  Your Anthropic API key appears in 3 tool configurations. Consider routing Claude Code,
  Aider, and OpenCode through the LAUP LiteLLM proxy to centralize credentials.
  Run: laup cost keys consolidate --provider anthropic
```

The output identifies that the same Anthropic key appears in three tool configurations (`claude-code`, `aider`, and `opencode`). LAUP recognizes this because it tracks the opaque secret reference ID — not the key value — across tool configurations.

### 9.3 Consolidation Recommendations

When the key registry identifies that three or more tool configurations reference the same API key, LAUP generates a consolidation recommendation. The guided consolidation workflow configures each affected tool to use the LAUP LiteLLM proxy endpoint instead, removing the need for the raw API key in those tool configurations:

```bash
laup cost keys consolidate --provider anthropic

# Output:
# Consolidation plan for Anthropic API key (personal-api-key):
#
# Tools currently using this key directly:
#   - claude-code: ~/.claude/settings.json
#   - aider: ~/.aider.conf.yml
#   - opencode: ~/.config/opencode/config.toml
#
# Proposed change: Configure all three tools to use the LAUP proxy at
# https://proxy.laup.dev, with the API key stored in LAUP secrets manager.
#
# Benefits:
#   - One credential to rotate (in LAUP secrets manager)
#   - Developer-level attribution for all calls (currently: key-level only)
#   - Unified rate limiting and cost tracking
#
# Apply this consolidation? [y/N]: y
#
# Configuring claude-code... done
# Configuring aider... done
# Configuring opencode... done
#
# Your Anthropic API key has been registered in LAUP secrets manager.
# The key value has been removed from the three tool configuration files.
# Run: laup cost keys list to verify.
```

### 9.4 Finding Unused Keys

Keys with no recorded activity for 30 or more days are flagged as inactive. The `laup cost keys unused` command lists them with disposal recommendations:

```bash
laup cost keys unused
```

Expected output:

```text
PROVIDER    KEY NAME          OWNER           LAST USED    AGE (DAYS)  RECOMMENDATION
anthropic   old-laptop-key    usr_example_developer   38d ago      38          Rotate (may be in an undetected config)
openai      test-key-q4-2025  usr_example_developer   94d ago      94          Revoke (no active tools)
google      unused-gcp-acct   usr_alicechen   Never        --          Revoke (never used after registration)
```

Revoke a key directly from the LAUP CLI (LAUP calls the provider's API on your behalf):

```bash
laup cost keys revoke \
  --key-name test-key-q4-2025 \
  --provider openai
# Requires provider credentials with key management scope.
# Alternatively: open https://platform.openai.com/api-keys to revoke manually.
```

### 9.5 Key Rotation Reminders

LAUP tracks the age of every registered key and sends rotation reminders at 90 days. The rotation reminder includes the key's name, its age, all tools using it, and step-by-step instructions for rotating it through LAUP's secrets manager (which propagates the new key value to all registered tool configurations automatically).

Configure the rotation reminder threshold for your organization:

```bash
laup cost keys rotation-policy set \
  --reminder-days 90 \
  --org

# Set a stricter policy for shared keys.
laup cost keys rotation-policy set \
  --reminder-days 30 \
  --key-type shared
```

Rotation reminders are delivered to the key owner via the organization's configured notification channel. Keys that have not been rotated within 30 days of the reminder trigger an escalation notification to the team lead or security admin.

---

## 10. Chargeback Reports

### 10.1 Purpose and Audience

Chargeback reporting is the mechanism by which AI infrastructure costs are allocated to internal cost centers, business units, or client engagements for internal accounting. LAUP generates chargeback reports from its attribution data — the same data that powers the Cost Dashboard — and delivers them in formats suitable for import into enterprise finance systems.

The primary use cases are:

- **Internal cost allocation:** Finance teams need to know what each engineering team spent on AI tooling last month to update their departmental budgets and track against annual AI spend forecasts.
- **Client billing:** Professional services teams that use AI assistance on client engagements need to track and report the AI costs attributable to each client, either for direct billing or for project cost accounting.
- **FinOps governance:** IT governance teams need to validate that AI spend stays within approved budgets and to produce the documentation required for budget renewal processes.

### 10.2 Generating a Chargeback Report

Generate a monthly chargeback report from the CLI:

```bash
# Generate a CSV chargeback report for February 2026.
laup cost report chargeback \
  --period 2026-02 \
  --format csv \
  --output chargeback-2026-02.csv

# Generate with team-level grouping.
laup cost report chargeback \
  --period 2026-02 \
  --format csv \
  --group-by team,project \
  --output chargeback-2026-02-by-team.csv

# Generate as JSON for programmatic processing.
laup cost report chargeback \
  --period 2026-02 \
  --format json \
  --output chargeback-2026-02.json
```

The report generates from the monthly summary data, which is available by the 2nd of each month. Attempting to generate a report for a period that has not yet been finalized produces a preliminary report with a warning header indicating that billing API reconciliation is not yet complete.

### 10.3 Report Structure

The chargeback report uses the structure defined in DOC-208 Section 10.2. Each line item represents the AI spend for a specific combination of team, project, model provider, and model. The following illustrates a partial JSON report for February 2026:

```json
{
  "report_id": "chargeback-2026-02-org-acme",
  "organization_id": "org-acme",
  "billing_period": {
    "start": "2026-02-01T00:00:00Z",
    "end": "2026-02-28T23:59:59Z"
  },
  "generated_at": "2026-03-01T06:14:22Z",
  "currency": "USD",
  "line_items": [
    {
      "team_id": "team_platform",
      "team_name": "Platform Engineering",
      "project_id": "proj_laup",
      "project_name": "LAUP Platform",
      "cost_type": "api_usage",
      "model_provider": "anthropic",
      "model_id": "claude-sonnet-4-6",
      "input_tokens": 48291047,
      "output_tokens": 8372819,
      "cache_read_tokens": 12040000,
      "cache_write_tokens": 3200000,
      "estimated_cost_usd": 288.47,
      "billed_cost_usd": 291.22,
      "allocated_subscription_cost_usd": 42.00,
      "total_allocated_cost_usd": 333.22,
      "cost_center_code": "CC-4421",
      "developer_count": 3
    },
    {
      "team_id": "team_platform",
      "team_name": "Platform Engineering",
      "project_id": "proj_auth_service",
      "project_name": "Auth Service",
      "cost_type": "api_usage",
      "model_provider": "openai",
      "model_id": "gpt-4o",
      "input_tokens": 19400200,
      "output_tokens": 4100050,
      "cache_read_tokens": 0,
      "cache_write_tokens": 0,
      "estimated_cost_usd": 89.75,
      "billed_cost_usd": null,
      "allocated_subscription_cost_usd": 0.00,
      "total_allocated_cost_usd": 89.75,
      "cost_center_code": "CC-4421",
      "developer_count": 2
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

Note the distinction between `estimated_cost_usd` (LAUP's calculation from token counts and the pricing table) and `billed_cost_usd` (the authoritative amount from the cloud billing API reconciliation, when available). The `data_quality` block at the bottom of the report documents attribution coverage and confidence levels so finance teams can assess the reliability of the report's figures.

The `unattributed_cost_usd` and `unattributed_pct` fields indicate spend that LAUP could not attribute to any team or project with confidence >= 0.25. High unattributed spend is typically caused by tools that bypass the LiteLLM proxy or by shared API keys. The admin dashboard's Unattributed Cost investigation tools can help reduce this figure over time.

### 10.4 Scheduling Automatic Report Delivery

Configure a monthly chargeback report to be generated and delivered automatically on the first of each month:

```bash
laup cost report schedule \
  --type chargeback \
  --period monthly \
  --recipients finance@company.com,eng-director@company.com \
  --format csv \
  --day-of-month 1 \
  --delivery-time "08:00" \
  --timezone "America/New_York"
```

List and manage scheduled reports:

```bash
laup cost report schedule list
# Output: shows all configured schedules with their IDs, recipients, and next delivery date.

laup cost report schedule cancel --schedule-id sched_01ABCDEF
```

Delivery channels supported by the scheduler:

- **Email** with CSV or PDF attachment. PDF delivery is generated by LAUP's report renderer and includes charts.
- **Slack** message with a download link to the completed report file.
- **Webhook POST** to an internal endpoint, delivering the JSON report body for automated ingestion into an internal finance system.

### 10.5 Cloud Billing Reconciliation

For organizations that procure AI APIs through cloud marketplace accounts, LAUP integrates with the corresponding cloud billing APIs to produce reconciled chargeback reports showing both LAUP's estimated cost and the provider-confirmed billed amount side by side.

**AWS Cost Explorer integration:**

```bash
laup cost sync aws-cost-explorer \
  --account-id 123456789012 \
  --role-arn arn:aws:iam::123456789012:role/LAUPCostReaderRole \
  --tag-filter "laup:project=proj_laup" \
  --period 2026-02
```

This command queries the AWS Cost Explorer API for cost and usage data tagged with the specified LAUP project tag, ingests the authoritative AWS billing figures, and reconciles them against LAUP's estimated costs. The reconciliation results in a `billed_cost_usd` field being populated on the relevant chargeback report line items.

**GCP Cloud Billing integration:**

```bash
laup cost sync gcp-billing \
  --project-id my-gcp-project \
  --dataset my_dataset.laup_billing_export \
  --period 2026-02
```

GCP billing data is ingested from a BigQuery billing export table. LAUP queries the table for Vertex AI and Gemini API line items and reconciles them against the corresponding cost events.

**Azure Cost Management integration:**

```bash
laup cost sync azure-cost-management \
  --subscription-id xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx \
  --resource-group my-ai-rg \
  --period 2026-02
```

Reconciliation discrepancies above 5% (the default threshold, configurable per integration) trigger a reconciliation alert in the Admin Web UI and are flagged in the chargeback report with a `reconciliation_variance_pct` field indicating the magnitude of the discrepancy. This is common when provider pricing includes negotiated volume discounts or committed use discounts that LAUP's standard pricing table does not reflect.

```bash
# Adjust the reconciliation alert threshold.
laup cost sync configure \
  --provider aws-cost-explorer \
  --reconciliation-alert-pct 3
```

---

*This document is part of the LAUP Phase 3 Development Series. It is the developer-facing companion to DOC-208 (Cost & Observability System Design). Implementation of the SDK interfaces described herein is tracked in DOC-308-related GitHub issues. The definitive API contract for the cost event ingest endpoint is published in the LAUP OpenAPI specification (docs/api/openapi.yaml). Questions about this document should be directed to the Platform Engineering team.*
