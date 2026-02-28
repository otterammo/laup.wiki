# DOC-212: ADR — Agent Handoff Transport Protocol

# LAUP — LLM Agent Unification Provider

| Field          | Value                                           |
|----------------|-------------------------------------------------|
| Document ID    | DOC-212                                         |
| Version        | 0.1.0                                           |
| Status         | Proposed                                        |
| Date           | 2026-02-25                                      |
| Authors        | Platform Architecture Team                      |
| Audience       | Engineering, Platform Operations, Tool Adapter Authors |
| Classification | Internal — Phase 2 Architecture                 |
| References     | DOC-206, DOC-201                                |

---

## Table of Contents

1. [Status](#1-status)
2. [Context](#2-context)
3. [Decision Drivers](#3-decision-drivers)
4. [Options Considered](#4-options-considered)
5. [Decision](#5-decision)
6. [Consequences](#6-consequences)
7. [Implementation Notes](#7-implementation-notes)
8. [References](#8-references)

---

## 1. Status

**Proposed**

This ADR is open for review by the Platform Architecture Team, tool adapter authors, and Platform Operations. Approval is required before implementation of the Agent Handoff subsystem begins in Phase 2.

---

## 2. Context

### 2.1 Background

As identified in Section 6, Gap #4 of `llm-agent-ecosystem.md` (February 2026), no standard protocol currently exists for transferring agent state when work moves between tools. When a task moves from a planning session in Claude Code to autonomous execution in Devin, from Cursor to Aider for a focused refactor, or between any two of the nine major tools in the surveyed ecosystem, the receiving tool has no standard mechanism for ingesting the sender's context, history, or intermediate state. Developers must manually copy, reformat, and re-inject context. This is a high-friction, error-prone process that eliminates the compounding value that comes from tool specialization.

LAUP's answer to this gap is the **Agent Handoff Packet (AHP)** — a structured, versioned payload that encodes the context, intent, artifacts, and metadata needed for a receiving tool to resume or extend the work of a sending tool. DOC-206 (Orchestration Bus Design) defines the AHP schema and the business rules governing its composition. This ADR addresses a separate and lower-level question: **how should AHP packets be transported from a sending tool to a receiving tool?**

### 2.2 The Transport Problem in Detail

Transport is non-trivial because the conditions under which handoffs occur vary significantly across real-world usage patterns:

**Topology variability.** The sending tool and the receiving tool may be co-located on a developer's workstation, or they may be running on entirely separate machines operated by different teams (e.g., an in-house Claude Code installation handing off to a Devin organization account managed by another team).

**Temporal variability.** The receiving tool may not be running at the time the handoff is initiated. Devin, for example, is a long-horizon asynchronous agent. A developer using Claude Code may initiate a handoff to Devin at 5 PM and expect Devin to pick up the work the next morning. The transport layer must preserve the packet across this gap without loss.

**Mode variability.** Not all handoffs are asynchronous fire-and-forget. Three distinct handoff modes must be supported:

- **Synchronous mode** — the sending tool blocks and waits for an acknowledgment that the receiving tool has accepted and ingested the packet. This is the expected behavior for in-session, same-machine handoffs (e.g., a Claude Code sub-agent passing control to a specialized tool mid-task). Latency requirements are strict: the overhead added by the transport layer must be less than 100 milliseconds end-to-end.

- **Asynchronous mode** — the sending tool fires the packet and continues (or terminates). The receiving tool consumes the packet when it becomes available. Delivery must occur within five seconds of the packet being accepted by LAUP when the receiving tool is online; delivery is deferred but guaranteed when the receiving tool comes online later. This mode is the primary path for cross-team and human-scheduled handoffs.

- **Streaming mode** — for large or progressively generated context payloads, the AHP is delivered in ordered chunks rather than as a single atomic message. The receiving tool reassembles chunks in sequence.

**Audit requirements.** LAUP must maintain a complete audit trail of all handoff activity — initiation timestamps, packet identifiers, sender and receiver tool identities, delivery confirmation timestamps, and failure events. This requirement (derived from the audit and compliance requirements in DOC-104) means the transport layer cannot be a direct peer-to-peer channel invisible to LAUP; LAUP must be the intermediary or observer for every handoff.

**Offline receiver.** A transport design that requires the receiving tool to be reachable at send time is insufficient. Devin and other long-horizon agents may be idle, rate-limited, or simply not yet configured when the handoff is initiated. The transport must persist the packet durably until the receiver is ready to consume it.

**Adapter author constraints.** LAUP's value depends on a healthy ecosystem of tool adapters. Tool adapter authors are, in the general case, individual developers or small teams with tool-specific expertise. They are not infrastructure engineers. A transport design that requires adapter authors to implement a message queue client, manage queue connection state, or understand distributed messaging semantics will create a significant adoption barrier. The transport design must present a simple, familiar interface to adapter implementors.

**Self-hosted deployments.** LAUP explicitly supports self-hosted deployments (see DOC-201, Principle 1: Tool Continuity Under Platform Unavailability). A transport design that mandates a managed external message broker creates an operational dependency that some self-hosted operators may be unable or unwilling to fulfill. For self-hosted deployments, the platform must function without requiring operators to provision and maintain external queue infrastructure.

---

## 3. Decision Drivers

The following requirements constrain the design space. Options that cannot satisfy all drivers are eliminated from consideration.

| # | Driver | Requirement |
|---|--------|-------------|
| D1 | **Reliability** | At-least-once delivery guarantee for all handoff modes. No silent packet loss. |
| D2 | **Sync latency** | Synchronous handoff transport overhead must be < 100 ms under normal operating conditions. |
| D3 | **Async durability** | Asynchronous packets must be persisted durably. Delivery must occur within 5 seconds when the receiving tool is online; delivery must be deferred (not dropped) when the receiving tool is offline. |
| D4 | **Adapter simplicity** | Tool adapter authors must be able to implement the transport contract using standard HTTP client libraries, with no knowledge of message queue protocols, connection pooling, or backpressure semantics. |
| D5 | **Auditability** | LAUP must observe every handoff initiation, delivery, and failure event in order to write audit log entries. Transport must pass through or be visible to LAUP. |
| D6 | **Self-hostable** | No mandatory external message broker for default self-hosted deployments. |
| D7 | **Ecosystem alignment** | Where protocol choices are required, prefer open standards over proprietary protocols. Avoid forcing adapter authors to take undifferentiated infrastructure dependencies. |

---

## 4. Options Considered

### Option A: HTTP/REST via LAUP Orchestration Bus

**Description.** The sending tool's adapter sends the AHP to LAUP via a single `POST /api/v1/handoffs` endpoint. LAUP becomes the intermediary: it validates the packet, writes an audit record, and delivers the packet to the receiving tool's adapter endpoint.

For **synchronous mode**, LAUP holds the inbound HTTP connection open (using long-polling or a streaming response) until the receiving tool's adapter acknowledges receipt. The 200 OK response to the sender is returned only after delivery is confirmed.

For **asynchronous mode**, LAUP returns `202 Accepted` immediately, persists the packet in its database, and delivers it to the receiving tool via one of two sub-mechanisms: (a) a registered webhook URL the receiving tool has declared, or (b) a polling endpoint (`GET /api/v1/handoffs/pending`) that receiving tools without publicly addressable webhook URLs can call.

For **streaming mode**, LAUP accepts chunked uploads and reassembles before delivery, or relays chunks progressively if the receiver is already connected.

**Pros.**

- Adapter implementation requires only a standard HTTP client. No queue SDK, no connection management, no protocol expertise beyond HTTP.
- LAUP is the explicit intermediary for every handoff — full audit visibility is a structural property of the design, not an add-on.
- Works across network boundaries, including tools on different machines and in different organizations, as long as both can reach the LAUP API.
- Consistent adapter interface regardless of handoff mode; senders and receivers interact only with the LAUP HTTP API.

**Cons.**

- The LAUP Orchestration Bus becomes a single point of failure for all handoffs. If LAUP is unavailable, no handoffs can be initiated or delivered. This is in direct tension with LAUP's general principle of tool continuity under platform unavailability (DOC-201, Principle 1), though handoff initiation — unlike config sync — does require an active LAUP connection by definition.
- Sync mode latency is bounded by two HTTP roundtrips (sender → LAUP and LAUP → receiver), plus LAUP's internal processing time. Achieving < 100 ms requires LAUP to be co-located or well-connected relative to both tools, and the receiving tool's webhook to respond quickly.
- Long-polling for sync mode introduces connection management complexity on the LAUP API side: open connections must be tracked, timed out, and cleaned up.
- Receiving tools without publicly addressable webhook URLs must poll, introducing delivery latency up to the polling interval.

---

### Option B: Message Queue (NATS or Redis Streams)

**Description.** AHP packets are published directly to a message queue topic. Each tool adapter subscribes to its own topic. LAUP operates the queue infrastructure.

For **synchronous mode**, the sender publishes to a request-reply topic and blocks on a correlated reply message.

For **asynchronous mode**, the sender publishes and the receiver consumes from its durable subscription at whatever pace it can sustain. The queue provides persistence and at-least-once delivery natively.

Two queue candidates are viable:

- **NATS with JetStream** — lightweight, self-hostable, purpose-built for high-throughput messaging, natively supports request-reply and durable consumers.
- **Redis Streams** — already required for other LAUP subsystems (caching, session state); provides consumer groups, stream persistence, and replay.

**Pros.**

- Native at-least-once (or exactly-once with NATS JetStream) delivery guarantees.
- Async durability is built in: the queue persists messages regardless of receiver availability.
- High throughput: both NATS and Redis Streams can handle tens of thousands of messages per second — well beyond LAUP's anticipated handoff volume.
- Fully self-hostable: NATS is a single binary; Redis is universally available.
- Clean decoupling: the sending tool need not know anything about the receiving tool's availability.

**Cons.**

- Adapter authors must implement a NATS or Redis Streams client. These are non-trivial: connection lifecycle management, stream consumer group registration, offset management, and backpressure handling are all required. This directly violates driver D4 (adapter simplicity).
- Adds an external infrastructure dependency for adapter authors — they must have a NATS or Redis client library available in the language they are using to implement their adapter. Not all tool ecosystems have mature queue client libraries.
- LAUP must expose queue credentials or access tokens to all registered adapters, creating a credential management surface for each adapter author to navigate.
- LAUP's audit log integration requires LAUP to consume from the queue on a side channel rather than being a natural intermediary — this is more complex to implement correctly than Option A's HTTP intermediary model.
- NATS and Redis Streams have meaningfully different APIs, semantics, and operational characteristics. Choosing one locks in the protocol across the adapter ecosystem; supporting both doubles adapter complexity.

---

### Option C: MCP Protocol Extension

**Description.** LAUP extends the Model Context Protocol (MCP) with a new capability for handoff packet delivery. AHP packets are encoded as MCP messages and transported over existing MCP connections that tool adapters already maintain for skill and tool invocation.

Since six of nine tools in the analyzed ecosystem already support MCP (Claude Code, Gemini CLI, Cursor, Windsurf, OpenCode, and GitHub Copilot in preview), the argument is that adapter authors already have MCP infrastructure in place and extending it for handoff delivery avoids introducing a new transport.

**Pros.**

- Leverages existing MCP infrastructure already present in the majority of analyzed tools.
- No new transport protocol for MCP-capable tool adapters to implement.
- Alignment with the emerging cross-vendor standard identified in Section 3 of `llm-agent-ecosystem.md` as MCP's trajectory toward table-stakes adoption.

**Cons.**

- MCP was designed for tool invocation and context provision, not for message delivery and state handoff. The semantics differ materially: MCP messages are request-response for capability invocations; AHP delivery is push-based, potentially deferred, and requires acknowledgment. Mapping AHP delivery onto MCP request-response semantics requires significant protocol gymnastics.
- MCP is governed by an external standards body (Anthropic, with the MCP specification hosted publicly). LAUP cannot unilaterally extend the protocol without going through a standards process. An unofficial extension risks interoperability breakage as the upstream MCP specification evolves.
- Three of the nine tools in the ecosystem — Aider, Continue.dev, and Devin — do not support MCP. Handoffs involving these tools require an entirely different transport, creating a two-path implementation that eliminates the simplicity argument for this option.
- Async support (deferred delivery to offline receivers) has no natural expression in MCP's current synchronous request-reply model. Supporting it would require MCP extensions that are even further outside the specification's intended scope.
- Destabilization risk: extending an established MCP integration with handoff semantics that MCP was not designed for risks introducing regressions in the existing tool integration if the extension is not implemented carefully.

---

### Option D: Hybrid — HTTP API Externally, Queue Internally

**Description.** This option separates the adapter-facing interface from LAUP's internal delivery mechanism.

**External interface (adapter-facing):** All tool adapters — both senders and receivers — interact exclusively with the LAUP HTTP API. Senders `POST` an AHP to `/api/v1/handoffs`; receivers either register a webhook URL or poll a pending-handoffs endpoint. From the adapter author's perspective, the transport is simply HTTP: no queue client, no connection management, no protocol expertise required.

**Internal mechanism (LAUP-internal):** LAUP's Orchestration Bus uses a queue internally for async handoff delivery. When LAUP receives an async handoff POST, it persists the packet to the queue and returns `202 Accepted` to the sender immediately. An internal consumer reads from the queue and delivers packets to receiving tools via their registered webhooks, with retry logic. For sync handoffs, LAUP routes the packet directly without queuing, using a direct forwarding path through the Orchestration Bus to the receiving tool's webhook, holding the sender's connection open until acknowledgment.

**Internal queue selection:** Redis Streams serves as the default internal queue for all deployment tiers, since Redis is already a required dependency for LAUP's caching and session state (established in DOC-201). For enterprise self-hosted deployments where operators want a dedicated message broker with higher throughput guarantees and more operational flexibility, NATS with JetStream is supported as an alternative queue backend, configured via LAUP's deployment settings.

The adapter-facing HTTP interface is identical regardless of which internal queue backend is in use. Adapter authors never interact with the queue directly.

**Pros.**

- Simple adapter interface: HTTP client calls to the LAUP API are the entire transport contract for adapter authors. No queue SDK, no distributed messaging concepts, no infrastructure knowledge required. Directly satisfies D4.
- LAUP is the explicit intermediary for every handoff, providing full and natural audit visibility. Every packet passes through a LAUP API handler that writes audit records before routing or queuing. Directly satisfies D5.
- Async durability and at-least-once delivery are properties of the internal queue layer, invisible to adapters. Directly satisfies D1 and D3.
- Sync latency is bounded by the LAUP internal forwarding path (no queue involved), keeping roundtrip overhead well within the 100 ms target for co-located or well-connected deployments. Directly satisfies D2.
- No external message broker required for self-hosted deployments: Redis Streams is the default backend, and Redis is already required by other LAUP subsystems. Directly satisfies D6.
- HTTP is an open, universal standard. NATS is open source and self-hostable. Neither imposes a proprietary lock-in on adapter authors. Satisfies D7.

**Cons.**

- The LAUP Orchestration Bus is the critical path for all handoffs. High availability of the LAUP API is a prerequisite for handoff reliability. A LAUP API outage means no handoffs can be initiated until LAUP recovers. Operators must treat the LAUP API as a high-availability service.
- LAUP must implement and maintain two internal delivery paths: the sync forwarding path and the async queue consumer. This is more internal complexity than a pure HTTP or pure queue solution.
- LAUP must operate an internal queue (Redis Streams or NATS). For operators with no existing Redis deployment, this adds an infrastructure requirement — though Redis is already required for other LAUP functions, so in practice this is not an additional dependency.
- Webhook-based delivery requires receiving tool adapters to expose an HTTPS endpoint reachable by LAUP. In environments where the receiving tool runs behind a firewall with no inbound connectivity, the polling fallback must be used, which introduces delivery latency up to the polling interval.

---

## 5. Decision

**Option D is selected: Hybrid — HTTP API externally, queue internally.**

### Rationale

The decision is driven primarily by drivers D4 (adapter simplicity) and D5 (auditability), which are the two requirements that most directly affect LAUP's ability to build a healthy tool adapter ecosystem and meet its compliance obligations.

Option A (pure HTTP) satisfies D4 and D5 but provides no durable persistence mechanism for async delivery: if LAUP is not storing packets in a queue, it must hold them in memory or in a database table and implement its own retry and delivery logic from scratch. This is structurally equivalent to Option D's internal queue, but without the benefit of a purpose-built queue primitive. Option A is best understood as a degenerate case of Option D in which the internal queue is a naive in-database implementation.

Option B (pure queue) provides superior async durability but fails D4 by requiring adapter authors to implement queue clients. This is a significant ecosystem risk. The pool of potential tool adapter authors is large but their infrastructure expertise is uneven. An adapter ecosystem that requires NATS or Redis Streams expertise to participate will be smaller, harder to grow, and more maintenance-intensive than one that requires only HTTP.

Option C (MCP extension) is technically elegant in principle but practically untenable: MCP does not support three of the nine tools in scope (Aider, Continue.dev, Devin), the protocol was not designed for push-based deferred delivery, and extending an external standard without a standards process creates long-term interoperability risk.

Option D resolves the central tension between Options A and B by locating complexity in the right place: internal LAUP infrastructure absorbs the queue complexity that adapter authors would otherwise have to deal with, and exposes only a clean HTTP surface outward. The cost is additional LAUP internal complexity, which is appropriate given that LAUP is the platform — it is designed to absorb infrastructure complexity on behalf of tool adapter authors.

### Internal Queue Backend Selection

Redis Streams is the default internal queue backend. Redis is already a required operational dependency for LAUP's caching, session state, and rate limiting subsystems (DOC-201, Section 7). Using Redis Streams for async handoff delivery adds no new operational dependency for any deployment tier.

NATS with JetStream is supported as an alternative backend for enterprise self-hosted deployments where operators want message broker separation of concerns, higher throughput guarantees, or tighter operational control over the messaging infrastructure. The choice between Redis Streams and NATS is a deployment configuration decision that does not affect the adapter-facing HTTP interface.

---

## 6. Consequences

### 6.1 Positive Consequences

**Adapter ecosystem simplicity.** Tool adapter authors — the primary consumers of the handoff transport API — interact exclusively with LAUP's HTTP API. The transport contract can be documented in a single page of HTTP endpoint specifications. Any developer who can issue HTTP requests can implement a LAUP-compatible handoff sender or receiver. This is the broadest possible prerequisite pool.

**Full audit visibility.** Because every handoff packet passes through the LAUP Orchestration Bus, LAUP can write a complete audit record for every handoff event: initiation (who sent what to whom, when), acceptance or rejection (validation outcome), delivery (when the receiver acknowledged), and failure (delivery attempts, error codes, final disposition). This satisfies the audit requirements in DOC-104 structurally, without relying on adapter-side instrumentation.

**Async durability without adapter complexity.** The async handoff path provides durable, at-least-once delivery with retry and dead-letter handling, all managed internally by LAUP. Adapter authors who send an async handoff and receive a `202 Accepted` can rely on delivery without implementing any retry logic themselves.

**No new adapter dependencies.** Adapter authors do not need to add a NATS client library, a Redis client, or any other queue SDK to their adapter implementation. HTTP client libraries are universally available in every language and runtime that could plausibly be used to implement a tool adapter.

**Single integration surface.** Regardless of whether a handoff is synchronous, asynchronous, or streaming, the adapter-facing API surface is the same LAUP HTTP API. Adapter authors write one transport integration and all three modes are available to them through request parameters, not through different client implementations.

### 6.2 Negative Consequences

**LAUP Orchestration Bus is critical path.** The LAUP API must be treated as a high-availability service. A LAUP outage prevents all handoffs from being initiated. This is a different availability profile from config sync, where tools operate on cached configuration during LAUP downtime. Handoff cannot be initiated offline by definition — it requires an active LAUP connection. Operators must plan for LAUP API high availability accordingly.

**SLA implication.** To support the at-least-once delivery guarantee and the 5-second async delivery target when receivers are online, LAUP must achieve 99.9% uptime for the Orchestration Bus (corresponding to approximately 8.7 hours of allowed downtime per year). This is an operational commitment that must be reflected in LAUP's production deployment architecture and SLA documentation.

**Internal queue operational responsibility.** LAUP must implement, operate, and monitor the internal Redis Streams (or NATS) queue consumer. This includes consumer group management, lag monitoring, dead-letter queue handling, and replay capability for audit and debugging. This is non-trivial internal infrastructure work.

**Webhook dependency for timely async delivery.** Receiving tools that cannot expose a publicly reachable webhook URL must fall back to polling the `GET /api/v1/handoffs/pending` endpoint. Polling introduces delivery latency bounded by the poll interval. LAUP should document recommended poll intervals and their tradeoffs (frequent polling improves latency but increases API load; infrequent polling conserves load but delays delivery).

**Sync latency budget is tight.** The < 100 ms sync latency target requires that the LAUP API internal forwarding path and the receiving tool's webhook handler both respond quickly. In deployments where LAUP and the receiving tool are geographically separated, network latency alone may consume a significant portion of the budget. Sync handoff should be documented as appropriate for co-located or low-latency deployments; async handoff should be recommended for cross-region or cross-organization use cases.

---

## 7. Implementation Notes

### 7.1 API Endpoints

#### 7.1.1 Initiate Handoff

```text
POST /api/v1/handoffs
Authorization: Bearer <adapter_token>
Content-Type: application/json

{
  "packet_id": "550e8400-e29b-41d4-a716-446655440000",  // UUID, idempotency key
  "mode": "sync" | "async" | "streaming",
  "sender_tool_id": "claude-code-adapter-v1",
  "receiver_tool_id": "devin-adapter-v1",
  "ahp_version": "1.0",
  "payload": { ... }  // Agent Handoff Packet per DOC-206 schema
}
```

**Sync mode response:** `200 OK` returned after delivery to receiver is confirmed.

```json
{
  "handoff_id": "...",
  "status": "delivered",
  "delivered_at": "2026-02-25T14:32:01.123Z",
  "receiver_ack": { ... }
}
```

**Async mode response:** `202 Accepted` returned immediately after persistence.

```json
{
  "handoff_id": "...",
  "status": "accepted",
  "accepted_at": "2026-02-25T14:32:01.123Z",
  "estimated_delivery": "within 5 seconds"
}
```

#### 7.1.2 Register Receiver Webhook

Receiving tools register a webhook URL so that LAUP can push delivered packets.

```text
POST /api/v1/tools/{tool_id}/handoff-webhook
Authorization: Bearer <adapter_token>
Content-Type: application/json

{
  "webhook_url": "https://my-tool-adapter.example.com/laup/handoffs",
  "secret": "<hmac_signing_secret>"
}
```

LAUP signs all webhook deliveries with the registered secret using HMAC-SHA256 in the `X-LAUP-Signature` header, allowing the receiving adapter to verify delivery authenticity.

#### 7.1.3 Polling Fallback for Receivers

For tool adapters that cannot expose a public webhook URL (e.g., tools running on developer workstations without inbound connectivity), a polling endpoint is provided.

```text
GET /api/v1/handoffs/pending?tool_id={id}&limit=10
Authorization: Bearer <adapter_token>
```

Response:

```json
{
  "handoffs": [
    {
      "handoff_id": "...",
      "packet_id": "...",
      "sender_tool_id": "...",
      "received_at": "...",
      "payload": { ... }
    }
  ]
}
```

After processing, the adapter acknowledges receipt:

```text
POST /api/v1/handoffs/{handoff_id}/ack
Authorization: Bearer <adapter_token>
```

Unacknowledged packets remain in the pending queue and are re-returned on subsequent polls.

#### 7.1.4 Handoff Status

Senders can query the current delivery status of any handoff:

```text
GET /api/v1/handoffs/{handoff_id}
Authorization: Bearer <adapter_token>
```

### 7.2 Idempotency

Every handoff request must include a `packet_id` field containing a UUID generated by the sender. LAUP uses `packet_id` as an idempotency key: if a request with a previously seen `packet_id` is received (e.g., due to a network retry), LAUP returns the original response without reprocessing or re-delivering the packet.

Receiving tool adapters must also implement receiver-side idempotency: if the same `packet_id` is delivered more than once (which can occur under at-least-once semantics during retry scenarios), the adapter must recognize the duplicate via the `packet_id` and discard or no-op the repeated delivery.

The combination of sender-side `packet_id` generation, LAUP's idempotency key tracking, and receiver-side de-duplication on `packet_id` provides end-to-end exactly-once semantic behavior despite the underlying at-least-once delivery guarantee.

### 7.3 Retry Policy

LAUP retries failed webhook deliveries using exponential backoff:

| Attempt | Delay Before Retry |
|---------|-------------------|
| 1 (initial) | — |
| 2 | 1 second |
| 3 | 5 seconds |
| 4 | 30 seconds |

After 4 total attempts (3 retries) without a successful `2xx` response from the receiving tool's webhook, the handoff is moved to the **dead-letter queue**. LAUP writes a `HANDOFF_FAILED` audit event and the handoff status transitions to `failed`.

Dead-lettered handoffs are retained for 72 hours. Operators can inspect dead-letter contents and trigger a manual re-delivery via the Admin Web UI or the Admin API.

### 7.4 Sync Handoff Sequence

```text
Sender Adapter           LAUP Orchestration Bus           Receiver Adapter
      |                          |                                |
      |  POST /api/v1/handoffs   |                                |
      |  { mode: "sync", ... }   |                                |
      |------------------------->|                                |
      |                          |  Write HANDOFF_INITIATED       |
      |                          |  to audit log                  |
      |                          |                                |
      |                          |  POST <receiver_webhook_url>   |
      |                          |  { handoff_id, payload, ... }  |
      |                          |------------------------------->|
      |                          |                                |
      |                          |                [process AHP]   |
      |                          |                                |
      |                          |  200 OK + { ack: ... }         |
      |                          |<-------------------------------|
      |                          |                                |
      |                          |  Write HANDOFF_DELIVERED       |
      |                          |  to audit log                  |
      |                          |                                |
      |  200 OK                  |                                |
      |  { status: "delivered" } |                                |
      |<-------------------------|                                |
      |                          |                                |
```

**Timeout behavior:** If the receiving tool's webhook does not respond within the sync timeout window (default: 10 seconds, configurable per receiving tool registration), LAUP returns `504 Gateway Timeout` to the sender and writes a `HANDOFF_SYNC_TIMEOUT` audit event. The sender is responsible for retrying or falling back to async mode.

### 7.5 Async Handoff Sequence

```text
Sender Adapter           LAUP Orchestration Bus       Redis Streams     Receiver Adapter
      |                          |                          |                    |
      |  POST /api/v1/handoffs   |                          |                    |
      |  { mode: "async", ... }  |                          |                    |
      |------------------------->|                          |                    |
      |                          |  Validate AHP            |                    |
      |                          |  Write HANDOFF_INITIATED |                    |
      |                          |  to audit log            |                    |
      |                          |                          |                    |
      |                          |  XADD handoffs:{tool_id} |                    |
      |                          |  { handoff_id, payload } |                    |
      |                          |------------------------->|                    |
      |                          |                          |                    |
      |  202 Accepted            |                          |                    |
      |  { status: "accepted" }  |                          |                    |
      |<-------------------------|                          |                    |
      |                          |                          |                    |
      |        [sender continues or terminates]             |                    |
      |                          |                          |                    |
      |                 [LAUP internal consumer]            |                    |
      |                          |  XREADGROUP              |                    |
      |                          |<-------------------------|                    |
      |                          |                          |                    |
      |                          |  POST <receiver_webhook> |                    |
      |                          |  { handoff_id, payload } |                    |
      |                          |------------------------------------------->  |
      |                          |                          |                    |
      |                          |                          |   [process AHP]    |
      |                          |                          |                    |
      |                          |  200 OK                  |                    |
      |                          |<-------------------------------------------|  |
      |                          |                          |                    |
      |                          |  XACK handoffs:{tool_id} |                    |
      |                          |------------------------->|                    |
      |                          |                          |                    |
      |                          |  Write HANDOFF_DELIVERED |                    |
      |                          |  to audit log            |                    |
      |                          |                          |                    |
```

**Offline receiver behavior:** If the receiving tool's webhook is unreachable (connection refused, DNS failure, or non-2xx response after all retries are exhausted), the internal consumer does not `XACK` the message. After the retry policy in Section 7.3 is exhausted, the packet is moved to the dead-letter queue and a `HANDOFF_FAILED` audit event is written. When the receiver registers or re-registers its webhook URL, an operator can trigger re-delivery of dead-lettered packets via the Admin API.

For receivers using the polling fallback (no registered webhook), the internal consumer places the packet in the pending-handoffs table and marks it available for polling. The packet remains available until the receiver polls and acknowledges it.

### 7.6 Streaming Handoff

Streaming mode uses chunked delivery for large AHP payloads. The sender initiates a streaming handoff session:

```text
POST /api/v1/handoffs
{ "mode": "streaming", "total_chunks": N, ... }
→ 201 Created  { "handoff_id": "...", "upload_session_id": "..." }
```

Subsequent chunk uploads:

```text
POST /api/v1/handoffs/{handoff_id}/chunks
{ "session_id": "...", "chunk_index": 0..N-1, "data": "..." }
→ 200 OK
```

LAUP reassembles chunks in order after all N chunks are received, then routes the reassembled packet through the sync or async delivery path as indicated in the initial request.

### 7.7 Security Considerations

- All API endpoints require a valid Bearer token issued by the LAUP Identity & Auth Service (DOC-209).
- Webhook deliveries are signed using HMAC-SHA256 with the receiving tool's registered secret. Adapters must verify the `X-LAUP-Signature` header before processing any delivered packet.
- AHP payloads may contain sensitive context (code, environment details, user data). LAUP must encrypt AHP payloads at rest in the Redis Streams queue backend using envelope encryption (AES-256-GCM with a per-record key derived from the org's root key). Payloads are decrypted only at delivery time.
- Webhook URLs registered by receiving tools must use HTTPS. LAUP must validate TLS certificates when delivering to webhook URLs; self-signed certificates are rejected in production environments.
- The `packet_id` idempotency key must be a cryptographically random UUID (version 4) generated by the sender. Sequential or predictable packet IDs create an enumeration risk.

### 7.8 Operational Requirements

- The LAUP Orchestration Bus must be deployed with a minimum of two instances behind a load balancer to satisfy the 99.9% availability SLA.
- Redis Streams consumer group lag must be monitored. A lag alert threshold of 1,000 unprocessed messages should trigger an on-call notification.
- Dead-letter queue depth must be monitored. Any non-zero dead-letter queue depth should trigger an operational alert for investigation.
- Sync handoff latency (sender POST to 200 OK) must be tracked as a p50/p95/p99 metric. The p99 must remain below 100 ms under normal load conditions.
- Handoff audit events must be written to the LAUP audit log before any outward action (webhook delivery or queue write). If the audit log write fails, the handoff must be rejected with a `503 Service Unavailable` response to the sender.

---

## 8. References

| Document | Title |
|----------|-------|
| DOC-201 | System Architecture Document — LAUP |
| DOC-206 | Orchestration Bus Design (defines AHP schema and handoff business rules) |
| `llm-agent-ecosystem.md` | LLM Agent Ecosystem: Fragmentation, Tooling & Configuration Patterns (February 2026) — Section 6, Gap #4: Standard Agent Handoff Protocol |

---

*Document ID: DOC-212 | Version: 0.1.0 | Status: Proposed | Date: 2026-02-25*
