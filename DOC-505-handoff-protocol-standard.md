# DOC-505 — Agent Handoff Protocol (AHP) Standard v1.0

**Document ID:** DOC-505
**Title:** Agent Handoff Protocol (AHP) Standard
**Version:** 1.0.0
**Status:** Production
**Effective Date:** 2025-01-01
**Platform:** LLM Agent Unification Provider (LAUP)
**Phase:** Phase 5 — Governance
**Issue Tracker:** <https://github.com/laup/platform/issues?label=DOC-505>

---

## Table of Contents

1. [Abstract](#1-abstract)
2. [Status](#2-status)
3. [Introduction](#3-introduction)
4. [Terminology](#4-terminology)
5. [Protocol Overview](#5-protocol-overview)
6. [AHP Envelope Format](#6-ahp-envelope-format)
7. [Payload Format](#7-payload-format)
8. [Handoff State Machine](#8-handoff-state-machine)
9. [Security Requirements](#9-security-requirements)
10. [Transport Binding: HTTP/REST](#10-transport-binding-httprest)
11. [Transport Binding: Redis Streams](#11-transport-binding-redis-streams)
12. [Conformance Levels](#12-conformance-levels)
13. [Complete Example](#13-complete-example)
14. [References](#14-references)

---

## 1. Abstract

The Agent Handoff Protocol (AHP) is a standardized wire protocol that enables lossless context transfer between heterogeneous AI coding tools within the LLM Agent Unification Provider (LAUP). When a developer switches from one AI agent to another mid-task — for example, from Claude Code to Cursor — all in-flight context is currently lost: conversation history, file state, task status, and accumulated reasoning. There is no existing protocol that allows one AI agent to transfer its working state to another in a machine-readable, verifiable, and transport-agnostic manner. AHP solves this by defining a structured envelope format, a lifecycle state machine, security requirements, and two normative transport bindings (HTTP/REST and Redis Streams) that collectively enable any conformant LAUP-integrated tool to initiate or receive a handoff without loss of task continuity. This specification defines the AHP wire format (the AHP Envelope and its Payload), the normative state machine governing handoff lifecycle, the security requirements for signing and verifying envelopes, and three conformance levels that implementors MUST claim and test against.

---

## 2. Status

| Field           | Value                                                                    |
|-----------------|--------------------------------------------------------------------------|
| Version         | 1.0.0                                                                    |
| Status          | Production                                                               |
| Effective Date  | 2025-01-01                                                               |
| Supersedes      | None (initial version)                                                   |
| Superseded By   | None                                                                     |
| Issue Tracker   | <https://github.com/laup/platform/issues?label=DOC-505>                  |
| Changelog       | <https://github.com/laup/platform/blob/main/docs/laup/CHANGELOG.md>      |
| Review Cycle    | Annual or upon major transport/schema revision                           |

This document is normative. It has been reviewed and approved by the LAUP Governance Committee. Implementations that claim AHP conformance MUST comply with all normative requirements marked with RFC 2119 keywords as defined in Section 4.

---

## 3. Introduction

### 3.1 The Missing Handoff Problem

The modern AI-assisted development workflow increasingly involves multiple AI coding tools. A developer may use Claude Code for initial architectural reasoning, switch to Cursor for an IDE-integrated editing session, then hand off to Devin for an autonomous implementation run, and finally return to GitHub Copilot for a final review pass. Each of these tools is capable, specialized, and increasingly indispensable — but they operate in complete isolation from one another with respect to shared task state.

When a developer switches tools today, the transition is entirely manual. They must reconstruct context from scratch: re-describe the task, re-identify relevant files, re-explain what has already been tried, and re-establish any constraints or permissions that were operative in the previous session. This process is error-prone, time-consuming, and fundamentally incompatible with the vision of a fluid, multi-agent development workflow.

Existing workarounds are inadequate. Copy-pasting conversation history into a new tool context window transfers raw text but loses structure, relevance ranking, and metadata. Manual re-briefing produces inconsistent summaries that omit critical details. Shared files (such as `LAUP.md` or `TASK.md`) offer a partial solution for static context but cannot capture dynamic state such as in-flight task status, accumulated reasoning, memory layer references, or tool-specific working state. None of these approaches are machine-readable, auditable, or secure.

The scale of this problem is significant. Across the nine AI coding tools integrated into LAUP — Claude Code, GitHub Copilot, Gemini CLI, OpenCode, Cursor, Windsurf, Aider, Continue.dev, and Devin — there are 72 possible directed handoff pairs. Without a protocol, every pair requires a bespoke integration or falls back to the manual workarounds described above. The combinatorial cost of maintaining 72 point-to-point integrations is prohibitive, and the resulting user experience is fragmented and unreliable.

### 3.2 Design Goals

AHP is designed around four primary goals that address the limitations of existing approaches:

**Goal 1: Lossless Context Transfer.** A handoff MUST preserve all task-relevant state that is known to the sending agent and interpretable by the receiving agent. This includes the task description, current status, relevant file context, conversation summary, memory layer references, and a suggested continuation prompt. Loss of context during handoff MUST be treated as a protocol failure, not an acceptable degradation.

**Goal 2: Security Isolation Between Tools.** AI coding tools have different permission scopes, trust levels, and execution environments. A handoff MUST NOT allow a tool to elevate its permissions by receiving a handoff from a higher-privileged tool. Envelopes MUST be cryptographically signed by the sender, and receivers MUST verify signatures before deserializing any tool-specific state. The `agentState` field, which contains tool-specific binary or structured data, is treated as untrusted input until validated.

**Goal 3: Transport Agnosticism.** LAUP tools operate in diverse deployment contexts: some run as local processes, others as cloud services, some are IDE extensions, and others are autonomous agents. AHP defines two normative transport bindings — HTTP/REST for external inter-tool communication and Redis Streams for LAUP-internal high-throughput messaging — and leaves the door open for future transport bindings via the extensibility mechanisms defined in this specification.

**Goal 4: Backward Compatibility.** As LAUP evolves and new tools are integrated, the handoff protocol MUST remain stable. AHP uses explicit schema versioning via the `schemaVersion` field, and defines a clear conformance level hierarchy so that new capabilities can be added without breaking existing implementations that have made lower-level conformance claims.

### 3.3 Relationship to Other LAUP Documents

AHP does not exist in isolation. This specification is normatively related to the following LAUP documents:

- **DOC-206 — Handoff Protocol Design**: The design document from which the AHP Envelope structure, state machine, and security model are derived. DOC-206 is informative; this document (DOC-505) is normative and supersedes DOC-206 for purposes of conformance.
- **DOC-212 — ADR: Handoff Transport Selection**: The Architecture Decision Record that documents the rationale for selecting HTTP/REST as the external transport and Redis Streams as the internal transport. Implementors who wish to understand why these transports were chosen over alternatives (WebSockets, gRPC, message queues) SHOULD consult DOC-212.
- **DOC-306 — LAUP Integration Guide**: The integration guide that describes how adapter authors implement AHP within their tool adapter. Adapter authors MUST read DOC-306 in conjunction with this specification.
- **DOC-502 — Vendor Standards**: The vendor standards document that defines the LAUP tool registry, tool IDs, and the adapter capability declaration format. The `sourceToolId` and `targetToolId` fields in the AHP Envelope reference tool IDs defined in DOC-502.
- **DOC-501 — Governance Model**: The governance document that defines the process for proposing changes to this specification.

---

## 4. Terminology

### 4.1 RFC 2119 Normative Language

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in RFC 2119 (https://www.rfc-editor.org/rfc/rfc2119).

These keywords appear in ALL CAPS throughout this document when used in their RFC 2119 normative sense. When they appear in lowercase, they are used in their ordinary English sense and are not normative.

### 4.2 Definitions

**Handoff**: The act of transferring task context and working state from one AI coding tool (the Sending Agent) to another (the Receiving Agent), mediated by the LAUP Handoff Broker, such that the Receiving Agent can resume the task without requiring manual re-briefing.

**Sending Agent**: The AI coding tool that initiates a handoff by constructing and transmitting a conformant AHP Envelope. The Sending Agent MUST have a valid tool ID in the LAUP tool registry and MUST possess a valid signing key issued by the LAUP platform.

**Receiving Agent**: The AI coding tool designated to receive and resume a handoff. The Receiving Agent is identified by the `targetToolId` field in the AHP Envelope. In broadcast handoffs (where `targetToolId` is `"any"`), any conformant agent MAY claim the handoff by accepting it.

**AHP Envelope**: The top-level structured object defined in Section 6 that contains all metadata necessary to route, authenticate, and process a handoff. The Envelope wraps the Payload and carries the cryptographic signature that authenticates its origin.

**Payload**: The nested object within the AHP Envelope, defined in Section 7, that contains the task-specific context being transferred. The Payload is the substantive content of the handoff: what the task is, where it stands, which files are relevant, and what the Receiving Agent should do next.

**Agent State**: The `agentState` field within the Payload, a tool-specific opaque object that the Sending Agent may include to transfer internal state that is meaningful only to agents of the same type or tool family. The Receiving Agent MUST treat Agent State as untrusted input and MUST validate it against a declared schema before use.

**Memory Reference**: An entry in the `memoryRefs` array within the Payload that points to a specific memory record in the LAUP Memory Layer. Memory References allow the Receiving Agent to retrieve detailed context that would be too large to inline in the Envelope, and to access episodic, semantic, or procedural memories accumulated across previous sessions.

**Continuation Prompt**: The `continuationPrompt` field within the Payload, a human-readable string suggested by the Sending Agent that the Receiving Agent MAY use as the initial prompt or system message to orient itself for the resumed task. The Continuation Prompt is advisory and the Receiving Agent is not required to use it verbatim.

**Handoff Session**: The bounded lifecycle of a single handoff, from the moment the AHP Envelope is submitted to the LAUP Handoff Broker until the handoff reaches a terminal state (COMPLETED, FAILED, EXPIRED, or REJECTED). A Handoff Session is identified by the `handoffId` field of the Envelope.

**Signature**: The `signature` field of the AHP Envelope, a string containing the HMAC-SHA256 digest of the canonical JSON serialization of the Envelope (excluding the `signature` field itself), keyed with the Sending Agent's LAUP-issued signing key. The Signature authenticates the origin and integrity of the Envelope.

**Endorsement**: An optional secondary signature applied by the LAUP Handoff Broker after validating the Sending Agent's Signature. An Endorsement certifies that the Broker has verified the Envelope's authenticity and that the handoff is authorized under the current LAUP permission policy. Endorsements are represented as an additional field appended by the Broker and are not part of the AHP Envelope schema defined in this specification; they are defined in the Broker implementation specification.

---

## 5. Protocol Overview

### 5.1 End-to-End Handoff Flow

A complete handoff proceeds through the following six steps:

**Step 1 — User Initiates Handoff.** The user signals their intent to transfer the current task to a different AI tool. This signal may be explicit (a `/handoff cursor` command in Claude Code) or implicit (opening the task in a second tool that supports AHP claiming). The Sending Agent MUST obtain user acknowledgment before proceeding if the handoff will include `fileContext` or `conversationSummary`, as required by Section 9.5.

**Step 2 — Sending Agent Constructs Envelope.** The Sending Agent collects all relevant task context, constructs the AHP Payload with `taskDescription`, `taskStatus`, `fileContext`, `conversationSummary`, `memoryRefs`, `agentState`, and `continuationPrompt` as applicable, then wraps the Payload in the AHP Envelope. The Sending Agent assigns a UUID v4 `handoffId`, records the current timestamp, and computes the `signature` over the canonical envelope as defined in Section 9.1.

**Step 3 — Sending Agent Submits Envelope to Broker.** The Sending Agent transmits the completed Envelope to the LAUP Handoff Broker via the appropriate transport binding. For HTTP/REST, this is a `POST /api/v1/handoffs` request as defined in Section 10. For Redis Streams, this is an `XADD` to the appropriate stream as defined in Section 11.

**Step 4 — Broker Validates and Persists.** The LAUP Handoff Broker receives the Envelope and performs the following operations in order: (a) verifies the Bearer token authenticating the Sending Agent, (b) checks for duplicate `handoffId` as required by Section 9.7, (c) validates the Envelope against the AHP JSON Schema, (d) verifies the `signature`, (e) persists the Envelope with a TTL equal to the `ttl` field value, and (f) transitions the handoff state to PENDING. If any validation step fails, the Broker returns an appropriate error code and does NOT persist the Envelope.

**Step 5 — Receiving Agent Discovers and Accepts.** The Receiving Agent discovers pending handoffs either by polling the Broker (`GET /api/v1/handoffs/pending`) or by consuming from its assigned Redis Stream. The Receiving Agent examines the Envelope metadata and Payload, verifies the `signature` independently, validates the `agentState` against its declared schema if present, and either accepts or rejects the handoff. Upon acceptance, the Broker transitions the state to ACCEPTED and notifies the Sending Agent.

**Step 6 — Receiving Agent Resumes Work.** The Receiving Agent uses the `taskDescription`, `taskStatus`, `fileContext`, `conversationSummary`, `memoryRefs`, and `continuationPrompt` to reconstruct task context. The Receiving Agent MUST re-verify any received permissions with the LAUP Permission Framework before acting on them, as required by Section 9.6. The Receiving Agent signals task completion by submitting a complete state transition to the Broker, which transitions the state to COMPLETED.

### 5.2 Transport Modes

AHP defines two normative transport bindings:

**HTTP/REST (External Transport).** This transport is used when the Sending Agent and Receiving Agent communicate through the LAUP Broker over an external network. It is the REQUIRED transport for all AHP-Basic and AHP-Full conformant implementations. HTTP/REST is synchronous from the perspective of envelope submission (the Broker responds with 201 Created or an error), but the overall handoff lifecycle remains asynchronous because the Receiving Agent may not poll immediately. Full normative specification is in Section 10.

**Redis Streams (Internal Transport).** This transport is used when both agents operate within the LAUP infrastructure and have direct access to the shared Redis instance. It provides higher throughput, persistent ordered delivery, and consumer group semantics that guarantee exactly-once processing per consumer group. Redis Streams transport is REQUIRED for AHP-Internal conformance and OPTIONAL for other levels. Full normative specification is in Section 11.

### 5.3 The LAUP Handoff Broker

The LAUP Handoff Broker is the central intermediary in the AHP protocol. It is not a passive message bus; it is an active participant that performs authentication, validation, routing, persistence, TTL management, and state machine enforcement. All envelopes MUST pass through the Broker; direct tool-to-tool transmission without Broker intermediation is NOT permitted under this specification and would bypass the security controls defined in Section 9.

The Broker maintains a persistent store (Redis with the schema defined in Section 11) of all active handoffs, indexed by `handoffId`, `targetToolId`, and `userId`. It enforces TTL expiration, delivers state change notifications to both parties, manages the dead-letter queue for failed deliveries, and provides the audit log required by DOC-501.

### 5.4 Sequence Description

The following prose describes the normative message sequence for an HTTP/REST handoff. The equivalent Redis Streams sequence is described in Section 11.

The sequence begins when the Sending Agent (for example, a Claude Code adapter) constructs and signs an AHP Envelope and issues a POST request to the Broker's `/api/v1/handoffs` endpoint with the Envelope as the JSON body and its Bearer token in the Authorization header. The Broker authenticates the token, validates the Envelope structure and signature, persists the Envelope, and returns HTTP 201 Created with the `handoffId` and `state: "PENDING"` in the response body. The Broker also records the handoff in the state machine store with TTL tracking.

At some subsequent point, the Receiving Agent (for example, a Cursor adapter) issues a GET request to `/api/v1/handoffs/pending?toolId=cursor&userId=<userId>`. The Broker returns a list of pending handoffs for that tool and user. The Receiving Agent retrieves the full Envelope, verifies the signature, validates `agentState` if present, and decides whether to accept or reject. If it accepts, it issues a POST to `/api/v1/handoffs/{handoffId}/accept`. The Broker transitions the state to ACCEPTED, notifies the Sending Agent, and returns 200 OK. The Receiving Agent then resumes the task. Upon completion, it issues a POST to `/api/v1/handoffs/{handoffId}/complete`, and the Broker transitions the state to COMPLETED.

If at any point the TTL expires before the handoff reaches ACCEPTED, the Broker transitions the state to EXPIRED and notifies the Sending Agent. Expired handoffs cannot be reactivated; the Sending Agent MUST create a new Envelope if the handoff is still desired.

---

## 6. AHP Envelope Format

### 6.1 Overview

The AHP Envelope is the top-level object transmitted in every handoff. It carries routing metadata, authentication material, and the Payload. All fields listed as REQUIRED MUST be present and non-null; fields listed as OPTIONAL MAY be omitted, in which case the Broker and Receiving Agent MUST apply the specified defaults.

The `schemaVersion` field MUST be `"1.0"` for all envelopes conformant with this version of the specification. Future versions of AHP will use different `schemaVersion` values, and the Broker MUST reject envelopes with unknown schema versions with HTTP 422.

The `sourceToolId` and `targetToolId` fields MUST reference valid tool IDs from the LAUP tool registry as defined in DOC-502. The valid tool IDs for the current LAUP v1 integration set are: `claude-code`, `github-copilot`, `gemini-cli`, `opencode`, `cursor`, `windsurf`, `aider`, `continue-dev`, and `devin`. The special value `"any"` is permitted for `targetToolId` only, indicating a broadcast handoff that any conformant Receiving Agent MAY claim.

### 6.2 Envelope JSON Schema

The following JSON Schema (Draft 2020-12) is normative. Implementations MUST validate all outbound envelopes against this schema before transmission and all inbound envelopes against this schema before processing.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://schema.laup.dev/ahp/v1/envelope.json",
  "title": "AHP Envelope",
  "description": "The top-level Agent Handoff Protocol envelope for LAUP v1.",
  "type": "object",
  "required": [
    "schemaVersion",
    "handoffId",
    "sourceToolId",
    "targetToolId",
    "userId",
    "sessionId",
    "timestamp",
    "signature",
    "payload"
  ],
  "additionalProperties": false,
  "properties": {
    "schemaVersion": {
      "type": "string",
      "const": "1.0",
      "description": "The AHP schema version. MUST be '1.0' for this version of the specification."
    },
    "handoffId": {
      "type": "string",
      "format": "uuid",
      "pattern": "^[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$",
      "description": "A UUID v4 generated by the Sending Agent uniquely identifying this handoff session."
    },
    "sourceToolId": {
      "type": "string",
      "enum": [
        "claude-code",
        "github-copilot",
        "gemini-cli",
        "opencode",
        "cursor",
        "windsurf",
        "aider",
        "continue-dev",
        "devin"
      ],
      "description": "The LAUP tool registry ID of the Sending Agent. MUST be a valid tool ID from the LAUP tool registry as defined in DOC-502."
    },
    "targetToolId": {
      "type": "string",
      "oneOf": [
        {
          "enum": [
            "claude-code",
            "github-copilot",
            "gemini-cli",
            "opencode",
            "cursor",
            "windsurf",
            "aider",
            "continue-dev",
            "devin"
          ]
        },
        {
          "const": "any"
        }
      ],
      "description": "The LAUP tool registry ID of the intended Receiving Agent, or 'any' for a broadcast handoff."
    },
    "userId": {
      "type": "string",
      "minLength": 1,
      "maxLength": 256,
      "description": "The LAUP platform user identifier for the user on whose behalf this handoff is being performed."
    },
    "sessionId": {
      "type": "string",
      "minLength": 1,
      "maxLength": 256,
      "description": "The LAUP session identifier for the current work session. Used to correlate handoffs with session records in the LAUP audit log."
    },
    "timestamp": {
      "type": "string",
      "format": "date-time",
      "description": "The ISO 8601 timestamp with timezone offset at which the Sending Agent constructed this envelope."
    },
    "ttl": {
      "type": "integer",
      "minimum": 60,
      "maximum": 604800,
      "default": 86400,
      "description": "Time-to-live in seconds. The Broker MUST expire this handoff and transition to EXPIRED state after this many seconds from the timestamp. Defaults to 86400 (24 hours). OPTIONAL."
    },
    "signature": {
      "type": "string",
      "pattern": "^[0-9a-f]{64}$",
      "description": "HMAC-SHA256 hex digest computed over the canonical JSON of the envelope (all fields except 'signature' itself, sorted lexicographically by key, no whitespace), keyed with the Sending Agent's LAUP-issued signing key."
    },
    "payload": {
      "$ref": "https://schema.laup.dev/ahp/v1/payload.json",
      "description": "The AHP Payload containing task context, file context, memory references, and agent state."
    }
  }
}
```

### 6.3 Field Constraints and Notes

The `handoffId` MUST be a UUID version 4 as specified in RFC 4122. The Broker MUST reject any envelope where the UUID version nibble is not `4`. The Sending Agent MUST generate a fresh UUID for every handoff; reuse of a `handoffId` from a previous handoff MUST result in a 409 Conflict response from the Broker.

The `timestamp` MUST include a timezone offset (e.g., `2025-03-15T14:23:00Z` or `2025-03-15T09:23:00-05:00`). The Broker MUST reject timestamps that are more than 300 seconds in the past or more than 60 seconds in the future relative to the Broker's system clock, to prevent replay attacks. This constraint supplements the replay prevention mechanism defined in Section 9.7.

The `ttl` field is OPTIONAL and defaults to 86400 (24 hours). Tools that expect the Receiving Agent to be available quickly (e.g., an IDE extension that is already open) MAY specify a shorter TTL. The minimum TTL is 60 seconds. The maximum TTL is 604800 seconds (7 days). The Broker MUST enforce the TTL regardless of the Receiving Agent's polling behavior.

---

## 7. Payload Format

### 7.1 Overview

The AHP Payload is the nested object within the Envelope that carries the substantive task context. The Payload is the primary deliverable of the handoff: it contains everything the Receiving Agent needs to resume work intelligently. Senders SHOULD populate as many Payload fields as are relevant to maximize the quality of context transfer.

The `taskDescription` and `taskStatus` fields are REQUIRED in all conformant Payloads. All other fields are OPTIONAL but SHOULD be included when the corresponding context is available. Omitting optional fields does not constitute a protocol error, but it degrades the quality of the handoff.

### 7.2 Payload JSON Schema

The following JSON Schema (Draft 2020-12) is normative.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://schema.laup.dev/ahp/v1/payload.json",
  "title": "AHP Payload",
  "description": "The task context payload carried within an AHP Envelope.",
  "type": "object",
  "required": [
    "taskDescription",
    "taskStatus"
  ],
  "additionalProperties": false,
  "properties": {
    "taskDescription": {
      "type": "string",
      "minLength": 1,
      "maxLength": 4096,
      "description": "REQUIRED. A human-readable description of the task currently in progress. SHOULD be concise but complete enough for the Receiving Agent to understand the work without additional context."
    },
    "taskStatus": {
      "type": "object",
      "required": ["phase"],
      "additionalProperties": false,
      "description": "REQUIRED. The current status of the task at the time of handoff.",
      "properties": {
        "phase": {
          "type": "string",
          "enum": ["planning", "in-progress", "blocked", "review", "complete"],
          "description": "The high-level phase of the task. MUST be one of the defined enum values."
        },
        "completionPct": {
          "type": "integer",
          "minimum": 0,
          "maximum": 100,
          "description": "OPTIONAL. An estimated percentage of task completion, from 0 to 100 inclusive."
        },
        "blockers": {
          "type": "array",
          "items": {
            "type": "string",
            "minLength": 1,
            "maxLength": 512
          },
          "maxItems": 20,
          "description": "OPTIONAL. A list of blocking issues preventing task completion. SHOULD be populated when phase is 'blocked'."
        },
        "nextSteps": {
          "type": "array",
          "items": {
            "type": "string",
            "minLength": 1,
            "maxLength": 512
          },
          "maxItems": 20,
          "description": "OPTIONAL. Ordered list of recommended next actions for the Receiving Agent to take upon resuming the task."
        }
      }
    },
    "fileContext": {
      "type": "array",
      "maxItems": 50,
      "description": "OPTIONAL. A list of files relevant to the current task, ordered by relevance descending.",
      "items": {
        "type": "object",
        "required": ["path", "relevance"],
        "additionalProperties": false,
        "properties": {
          "path": {
            "type": "string",
            "minLength": 1,
            "maxLength": 1024,
            "description": "The path to the file, relative to the project root. MUST use forward slashes on all platforms."
          },
          "relevance": {
            "type": "string",
            "enum": ["primary", "secondary", "reference"],
            "description": "The relevance classification of this file to the current task. 'primary' files are actively being modified. 'secondary' files are dependencies or context. 'reference' files are documentation or examples."
          },
          "snippet": {
            "type": "string",
            "maxLength": 4096,
            "description": "OPTIONAL. A relevant excerpt from the file. SHOULD focus on the portion most relevant to the task, not the entire file. Maximum 4096 characters."
          },
          "lineRange": {
            "type": "object",
            "required": ["start", "end"],
            "additionalProperties": false,
            "description": "OPTIONAL. The 1-indexed line range within the file that the snippet covers or that is most relevant.",
            "properties": {
              "start": {
                "type": "integer",
                "minimum": 1,
                "description": "The first line number of the relevant range (1-indexed, inclusive)."
              },
              "end": {
                "type": "integer",
                "minimum": 1,
                "description": "The last line number of the relevant range (1-indexed, inclusive). MUST be greater than or equal to start."
              }
            }
          }
        }
      }
    },
    "conversationSummary": {
      "type": "string",
      "maxLength": 8192,
      "description": "OPTIONAL. A human-readable summary of the conversation or reasoning session that produced the current task state. SHOULD be an agent-generated summary, not a raw transcript. Maximum 8192 characters."
    },
    "memoryRefs": {
      "type": "array",
      "maxItems": 100,
      "description": "OPTIONAL. References to records in the LAUP Memory Layer that are relevant to this task. The Receiving Agent MAY retrieve these records for additional context.",
      "items": {
        "type": "object",
        "required": ["memoryId", "type"],
        "additionalProperties": false,
        "properties": {
          "memoryId": {
            "type": "string",
            "minLength": 1,
            "maxLength": 256,
            "description": "The LAUP Memory Layer record identifier."
          },
          "type": {
            "type": "string",
            "enum": ["episodic", "semantic", "procedural"],
            "description": "The memory type. 'episodic' records describe past events. 'semantic' records describe facts and knowledge. 'procedural' records describe how-to instructions and patterns."
          },
          "relevanceScore": {
            "type": "number",
            "minimum": 0.0,
            "maximum": 1.0,
            "description": "OPTIONAL. A relevance score from 0.0 (least relevant) to 1.0 (most relevant) indicating how relevant this memory record is to the current task."
          }
        }
      }
    },
    "permissions": {
      "type": "object",
      "description": "OPTIONAL. The permission context from the LAUP Permission Framework that was operative at the time of handoff. The Receiving Agent MUST re-verify these permissions with the LAUP Permission Framework before acting on them; it MUST NOT treat received permissions as valid authorization in isolation.",
      "additionalProperties": true
    },
    "agentState": {
      "type": "object",
      "description": "OPTIONAL. A tool-specific blob carrying internal state from the Sending Agent. The structure of this object is defined by the Sending Agent's tool type. The Receiving Agent MUST treat this as untrusted input and MUST validate against a declared schema before use. MUST NOT contain executable code.",
      "additionalProperties": true,
      "properties": {
        "$stateSchema": {
          "type": "string",
          "format": "uri",
          "description": "RECOMMENDED. A URI pointing to the JSON Schema that validates the remainder of the agentState object. The Receiving Agent SHOULD retrieve and validate against this schema before deserializing the state."
        }
      }
    },
    "continuationPrompt": {
      "type": "string",
      "maxLength": 2048,
      "description": "OPTIONAL. A suggested prompt or instruction that the Receiving Agent MAY use to orient itself when resuming the task. This is advisory; the Receiving Agent is not required to use it verbatim. Maximum 2048 characters."
    },
    "metadata": {
      "type": "object",
      "description": "OPTIONAL. Arbitrary key-value pairs for protocol extensions, tool-specific annotations, or integration metadata. Keys MUST be strings. Values MUST be JSON-serializable primitives or objects.",
      "additionalProperties": true
    }
  }
}
```

### 7.3 Field Guidance

**taskDescription**: The Sending Agent SHOULD write this as a goal statement, not a command. "Implement the POST /api/v1/users endpoint with JWT authentication" is preferred over "write the users endpoint". This framing helps the Receiving Agent understand the intent rather than just the immediate action.

**taskStatus.nextSteps**: The Sending Agent SHOULD populate this array in priority order, with the most immediate action first. The Receiving Agent SHOULD present these steps to the user as the suggested starting point, but MAY reorder or add to them based on its own analysis.

**fileContext**: The Sending Agent SHOULD order file context entries by relevance (primary files first). The `snippet` field SHOULD contain the most recent version of the relevant code, not the version as it was at the start of the session. Including line ranges is RECOMMENDED when the snippet is a fragment of a large file.

**conversationSummary**: The Sending Agent SHOULD generate this summary specifically for the purpose of handoff, focusing on decisions made, approaches rejected, and constraints discovered — information that would be most valuable to an agent seeing the task for the first time. Raw conversation transcripts SHOULD NOT be inlined here due to the 8192-character limit; raw transcripts SHOULD be stored in the LAUP Memory Layer and referenced via `memoryRefs`.

**agentState**: When present, this field MUST include a `$stateSchema` URI pointing to a publicly accessible JSON Schema that describes the structure. The Receiving Agent MUST retrieve this schema and validate the `agentState` object before use. If the schema URI is unreachable or the validation fails, the Receiving Agent MUST treat the `agentState` as if it were absent and MUST log a warning.

---

## 8. Handoff State Machine

### 8.1 Overview

Every handoff managed by the LAUP Handoff Broker progresses through a well-defined state machine. The Broker is the authoritative state machine manager; neither the Sending Agent nor the Receiving Agent may transition state unilaterally. All state transitions are triggered by explicit API calls to the Broker, and the Broker persists the current state alongside the Envelope in its store.

### 8.2 States

| State       | Description                                                                                                           |
|-------------|-----------------------------------------------------------------------------------------------------------------------|
| PENDING     | The Envelope has been received and validated by the Broker but has not yet been delivered to or claimed by the Receiving Agent. Initial state for all handoffs. |
| DELIVERED   | The Envelope has been read by the Receiving Agent (i.e., it appeared in a response to `GET /api/v1/handoffs/pending`). The Receiving Agent has not yet made an ACCEPT or REJECT decision. |
| ACCEPTED    | The Receiving Agent has explicitly accepted the handoff and is in the process of resuming the task.                   |
| REJECTED    | The Receiving Agent has explicitly rejected the handoff. The rejection reason MUST be recorded. Terminal state.       |
| COMPLETED   | The task has been completed by the Receiving Agent and the handoff has been formally closed. Terminal state.          |
| FAILED      | An unrecoverable error prevented the handoff from completing. The error reason MUST be recorded. Terminal state.      |
| EXPIRED     | The TTL elapsed before the handoff reached ACCEPTED. Terminal state.                                                  |

### 8.3 Transitions

The following transitions are normative. The Broker MUST enforce these transitions and MUST reject any transition not listed here.

**PENDING -> DELIVERED**

- Trigger: Receiving Agent reads the Envelope via `GET /api/v1/handoffs/pending`.
- Precondition: State is PENDING. TTL has not expired.
- Postcondition: State is DELIVERED. A `deliveredAt` timestamp is recorded.
- Notifications: None required at this transition.

**PENDING -> EXPIRED**

- Trigger: TTL elapses (wall clock time since `timestamp` exceeds `ttl` seconds).
- Precondition: State is PENDING.
- Postcondition: State is EXPIRED. An `expiredAt` timestamp is recorded.
- Notifications: Broker MUST notify the Sending Agent of expiration.

**DELIVERED -> ACCEPTED**

- Trigger: Receiving Agent calls `POST /api/v1/handoffs/{handoffId}/accept`.
- Precondition: State is DELIVERED. TTL has not expired.
- Postcondition: State is ACCEPTED. An `acceptedAt` timestamp is recorded.
- Notifications: Broker MUST notify the Sending Agent that the handoff has been accepted.

**DELIVERED -> REJECTED**

- Trigger: Receiving Agent calls `POST /api/v1/handoffs/{handoffId}/reject` with a `reason`.
- Precondition: State is DELIVERED. TTL has not expired.
- Postcondition: State is REJECTED. The rejection `reason` and a `rejectedAt` timestamp are recorded.
- Notifications: Broker MUST notify the Sending Agent that the handoff has been rejected, including the reason.

**DELIVERED -> EXPIRED**

- Trigger: TTL elapses while the handoff is in DELIVERED state.
- Precondition: State is DELIVERED.
- Postcondition: State is EXPIRED. An `expiredAt` timestamp is recorded.
- Notifications: Broker MUST notify the Sending Agent of expiration.

**ACCEPTED -> COMPLETED**

- Trigger: Receiving Agent calls `POST /api/v1/handoffs/{handoffId}/complete`.
- Precondition: State is ACCEPTED.
- Postcondition: State is COMPLETED. A `completedAt` timestamp is recorded.
- Notifications: Broker SHOULD notify the Sending Agent of completion.

**ACCEPTED -> FAILED**

- Trigger: Receiving Agent calls `POST /api/v1/handoffs/{handoffId}/fail` with a `reason`, OR the Broker detects an unrecoverable internal error for this handoff.
- Precondition: State is ACCEPTED.
- Postcondition: State is FAILED. The failure `reason` and a `failedAt` timestamp are recorded.
- Notifications: Broker MUST notify the Sending Agent of the failure.

**PENDING -> FAILED** and **DELIVERED -> FAILED**

- Trigger: Broker detects an unrecoverable internal processing error (e.g., persistence failure, corruption).
- Precondition: State is PENDING or DELIVERED.
- Postcondition: State is FAILED.
- Notifications: Broker MUST notify the Sending Agent.

### 8.4 Terminal States

The states COMPLETED, FAILED, EXPIRED, and REJECTED are terminal. The Broker MUST NOT allow any further state transitions from these states. Any attempt by a Sending Agent or Receiving Agent to transition a handoff from a terminal state MUST result in HTTP 409 Conflict (for HTTP/REST) or a Broker-recorded error event (for Redis Streams).

### 8.5 State Persistence

The Broker MUST persist the full state machine record alongside the Envelope for the duration of the TTL plus 1 hour (to allow late queries about expired handoffs). After that retention window, state records MAY be purged. Terminal state records SHOULD be retained for at least 30 days to support audit logging as required by DOC-501.

### 8.6 AHP-Basic State Machine Subset

Implementations claiming AHP-Basic conformance are only REQUIRED to implement the following state subset: PENDING -> DELIVERED -> ACCEPTED, and PENDING -> DELIVERED -> REJECTED. The FAILED and EXPIRED states and their associated transitions are REQUIRED for AHP-Full and AHP-Internal conformance.

---

## 9. Security Requirements

Security is a first-class concern of AHP. AI coding tools operate with elevated privileges — they can read and write files, execute commands, and access credentials. A compromised handoff channel could allow privilege escalation, context injection, or agent impersonation. This section defines normative security requirements that all AHP implementations MUST follow.

### 9.1 Signature Generation

The Sending Agent MUST compute the `signature` field as follows:

1. Construct a copy of the Envelope object with all fields populated, including `payload`, but **excluding** the `signature` field itself.
2. Serialize this object to canonical JSON: sort all object keys lexicographically (recursively, including nested objects), remove all whitespace (no spaces, no newlines, no indentation), and use UTF-8 encoding.
3. Compute HMAC-SHA256 over the canonical JSON byte string using the Sending Agent's LAUP-issued signing key as the key.
4. Encode the result as a lowercase hexadecimal string of exactly 64 characters.
5. Set the `signature` field of the Envelope to this hex string.

The signing key is a 256-bit (32-byte) secret issued by the LAUP platform during tool registration. It MUST be stored securely (e.g., in the OS keychain or a secrets manager) and MUST NOT be included in the Envelope or any log output.

### 9.2 Signature Verification

The LAUP Handoff Broker MUST verify the `signature` field of every incoming Envelope before persisting it or routing it. The Receiving Agent MUST independently verify the `signature` before deserializing the `payload.agentState` field. The verification procedure is the inverse of Section 9.1: reconstruct the canonical JSON (excluding `signature`), recompute the HMAC-SHA256 using the Sending Agent's registered public signing key (retrieved from the LAUP tool registry), and compare the result to the `signature` field using a constant-time comparison.

Envelopes with invalid signatures MUST be rejected. For the Broker, rejection means returning HTTP 401 Unauthorized with error code `invalid_signature`. For the Receiving Agent, rejection means calling `POST /api/v1/handoffs/{handoffId}/reject` with `reason: "signature_verification_failed"` and refusing to process the Payload.

### 9.3 Agent State Isolation

The `payload.agentState` field contains tool-specific data that may include internal representations, serialized objects, or structured state. This data originates from a different tool and MUST be treated as untrusted input.

The Receiving Agent MUST adhere to the following rules for `agentState` processing:

- The Receiving Agent MUST verify the Envelope `signature` before accessing `agentState`.
- If `agentState.$stateSchema` is present, the Receiving Agent MUST retrieve the schema at that URI and validate the `agentState` object against it. If the schema is unreachable or validation fails, the Receiving Agent MUST treat `agentState` as absent.
- The Receiving Agent MUST NOT execute, eval, or interpret any string values within `agentState` as code or commands.
- The Receiving Agent MUST NOT use `agentState` values in any context that could cause code injection (e.g., constructing shell commands, SQL queries, or dynamic require() calls from `agentState` strings).
- The Receiving Agent SHOULD apply a size limit (RECOMMENDED: 512KB) to `agentState` and MUST reject `agentState` objects that exceed this limit.

### 9.4 Transport Security

All HTTP/REST communication between agents and the LAUP Handoff Broker MUST use TLS 1.3. TLS 1.2 MAY be permitted during a transition period expiring 2025-07-01; after that date, TLS 1.3 MUST be the minimum version.

All HTTP requests to the Broker MUST include a valid Bearer token in the `Authorization` header. The Bearer token is issued by the LAUP authentication service and is scoped to the authenticated tool instance and user. Tokens MUST have a maximum lifetime of 1 hour and MUST be refreshed using the LAUP token refresh endpoint.

### 9.5 User Consent

The Sending Agent MUST obtain explicit user acknowledgment before initiating a handoff that includes either `payload.fileContext` or `payload.conversationSummary`. The acknowledgment MUST clearly communicate:

- The identity of the target tool (`targetToolId`).
- A summary of what context will be transferred (e.g., "3 files and a conversation summary will be sent to Cursor").
- That the user may cancel the handoff.

Automated handoffs (initiated without direct user action) MUST only include `taskDescription`, `taskStatus`, `memoryRefs`, and `continuationPrompt`. Including `fileContext`, `conversationSummary`, or `agentState` in an automated handoff is a MUST NOT violation.

### 9.6 Permission Inheritance

The `payload.permissions` field MAY carry the permission context that was operative for the Sending Agent at the time of handoff. The Receiving Agent MUST NOT treat this as valid authorization. The Receiving Agent MUST independently verify all permissions with the LAUP Permission Framework before performing any privileged action. The `payload.permissions` field is informational only — it helps the Receiving Agent understand what permissions were in effect, which may inform how it requests permissions, but it does not grant those permissions.

### 9.7 Replay Prevention

The LAUP Handoff Broker MUST maintain a store of all `handoffId` values seen within the past 24 hours. Any incoming Envelope whose `handoffId` is already present in this store MUST be rejected with HTTP 409 Conflict and error code `duplicate_handoff_id`. This prevents replay attacks where a valid captured Envelope is retransmitted. The 24-hour window aligns with the maximum `ttl` default value, ensuring that all replayable envelopes are covered.

---

## 10. Transport Binding: HTTP/REST

### 10.1 Overview

The HTTP/REST transport binding is the primary external transport for AHP. It is REQUIRED for all AHP-Basic, AHP-Full, and AHP-Internal conformance levels. All requests MUST be directed to the LAUP Handoff Broker base URL, which is configured in the LAUP adapter as `LAUP_BROKER_URL`.

All request bodies MUST be JSON (`Content-Type: application/json`). All response bodies are JSON. The Broker API uses standard HTTP status codes as defined below.

### 10.2 Required Headers

All requests to the Broker MUST include the following headers:

| Header                      | Value                                | Required |
|-----------------------------|--------------------------------------|----------|
| `Authorization`             | `Bearer <laup-access-token>`         | REQUIRED |
| `Content-Type`              | `application/json`                   | REQUIRED for POST/PUT |
| `X-LAUP-Adapter-Version`    | Semver string, e.g. `"1.0.3"`       | REQUIRED |
| `X-LAUP-Request-Id`         | UUID v4 for idempotency tracking     | RECOMMENDED |

### 10.3 Endpoints

#### 10.3.1 Submit a Handoff

Submits a new AHP Envelope to the Broker. The Broker validates, persists, and returns the initial handoff state.

```text
POST /api/v1/handoffs
```

**Request Body:** Complete AHP Envelope (see Section 6).

**Response Codes:**

| Code | Meaning                                                                        |
|------|--------------------------------------------------------------------------------|
| 201  | Created. Handoff accepted and persisted. State: PENDING.                      |
| 400  | Bad Request. Malformed JSON.                                                   |
| 401  | Unauthorized. Invalid or expired Bearer token, or invalid envelope signature. |
| 403  | Forbidden. The authenticated tool is not permitted to send handoffs.           |
| 409  | Conflict. `handoffId` has been seen within the past 24 hours.                  |
| 422  | Unprocessable Entity. Valid JSON but schema validation failed.                 |

**Example:**

```bash
curl -X POST "${LAUP_BROKER_URL}/api/v1/handoffs" \
  -H "Authorization: Bearer ${LAUP_ACCESS_TOKEN}" \
  -H "Content-Type: application/json" \
  -H "X-LAUP-Adapter-Version: 1.0.3" \
  -H "X-LAUP-Request-Id: $(uuidgen | tr '[:upper:]' '[:lower:]')" \
  -d @envelope.json
```

**Example 201 Response:**

```json
{
  "handoffId": "d290f1ee-6c54-4b01-90e6-d701748f0851",
  "state": "PENDING",
  "createdAt": "2025-03-15T14:23:00Z",
  "expiresAt": "2025-03-16T14:23:00Z"
}
```

#### 10.3.2 Poll for Pending Handoffs

The Receiving Agent polls this endpoint on startup and periodically to discover handoffs directed at it.

```text
GET /api/v1/handoffs/pending?toolId=<toolId>&userId=<userId>
```

**Query Parameters:**

| Parameter | Type   | Required | Description                                           |
|-----------|--------|----------|-------------------------------------------------------|
| `toolId`  | string | REQUIRED | The tool ID of the Receiving Agent.                   |
| `userId`  | string | REQUIRED | The LAUP user ID.                                     |
| `limit`   | int    | OPTIONAL | Maximum number of handoffs to return (default: 10).   |
| `after`   | string | OPTIONAL | Cursor for pagination (ISO 8601 timestamp).            |

**Response Codes:** 200 (OK), 401 (Unauthorized), 403 (Forbidden).

**Example:**

```bash
curl -X GET \
  "${LAUP_BROKER_URL}/api/v1/handoffs/pending?toolId=cursor&userId=user-abc123" \
  -H "Authorization: Bearer ${LAUP_ACCESS_TOKEN}" \
  -H "X-LAUP-Adapter-Version: 1.0.3"
```

**Example 200 Response:**

```json
{
  "handoffs": [
    {
      "handoffId": "d290f1ee-6c54-4b01-90e6-d701748f0851",
      "sourceToolId": "claude-code",
      "timestamp": "2025-03-15T14:23:00Z",
      "state": "DELIVERED",
      "payload": {
        "taskDescription": "Implement POST /api/v1/users endpoint with JWT auth",
        "taskStatus": { "phase": "in-progress", "completionPct": 45 }
      }
    }
  ],
  "nextCursor": null
}
```

#### 10.3.3 Accept a Handoff

The Receiving Agent calls this endpoint to accept a pending handoff and signal that it is taking ownership.

```text
POST /api/v1/handoffs/{handoffId}/accept
```

**Response Codes:** 200 (OK), 401 (Unauthorized), 404 (Not Found), 409 (Conflict — handoff not in a state that permits acceptance).

**Example:**

```bash
curl -X POST \
  "${LAUP_BROKER_URL}/api/v1/handoffs/d290f1ee-6c54-4b01-90e6-d701748f0851/accept" \
  -H "Authorization: Bearer ${LAUP_ACCESS_TOKEN}" \
  -H "Content-Type: application/json" \
  -H "X-LAUP-Adapter-Version: 1.0.3" \
  -d '{}'
```

**Example 200 Response:**

```json
{
  "handoffId": "d290f1ee-6c54-4b01-90e6-d701748f0851",
  "state": "ACCEPTED",
  "acceptedAt": "2025-03-15T14:24:15Z"
}
```

#### 10.3.4 Reject a Handoff

The Receiving Agent calls this endpoint to reject a handoff it cannot or will not process. A `reason` MUST be provided.

```text
POST /api/v1/handoffs/{handoffId}/reject
```

**Request Body:**

```json
{
  "reason": "string (REQUIRED, max 512 chars)"
}
```

**Response Codes:** 200 (OK), 400 (Bad Request — missing reason), 401 (Unauthorized), 404 (Not Found), 409 (Conflict).

**Example:**

```bash
curl -X POST \
  "${LAUP_BROKER_URL}/api/v1/handoffs/d290f1ee-6c54-4b01-90e6-d701748f0851/reject" \
  -H "Authorization: Bearer ${LAUP_ACCESS_TOKEN}" \
  -H "Content-Type: application/json" \
  -H "X-LAUP-Adapter-Version: 1.0.3" \
  -d '{"reason": "Target project not open in Cursor. Cannot resume task in current workspace."}'
```

**Example 200 Response:**

```json
{
  "handoffId": "d290f1ee-6c54-4b01-90e6-d701748f0851",
  "state": "REJECTED",
  "rejectedAt": "2025-03-15T14:24:30Z",
  "reason": "Target project not open in Cursor. Cannot resume task in current workspace."
}
```

#### 10.3.5 Complete a Handoff

The Receiving Agent calls this endpoint when the transferred task has been completed.

```text
POST /api/v1/handoffs/{handoffId}/complete
```

**Response Codes:** 200 (OK), 401 (Unauthorized), 404 (Not Found), 409 (Conflict — handoff not in ACCEPTED state).

**Example:**

```bash
curl -X POST \
  "${LAUP_BROKER_URL}/api/v1/handoffs/d290f1ee-6c54-4b01-90e6-d701748f0851/complete" \
  -H "Authorization: Bearer ${LAUP_ACCESS_TOKEN}" \
  -H "Content-Type: application/json" \
  -H "X-LAUP-Adapter-Version: 1.0.3" \
  -d '{}'
```

**Example 200 Response:**

```json
{
  "handoffId": "d290f1ee-6c54-4b01-90e6-d701748f0851",
  "state": "COMPLETED",
  "completedAt": "2025-03-15T16:47:03Z"
}
```

#### 10.3.6 Get Handoff Status

Both the Sending Agent and the Receiving Agent MAY call this endpoint to query the current state of a handoff.

```text
GET /api/v1/handoffs/{handoffId}
```

**Response Codes:** 200 (OK), 401 (Unauthorized), 403 (Forbidden — caller is not a party to this handoff), 404 (Not Found).

**Example:**

```bash
curl -X GET \
  "${LAUP_BROKER_URL}/api/v1/handoffs/d290f1ee-6c54-4b01-90e6-d701748f0851" \
  -H "Authorization: Bearer ${LAUP_ACCESS_TOKEN}" \
  -H "X-LAUP-Adapter-Version: 1.0.3"
```

**Example 200 Response:**

```json
{
  "handoffId": "d290f1ee-6c54-4b01-90e6-d701748f0851",
  "sourceToolId": "claude-code",
  "targetToolId": "cursor",
  "state": "ACCEPTED",
  "createdAt": "2025-03-15T14:23:00Z",
  "deliveredAt": "2025-03-15T14:24:10Z",
  "acceptedAt": "2025-03-15T14:24:15Z",
  "expiresAt": "2025-03-16T14:23:00Z"
}
```

### 10.4 Error Response Format

All error responses from the Broker MUST conform to the following structure:

```json
{
  "error": {
    "code": "string (machine-readable error code)",
    "message": "string (human-readable description)",
    "details": "object (OPTIONAL, additional context)"
  }
}
```

Standard error codes include: `invalid_envelope`, `invalid_signature`, `duplicate_handoff_id`, `schema_validation_failed`, `handoff_not_found`, `invalid_state_transition`, `ttl_expired`, `permission_denied`.

### 10.5 Polling Guidance

The Receiving Agent SHOULD poll `/api/v1/handoffs/pending` on startup and on a regular interval. The RECOMMENDED polling interval is 30 seconds. Polling intervals shorter than 5 seconds are NOT RECOMMENDED as they impose unnecessary load on the Broker. Implementations that have access to server-sent events or WebSocket notifications from the Broker MAY use push delivery instead of polling, but this is not normatively defined in this version of the specification.

---

## 11. Transport Binding: Redis Streams

### 11.1 Overview

The Redis Streams transport binding is designed for use when both the Sending Agent adapter and the Receiving Agent adapter operate within the LAUP infrastructure and have direct authenticated access to the shared Redis instance. This binding provides significantly lower latency than the HTTP/REST binding (sub-millisecond delivery for local Redis instances), ordered delivery, and consumer group semantics that guarantee at-least-once processing with exactly-once acknowledgment.

This binding is REQUIRED for AHP-Internal conformance and OPTIONAL for other conformance levels.

### 11.2 Stream Naming Convention

The LAUP Handoff Broker writes incoming handoffs to Redis Streams following this key naming convention:

```text
laup:handoffs:{targetToolId}:{userId}
```

For broadcast handoffs (where `targetToolId` is `"any"`), the Broker writes to all registered tool streams for the given `userId`. Each adapter is responsible for consuming from its own stream.

For example, a handoff from `claude-code` to `cursor` for user `user-abc123` is written to:

```text
laup:handoffs:cursor:user-abc123
```

### 11.3 Message Structure

Each message written to the stream by the Broker MUST contain the following fields:

| Field           | Type   | Description                                                                         |
|-----------------|--------|-------------------------------------------------------------------------------------|
| `envelopeId`    | string | The `handoffId` from the AHP Envelope. Used for deduplication and acknowledgment.  |
| `envelopeJson`  | string | The complete AHP Envelope serialized as a JSON string.                              |
| `timestamp`     | string | ISO 8601 timestamp at which the Broker wrote the message to the stream.             |
| `state`         | string | The current state of the handoff (`PENDING` when first written).                    |

The Redis Stream message ID (auto-generated by Redis as `{millisecondsTimestamp}-{sequenceNumber}`) is used for stream cursor tracking but MUST NOT be used as the handoff identifier. The `envelopeId` field is authoritative.

### 11.4 Consumer Groups

Each adapter instance that consumes from a Redis Stream MUST use a consumer group to ensure that each handoff is processed by exactly one adapter instance, even if multiple instances of the same tool are running.

Consumer groups MUST be named according to the following convention:

```text
adapter:{toolId}:{instanceId}
```

Where `{instanceId}` is a unique identifier for the running adapter instance (e.g., a UUID generated at startup). For example:

```text
adapter:cursor:7f3a9b21-4c5e-4d8f-a123-0987654321ef
```

Adapters MUST create their consumer group with `XGROUP CREATE ... MKSTREAM` on startup if it does not already exist. The `$` starting offset SHOULD be used for new groups (to receive only new messages), and a specific historical offset MAY be used during recovery scenarios.

### 11.5 Message Reading

Adapters MUST use `XREADGROUP GROUP {groupName} {consumerId} COUNT {n} BLOCK {ms} STREAMS {streamKey} >` to read new messages. The `>` special ID means "deliver only messages that have not yet been delivered to any consumer in this group."

The RECOMMENDED block duration is 5000 milliseconds. The RECOMMENDED count per read is 10 messages. Adapters MUST NOT block indefinitely (i.e., BLOCK 0) in production environments, as this prevents graceful shutdown.

### 11.6 Message Acknowledgment

Adapters MUST acknowledge messages using `XACK` only after successfully processing the handoff (i.e., after issuing an ACCEPT or REJECT decision and recording it). Acknowledging a message before processing it risks losing the handoff if the adapter crashes between acknowledgment and processing.

The acknowledgment command is:

```text
XACK laup:handoffs:{targetToolId}:{userId} {groupName} {messageId}
```

Where `{messageId}` is the Redis Stream message ID (not the `envelopeId`).

### 11.7 Message Retention

The LAUP Redis Streams instance MUST be configured to retain messages for at least 25 hours (86400 seconds plus a 3600-second buffer beyond the maximum default TTL). This ensures that adapters that are temporarily offline can recover missed handoffs upon restart. Retention is configured via Redis MAXLEN or MINID trimming strategies on the stream; the RECOMMENDED approach is approximate trimming with `MAXLEN ~ {count}` to balance memory usage with retention guarantees.

### 11.8 Dead-Letter Queue

If an adapter fails to process a message after 3 attempts (where a "failed attempt" is determined by the message appearing in `XPENDING` with a delivery count greater than 3), the adapter or the Broker MUST move the message to the dead-letter stream:

```text
laup:handoffs:dlq
```

The dead-letter stream message MUST include all fields from the original message plus:

| Field               | Description                                                                |
|---------------------|----------------------------------------------------------------------------|
| `originalStreamKey` | The stream key from which the message originated.                          |
| `failureReason`     | A human-readable description of why the message could not be processed.    |
| `failureTimestamp`  | ISO 8601 timestamp of the final failure.                                   |
| `deliveryCount`     | The number of delivery attempts before DLQ routing.                        |

Messages in the DLQ MUST be retained for at least 30 days to support incident investigation. The LAUP operations team MUST have tooling to replay DLQ messages after resolving the underlying issue.

### 11.9 Stream Operations Reference

The following Redis commands summarize the normative stream operations for adapter implementors:

```bash
# Create consumer group on startup (if not exists)
XGROUP CREATE laup:handoffs:cursor:user-abc123 \
  adapter:cursor:7f3a9b21 $ MKSTREAM

# Read up to 10 new messages, blocking for 5 seconds
XREADGROUP GROUP adapter:cursor:7f3a9b21 \
  consumer-instance-1 \
  COUNT 10 BLOCK 5000 \
  STREAMS laup:handoffs:cursor:user-abc123 >

# Acknowledge a successfully processed message
XACK laup:handoffs:cursor:user-abc123 \
  adapter:cursor:7f3a9b21 \
  1710507780123-0

# Check for pending (unacknowledged) messages
XPENDING laup:handoffs:cursor:user-abc123 \
  adapter:cursor:7f3a9b21 - + 10

# Claim a stale pending message (for recovery after crash)
XCLAIM laup:handoffs:cursor:user-abc123 \
  adapter:cursor:7f3a9b21 \
  consumer-instance-2 \
  300000 \
  1710507780123-0
```

---

## 12. Conformance Levels

### 12.1 Overview

AHP defines three conformance levels to accommodate the diverse deployment contexts of LAUP-integrated tools. A tool adapter MUST claim exactly one conformance level and MUST meet all normative requirements associated with that level and all levels below it (i.e., AHP-Full implies all AHP-Basic requirements, and AHP-Internal implies all AHP-Full and AHP-Basic requirements).

### 12.2 AHP-Basic

**Claim string:** `AHP/1.0/Basic`

AHP-Basic is the minimum conformance level for any tool that wishes to participate in the LAUP handoff ecosystem. It establishes the baseline interoperability guarantee.

AHP-Basic conformant implementations MUST:

- Implement the HTTP/REST transport binding as defined in Section 10, including all six endpoints.
- Construct and transmit AHP Envelopes that are valid against the schema defined in Section 6.2.
- Include `taskDescription` and `taskStatus` in all Payloads.
- Implement the PENDING -> DELIVERED -> ACCEPTED and PENDING -> DELIVERED -> REJECTED state transitions.
- Verify the Envelope `signature` before processing any received Payload.
- Use TLS 1.3 for all Broker communication.
- Obtain user consent before including `fileContext` or `conversationSummary` in a Payload.

AHP-Basic conformant implementations are NOT REQUIRED to:

- Support `agentState` (MAY be omitted from all Payloads).
- Implement the FAILED and EXPIRED state transitions.
- Implement the Redis Streams transport binding.
- Support `memoryRefs` resolution.

### 12.3 AHP-Full

**Claim string:** `AHP/1.0/Full`

AHP-Full is the standard conformance level for production-quality integrations that participate in the full LAUP context transfer ecosystem.

AHP-Full conformant implementations MUST implement everything required by AHP-Basic, plus:

- Support `agentState` with a declared `$stateSchema` URI when sending, and validate `agentState` against the declared schema when receiving.
- Include `memoryRefs` when the LAUP Memory Layer has relevant records for the current task.
- Include `fileContext` (with `snippet` and `lineRange` where applicable) for the primary and secondary files of the current task.
- Implement the FAILED and EXPIRED state transitions.
- Implement replay prevention as defined in Section 9.7.
- Re-verify received `permissions` with the LAUP Permission Framework before acting on them.
- Include the complete `conversationSummary` (up to the 8192-character limit) in all handoffs where a conversation session exists.

### 12.4 AHP-Internal

**Claim string:** `AHP/1.0/Internal`

AHP-Internal is the highest conformance level, designed for tool adapters that run within the LAUP infrastructure and have direct Redis access.

AHP-Internal conformant implementations MUST implement everything required by AHP-Full, plus:

- Implement the Redis Streams transport binding as defined in Section 11, including consumer groups, at-least-once acknowledgment, and dead-letter queue routing.
- Support both HTTP/REST and Redis Streams transport, selecting the appropriate transport based on the deployment context.
- Implement XPENDING-based recovery for unacknowledged messages on adapter startup.
- Publish heartbeat messages to a liveness stream `laup:adapters:liveness:{toolId}` at least every 30 seconds.

### 12.5 Conformance Declaration

Tool adapters MUST declare their conformance level in the adapter manifest file as defined in DOC-502, using the `ahpConformance` field:

```json
{
  "toolId": "cursor",
  "adapterVersion": "1.2.0",
  "ahpConformance": "AHP/1.0/Full",
  "ahpSchemaVersion": "1.0"
}
```

### 12.6 Conformance Test Suite

LAUP provides an automated conformance test suite that adapter authors MUST run before claiming a conformance level. The suite validates envelope construction, signature generation and verification, state machine correctness, transport binding compliance, and security requirement adherence.

**Running the conformance test suite:**

```bash
# Install the conformance suite
npm install -g @laup/ahp-conformance-suite

# Run AHP-Basic conformance tests
npx @laup/ahp-conformance-suite \
  --level basic \
  --target-url https://your-broker.example.com \
  --tool-id cursor \
  --access-token "${LAUP_ACCESS_TOKEN}"

# Run AHP-Full conformance tests
npx @laup/ahp-conformance-suite \
  --level full \
  --target-url https://your-broker.example.com \
  --tool-id cursor \
  --access-token "${LAUP_ACCESS_TOKEN}"

# Run AHP-Internal conformance tests (requires Redis access)
npx @laup/ahp-conformance-suite \
  --level internal \
  --target-url https://your-broker.example.com \
  --redis-url redis://your-redis.example.com:6379 \
  --tool-id cursor \
  --access-token "${LAUP_ACCESS_TOKEN}"
```

The test suite exits with code 0 on full conformance, code 1 on partial conformance (some tests passed), and code 2 on conformance failure. The `--report-format junit` flag generates an XML report suitable for CI integration.

---

## 13. Complete Example

### 13.1 Scenario

A developer is working with Claude Code on a REST API project. They have been implementing a new `POST /api/v1/users` endpoint with JWT authentication. The implementation is approximately 45% complete: the route handler structure is in place, the JWT validation middleware exists, but the database persistence layer and response formatting are not yet done. The developer needs to switch to Cursor to use its inline completion features for the remaining implementation. They issue a `/handoff cursor` command in Claude Code.

### 13.2 Complete AHP Envelope

```json
{
  "schemaVersion": "1.0",
  "handoffId": "d290f1ee-6c54-4b01-90e6-d701748f0851",
  "sourceToolId": "claude-code",
  "targetToolId": "cursor",
  "userId": "user-abc123",
  "sessionId": "session-20250315-001",
  "timestamp": "2025-03-15T14:23:00Z",
  "ttl": 86400,
  "signature": "a3f8e4d2b1c9e7f05a6b3c8d2e1f4a7b9c0d5e2f8a1b4c7d0e3f6a9b2c5d8e1f",
  "payload": {
    "taskDescription": "Implement the POST /api/v1/users endpoint. This endpoint should accept a JSON body with 'email' and 'password' fields, validate them, create a new user record in PostgreSQL via the UserRepository, hash the password with bcrypt (12 rounds), and return a signed JWT access token (1 hour expiry) and a refresh token (7 days expiry). JWT secret is loaded from the LAUP secrets store under key 'jwt-signing-secret'.",
    "taskStatus": {
      "phase": "in-progress",
      "completionPct": 45,
      "blockers": [],
      "nextSteps": [
        "Implement UserRepository.createUser(email, hashedPassword) method in src/repositories/UserRepository.ts",
        "Add bcrypt password hashing in the route handler before calling createUser",
        "Implement JWT token pair generation (access + refresh) in src/services/AuthService.ts",
        "Add input validation using the existing Zod schema in src/schemas/userSchemas.ts",
        "Write integration test in src/routes/__tests__/users.test.ts covering success, duplicate email, and invalid input cases"
      ]
    },
    "fileContext": [
      {
        "path": "src/routes/users.ts",
        "relevance": "primary",
        "snippet": "import { Router, Request, Response } from 'express';\nimport { validateJWT } from '../middleware/auth';\nimport { UserRepository } from '../repositories/UserRepository';\n\nconst router = Router();\n\n// TODO: POST /api/v1/users — registration endpoint\n// This handler is stubbed. Needs: input validation, password hashing,\n// UserRepository.createUser call, and JWT generation.\nrouter.post('/', async (req: Request, res: Response) => {\n  const { email, password } = req.body;\n  // Implementation incomplete — see handoff nextSteps\n  res.status(501).json({ error: 'Not implemented' });\n});\n\nexport default router;",
        "lineRange": {
          "start": 1,
          "end": 18
        }
      },
      {
        "path": "src/repositories/UserRepository.ts",
        "relevance": "primary",
        "snippet": "import { Pool } from 'pg';\nimport { db } from '../database/connection';\n\nexport class UserRepository {\n  private pool: Pool;\n\n  constructor() {\n    this.pool = db.getPool();\n  }\n\n  async findByEmail(email: string): Promise<User | null> {\n    const result = await this.pool.query(\n      'SELECT * FROM users WHERE email = $1 LIMIT 1',\n      [email]\n    );\n    return result.rows[0] ?? null;\n  }\n\n  // TODO: implement createUser(email: string, hashedPassword: string): Promise<User>\n}",
        "lineRange": {
          "start": 1,
          "end": 20
        }
      },
      {
        "path": "src/services/AuthService.ts",
        "relevance": "secondary",
        "snippet": "import jwt from 'jsonwebtoken';\nimport { laupSecrets } from '../config/secrets';\n\nexport class AuthService {\n  private signingSecret: string;\n\n  constructor() {\n    this.signingSecret = laupSecrets.get('jwt-signing-secret');\n  }\n\n  generateAccessToken(userId: string): string {\n    return jwt.sign({ sub: userId, type: 'access' }, this.signingSecret, {\n      expiresIn: '1h'\n    });\n  }\n\n  // TODO: generateRefreshToken(userId: string): string\n  // TODO: generateTokenPair(userId: string): { accessToken: string; refreshToken: string }\n}",
        "lineRange": {
          "start": 1,
          "end": 19
        }
      }
    ],
    "conversationSummary": "The developer is building a Node.js/Express REST API with TypeScript and PostgreSQL. The project uses the Repository pattern for data access, Zod for input validation, bcrypt for password hashing, and jsonwebtoken for JWT generation. The LAUP secrets store integration is already in place via src/config/secrets.ts. The Express app is configured in src/app.ts and the users router is already registered at /api/v1/users. The database schema has a 'users' table with columns: id (UUID, default gen_random_uuid()), email (text, unique, not null), password_hash (text, not null), created_at (timestamptz, default now()). The developer explored using Passport.js but decided against it to keep dependencies minimal. The existing JWT middleware (validateJWT) is used for protected routes — the registration endpoint itself does NOT require authentication.",
    "memoryRefs": [
      {
        "memoryId": "mem-project-architecture-2025-03-10",
        "type": "semantic",
        "relevanceScore": 0.92
      },
      {
        "memoryId": "mem-db-schema-users-table-2025-03-14",
        "type": "procedural",
        "relevanceScore": 0.87
      }
    ],
    "permissions": {
      "fileAccess": {
        "read": ["src/**/*", "tests/**/*", "package.json", "tsconfig.json"],
        "write": ["src/**/*", "tests/**/*"]
      },
      "commandExecution": {
        "allowed": ["npm test", "npm run build", "npx tsc --noEmit"]
      },
      "networkAccess": false
    },
    "agentState": {
      "$stateSchema": "https://schema.laup.dev/ahp/v1/agent-state/claude-code.json",
      "workingDirectory": "/home/user/projects/my-api",
      "openFiles": [
        "src/routes/users.ts",
        "src/repositories/UserRepository.ts",
        "src/services/AuthService.ts"
      ],
      "diagnostics": [],
      "lastCommandRun": "npm run build",
      "lastCommandExitCode": 0
    },
    "continuationPrompt": "You are resuming implementation of a POST /api/v1/users registration endpoint in a Node.js/TypeScript/Express/PostgreSQL project. The route handler stub is at src/routes/users.ts. Start by implementing UserRepository.createUser() in src/repositories/UserRepository.ts, then add bcrypt hashing in the route handler, then complete AuthService.generateTokenPair(). The users table schema and database connection are already set up. See the fileContext for current file states and nextSteps for the ordered implementation plan.",
    "metadata": {
      "laupAdapterVersion": "1.0.3",
      "sourceSessionDurationSeconds": 1847,
      "handoffReason": "user-initiated",
      "projectLanguage": "typescript",
      "projectFramework": "express"
    }
  }
}
```

### 13.3 Submitting the Envelope

```bash
curl -X POST "https://broker.laup.dev/api/v1/handoffs" \
  -H "Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.example" \
  -H "Content-Type: application/json" \
  -H "X-LAUP-Adapter-Version: 1.0.3" \
  -H "X-LAUP-Request-Id: f47ac10b-58cc-4372-a567-0e02b2c3d479" \
  -d @envelope.json
```

### 13.4 201 Created Response

```json
{
  "handoffId": "d290f1ee-6c54-4b01-90e6-d701748f0851",
  "state": "PENDING",
  "sourceToolId": "claude-code",
  "targetToolId": "cursor",
  "createdAt": "2025-03-15T14:23:00Z",
  "expiresAt": "2025-03-16T14:23:00Z",
  "brokerVersion": "1.0.0"
}
```

### 13.5 Cursor Polling and Accepting

Once the Cursor adapter polls for pending handoffs and receives the Envelope, the developer is presented with a notification:

> "Claude Code has handed off a task: 'Implement the POST /api/v1/users endpoint.' Accept to resume in Cursor?"

If the user accepts, Cursor calls:

```bash
curl -X POST \
  "https://broker.laup.dev/api/v1/handoffs/d290f1ee-6c54-4b01-90e6-d701748f0851/accept" \
  -H "Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.cursor-token" \
  -H "Content-Type: application/json" \
  -H "X-LAUP-Adapter-Version: 1.0.3" \
  -d '{}'
```

Cursor then reconstructs the task context from the Payload, opens the three files listed in `fileContext`, and presents the `continuationPrompt` to its AI backend to orient the session. The `nextSteps` array is surfaced to the developer as a suggested task checklist. Memory records referenced by `memoryRefs` are retrieved from the LAUP Memory Layer to provide deeper architectural context.

---

## 14. References

### 14.1 LAUP Internal Documents

| Document | Title | Relationship |
|----------|-------|--------------|
| DOC-206  | Handoff Protocol Design | Informative. Design document from which this specification is derived. This document (DOC-505) is normative and takes precedence over DOC-206 for conformance purposes. |
| DOC-212  | ADR: Handoff Transport Selection | Informative. Architecture Decision Record documenting the selection of HTTP/REST and Redis Streams as the normative transports. |
| DOC-306  | LAUP Integration Guide | Normative for adapter authors. Describes implementation procedures that reference this specification. |
| DOC-501  | LAUP Governance Model | Normative. Defines the amendment and review process for this specification. |
| DOC-502  | LAUP Vendor Standards | Normative. Defines the tool registry, tool IDs, and adapter manifest format referenced in Sections 6 and 12. |
| DOC-503  | Instruction Schema Standard | Informative. Defines the instruction schema used by LAUP-integrated tools, relevant to the `agentState` field design. |
| DOC-504  | Skill Schema Standard | Informative. Defines the skill schema referenced by agents that may include skill execution state in `agentState`. |

### 14.2 External Standards

| Reference      | Title | URL |
|----------------|-------|-----|
| RFC 2119       | Key words for use in RFCs to Indicate Requirement Levels | https://www.rfc-editor.org/rfc/rfc2119 |
| RFC 4122       | A Universally Unique IDentifier (UUID) URN Namespace | https://www.rfc-editor.org/rfc/rfc4122 |
| RFC 8259       | The JavaScript Object Notation (JSON) Data Interchange Format | https://www.rfc-editor.org/rfc/rfc8259 |
| RFC 9110       | HTTP Semantics | https://www.rfc-editor.org/rfc/rfc9110 |
| RFC 8446       | The Transport Layer Security (TLS) Protocol Version 1.3 | https://www.rfc-editor.org/rfc/rfc8446 |
| JSON Schema    | JSON Schema 2020-12: A Media Type for Describing JSON Documents | https://json-schema.org/specification |
| Redis Streams  | Redis Streams documentation | https://redis.io/docs/data-types/streams/ |
| FIPS 198-1     | The Keyed-Hash Message Authentication Code (HMAC) | https://csrc.nist.gov/publications/detail/fips/198/1/final |

---

*End of DOC-505 — Agent Handoff Protocol (AHP) Standard v1.0*

*Copyright 2025 LAUP Platform Contributors. This specification is maintained under the LAUP Governance Model (DOC-501). To propose changes, open an issue at https://github.com/laup/platform/issues with label DOC-505.*
