# DOC-306: Agent Handoff Integration Guide

# LAUP — LLM Agent Unification Provider

| Field          | Value                                                    |
|----------------|----------------------------------------------------------|
| Document ID    | DOC-306                                                  |
| Version        | 1.0.0                                                    |
| Status         | Draft                                                    |
| Date           | 2026-02-25                                               |
| Authors        | Platform Engineering Team                                |
| Audience       | Tool Integration Engineers, Adapter Developers           |
| Classification | Internal — Phase 3 Development                           |
| Parent Docs    | DOC-206 (Handoff Protocol Design), DOC-201 (System Architecture) |

---

## Table of Contents

1. [Overview](#1-overview)
2. [Agent Handoff Packet (AHP) Schema Reference](#2-agent-handoff-packet-ahp-schema-reference)
3. [Handoff Modes](#3-handoff-modes)
4. [Implementing Handoff Initiation](#4-implementing-handoff-initiation)
5. [Implementing Handoff Receipt](#5-implementing-handoff-receipt)
6. [Security: Validating Packet Signatures](#6-security-validating-packet-signatures)
7. [Working with Memory During Handoff](#7-working-with-memory-during-handoff)
8. [Error Handling Patterns](#8-error-handling-patterns)
9. [Testing Handoff](#9-testing-handoff)
10. [Worked Examples](#10-worked-examples)

---

## 1. Overview

### 1.1 The Problem This Solves

Every developer who has worked with more than one AI agent tool has experienced the same friction: the moment you move work from one agent to another, all accumulated context evaporates. The receiving agent knows nothing about the decisions made, the files explored, the constraints discovered, or the progress achieved. You become the integration layer. You copy text, reconstruct reasoning, re-explain constraints, and hope the reconstruction is faithful enough for the receiving agent to proceed without repeating work or introducing regressions.

This is the agent-era equivalent of copy-paste between applications, and it becomes structurally worse as workflows grow more sophisticated. A multi-agent pipeline where a planning agent hands to a coding agent, which hands to a review agent, which hands to a deployment agent suffers compounding context loss at every boundary. Architectural decisions made in step one fail to reach the agent implementing step three. Known blockers are rediscovered rather than communicated. The cumulative quality degradation across a five-step pipeline can be severe enough to negate the productivity gains of specialized agents in each role.

The Agent Handoff Protocol (AHP) eliminates this problem by providing a structured, tool-neutral protocol for encoding the complete state of an active agent session into a portable packet and delivering that packet to a receiving agent tool, which unpacks it into a native session initialization context. The developer issues a single command. The sending agent packages its context. The LAUP Orchestration Bus routes the packet. The receiving agent initializes its session from the packet contents. Context transfer is automatic, complete, and auditable.

### 1.2 What AHP Enables

AHP makes the following workflows possible without manual context reconstruction:

- **Claude Code to Devin**: A developer designs an implementation plan interactively in Claude Code over 90 minutes, then hands the full design context to Devin for autonomous multi-hour implementation without the developer needing to be present.
- **Claude Code to Cursor**: A developer finishes a design pass in Claude Code and routes the context to Cursor Composer for focused editing, with Cursor receiving the exact file list, next steps, and relevant memory without any manual re-entry.
- **Planning agent to implementation agent**: A high-capability planning model performs expensive analysis, then hands a rich context packet to a cost-efficient implementation model, with HITL approval gates ensuring consequential actions are reviewed before execution.
- **Fan-out orchestration**: An orchestrating Claude Code session dispatches parallel sub-tasks to multiple agents simultaneously, each receiving a tailored AHP with only the context relevant to its assigned work.
- **Gemini CLI to Claude Code**: A Gemini CLI session performing large-scale codebase analysis streams partial findings to a Claude Code session in real time, enabling Claude Code to begin planning before the analysis is complete.

### 1.3 What This Document Covers

This guide is written for tool integration engineers who are implementing the Agent Handoff Protocol (AHP) in a new adapter or extending an existing adapter with handoff capabilities. It covers:

- The complete AHP JSON schema with every field documented and a fully populated example
- The three handoff modes (synchronous, asynchronous, streaming) and when to use each
- Step-by-step implementation of handoff initiation (sending) with TypeScript code
- Step-by-step implementation of handoff receipt (receiving) with TypeScript code
- Security requirements for signature verification, replay prevention, and injection defense
- Best practices for working with the LAUP Memory API during handoff
- Error handling for every common failure mode
- The test harness and conformance test suite
- Two complete end-to-end worked examples

### 1.4 Protocol Specification Reference

This guide is a developer-oriented implementation guide. It does not reproduce the full normative protocol specification. For the authoritative AHP specification, including the complete state machine, transport layer details, orchestration topology patterns, per-tool implementation specifications, and conformance test suite description, refer to **DOC-206: Agent Handoff Protocol — Technical Design Document**.

When this guide says "as specified in DOC-206," it means the behavior is normatively defined there and the details here are a practical summary intended to help you implement correctly, not to replace the specification.

---

## 2. Agent Handoff Packet (AHP) Schema Reference

An Agent Handoff Packet (AHP) is a JSON document that encodes everything a receiving agent needs to continue work that a sending agent began. The schema is deliberately tool-neutral: it does not reflect any single tool's internal representation. Your adapter is responsible for translating between the neutral AHP schema and your tool's native session model in both directions.

This section documents every field in AHP version 1.0.0.

### 2.1 Envelope Fields

The envelope fields constitute the packet's identity and routing metadata. They are validated by the Orchestration Bus before the packet body is processed, and they must be present in every conformant packet.

**`packet_id`** — REQUIRED. String, UUID v4. A globally unique identifier for this handoff packet, generated by the sending adapter at construction time. `packet_id` serves as the idempotency key for deduplication: the Orchestration Bus maintains a 24-hour index of processed packet IDs and rejects any duplicate submission with a `409 Conflict`. Each retry of a failed handoff must generate a new `packet_id`; retry identity across attempts is maintained by `idempotency_key`, not by `packet_id`.

**`protocol_version`** — REQUIRED. String, semantic version. The AHP schema version this packet conforms to. Format: `"MAJOR.MINOR.PATCH"`. Current version: `"1.0.0"`. Receiving adapters must validate this field before processing the packet body. Packets whose `MAJOR` version exceeds the adapter's supported major version must be rejected with `AHP-VERSION-INCOMPATIBLE`. Packets from older minor versions within the same major version must be accepted gracefully.

**`created_at`** — REQUIRED. String, ISO 8601 with millisecond precision and UTC offset. The moment the packet was constructed. Example: `"2026-02-25T14:35:22.417Z"`. Used for replay attack detection: packets older than 24 hours or more than 5 minutes in the future are rejected. Also used for audit log ordering.

**`idempotency_key`** — CONDITIONAL. String. A stable identifier that remains constant across retries of the same logical handoff. Required for asynchronous and queue-backed delivery modes. The sending adapter generates it by hashing the source session ID and the handoff intent, ensuring that all retries of the same logical handoff share the same key even as `packet_id` changes between attempts.

### 2.2 Tool Identity Fields

**`sending_tool`** — REQUIRED. Object. Identifies the tool and adapter that constructed this packet. Contains three required sub-fields:

- **`tool_id`**: The canonical LAUP tool identifier. Registered values for v1.0: `claude-code`, `cursor`, `windsurf`, `gemini-cli`, `github-copilot`, `opencode`, `aider`, `continue-dev`, `devin`. Third-party tools use the format `{vendor}.{tool-name}`.
- **`tool_version`**: The version string of the sending tool as reported by the tool itself at construction time. Example: `"1.42.0"`.
- **`adapter_version`**: The semantic version of the LAUP adapter that constructed this packet. Example: `"1.3.2"`. The Orchestration Bus uses this to enforce adapter compatibility constraints.

**`receiving_tool`** — CONDITIONAL. Object or null. Identifies the intended recipient.

When set to an object, it specifies the target tool:

- **`tool_id`**: Required. The canonical LAUP tool identifier of the receiving tool.
- **`session_id`**: Optional. If the sending adapter knows the identifier of a specific active session in the receiving tool (for example, a previously established Devin session), this field routes the packet to that session rather than creating a new one.

When set to `null`, the packet is a broadcast, intended to be accepted by any tool adapter configured to receive broadcasts for the relevant project. Broadcast mode is used for fan-out orchestration patterns where the orchestrating agent dispatches parallel sub-tasks to multiple tools. The Orchestration Bus applies operator-configured routing rules to determine which adapters receive a broadcast.

### 2.3 Task Context Block

The task context block (`task_context`) is the primary payload of an AHP. It describes what the sending agent was working on, how far it progressed, and what the receiving agent should do next.

**`task_context.goal`** — Optional. String. The original high-level goal description as understood by the sending agent. This should be a human-readable statement of intent, not a machine-executable instruction. The goal should remain stable across the lifetime of a multi-agent pipeline: it represents what the overall workflow is trying to achieve, not the specific sub-task assigned to any individual agent. When serializing a handoff, your adapter should extract or generate this from the session's active task description. Example: `"Refactor the authentication module to use the new TokenValidator pipeline designed in this session. The refactor must maintain full backward compatibility with the existing session token format."`

**`task_context.progress_summary`** — Optional. String. A concise narrative summary, written by the sending agent at handoff time, of what has been accomplished toward the goal. The target length is one to three paragraphs. The summary should be actionable: the receiving agent should be able to read this field alone and immediately understand the current state of the work without reading the full `completed_steps` array. Adapters implementing a sending interface should generate this field via a summarization prompt to the in-session model.

**`task_context.completed_steps`** — Optional. Array of objects. A structured record of discrete steps the sending agent completed during its session. Each element represents one completed step:

- `step_id`: String. Stable identifier within this packet. Sequential integers (`"1"`, `"2"`) or short slugs (`"design-interface"`) are both acceptable.
- `description`: String. Human-readable description of what this step accomplished.
- `output_summary`: String (optional). A brief summary of the output or result produced by this step.
- `output_refs`: Array of strings (optional). LAUP memory IDs or repository-relative paths capturing the full output of this step.
- `completed_at`: ISO 8601 timestamp.

**`task_context.next_steps`** — Optional. Array of strings. An ordered list of suggested next steps for the receiving agent. These are recommendations, not authoritative instructions: the receiving agent may deviate if its analysis warrants. The first element is the highest-priority action. Security note: treat this array as user-supplied data and sanitize it before injecting into a session prompt (see Section 6).

**`task_context.blockers`** — Optional. Array of objects. Known blockers the receiving agent should be aware of before beginning work. Each element:

- `blocker_id`: String. Stable identifier.
- `description`: String. Human-readable description of the blocker.
- `severity`: String enum: `informational`, `warning`, `blocking`. A `blocking` severity blocker means work cannot proceed without resolution.
- `resolution_suggestion`: String (optional). Suggested resolution path if the sending agent has one.

### 2.4 Working Memory Block

The working memory block (`working_memory`) carries or references the accumulated knowledge the sending agent considers relevant to the task. The AHP schema strongly prefers memory references over inline content: references are smaller, allow the receiving agent to retrieve the current version of each memory entry, and avoid duplicating content that may change after the packet is sent.

**`working_memory.memory_refs`** — Optional. Array of strings. LAUP Memory/Context Store entry IDs relevant to this handoff. The receiving adapter queries the Memory API by these IDs to retrieve full memory content. This is the preferred mechanism for including accumulated knowledge in an AHP. Memory IDs are globally unique UUIDs assigned by the Memory/Context Store at write time. Example: `["mem_4f2a1b3c-9d8e-4a12-b567-3e9f1c2d5a78", "mem_9c1d4e2f-5a3b-4d87-c021-7f8e3a9b6c14"]`.

**`working_memory.inline_context`** — Optional. Array of objects. Small, critical facts inlined directly in the packet. Use inline context when: (a) the receiving tool cannot query the LAUP Memory API, (b) a fact is small enough that inline inclusion is not wasteful (target: under 500 characters per entry), or (c) a fact is so time-sensitive it must be delivered atomically with the packet. Each element:

- `key`: String. Short, human-readable identifier for this fact.
- `value`: String. The fact content, under 500 characters.
- `source`: String (optional). Where this fact originated — a session transcript excerpt, a file path, or a memory ID.

**Security note:** `inline_context` is a potential prompt-injection vector. Never inject these values into a model's system prompt without sanitization. See Section 6.4 for required sanitization. Treat inline context as user-supplied data, not as trusted instructions.

**`working_memory.conversation_summary`** — Optional. String. A condensed summary of the conversation history from the sending agent's session. This is not a transcript; it is a distilled narrative of the exchanges most relevant to the task. Target length: one to five paragraphs. Longer conversation histories should be stored as memory entries and referenced via `memory_refs` rather than inlined.

### 2.5 Repository Context Block

The repository context block (`repo_context`) carries the exact repository state at the time of handoff, enabling the receiving agent to locate and understand the code it is being asked to work with.

**`repo_context.repo_url`** — Optional. String. The canonical URL of the repository. Example: `"https://github.com/acme-corp/platform-api"`.

**`repo_context.branch`** — Optional. String. The branch name active in the sending session. Example: `"feature/auth-refactor"`.

**`repo_context.commit_sha`** — Optional. String. The full 40-character Git commit SHA of the HEAD commit in the sending session. The receiving agent should check out or reference this commit to ensure it is working from the same code state as the sending agent. If `modified_files` or `staged_files` are present, this SHA represents the committed state before those pending changes.

**`repo_context.modified_files`** — Optional. Array of strings. Repository-root-relative paths of files modified during the sending session but not yet committed. The receiving agent must not assume the state at `commit_sha` is the complete picture when this array is non-empty.

**`repo_context.staged_files`** — Optional. Array of strings. Repository-root-relative paths of files that have been `git add`-ed but not yet committed. A subset of `modified_files` in the typical case, listed separately to allow the receiving agent to determine whether a commit is immediately viable.

**`repo_context.open_prs`** — Optional. Array of objects. Pull requests open against this repository and directly relevant to the task. Each element: `pr_number` (integer), `pr_url` (string), `title` (string), `relevance_note` (string, optional).

### 2.6 Permissions Context Block

The permissions context block (`permissions_context`) carries information about what the receiving agent is permitted to do, derived from the active LAUP policy and any HITL pre-approvals obtained during the sending session.

**`permissions_context.permission_policy_ref`** — Optional. String. The LAUP policy document ID and version that was active during the sending session and should govern the receiving session. Format: `"{policy_id}@{version}"`. Example: `"pol_7f3a2b91-4c12@3"`. The receiving adapter uses this reference to initialize the receiving tool under a consistent policy without requiring the developer to re-select a policy.

**`permissions_context.approved_actions`** — Optional. Array of objects. Actions that a human operator explicitly pre-approved during the sending session via HITL gates. These approvals are carried forward to the receiving agent to avoid requiring re-approval for actions already reviewed. Each element:

- `action_type`: The Cedar action identifier that was approved. Example: `"git:push"`.
- `resource_pattern`: The resource pattern for which the action was approved. Example: `"repo:feature/auth-refactor"`.
- `approved_by`: The LAUP user ID of the operator who granted the approval.
- `approved_at`: ISO 8601 timestamp of the approval decision.
- `expires_at`: ISO 8601 timestamp (optional). The approval is valid only until this time.
- `approval_ref`: The LAUP audit log entry ID for this approval. The receiving adapter must verify this approval against the audit log before treating it as valid.

### 2.7 Metadata Fields

**`metadata.handoff_reason`** — Optional. String. A human-readable statement of why the work is being handed off at this point. Informational; intended for audit logs and operator dashboards. Example: `"Handing off to Devin for autonomous implementation; design phase complete. Developer will be in meetings for 3 hours."`.

**`metadata.priority`** — Optional. String enum: `low`, `normal`, `high`, `urgent`. Default: `normal`. Affects queue priority when the handoff is delivered via async transport. Does not directly affect the receiving agent's execution scheduling.

**`metadata.deadline`** — Optional. String, ISO 8601 timestamp. A time by which the receiving agent should complete the task or surface a status update. The receiving tool is not required to enforce this deadline, but the LAUP Orchestration Bus uses it to set TTL on queued packets in asynchronous mode.

**`metadata.tags`** — Optional. Array of strings. Operator-defined tags for filtering and routing. Example: `["auth", "sprint-47", "backend"]`.

### 2.8 Extensions Namespace

**`extensions`** — Optional. Object. A namespace for vendor-specific and tool-specific fields that do not belong in the core AHP schema. Fields must be namespaced under a registered vendor key to prevent collisions.

Format: `extensions.{vendor-id}.{field-name}`. The vendor ID is a short, lowercase, reverse-DNS-style identifier registered with the LAUP AHP registry. Registration requires only a unique identifier and a contact email; no review of extension content is performed.

Receiving adapters must ignore extension fields from vendors other than themselves. The presence or absence of extension fields must never cause a receiving adapter to accept or reject a packet.

### 2.9 Packet Signature

**`signature`** — REQUIRED for all packets delivered over network transports. Object. The HMAC-SHA256 signature of the packet's canonical representation. Contains three required sub-fields:

- **`algorithm`**: Must be `"HMAC-SHA256"` for AHP v1.0.0.
- **`key_id`**: The key ID of the adapter key used to sign this packet. The receiving adapter uses this to retrieve the correct verification key.
- **`value`**: The base64url-encoded HMAC-SHA256 signature.

### 2.10 Complete JSON Example

The following is a fully populated AHP packet representing a handoff from Claude Code to Devin for autonomous implementation of an authentication module refactor. Every field documented above appears in this example.

```json
{
  "packet_id": "7f3a2b91-4c12-4d89-b7e1-0d5f3c1a9e42",
  "protocol_version": "1.0.0",
  "created_at": "2026-02-25T14:35:22.417Z",
  "idempotency_key": "idk_ses_01HKZGT_handoff_20260225T143522",

  "sending_tool": {
    "tool_id": "claude-code",
    "tool_version": "1.42.0",
    "adapter_version": "1.3.2"
  },

  "receiving_tool": {
    "tool_id": "devin",
    "session_id": null
  },

  "task_context": {
    "goal": "Refactor the authentication module to use the new TokenValidator pipeline designed in this session. The refactor must maintain full backward compatibility with the existing session token format.",

    "progress_summary": "Completed full analysis of the existing auth module (src/auth/). Identified three files requiring changes: auth_middleware.ts, session_manager.ts, and token_validator.ts (new file). Designed the TokenValidator interface; the full design is documented in src/auth/DESIGN.md, which was created during this session and committed to the feature branch. Wrote skeleton unit tests in src/auth/__tests__/token_validator.test.ts. Did not begin implementation of the validator logic; implementation is the primary task for the receiving agent.",

    "completed_steps": [
      {
        "step_id": "1",
        "description": "Audited all callers of the current token validation logic across the codebase",
        "output_summary": "Found 7 call sites: 5 in middleware, 2 in session_manager. All use the validateToken(token: string): boolean signature.",
        "output_refs": ["mem_4f2a1b3c-9d8e-4a12-b567-3e9f1c2d5a78"],
        "completed_at": "2026-02-25T13:12:05.000Z"
      },
      {
        "step_id": "2",
        "description": "Designed new TokenValidator interface and documented in src/auth/DESIGN.md",
        "output_summary": "New interface: TokenValidator.validate(token: string): ValidationResult. ValidationResult carries error codes for failed validations rather than boolean only. Fully backward compatible: existing callers can check result.isValid for drop-in replacement.",
        "output_refs": ["mem_9c1d4e2f-5a3b-4d87-c021-7f8e3a9b6c14"],
        "completed_at": "2026-02-25T13:48:30.000Z"
      },
      {
        "step_id": "3",
        "description": "Created src/auth/__tests__/token_validator.test.ts with skeleton test cases",
        "output_summary": "12 test cases written covering: valid token, expired token, malformed token, revoked token, and boundary conditions. All tests currently failing (no implementation).",
        "output_refs": [],
        "completed_at": "2026-02-25T14:20:15.000Z"
      }
    ],

    "next_steps": [
      "Read src/auth/DESIGN.md in full before writing any implementation code",
      "Implement TokenValidator class in src/auth/token_validator.ts following the interface in DESIGN.md",
      "Update auth_middleware.ts to use TokenValidator.validate() in place of direct validateToken() calls",
      "Update session_manager.ts similarly at both call sites",
      "Make all 12 unit tests in src/auth/__tests__/token_validator.test.ts pass",
      "Run the full auth test suite: npm test -- --testPathPattern=src/auth",
      "Open a draft PR against feature/auth-refactor when tests pass; do not merge"
    ],

    "blockers": [
      {
        "blocker_id": "blk-1",
        "description": "The test database fixture for token tests (fixtures/auth_tokens.sql) contains tokens generated with the legacy HMAC-MD5 algorithm. The new TokenValidator must accept these tokens during the transition period.",
        "severity": "warning",
        "resolution_suggestion": "Add a TokenValidator option flag acceptLegacyHmacMd5: true during the transition window. This flag is documented in DESIGN.md Section 3.2."
      }
    ]
  },

  "working_memory": {
    "memory_refs": [
      "mem_4f2a1b3c-9d8e-4a12-b567-3e9f1c2d5a78",
      "mem_9c1d4e2f-5a3b-4d87-c021-7f8e3a9b6c14",
      "mem_1a7b3c4d-e5f6-4a21-9087-2b3c4d5e6f78"
    ],
    "inline_context": [
      {
        "key": "backward-compat-constraint",
        "value": "Existing session tokens use HMAC-SHA256 with a 32-byte key. The new validator must accept these without re-issuance. Do not change the token format.",
        "source": "Architecture decision recorded in session at 13:31 UTC"
      },
      {
        "key": "test-command",
        "value": "npm test -- --testPathPattern=src/auth runs the full auth suite. Expected time: ~45 seconds.",
        "source": "Verified during session"
      }
    ],
    "conversation_summary": "Developer and Claude Code conducted a 90-minute design session for the auth module refactor. Key decisions: (1) new TokenValidator interface wraps legacy validateToken behavior for backward compatibility; (2) legacy HMAC-MD5 tokens in test fixtures must be accepted during a 90-day transition window; (3) the PR must remain a draft until the full test suite passes; (4) no database schema changes are in scope for this refactor. All design artifacts are committed to the feature/auth-refactor branch."
  },

  "repo_context": {
    "repo_url": "https://github.com/acme-corp/platform-api",
    "branch": "feature/auth-refactor",
    "commit_sha": "a3f7b2c1d4e8f5a6b7c8d9e0f1a2b3c4d5e6f7a8",
    "modified_files": [
      "src/auth/__tests__/token_validator.test.ts"
    ],
    "staged_files": [],
    "open_prs": []
  },

  "permissions_context": {
    "permission_policy_ref": "pol_7f3a2b91-4c12@3",
    "approved_actions": [
      {
        "action_type": "git:push",
        "resource_pattern": "repo:feature/auth-refactor",
        "approved_by": "usr_01HKZGT9M3Q7P2R4S5T6U7V8W",
        "approved_at": "2026-02-25T14:30:00.000Z",
        "expires_at": "2026-02-26T14:30:00.000Z",
        "approval_ref": "aud_3b4c5d6e-7f8a-9b0c-1d2e-3f4a5b6c7d8e"
      }
    ]
  },

  "metadata": {
    "handoff_reason": "Handing off to Devin for autonomous implementation; design phase complete. Developer will be in meetings for 3 hours.",
    "priority": "normal",
    "deadline": "2026-02-25T20:00:00.000Z",
    "tags": ["auth", "sprint-47", "backend"]
  },

  "extensions": {
    "anthropic": {
      "claude_session_id": "ses_01HKZGT9M3Q7P2R4S5T6U7V8",
      "model_used": "claude-opus-4-6",
      "total_session_tokens": 142847
    }
  },

  "signature": {
    "algorithm": "HMAC-SHA256",
    "key_id": "adp_key_claude_code_prod_v3",
    "value": "dGhpcyBpcyBhIHBsYWNlaG9sZGVyIHNpZ25hdHVyZSB2YWx1ZQ"
  }
}
```

---

## 3. Handoff Modes

The AHP protocol supports three handoff modes. You specify the mode via the `AHP-Delivery-Mode` HTTP header when submitting a packet to the Orchestration Bus. Each mode makes different trade-offs between latency, coupling, and resilience.

### 3.1 Synchronous Mode

In synchronous mode, your adapter blocks the handoff operation until it receives confirmation from the receiving tool adapter that the packet has been received and the receiving session has been initialized. The call to `POST /api/v1/handoffs` does not return until the receiving agent is confirmed ready.

**When to use synchronous mode:**

- The developer is present and watching the handoff happen, and they expect a clear confirmation that the receiving agent is ready before they switch contexts.
- You are orchestrating a pipeline where the next action depends on the receiving agent having acknowledged its task.
- You are implementing a fan-out pattern where the orchestrating agent must confirm all sub-agents received their assignments before proceeding.
- The round-trip time for the target adapter to initialize is short (seconds, not minutes).

**When not to use synchronous mode:** Synchronous mode is impractical for targets that take more than a few seconds to initialize. Devin, for example, provisions a cloud VM for each session; this can take 30–60 seconds, which typically exceeds synchronous handoff timeout limits. Use asynchronous mode for Devin and other long-initializing targets.

The default synchronous timeout is 30 seconds. If the bus does not receive a `session_ready` acknowledgment within this window, it returns a `504 Gateway Timeout` and the handoff transitions to `FAILED` state. Your adapter should be prepared to fall back to asynchronous mode on timeout.

```typescript
// Synchronous handoff — blocks until receiving agent is confirmed ready
const response = await fetch('https://api.laup.dev/api/v1/handoffs', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': `Bearer ${adapterToken}`,
    'AHP-Delivery-Mode': 'sync',
    'AHP-Sync-Timeout': '30000',  // milliseconds
  },
  body: JSON.stringify(packet),
});

if (response.status === 200) {
  const ack = await response.json();
  // ack.session_ready === true: receiving agent is initialized and active
  // ack.session_url: URL to navigate to the receiving session (if applicable)
  console.log(`Handoff complete. Receiving session: ${ack.session_url}`);
} else if (response.status === 504) {
  // Synchronous timeout: fall back to async
  console.warn('Sync handoff timed out; retrying in async mode');
  await sendAsyncHandoff(packet);
} else {
  throw new HandoffError(`Handoff failed: ${response.status}`, await response.json());
}
```

### 3.2 Asynchronous Mode

In asynchronous mode, your adapter fires the AHP into the Orchestration Bus and returns immediately with a `202 Accepted`. The packet is queued durably and delivered to the receiving adapter when that adapter is available and ready. Your adapter receives a `packet_id` and a `poll_url` for status queries; the sending tool session can close immediately without waiting for delivery.

**When to use asynchronous mode:**

- You are handing off a multi-hour autonomous task to Devin and the developer is closing their session.
- You are dispatching work to a tool that may not be immediately available or that runs on its own schedule.
- You are building a fan-out pattern where multiple tools receive sub-tasks in parallel.
- The handoff is part of a CI/CD pipeline or background workflow.

Asynchronous delivery uses at-least-once semantics with exponential backoff retry. The `idempotency_key` field ensures that retries do not create duplicate sessions in the receiving tool.

```typescript
// Asynchronous handoff — returns immediately with 202 Accepted
const response = await fetch('https://api.laup.dev/api/v1/handoffs', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': `Bearer ${adapterToken}`,
    'AHP-Delivery-Mode': 'async',
    'Idempotency-Key': packet.idempotency_key,
  },
  body: JSON.stringify(packet),
});

if (response.status === 202) {
  const { packet_id, poll_url, estimated_delivery_ms } = await response.json();
  console.log(`Handoff queued: ${packet_id}`);
  console.log(`Poll status at: ${poll_url}`);
  // The sending session may close now. Delivery happens independently.
  // To check delivery status later:
  // GET poll_url -> { status: 'SENT' | 'ACKNOWLEDGED' | 'ACTIVE' | 'COMPLETED' | 'FAILED' }
} else {
  throw new HandoffError(`Failed to queue handoff: ${response.status}`, await response.json());
}

// Polling for delivery status (optional):
async function pollHandoffStatus(pollUrl: string, maxAttempts = 20): Promise<string> {
  for (let attempt = 0; attempt < maxAttempts; attempt++) {
    await delay(5000 * Math.pow(1.5, attempt));  // exponential backoff
    const statusResponse = await fetch(pollUrl, {
      headers: { 'Authorization': `Bearer ${adapterToken}` },
    });
    const { status } = await statusResponse.json();
    if (['ACTIVE', 'COMPLETED', 'FAILED', 'REJECTED'].includes(status)) {
      return status;
    }
  }
  throw new Error('Status polling exceeded max attempts');
}
```

### 3.3 Streaming Mode

In streaming mode, the AHP is delivered to the receiving adapter as a sequence of JSON-encoded chunks as the sending adapter generates context, rather than as a single atomic packet. The receiving adapter can begin preparation — loading memory references, initializing context — before the handoff is formally complete.

**When to use streaming mode:**

- Two agents are collaborating in real time and context is being generated continuously (for example, a Gemini CLI analysis session streaming findings to a Claude Code planning session).
- The sending agent is producing a long-running analysis and you want the receiving agent to begin acting on partial results as they become available.
- Both adapters are active simultaneously and the network path between them has low latency.

The stream opens an HTTP/2 connection and sends chunks in order. Chunk types include `envelope` (required envelope fields, sent first), `task_context_update` (progressive updates to task context), `memory_ref_add` (adds a memory reference), `repo_context_update`, and `finalize` (signals the stream is complete and carries a checksum of all preceding chunks). The receiving adapter validates the checksum on `finalize` before activating the assembled session.

```typescript
// Streaming handoff — sends context chunks as they are generated
async function sendStreamingHandoff(
  envelopeFields: AHPEnvelope,
  adapterToken: string
): Promise<StreamingHandoffSession> {
  const response = await fetch('https://api.laup.dev/api/v1/handoffs/stream', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${adapterToken}`,
      'AHP-Delivery-Mode': 'stream',
    },
    body: JSON.stringify({
      type: 'envelope',
      sequence: 0,
      data: envelopeFields,
    }),
  });

  const { stream_id, chunk_url } = await response.json();

  return {
    // Send a task context update chunk
    async sendTaskContextUpdate(update: Partial<TaskContext>) {
      await fetch(chunk_url, {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'Authorization': `Bearer ${adapterToken}`,
        },
        body: JSON.stringify({
          type: 'task_context_update',
          stream_id,
          sequence: nextSequence++,
          data: update,
        }),
      });
    },

    // Add a memory reference as it is identified
    async addMemoryRef(memoryId: string) {
      await fetch(chunk_url, {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'Authorization': `Bearer ${adapterToken}`,
        },
        body: JSON.stringify({
          type: 'memory_ref_add',
          stream_id,
          sequence: nextSequence++,
          data: { memory_id: memoryId },
        }),
      });
    },

    // Finalize the stream and activate the receiving session
    async finalize(checksum: string) {
      await fetch(chunk_url, {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'Authorization': `Bearer ${adapterToken}`,
        },
        body: JSON.stringify({
          type: 'finalize',
          stream_id,
          sequence: nextSequence++,
          data: { checksum },
        }),
      });
    },
  };

  let nextSequence = 1;
}
```

---

## 4. Implementing Handoff Initiation

This section walks through the complete process of implementing the sending side of a handoff in your tool adapter. The goal is to produce a fully populated, correctly signed AHP and submit it to the LAUP Orchestration Bus.

### 4.1 Step 1: Build the Task Context

The task context is the most important part of the AHP: it is what tells the receiving agent what to do, what has been done, and what problems exist. Your adapter should generate the task context by querying or extracting from the sending tool's active session.

For `goal` and `progress_summary`, the most reliable approach is to submit a structured summarization prompt to the in-session model. The model has full access to the conversation history and can generate a more accurate summary than any heuristic extraction approach.

For `completed_steps`, map your tool's native concept of discrete work units to the step structure. In Claude Code, each completed Task tool invocation corresponds to a step. In Aider, each auto-commit is a step. In Cursor Composer, each distinct code edit block in the session history is a reasonable proxy for a step.

For `next_steps`, prompt the in-session model to generate a prioritized list of next actions based on what it knows about the task and what remains unfinished. Alternatively, if your tool maintains an explicit task list, serialize that list directly.

For `blockers`, collect any issues the sending agent has identified as impediments. Many tools surface these as error messages, failed tool calls, or explicit notes in conversation history.

```typescript
async function buildTaskContext(session: ToolSession): Promise<TaskContext> {
  // Prompt the in-session model to generate goal and progress summary
  const summary = await session.generateSummary(`
    Produce a structured summary of this session for agent handoff.
    Return JSON with these fields:
    - goal: string (the high-level objective of this session, 1-2 sentences)
    - progress_summary: string (what has been accomplished, 2-3 paragraphs)
    - next_steps: string[] (prioritized list of recommended next actions)
    - blockers: Array<{ description: string, severity: 'informational'|'warning'|'blocking', resolution_suggestion?: string }>
  `);

  // Map native step history to AHP completed_steps format
  const completedSteps = session.getCompletedTasks().map((task, index) => ({
    step_id: String(index + 1),
    description: task.description,
    output_summary: task.result?.summary ?? undefined,
    output_refs: task.result?.memoryIds ?? [],
    completed_at: task.completedAt.toISOString(),
  }));

  return {
    goal: summary.goal,
    progress_summary: summary.progress_summary,
    completed_steps: completedSteps,
    next_steps: summary.next_steps,
    blockers: summary.blockers.map((b, i) => ({
      blocker_id: `blk-${i + 1}`,
      ...b,
    })),
  };
}
```

### 4.2 Step 2: Gather Memory References

Prefer memory references over inline content whenever possible. Inline content bloats the packet, can become stale if memory entries are updated after the packet is sent, and requires the receiving agent to load everything upfront rather than retrieving what it needs on demand.

Query the LAUP Memory API to find memory entries relevant to the current task. Use a semantic search with the `goal` as the query — this surfaces entries the sending session has accumulated that are thematically relevant to what the receiving agent will be doing. Also collect any memory IDs that were explicitly written during the current session (session-scope memories).

```typescript
async function gatherMemoryRefs(
  goal: string,
  sessionId: string,
  laupApiToken: string
): Promise<string[]> {
  const memoryApiBase = 'https://api.laup.dev/v1/memory';

  // Find semantically relevant memories using the task goal
  const searchResponse = await fetch(`${memoryApiBase}/search`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${laupApiToken}`,
    },
    body: JSON.stringify({
      query: goal,
      limit: 20,
      filters: {
        project_id: getCurrentProjectId(),
        min_relevance_score: 0.72,
      },
    }),
  });

  const searchResults = await searchResponse.json();
  const semanticRefs: string[] = searchResults.entries.map((e: MemoryEntry) => e.memory_id);

  // Also include session-scope memories written during this session
  const sessionMemoriesResponse = await fetch(
    `${memoryApiBase}/sessions/${sessionId}/entries`,
    {
      headers: { 'Authorization': `Bearer ${laupApiToken}` },
    }
  );
  const sessionMemories = await sessionMemoriesResponse.json();
  const sessionRefs: string[] = sessionMemories.entries.map((e: MemoryEntry) => e.memory_id);

  // Deduplicate and return
  return [...new Set([...semanticRefs, ...sessionRefs])];
}
```

Reserve `inline_context` for facts that are small, critical, and time-sensitive — things the receiving agent absolutely needs even if the Memory API is unavailable, or things that changed so recently they may not yet be indexed. Each inline value should be under 500 characters. If you have a larger piece of context that must be included, write it to the Memory API first and include the resulting memory ID in `memory_refs` instead.

### 4.3 Step 3: Capture Repository Context

Repository context is captured by running git commands against the project root at the moment of handoff. These commands give you the exact repository state the sending agent is working from.

```typescript
import { execSync } from 'child_process';

function captureRepoContext(projectRoot: string): RepoContext | null {
  try {
    const headSha = execSync('git rev-parse HEAD', { cwd: projectRoot })
      .toString()
      .trim();

    const branch = execSync('git rev-parse --abbrev-ref HEAD', { cwd: projectRoot })
      .toString()
      .trim();

    const remoteUrl = execSync('git remote get-url origin', { cwd: projectRoot })
      .toString()
      .trim();

    // Files modified but not staged
    const unstagedOutput = execSync('git diff --name-only', { cwd: projectRoot })
      .toString()
      .trim();

    // Files staged but not committed
    const stagedOutput = execSync('git diff --cached --name-only', { cwd: projectRoot })
      .toString()
      .trim();

    const modifiedFiles = [
      ...unstagedOutput.split('\n').filter(Boolean),
      ...stagedOutput.split('\n').filter(Boolean),
    ];
    const stagedFiles = stagedOutput.split('\n').filter(Boolean);

    // Normalize GitHub HTTPS URL
    const repoUrl = remoteUrl
      .replace(/^git@github\.com:/, 'https://github.com/')
      .replace(/\.git$/, '');

    return {
      repo_url: repoUrl,
      branch,
      commit_sha: headSha,
      modified_files: [...new Set(modifiedFiles)],
      staged_files: stagedFiles,
      open_prs: [],  // populate via GitHub API if needed
    };
  } catch (error) {
    // Not a git repository, or git is not available
    console.warn('Could not capture repo context:', error);
    return null;
  }
}
```

### 4.4 Step 4: Sign the Packet

Every AHP submitted over a network transport must be signed with HMAC-SHA256 using your adapter's signing key. The signing key is provisioned by the LAUP Identity and Auth Service when your adapter is registered. Store it in your configured secrets manager; never embed it in source code or configuration files.

The canonical representation that is signed is the full AHP JSON document with keys sorted lexicographically and with the `signature` field excluded. The same deterministic serialization must be used by both sender and receiver.

```typescript
import { createHmac } from 'crypto';

function signPacket(
  packetWithoutSignature: Omit<AgentHandoffPacket, 'signature'>,
  signingKey: string,
  keyId: string
): AgentHandoffPacket {
  // Canonical serialization: keys sorted lexicographically, signature field excluded
  const canonicalJson = JSON.stringify(
    packetWithoutSignature,
    Object.keys(packetWithoutSignature).sort()
  );

  // HMAC-SHA256, base64url-encoded
  const signatureValue = createHmac('sha256', signingKey)
    .update(canonicalJson, 'utf8')
    .digest('base64url');

  return {
    ...packetWithoutSignature,
    signature: {
      algorithm: 'HMAC-SHA256',
      key_id: keyId,
      value: signatureValue,
    },
  };
}
```

### 4.5 Step 5: POST to the Handoffs API

With all components assembled, construct the full AHP and submit it to the Orchestration Bus.

**Endpoint:** `POST /api/v1/handoffs`
**Authentication:** Bearer token or adapter mTLS client certificate
**Content-Type:** `application/json`
**Required headers:** `AHP-Delivery-Mode` (`sync`, `async`, or `stream`), `Idempotency-Key` (for async mode)

```typescript
import { createHmac, timingSafeEqual } from 'crypto';
import { v4 as uuidv4 } from 'uuid';

interface HandoffConfig {
  receivingToolId: string;
  mode: 'sync' | 'async' | 'stream';
  adapterToken: string;
  signingKey: string;
  signingKeyId: string;
  laupApiBase: string;
}

async function initiateHandoff(
  session: ToolSession,
  config: HandoffConfig
): Promise<HandoffResult> {
  const packetId = uuidv4();
  const createdAt = new Date().toISOString();

  // Step 1: Build task context
  const taskContext = await buildTaskContext(session);

  // Step 2: Gather memory references
  const memoryRefs = await gatherMemoryRefs(
    taskContext.goal ?? '',
    session.id,
    config.adapterToken
  );

  // Step 3: Capture repository context
  const repoContext = captureRepoContext(session.projectRoot);

  // Assemble the unsigned packet
  const packetBody: Omit<AgentHandoffPacket, 'signature'> = {
    packet_id: packetId,
    protocol_version: '1.0.0',
    created_at: createdAt,
    idempotency_key: generateIdempotencyKey(session.id, config.signingKey),

    sending_tool: {
      tool_id: 'my-tool',           // your registered LAUP tool_id
      tool_version: MY_TOOL_VERSION,
      adapter_version: ADAPTER_VERSION,
    },

    receiving_tool: {
      tool_id: config.receivingToolId,
      session_id: null,
    },

    task_context: taskContext,

    working_memory: {
      memory_refs: memoryRefs,
      inline_context: session.getCriticalInlineFacts(),
      conversation_summary: await session.generateConversationSummary(),
    },

    ...(repoContext ? { repo_context: repoContext } : {}),

    permissions_context: {
      permission_policy_ref: session.getActivePolicyRef(),
      approved_actions: session.getPreApprovedActions(),
    },

    metadata: {
      handoff_reason: session.getHandoffReason(),
      priority: 'normal',
      tags: session.getTags(),
    },

    extensions: {
      'my-vendor': {
        native_session_id: session.id,
      },
    },
  };

  // Step 4: Sign the packet
  const signedPacket = signPacket(packetBody, config.signingKey, config.signingKeyId);

  // Step 5: Submit to the Orchestration Bus
  const response = await fetch(`${config.laupApiBase}/api/v1/handoffs`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${config.adapterToken}`,
      'AHP-Delivery-Mode': config.mode,
      'Idempotency-Key': signedPacket.idempotency_key ?? packetId,
    },
    body: JSON.stringify(signedPacket),
  });

  if (!response.ok) {
    const error = await response.json().catch(() => ({}));
    throw new HandoffError(
      `Handoff submission failed with status ${response.status}`,
      error
    );
  }

  return response.json();
}

function generateIdempotencyKey(sessionId: string, signingKey: string): string {
  const intent = createHmac('sha256', signingKey)
    .update(`${sessionId}|handoff`)
    .digest('hex');
  return `idk_${intent.slice(0, 32)}`;
}
```

### 4.6 Error Handling: API Unavailable

If the LAUP Orchestration Bus is unreachable, your adapter must not silently drop the handoff. Implement a `CONTEXT.md` fallback: render the AHP content as a Markdown file in the project root so the developer can manually continue the handoff even without platform connectivity.

```typescript
async function initiateHandoffWithFallback(
  session: ToolSession,
  config: HandoffConfig
): Promise<HandoffResult> {
  try {
    // Attempt to reach the platform
    const healthResponse = await fetch(`${config.laupApiBase}/health`, {
      signal: AbortSignal.timeout(3000),
    });
    if (!healthResponse.ok) throw new Error('Platform health check failed');

    return await initiateHandoff(session, config);

  } catch (error) {
    if (isNetworkError(error)) {
      console.warn('LAUP API unreachable; falling back to CONTEXT.md');

      const taskContext = await buildTaskContext(session);
      const repoContext = captureRepoContext(session.projectRoot);
      await writeContextMdFallback(session.projectRoot, taskContext, repoContext);

      return {
        status: 'FALLBACK',
        message: 'Handoff API unavailable. CONTEXT.md written to project root.',
        fallback_file: `${session.projectRoot}/CONTEXT.md`,
      };
    }
    throw error;
  }
}

async function writeContextMdFallback(
  projectRoot: string,
  taskContext: TaskContext,
  repoContext: RepoContext | null
): Promise<void> {
  const lines: string[] = [
    '# LAUP Agent Handoff Context',
    '',
    `> Generated by LAUP AHP fallback on ${new Date().toISOString()}`,
    `> The LAUP API was unreachable. Load this file manually in the receiving tool.`,
    '',
    '---',
    '',
    '## Goal',
    '',
    taskContext.goal ?? '(not specified)',
    '',
    '## Progress Summary',
    '',
    taskContext.progress_summary ?? '(not specified)',
    '',
    '## Next Steps',
    '',
    ...(taskContext.next_steps ?? []).map(step => `- ${step}`),
    '',
    '## Known Blockers',
    '',
    ...(taskContext.blockers ?? []).flatMap(b => [
      `### ${b.blocker_id} (${b.severity})`,
      b.description,
      b.resolution_suggestion ? `Resolution: ${b.resolution_suggestion}` : '',
      '',
    ]),
    ...(repoContext ? [
      '## Repository State',
      '',
      `- Branch: ${repoContext.branch}`,
      `- Last commit: ${repoContext.commit_sha}`,
      `- Modified files: ${repoContext.modified_files?.join(', ') ?? 'none'}`,
      '',
    ] : []),
    '---',
    '',
    '*Delete this file after the receiving agent has loaded its contents.*',
  ];

  await fs.writeFile(`${projectRoot}/CONTEXT.md`, lines.join('\n'), 'utf8');
  await appendToGitignore(projectRoot, 'CONTEXT.md');
}
```

---

## 5. Implementing Handoff Receipt

This section walks through the complete process of implementing the receiving side of a handoff in your tool adapter. The goal is to accept an incoming AHP, validate it, resolve its memory references, construct the receiving agent's initial context, and acknowledge receipt.

### 5.1 Step 1: Register a Webhook

The LAUP Orchestration Bus delivers incoming AHPs to your adapter via a webhook. Register your webhook endpoint with the platform to receive deliveries for your tool.

```text
POST /api/v1/tools/{tool_id}/handoff-webhook
Authorization: Bearer {adapter_token}
Content-Type: application/json

{
  "webhook_url": "https://your-adapter-host.example.com/laup/ahp/receive",
  "signing_secret_id": "whs_abc123",
  "event_types": ["ahp.packet.received"],
  "retry_policy": {
    "max_attempts": 5,
    "backoff_strategy": "exponential"
  }
}
```

The platform sends AHP packets to your webhook URL as HTTP POST requests. The request body is the full AHP JSON document. The LAUP platform signs these webhook deliveries with an HMAC-SHA256 signature carried in the `LAUP-Signature` header so you can verify the delivery came from the platform. Use the `signing_secret_id` you specified at registration to verify this header.

Your webhook endpoint must respond within 10 seconds. For workloads that take longer to process (for example, initializing a new agent session), respond with `202 Accepted` immediately and process the packet asynchronously, then call the acknowledgment API when processing is complete.

### 5.2 Step 2: Handle the Incoming Webhook POST

The first thing your webhook handler must do is validate the HMAC signature before reading or acting on any content in the packet body.

```typescript
import { createHmac, timingSafeEqual } from 'crypto';
import { IncomingMessage, ServerResponse } from 'http';

async function handleIncomingHandoffWebhook(
  req: IncomingMessage,
  res: ServerResponse,
  webhookSigningSecret: string
): Promise<void> {
  // Read the raw body first — needed for signature verification
  const rawBody = await readRequestBody(req);

  // Step 1: Verify the LAUP webhook delivery signature (proves this came from the bus)
  const laupSig = req.headers['laup-signature'] as string;
  if (!verifyWebhookDeliverySignature(rawBody, laupSig, webhookSigningSecret)) {
    console.error('Webhook delivery signature verification failed');
    res.writeHead(401);
    res.end(JSON.stringify({ error: 'invalid-webhook-signature' }));
    return;
  }

  let packet: AgentHandoffPacket;
  try {
    packet = JSON.parse(rawBody);
  } catch {
    res.writeHead(400);
    res.end(JSON.stringify({ error: 'invalid-json' }));
    return;
  }

  // Respond immediately with 202 so the bus doesn't time out the delivery
  res.writeHead(202);
  res.end(JSON.stringify({ status: 'accepted', packet_id: packet.packet_id }));

  // Process the packet asynchronously
  processIncomingPacket(packet).catch(err => {
    console.error('Error processing incoming AHP:', err);
    // Report failure to the audit log
    reportProcessingFailure(packet.packet_id, err);
  });
}

function verifyWebhookDeliverySignature(
  rawBody: string,
  signature: string,
  secret: string
): boolean {
  const expected = createHmac('sha256', secret)
    .update(rawBody, 'utf8')
    .digest('hex');
  const actual = signature.replace(/^sha256=/, '');
  try {
    return timingSafeEqual(Buffer.from(expected, 'hex'), Buffer.from(actual, 'hex'));
  } catch {
    return false;
  }
}
```

### 5.3 Step 3: Validate the Packet

After verifying the delivery signature, validate the AHP packet itself. Validation has two layers: verifying the AHP's own HMAC-SHA256 signature (proves the packet came from the claimed sending adapter), and validating the packet's structure and required fields.

```typescript
async function validateIncomingPacket(
  packet: AgentHandoffPacket,
  adapterKeyStore: KeyStore
): Promise<ValidationResult> {
  const errors: string[] = [];

  // 1. Verify AHP packet signature
  const signatureValid = await verifyPacketSignature(packet, adapterKeyStore);
  if (!signatureValid) {
    await auditLog.record('security.ahp.signature_failure', {
      packet_id: packet.packet_id,
      key_id: packet.signature?.key_id,
      sending_tool: packet.sending_tool?.tool_id,
    });
    return { valid: false, reason: 'signature-invalid' };
  }

  // 2. Validate required fields
  if (!packet.packet_id) errors.push('missing: packet_id');
  if (!packet.protocol_version) errors.push('missing: protocol_version');
  if (!packet.created_at) errors.push('missing: created_at');
  if (!packet.sending_tool?.tool_id) errors.push('missing: sending_tool.tool_id');

  // 3. Check protocol version compatibility
  const [major] = packet.protocol_version.split('.').map(Number);
  const SUPPORTED_MAJOR = 1;
  if (major > SUPPORTED_MAJOR) {
    return { valid: false, reason: 'AHP-VERSION-INCOMPATIBLE' };
  }

  // 4. Validate timestamp window (replay prevention)
  const packetAge = Date.now() - new Date(packet.created_at).getTime();
  const MAX_AGE_MS = 24 * 60 * 60 * 1000;  // 24 hours
  const MAX_FUTURE_MS = 5 * 60 * 1000;       // 5 minutes
  if (packetAge > MAX_AGE_MS) {
    return { valid: false, reason: 'timestamp-out-of-window' };
  }
  if (packetAge < -MAX_FUTURE_MS) {
    return { valid: false, reason: 'timestamp-out-of-window' };
  }

  // 5. Check for duplicate packet_id (replay prevention)
  const isDuplicate = await deduplicationStore.check(packet.packet_id);
  if (isDuplicate) {
    return { valid: false, reason: 'packet-id-duplicate' };
  }
  await deduplicationStore.record(packet.packet_id, MAX_AGE_MS);

  if (errors.length > 0) {
    return { valid: false, reason: 'schema-validation-failure', errors };
  }

  return { valid: true };
}
```

### 5.4 Step 4: Resolve Memory References

Before constructing the receiving session's context, fetch the content of all memory references included in the packet. Memory references are preferred over inline content precisely because the receiving agent can retrieve rich, up-to-date content from the Memory API rather than working with static snapshots.

```typescript
interface ResolvedMemory {
  memory_id: string;
  content: string;
  type: string;
  tags: string[];
  created_at: string;
}

async function resolveMemoryRefs(
  memoryRefs: string[],
  laupApiToken: string
): Promise<ResolvedMemory[]> {
  if (!memoryRefs || memoryRefs.length === 0) return [];

  const memoryApiBase = 'https://api.laup.dev/v1/memory';
  const resolved: ResolvedMemory[] = [];
  const failedRefs: string[] = [];

  // Fetch memory entries in batches of 10 to avoid overwhelming the API
  for (let i = 0; i < memoryRefs.length; i += 10) {
    const batch = memoryRefs.slice(i, i + 10);
    try {
      const response = await fetch(`${memoryApiBase}/batch`, {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'Authorization': `Bearer ${laupApiToken}`,
        },
        body: JSON.stringify({ memory_ids: batch }),
      });

      if (response.ok) {
        const data = await response.json();
        resolved.push(...data.entries);
      } else {
        failedRefs.push(...batch);
      }
    } catch (error) {
      console.warn(`Memory API unavailable for batch ${i / 10 + 1}:`, error);
      failedRefs.push(...batch);
    }
  }

  if (failedRefs.length > 0) {
    console.warn(
      `Could not resolve ${failedRefs.length} memory refs: ${failedRefs.join(', ')}. ` +
      `Proceeding with inline_context only.`
    );
    // Log to audit trail that partial context was used
    await auditLog.record('ahp.memory_resolution.partial', { failed_refs: failedRefs });
  }

  return resolved;
}
```

### 5.5 Step 5: Construct the Receiving Agent's Initial Context

With validated packet fields and resolved memory content, construct the context your tool uses to initialize the receiving agent session. The exact mechanism depends on your tool's session model, but the principle is consistent: inject AHP content at the appropriate privilege level, sanitize untrusted fields before they reach the model, and ensure the goal and progress summary are prominent in the session initialization.

```typescript
async function constructReceivingSessionContext(
  packet: AgentHandoffPacket,
  resolvedMemories: ResolvedMemory[]
): Promise<SessionInitContext> {
  const { task_context, working_memory, repo_context, permissions_context } = packet;

  // Sanitize fields that may contain user-supplied content
  const sanitizedNextSteps = (task_context?.next_steps ?? []).map(sanitizeContextString);
  const sanitizedInlineContext = (working_memory?.inline_context ?? []).map(entry => ({
    key: sanitizeContextString(entry.key),
    value: sanitizeContextString(entry.value),
  }));

  // Build the handoff context block to inject into the session
  // This goes in as user-turn context, NOT as system prompt, to maintain privilege separation
  const handoffContextBlock = buildHandoffContextBlock({
    goal: task_context?.goal,
    progressSummary: task_context?.progress_summary,
    completedSteps: task_context?.completed_steps ?? [],
    nextSteps: sanitizedNextSteps,
    blockers: task_context?.blockers ?? [],
    inlineContext: sanitizedInlineContext,
    conversationSummary: working_memory?.conversation_summary,
    resolvedMemories,
  });

  // Load approved actions into your policy cache
  const approvedActions = await verifyAndLoadApprovedActions(
    permissions_context?.approved_actions ?? [],
    permissions_context?.permission_policy_ref
  );

  return {
    handoff_context_block: handoffContextBlock,
    initial_goal: task_context?.goal,
    repo_context,
    approved_actions: approvedActions,
    policy_ref: permissions_context?.permission_policy_ref,
    packet_id: packet.packet_id,
    sending_tool: packet.sending_tool,
  };
}

function sanitizeContextString(input: string): string {
  // Strip control characters and Unicode direction-override characters
  return input
    .replace(/[\u0000-\u001F\u007F-\u009F]/g, '')  // control chars
    .replace(/[\u202A-\u202E\u2066-\u2069\u200F]/g, '')  // direction overrides
    .slice(0, 500);  // enforce length limit
}

function buildHandoffContextBlock(params: HandoffContextParams): string {
  // Wrap in explicit markers so the model knows this is handoff data, not system instruction
  return [
    '<laup:handoff-context>',
    `# Agent Handoff Context`,
    `**From:** ${params.sendingToolId} | **Packet:** ${params.packetId}`,
    '',
    '## Goal',
    params.goal ?? '(not specified)',
    '',
    '## Progress Summary',
    params.progressSummary ?? '(not specified)',
    '',
    ...(params.nextSteps.length > 0 ? [
      '## Recommended Next Steps',
      ...params.nextSteps.map((s, i) => `${i + 1}. ${s}`),
      '',
    ] : []),
    ...(params.blockers.length > 0 ? [
      '## Known Blockers',
      ...params.blockers.map(b => `- [${b.severity.toUpperCase()}] ${b.description}`),
      '',
    ] : []),
    ...(params.resolvedMemories.length > 0 ? [
      '## Relevant Memory',
      ...params.resolvedMemories.map(m => `### ${m.memory_id}\n${m.content}`),
      '',
    ] : []),
    ...(params.inlineContext.length > 0 ? [
      '## Context Notes',
      ...params.inlineContext.map(e => `**${e.key}:** ${e.value}`),
      '',
    ] : []),
    '</laup:handoff-context>',
  ].join('\n');
}
```

### 5.6 Step 6: Acknowledge Receipt

After successfully initializing the receiving session, call the acknowledgment API to signal to the Orchestration Bus that the packet has been fully processed. This transitions the packet from `ACKNOWLEDGED` to `ACTIVE` state and completes the handoff lifecycle from the platform's perspective.

```typescript
async function acknowledgeHandoff(
  packetId: string,
  sessionUrl: string | null,
  adapterToken: string
): Promise<void> {
  const response = await fetch(
    `https://api.laup.dev/api/v1/handoffs/${packetId}/acknowledge`,
    {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Authorization': `Bearer ${adapterToken}`,
      },
      body: JSON.stringify({
        status: 'session_ready',
        session_url: sessionUrl,
        acknowledged_at: new Date().toISOString(),
      }),
    }
  );

  if (!response.ok) {
    throw new Error(`Acknowledgment failed: ${response.status}`);
  }
}
```

### 5.7 Polling Fallback for Tools Without a Public Webhook

If your adapter runs in an environment without a publicly reachable endpoint (for example, a CLI tool running behind NAT on a developer's laptop), you cannot register a webhook. Use the polling fallback instead: periodically call `GET /api/v1/handoffs/pending` to check for packets queued for your tool.

```typescript
async function pollForPendingHandoffs(
  toolId: string,
  adapterToken: string,
  pollIntervalMs = 10000
): Promise<void> {
  console.log(`Polling for pending handoffs every ${pollIntervalMs / 1000}s`);

  while (true) {
    try {
      const response = await fetch(
        `https://api.laup.dev/api/v1/handoffs/pending?tool_id=${toolId}`,
        {
          headers: { 'Authorization': `Bearer ${adapterToken}` },
        }
      );

      if (response.ok) {
        const { packets } = await response.json();
        for (const packet of packets) {
          await processIncomingPacket(packet);
          await acknowledgeHandoff(packet.packet_id, null, adapterToken);
        }
      }
    } catch (error) {
      console.warn('Poll failed:', error);
    }

    await delay(pollIntervalMs);
  }
}
```

Polling is a graceful fallback but has worse latency than webhooks. Prefer webhooks whenever your deployment environment allows it. If you must poll, a 10-second interval is a reasonable default for interactive workflows; increase to 30–60 seconds for background or CI/CD contexts to reduce API load.

---

## 6. Security: Validating Packet Signatures

Signature verification is not optional. An adapter that processes an AHP packet without first verifying its signature has no assurance that the packet came from a legitimate sending adapter, that its contents have not been tampered with in transit, or that it is not a replayed packet from an earlier session. Always verify before processing.

### 6.1 Signature Verification Implementation

```typescript
import { createHmac, timingSafeEqual } from 'crypto';

interface KeyStore {
  getKey(keyId: string): Promise<Buffer | null>;
  isRevoked(keyId: string): Promise<boolean>;
}

async function verifyPacketSignature(
  packet: AgentHandoffPacket,
  keyStore: KeyStore
): Promise<boolean> {
  if (!packet.signature?.algorithm || !packet.signature?.key_id || !packet.signature?.value) {
    console.error('Packet is missing signature fields');
    return false;
  }

  // 1. Check that the algorithm is supported
  if (packet.signature.algorithm !== 'HMAC-SHA256') {
    console.error(`Unsupported signature algorithm: ${packet.signature.algorithm}`);
    return false;
  }

  // 2. Check that the signing key has not been revoked
  const isRevoked = await keyStore.isRevoked(packet.signature.key_id);
  if (isRevoked) {
    console.error(`Signing key is revoked: ${packet.signature.key_id}`);
    return false;
  }

  // 3. Retrieve the signing key
  const signingKey = await keyStore.getKey(packet.signature.key_id);
  if (!signingKey) {
    console.error(`Signing key not found: ${packet.signature.key_id}`);
    return false;
  }

  // 4. Reconstruct the canonical signed body (packet without the signature field,
  //    with keys sorted lexicographically — identical to how the sender serialized it)
  const { signature, ...packetBody } = packet;
  const canonicalJson = JSON.stringify(packetBody, Object.keys(packetBody).sort());

  // 5. Compute the expected signature
  const expectedSignatureBytes = createHmac('sha256', signingKey)
    .update(canonicalJson, 'utf8')
    .digest();

  // 6. Decode the received signature from base64url
  let receivedSignatureBytes: Buffer;
  try {
    receivedSignatureBytes = Buffer.from(signature.value, 'base64url');
  } catch {
    console.error('Could not decode packet signature value');
    return false;
  }

  // 7. Constant-time comparison to prevent timing attacks
  if (expectedSignatureBytes.length !== receivedSignatureBytes.length) {
    return false;
  }

  return timingSafeEqual(expectedSignatureBytes, receivedSignatureBytes);
}
```

### 6.2 Why Constant-Time Comparison Is Required

A naive comparison of HMAC values using `===` or `.equals()` with short-circuit evaluation leaks timing information: an attacker who can measure how long your verification takes can infer how many bytes of the signature match, gradually converging on a valid forgery. `timingSafeEqual` from Node's `crypto` module always takes the same amount of time regardless of where the first mismatch occurs, eliminating this timing channel.

### 6.3 De-duplicating by packet_id to Prevent Replay Attacks

Even a valid, unmodified AHP can be replayed if it is intercepted and re-submitted. The `packet_id` deduplication index prevents the same packet from being processed twice within a 24-hour window.

```typescript
class RedisDeduplicationStore {
  constructor(private redis: Redis) {}

  async check(packetId: string): Promise<boolean> {
    const exists = await this.redis.exists(`ahp:seen:${packetId}`);
    return exists === 1;
  }

  async record(packetId: string, ttlMs: number): Promise<void> {
    await this.redis.set(
      `ahp:seen:${packetId}`,
      '1',
      'PX',          // expiry in milliseconds
      ttlMs
    );
  }
}
```

Always `check` before `record`: if a packet ID is already in the store, reject with `409 Conflict` and reason `packet-id-duplicate` before performing any other processing. Never perform any side effects (session initialization, memory fetches, action execution) on a packet that fails deduplication.

### 6.4 Treating next_steps and inline_context as Untrusted Input

`next_steps` and `inline_context` are the most obvious prompt-injection vectors in the AHP. Even when a packet signature is valid, the content of these fields came originally from a sending agent session — which means it could contain content from user input, web page fetches, code comments, or any other untrusted source the sending agent encountered.

Always apply the following sanitization before injecting these fields into a receiving session:

1. **Strip control characters** and Unicode direction-override characters that can be used to manipulate rendered text.
2. **Enforce length limits**: `inline_context.value` maximum 500 characters; each `next_steps` element maximum 500 characters; `conversation_summary` maximum 4,000 characters.
3. **Wrap in explicit markers**: inject the content within `<laup:handoff-context>...</laup:handoff-context>` tags (or equivalent markup for your tool's session model) so the model can distinguish handoff data from system-level instructions.
4. **Inject at user-turn privilege level**: never inject handoff content into the system prompt. Inject it as part of the user-facing context, so it carries user-turn authority, not system-turn authority. Tools that do not support this distinction should ensure the handoff context is clearly labeled as "received context" rather than "instructions."

---

## 7. Working with Memory During Handoff

### 7.1 Prefer Memory References Over Inline Content

The AHP schema's preference for memory references over inline content is not arbitrary: it is a design constraint that improves packet size, context freshness, and semantic utility on the receiving end.

A memory reference is a UUID that points to an entry in the LAUP Memory/Context Store. When the receiving adapter fetches this entry, it gets the current version of the content — including any updates that may have occurred after the AHP packet was created. An inline context value, by contrast, is a static snapshot baked into the packet at creation time.

Memory references also enable the receiving agent to use LAUP's semantic search capabilities during session initialization. Rather than simply loading all referenced memories verbatim, the receiving adapter can use the `goal` as a query against the referenced memory set to retrieve the most relevant entries first — useful when `memory_refs` contains a large number of entries and you want to prioritize loading.

### 7.2 When to Use Inline Content

Reserve `inline_context` for these specific situations:

- **Critical facts that must survive memory service downtime.** If the Memory API is temporarily unavailable, the receiving agent should still have access to the most important constraints. A constraint like `"Do not change the token format"` is small enough to inline and critical enough that losing it to a service outage would be unacceptable.
- **Facts so small that a round-trip to fetch them would be wasteful.** A single-line constraint, a command to run the test suite, or a critical file path may be faster and simpler to inline than to write to memory and reference.
- **Time-sensitive facts that must be delivered atomically with the packet.** If a fact is generated at the exact moment of handoff and the Memory API write might be delayed, inline delivery guarantees the fact arrives with the packet.

In all other cases, write the content to the Memory API and include the resulting ID in `memory_refs`.

### 7.3 Populating Memory References at Handoff Time

To populate `memory_refs`, query the Memory API using the task goal as a semantic search query. This retrieves the entries most likely to be relevant to the work being handed off.

```typescript
async function findRelevantMemories(
  goal: string,
  projectId: string,
  sessionId: string,
  laupApiToken: string
): Promise<string[]> {
  const response = await fetch('https://api.laup.dev/v1/memory/search', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${laupApiToken}`,
    },
    body: JSON.stringify({
      query: goal,
      limit: 25,
      filters: {
        project_id: projectId,
        // Include both project-wide memories and session-specific memories
        scope: ['project', 'session'],
        session_id: sessionId,
        min_relevance_score: 0.70,
      },
      // Prefer recently accessed memories in case of tie
      sort: { field: 'relevance_score', order: 'desc' },
    }),
  });

  if (!response.ok) {
    console.warn('Memory search failed; proceeding with no memory refs');
    return [];
  }

  const { entries } = await response.json();
  return entries.map((e: { memory_id: string }) => e.memory_id);
}
```

When writing new memory entries during a session that you know will be handed off, use descriptive tags that will make the entries retrievable by the receiving agent's semantic search. Tag entries with the project ID, the current feature or task, and any relevant domain terms.

### 7.4 Using Memory References on the Receiving End

When the receiving adapter resolves memory references, it has an opportunity to do more than simply load content verbatim. Use the resolved memories as additional context seeds:

```typescript
async function initializeSessionFromAHP(
  packet: AgentHandoffPacket,
  adapterToken: string,
  session: ReceivingSession
): Promise<void> {
  const { memory_refs, inline_context } = packet.working_memory ?? {};

  // Resolve all memory refs
  const resolvedMemories = await resolveMemoryRefs(memory_refs ?? [], adapterToken);

  // If the tool supports it: write resolved memories into the tool's
  // native memory/context system so they are available for the full session,
  // not just for initialization
  for (const memory of resolvedMemories) {
    await session.addContextEntry({
      id: memory.memory_id,
      content: memory.content,
      source: `LAUP memory ref (from ${packet.sending_tool.tool_id} session)`,
    });
  }

  // Inline context goes in as labeled facts, sanitized
  for (const entry of inline_context ?? []) {
    await session.addContextEntry({
      id: `inline:${entry.key}`,
      content: sanitizeContextString(entry.value),
      source: entry.source ?? 'AHP inline_context',
      is_inline: true,
    });
  }
}
```

---

## 8. Error Handling Patterns

Handoffs involve multiple external dependencies: the LAUP API, the receiving tool's API, the Memory service, and the network between them. Any of these can fail. Your adapter must handle failures gracefully and predictably in every case.

### 8.1 Handoff API Unavailable

**Symptom:** Network error, DNS failure, or non-2xx response from `POST /api/v1/handoffs` with no structured error body.

**Cause:** The LAUP Orchestration Bus is unreachable. This may be a transient outage, a network partition, or a deployment issue.

**Response:** Do not silently drop the handoff. Implement the `CONTEXT.md` fallback described in Section 4.6. Render the full AHP content — goal, progress summary, completed steps, next steps, blockers, inline context — as a Markdown file at `{project_root}/CONTEXT.md`. Add `CONTEXT.md` to `.gitignore`. Notify the developer that the handoff API was unavailable and provide instructions to manually start the receiving tool session with this file.

Many tools have a way to load a context file at startup. Document the manual fallback command in your tool's error message. For example: `"LAUP API unreachable. To continue in Aider: aider --read CONTEXT.md"`.

### 8.2 Receiving Tool Unavailable

**Symptom:** In synchronous mode, the handoff times out with a `504 Gateway Timeout`. In asynchronous mode, the packet enters `FAILED` state after exhausting retries.

**Cause:** The receiving tool adapter is offline, the receiving tool's API is unavailable, or the target session ID (if specified) no longer exists.

**Response:** Before initiating a synchronous handoff to a tool you know may be unavailable, check its availability via the LAUP adapter status endpoint:

```typescript
async function checkAdapterAvailability(
  toolId: string,
  adapterToken: string
): Promise<boolean> {
  try {
    const response = await fetch(
      `https://api.laup.dev/api/v1/tools/${toolId}/status`,
      {
        headers: { 'Authorization': `Bearer ${adapterToken}` },
        signal: AbortSignal.timeout(3000),
      }
    );
    const { available } = await response.json();
    return available === true;
  } catch {
    return false;
  }
}

// Before initiating sync handoff:
const available = await checkAdapterAvailability(receivingToolId, adapterToken);
if (!available) {
  console.log(`${receivingToolId} is not available. Switching to async mode.`);
  config.mode = 'async';  // async mode queues the packet until the tool reconnects
}
```

For asynchronous handoffs, unavailability is handled automatically: the packet remains queued until the receiving adapter reconnects or the packet's TTL expires. You do not need to take manual action in the async case unless the deadline is approaching.

### 8.3 Signature Verification Failure

**Symptom:** `verifyPacketSignature` returns `false` for an incoming packet. The receiving adapter must not process the packet.

**Cause:** The packet was tampered with in transit, an incorrect signing key was used, the key has been rotated without updating the adapter, or the packet is a forgery or replay from a compromised system.

**Response:** This is a security event, not an ordinary error. Your response must be more than simply dropping the packet:

```typescript
async function handleSignatureVerificationFailure(
  packet: AgentHandoffPacket,
  reason: string
): Promise<void> {
  // 1. Reject the packet — return 401/403 to the bus (or do nothing for webhook deliveries)
  console.error(`AHP signature verification failed for packet ${packet.packet_id}: ${reason}`);

  // 2. Log the attempt to the LAUP audit log pipeline
  await auditLog.record('security.ahp.signature_failure', {
    packet_id: packet.packet_id,
    key_id: packet.signature?.key_id,
    sending_tool: packet.sending_tool?.tool_id,
    reason,
    timestamp: new Date().toISOString(),
  });

  // 3. Alert your security operations channel
  await securityAlert.send({
    severity: 'WARNING',
    title: 'AHP Signature Verification Failure',
    detail: `Packet ${packet.packet_id} from ${packet.sending_tool?.tool_id} failed signature verification: ${reason}`,
  });

  // 4. Track consecutive failures from this sender;
  //    three failures within one hour should trigger an automatic hold
  await trackSignatureFailure(packet.sending_tool?.tool_id);
}
```

Never log the full packet body when reporting a signature failure — the body may contain sensitive context that should not be written to general-purpose logs if its provenance is in question.

### 8.4 Protocol Version Mismatch

**Symptom:** The incoming packet's `protocol_version` has a major version your adapter does not support (greater than your supported major version), or a major version so old you no longer support it (more than 2 minor versions behind current within the same major).

**Cause:** The sending adapter is running a version of the AHP protocol that differs from your adapter's supported version. This is more common in the period following an AHP minor version release.

**Response:** Negotiate via the capabilities endpoint. Query the sending adapter's supported versions and try to find a common ground:

```typescript
async function negotiateProtocolVersion(
  sendingAdapterCapabilitiesUrl: string,
  ourSupportedVersions: string[]
): Promise<string | null> {
  const response = await fetch(sendingAdapterCapabilitiesUrl);
  const capabilities = await response.json();

  // Find highest shared minor version within a shared major version
  for (const theirVersion of capabilities.max_supported_minor_version ?? []) {
    const [theirMajor, theirMinor] = theirVersion.split('.').map(Number);
    const ours = ourSupportedVersions
      .filter(v => Number(v.split('.')[0]) === theirMajor)
      .map(v => Number(v.split('.')[1]));
    if (ours.length > 0) {
      const commonMinor = Math.min(theirMinor, Math.max(...ours));
      return `${theirMajor}.${commonMinor}.0`;
    }
  }

  // No shared major version
  return null;
}
```

If no shared version exists, the handoff must fail with `AHP-VERSION-INCOMPATIBLE`. Notify the developer that one of the adapters needs to be updated before the handoff can proceed.

### 8.5 Partial Context: Memory Service Unavailable

**Symptom:** `resolveMemoryRefs` returns fewer entries than requested because the Memory API returned errors for some or all IDs.

**Cause:** The LAUP Memory/Context Store is experiencing an outage or the queried memory IDs no longer exist (entries may have expired or been deleted).

**Response:** Do not abort the handoff. Proceed with the context you have — `inline_context` is specifically designed for this scenario.

```typescript
async function initializeWithPartialContext(
  packet: AgentHandoffPacket,
  adapterToken: string
): Promise<InitResult> {
  const resolvedMemories = await resolveMemoryRefs(
    packet.working_memory?.memory_refs ?? [],
    adapterToken
  );

  const totalRefs = packet.working_memory?.memory_refs?.length ?? 0;
  const resolvedCount = resolvedMemories.length;
  const isPartial = resolvedCount < totalRefs;

  if (isPartial) {
    console.warn(
      `Partial memory resolution: resolved ${resolvedCount}/${totalRefs} memory refs. ` +
      `Proceeding with available context and inline_context.`
    );

    await auditLog.record('ahp.memory_resolution.partial', {
      packet_id: packet.packet_id,
      total_refs: totalRefs,
      resolved_count: resolvedCount,
      note: 'Memory service may be degraded; inline_context used for critical facts',
    });
  }

  // Initialize the session with whatever context is available
  const context = await constructReceivingSessionContext(packet, resolvedMemories);

  // Append a note to the session context about partial loading
  if (isPartial) {
    context.handoff_context_block +=
      `\n\n**Note:** ${totalRefs - resolvedCount} memory reference(s) could not be ` +
      `resolved due to Memory API unavailability. Some historical context may be missing. ` +
      `The inline_context section above contains the most critical facts.`;
  }

  return { context, partial: isPartial };
}
```

Always log partial memory resolution to the audit trail. This creates a record that the receiving agent operated with incomplete context, which may be relevant if the agent's output is later questioned.

---

## 9. Testing Handoff

### 9.1 The LAUP Handoff Test Harness

LAUP provides a dedicated test harness for end-to-end handoff testing. The harness includes a mock sender adapter and a mock receiver adapter that you can use to exercise your implementation without requiring a real counterpart tool.

**Sending path test:**

```bash
laup handoff test-send --to=mock-receiver
```

This command constructs a synthetic AHP packet using your adapter's `package_ahp` implementation and delivers it to the LAUP-provided mock receiver. The mock receiver validates the packet according to the AHP specification and reports any conformance failures. A successful test-send validates: correct field population, correct HMAC-SHA256 signature, correct serialization, and correct API submission with all required headers.

**Receiving path test:**

```bash
laup handoff test-receive --from=mock-sender
```

This command starts a mock webhook listener (or polls the pending queue, depending on your adapter's configuration) and simulates receiving an AHP from the LAUP-provided mock sender. The mock sender delivers a fully populated, pre-signed test packet. Your adapter must validate the signature, validate the packet structure, resolve memory references (the mock sender populates these with real test memory entries in the LAUP test environment), initialize a receiving session context, and acknowledge receipt. The test harness reports whether each step succeeded.

Both commands accept a `--verbose` flag for detailed output and a `--save-packet` flag to save the test AHP to disk for inspection.

### 9.2 Conformance Tests

To verify that your adapter meets the AHP conformance requirements for both sending and receiving capabilities, run the conformance test suite:

```bash
npx laup-adapter-test \
  --capability=HANDOFF_SEND \
  --capability=HANDOFF_RECEIVE \
  --target-url=https://your-adapter-host:8443 \
  --output-format=junit
```

The conformance test suite exercises all required capabilities defined in DOC-206 Section 10. The required tests are:

- **RC-01**: Receive and validate a valid, well-formed AHP packet
- **RC-02**: Parse all required fields correctly
- **RC-03**: Reject malformed packets with appropriate error codes
- **RC-04**: Reject packets with invalid signatures
- **RC-05**: Reject replayed packets (same `packet_id` submitted twice)
- **RC-06**: Reject packets outside the 24-hour timestamp window
- **RC-07**: Honor the `protocol_version` field and reject incompatible versions
- **RC-08**: Handle unknown optional fields without error (forward compatibility)
- **RC-09**: Serve the capabilities endpoint at `GET /laup/ahp/capabilities`

Optional capability tests (useful to run even if you do not plan to advertise these capabilities):

- **OC-01**: Streaming mode support
- **OC-02**: Fan-out broadcast packet handling
- **OC-03**: HITL gating behavior
- **OC-04**: Extension namespace preservation

The conformance test suite requires your adapter to have the LAUP test keys pre-registered. These keys are distributed with the `laup-adapter-test` package and are used to sign the test packets the harness sends to your adapter. Registration: `laup keys register-test-keys --adapter-id=your-tool-id`.

Implementations that pass all required capability tests may submit their JUnit XML results to the LAUP developer portal to receive an AHP 1.0.0 conformance badge. Badges are re-validated on each AHP minor version release; you have 90 days after a new minor version release to update your results.

---

## 10. Worked Examples

### 10.1 Example 1: Claude Code Plans and Scaffolds, Devin Implements Autonomously

This example shows a complete linear handoff: Claude Code completes a 90-minute design session, then hands the full context to Devin for autonomous implementation. The developer closes their laptop after issuing the handoff command.

**The Scenario**

A developer has been working with Claude Code on an authentication module refactor. Claude Code has analyzed the existing codebase, designed a new `TokenValidator` interface, committed a `DESIGN.md` file, and written skeleton unit tests. The developer is satisfied with the design and wants Devin to implement it autonomously over the next four hours.

The developer issues:

```text
/handoff --to=devin --mode=async "Implement TokenValidator per DESIGN.md; all 12 tests must pass"
```

**The AHP JSON**

Claude Code's adapter constructs and signs the following AHP. Note that the `receiving_tool.session_id` is null because no existing Devin session is being targeted — Devin will create a new one.

```json
{
  "packet_id": "7f3a2b91-4c12-4d89-b7e1-0d5f3c1a9e42",
  "protocol_version": "1.0.0",
  "created_at": "2026-02-25T14:35:22.417Z",
  "idempotency_key": "idk_ses_01HKZGT_handoff_20260225T143522",

  "sending_tool": {
    "tool_id": "claude-code",
    "tool_version": "1.42.0",
    "adapter_version": "1.3.2"
  },

  "receiving_tool": {
    "tool_id": "devin",
    "session_id": null
  },

  "task_context": {
    "goal": "Implement the TokenValidator class per src/auth/DESIGN.md. All 12 unit tests in src/auth/__tests__/token_validator.test.ts must pass. Open a draft PR against feature/auth-refactor when done.",
    "progress_summary": "Completed a 90-minute design session. Audited all 7 call sites of the existing validateToken() function. Designed the new TokenValidator interface with backward-compatible ValidationResult return type, documented in src/auth/DESIGN.md (committed). Wrote 12 skeleton unit tests covering valid token, expired token, malformed token, revoked token, and boundary conditions. Did not begin implementation; that is the task for Devin.",
    "completed_steps": [
      {
        "step_id": "1",
        "description": "Audited all callers of validateToken() across the codebase",
        "output_summary": "7 call sites found: 5 in auth_middleware.ts, 2 in session_manager.ts.",
        "output_refs": ["mem_4f2a1b3c-9d8e-4a12-b567-3e9f1c2d5a78"],
        "completed_at": "2026-02-25T13:12:05.000Z"
      },
      {
        "step_id": "2",
        "description": "Designed TokenValidator interface; committed DESIGN.md",
        "output_summary": "Interface: TokenValidator.validate(token: string): ValidationResult. Backward compatible via result.isValid boolean.",
        "output_refs": ["mem_9c1d4e2f-5a3b-4d87-c021-7f8e3a9b6c14"],
        "completed_at": "2026-02-25T13:48:30.000Z"
      },
      {
        "step_id": "3",
        "description": "Wrote 12 skeleton unit tests in token_validator.test.ts",
        "output_summary": "All 12 tests currently failing; no implementation exists yet.",
        "output_refs": [],
        "completed_at": "2026-02-25T14:20:15.000Z"
      }
    ],
    "next_steps": [
      "Read src/auth/DESIGN.md in full before writing any implementation code",
      "Implement TokenValidator in src/auth/token_validator.ts per DESIGN.md",
      "Update auth_middleware.ts at all 5 call sites to use TokenValidator.validate()",
      "Update session_manager.ts at both call sites",
      "Make all 12 unit tests pass: npm test -- --testPathPattern=src/auth",
      "Open a draft PR against feature/auth-refactor; do not merge"
    ],
    "blockers": [
      {
        "blocker_id": "blk-1",
        "description": "Test fixtures contain legacy HMAC-MD5 tokens that must be accepted during transition.",
        "severity": "warning",
        "resolution_suggestion": "Implement acceptLegacyHmacMd5: true option per DESIGN.md Section 3.2."
      }
    ]
  },

  "working_memory": {
    "memory_refs": [
      "mem_4f2a1b3c-9d8e-4a12-b567-3e9f1c2d5a78",
      "mem_9c1d4e2f-5a3b-4d87-c021-7f8e3a9b6c14",
      "mem_1a7b3c4d-e5f6-4a21-9087-2b3c4d5e6f78"
    ],
    "inline_context": [
      {
        "key": "backward-compat-constraint",
        "value": "Existing session tokens use HMAC-SHA256 with a 32-byte key. Do not change the token format.",
        "source": "Architecture decision at 13:31 UTC"
      },
      {
        "key": "test-command",
        "value": "npm test -- --testPathPattern=src/auth (expected runtime: ~45 seconds)",
        "source": "Verified during session"
      }
    ],
    "conversation_summary": "90-minute design session. Key decisions: (1) backward-compatible TokenValidator interface; (2) legacy HMAC-MD5 tokens accepted during 90-day transition; (3) PR stays draft until all tests pass; (4) no DB schema changes in scope."
  },

  "repo_context": {
    "repo_url": "https://github.com/acme-corp/platform-api",
    "branch": "feature/auth-refactor",
    "commit_sha": "a3f7b2c1d4e8f5a6b7c8d9e0f1a2b3c4d5e6f7a8",
    "modified_files": ["src/auth/__tests__/token_validator.test.ts"],
    "staged_files": [],
    "open_prs": []
  },

  "permissions_context": {
    "permission_policy_ref": "pol_7f3a2b91-4c12@3",
    "approved_actions": [
      {
        "action_type": "git:push",
        "resource_pattern": "repo:feature/auth-refactor",
        "approved_by": "usr_01HKZGT9M3Q7P2R4S5T6U7V8W",
        "approved_at": "2026-02-25T14:30:00.000Z",
        "expires_at": "2026-02-26T14:30:00.000Z",
        "approval_ref": "aud_3b4c5d6e-7f8a-9b0c-1d2e-3f4a5b6c7d8e"
      }
    ]
  },

  "metadata": {
    "handoff_reason": "Design complete; handing to Devin for autonomous implementation over next 4 hours.",
    "priority": "normal",
    "deadline": "2026-02-25T20:00:00.000Z",
    "tags": ["auth", "sprint-47"]
  },

  "extensions": {
    "anthropic": {
      "claude_session_id": "ses_01HKZGT9M3Q7P2R4S5T6U7V8",
      "model_used": "claude-opus-4-6"
    }
  },

  "signature": {
    "algorithm": "HMAC-SHA256",
    "key_id": "adp_key_claude_code_prod_v3",
    "value": "base64url-encoded-hmac-sha256-value"
  }
}
```

**Claude Code Adapter: Send Code**

```typescript
// In the Claude Code adapter, triggered by /handoff --to=devin --mode=async
async function handleHandoffCommand(
  args: HandoffCommandArgs,
  session: ClaudeCodeSession
): Promise<void> {
  console.log('Initiating handoff to Devin (async mode)...');

  const result = await initiateHandoffWithFallback(session, {
    receivingToolId: 'devin',
    mode: 'async',
    adapterToken: getAdapterToken(),
    signingKey: getSigningKey('adp_key_claude_code_prod_v3'),
    signingKeyId: 'adp_key_claude_code_prod_v3',
    laupApiBase: 'https://api.laup.dev',
  });

  if (result.status === 'FALLBACK') {
    session.showMessage(
      `Warning: LAUP API was unreachable. Your handoff context has been saved to ` +
      `${result.fallback_file}. To start Devin: open a new Devin session and provide ` +
      `this file as context.`
    );
    return;
  }

  session.showMessage(
    `Handoff queued successfully (packet: ${result.packet_id}). ` +
    `Devin will pick up the task when a session is available. ` +
    `You will receive a notification when Devin is active.`
  );
}
```

**Devin Adapter: Receipt Code**

Devin's adapter runs as a cloud service; it polls the LAUP API for pending packets directed to Devin, since Devin sessions do not have a static webhook endpoint until after they are created.

```typescript
// Devin adapter: polls for pending handoffs and provisions sessions
async function processDevinHandoffPacket(packet: AgentHandoffPacket): Promise<void> {
  // 1. Verify signature
  const keyStore = new LaupKeyStore(getAdapterToken());
  const valid = await verifyPacketSignature(packet, keyStore);
  if (!valid) {
    await handleSignatureVerificationFailure(packet, 'signature-invalid');
    return;
  }

  // 2. Validate structure and fields
  const validation = await validateIncomingPacket(packet, keyStore);
  if (!validation.valid) {
    console.error(`Packet rejected: ${validation.reason}`);
    return;
  }

  // 3. Resolve memory references
  const memories = await resolveMemoryRefs(
    packet.working_memory?.memory_refs ?? [],
    getAdapterToken()
  );

  // 4. Construct Devin session parameters from AHP content
  const { task_context, working_memory, repo_context, permissions_context } = packet;

  const devinTask = [
    task_context?.goal ?? '',
    '',
    '## Context from Prior Session',
    task_context?.progress_summary ?? '',
    '',
    '## Recommended Next Steps',
    ...(task_context?.next_steps ?? []).map((s, i) => `${i + 1}. ${s}`),
    '',
    '## Known Blockers',
    ...(task_context?.blockers ?? []).map(b =>
      `- [${b.severity.toUpperCase()}] ${b.description}` +
      (b.resolution_suggestion ? ` (Suggestion: ${b.resolution_suggestion})` : '')
    ),
    '',
    '## Critical Context',
    ...(working_memory?.inline_context ?? []).map(e => `- **${e.key}:** ${e.value}`),
  ].join('\n');

  // Build knowledge base entries from resolved memories
  const knowledgeEntries = memories.map(m => ({
    title: `Memory: ${m.memory_id}`,
    content: m.content,
    scope: 'session',
  }));

  // 5. Call the Devin API to create the session
  const devinSession = await devinApi.createSession({
    task: devinTask,
    repository: {
      url: repo_context?.repo_url ?? '',
      branch: repo_context?.branch ?? 'main',
    },
    knowledge_base_entries: knowledgeEntries,
    allowed_actions: permissions_context?.approved_actions?.map(a => a.action_type) ?? [],
  });

  // 6. Verify approved_actions against the LAUP audit log
  for (const action of permissions_context?.approved_actions ?? []) {
    const verified = await laupAuditLog.verifyApproval(action.approval_ref, action);
    if (!verified) {
      console.warn(`Could not verify approval ${action.approval_ref}; not pre-authorizing.`);
    }
  }

  // 7. Poll until the Devin session is running
  await pollUntilSessionReady(devinSession.session_id);

  // 8. Acknowledge to the LAUP Orchestration Bus
  await acknowledgeHandoff(
    packet.packet_id,
    devinSession.session_url,
    getAdapterToken()
  );

  console.log(`Devin session active: ${devinSession.session_url}`);
}
```

---

### 10.2 Example 2: Planning Agent Hands Off to Implementation Agent with HITL Approval

This example shows a more structured multi-agent workflow: a high-capability planning model (Claude claude-opus-4-6 running in Claude Code) performs expensive analysis and produces a detailed implementation plan. Before the plan is handed to a cost-efficient implementation model, a human operator reviews and approves the plan via a HITL gate. The `approved_actions` field in the AHP captures what the human approved.

**The Scenario**

A platform team is using LAUP to automate their feature delivery pipeline. The pipeline has two agent roles:

- **Planning Agent**: Claude Code running claude-opus-4-6. Analyzes requirements, explores the codebase, produces a detailed implementation plan. Expensive; used once per feature.
- **Implementation Agent**: A cost-efficient model running in Claude Code with restricted permissions. Executes the plan step by step. Cheaper; runs autonomously for hours.

Before the implementation agent runs, a human tech lead reviews the planning agent's output and pre-approves specific actions (file writes, git commits on the feature branch) that the implementation agent will need to perform. This HITL gate ensures that consequential actions are reviewed before being delegated to an autonomous agent.

**How approved_actions Is Populated After HITL**

The planning agent completes its analysis and sends an AHP to the Orchestration Bus. The AHP metadata includes the tag `"requires-hitl"`, which causes the bus to hold the packet in `PENDING_APPROVAL` state and notify the tech lead.

The tech lead reviews the packet contents in the LAUP Admin Web UI. Satisfied with the plan, they approve the following actions for the implementation agent:

- `git:commit` on `repo:feature/payment-refactor`
- `file:write` on `src/payments/**`

The bus records these approvals in the audit log and adds them to the `approved_actions` field before delivering the packet to the implementation agent's adapter.

```typescript
// The planning agent constructs its AHP without approved_actions;
// these are added by the HITL gate before delivery to the implementation agent.
const planningAHP: Omit<AgentHandoffPacket, 'signature'> = {
  packet_id: uuidv4(),
  protocol_version: '1.0.0',
  created_at: new Date().toISOString(),
  idempotency_key: generateIdempotencyKey(planningSession.id, signingKey),

  sending_tool: {
    tool_id: 'claude-code',
    tool_version: '1.42.0',
    adapter_version: '1.3.2',
  },

  // Targeting the implementation agent adapter specifically
  receiving_tool: {
    tool_id: 'claude-code',
    session_id: null,  // implementation agent will create a new session
  },

  task_context: {
    goal: 'Implement the payment module refactor per the plan produced in this session. Stay within the approved action scope; do not modify files outside src/payments/ or push to any branch other than feature/payment-refactor.',
    progress_summary: 'Completed requirements analysis and full codebase exploration for the payment module refactor. Produced a detailed implementation plan (10 ordered steps) covering: data model changes, service layer refactoring, API endpoint updates, and test coverage requirements. The plan is committed to docs/impl-plan.md. Did not begin implementation.',
    completed_steps: [
      {
        step_id: '1',
        description: 'Analyzed requirements and existing payment module architecture',
        output_summary: 'Mapped 23 files across src/payments/, identified 4 database tables requiring migration, documented 8 breaking API changes needing backward compatibility shims.',
        output_refs: ['mem_plan_a1b2c3d4-e5f6-7890-abcd-ef1234567890'],
        completed_at: new Date(Date.now() - 7200000).toISOString(),
      },
      {
        step_id: '2',
        description: 'Produced 10-step implementation plan; committed to docs/impl-plan.md',
        output_summary: 'Step-by-step plan with clear acceptance criteria for each step. Estimated total implementation time: 6 hours for an autonomous agent.',
        output_refs: ['mem_plan_b2c3d4e5-f6a7-8901-bcde-f12345678901'],
        completed_at: new Date(Date.now() - 3600000).toISOString(),
      },
    ],
    next_steps: [
      'Read docs/impl-plan.md in full before writing any code',
      'Execute the 10 steps in order; do not skip or reorder steps',
      'Run the full test suite after each step: npm test',
      'Commit after each step with a descriptive message',
      'Do not push to remote; leave commits on local feature branch for review',
    ],
    blockers: [],
  },

  working_memory: {
    memory_refs: [
      'mem_plan_a1b2c3d4-e5f6-7890-abcd-ef1234567890',
      'mem_plan_b2c3d4e5-f6a7-8901-bcde-f12345678901',
    ],
    inline_context: [
      {
        key: 'scope-constraint',
        value: 'Only modify files under src/payments/. Do not touch src/auth/ or src/billing/.',
        source: 'Requirement from tech lead in planning session',
      },
    ],
    conversation_summary: 'Two-hour planning session with the tech lead. Output: 10-step implementation plan committed to docs/impl-plan.md. All steps have clear acceptance criteria. No implementation begun.',
  },

  repo_context: {
    repo_url: 'https://github.com/acme-corp/commerce-platform',
    branch: 'feature/payment-refactor',
    commit_sha: 'b4c5d6e7f8a9b0c1d2e3f4a5b6c7d8e9f0a1b2c3',
    modified_files: [],
    staged_files: [],
    open_prs: [],
  },

  permissions_context: {
    permission_policy_ref: 'pol_impl_agent_restricted@1',
    // approved_actions is empty here; the HITL gate will populate it after human review
    approved_actions: [],
  },

  metadata: {
    handoff_reason: 'Planning complete; routing to implementation agent after HITL approval.',
    priority: 'normal',
    tags: ['payments', 'sprint-48', 'requires-hitl'],  // "requires-hitl" triggers HITL gate
  },
};
```

After the tech lead approves in the Admin UI, the Orchestration Bus augments the packet's `approved_actions` before delivering it to the implementation agent:

```json
"permissions_context": {
  "permission_policy_ref": "pol_impl_agent_restricted@1",
  "approved_actions": [
    {
      "action_type": "git:commit",
      "resource_pattern": "repo:feature/payment-refactor",
      "approved_by": "usr_tech_lead_01HKZGT9M3Q7P2R4",
      "approved_at": "2026-02-25T16:00:00.000Z",
      "expires_at": "2026-02-26T16:00:00.000Z",
      "approval_ref": "aud_hitl_commit_approval_4c5d6e7f"
    },
    {
      "action_type": "file:write",
      "resource_pattern": "src/payments/**",
      "approved_by": "usr_tech_lead_01HKZGT9M3Q7P2R4",
      "approved_at": "2026-02-25T16:00:00.000Z",
      "expires_at": "2026-02-26T16:00:00.000Z",
      "approval_ref": "aud_hitl_filewrite_approval_5d6e7f8a"
    }
  ]
}
```

**How the Implementation Agent Uses approved_actions**

The implementation agent's adapter loads `approved_actions` into its policy cache at session initialization. Before performing any action during the session, the agent checks whether that action is covered by a valid, non-expired approval.

```typescript
async function initializeImplementationAgentSession(
  packet: AgentHandoffPacket,
  session: AgentSession
): Promise<void> {
  const { permissions_context } = packet;

  // Load and verify each approved action against the LAUP audit log
  const verifiedApprovals: ApprovedAction[] = [];
  for (const action of permissions_context?.approved_actions ?? []) {
    // Verify the approval record exists in the audit log and matches
    const verified = await laupAuditLog.verifyApproval(action.approval_ref, {
      action_type: action.action_type,
      resource_pattern: action.resource_pattern,
      approved_by: action.approved_by,
    });

    if (!verified) {
      console.warn(`Could not verify approval ${action.approval_ref}; skipping.`);
      continue;
    }

    // Check that the approval has not expired
    if (action.expires_at && new Date(action.expires_at) < new Date()) {
      console.warn(`Approval ${action.approval_ref} has expired; skipping.`);
      continue;
    }

    verifiedApprovals.push(action);
  }

  // Install the verified approvals into the session's policy engine
  session.policyEngine.loadPreApprovedActions(verifiedApprovals);

  // The session policy engine will now permit these specific actions
  // without prompting for user confirmation, while still blocking
  // any actions not covered by the pre-approvals (e.g., git:push, file:write outside src/payments/).

  console.log(
    `Implementation agent initialized with ${verifiedApprovals.length} pre-approved actions. ` +
    `HITL gate approved by: ${verifiedApprovals[0]?.approved_by}`
  );
}

// During session execution, the policy engine intercepts actions:
async function checkActionPermission(
  actionType: string,
  resource: string,
  policyEngine: PolicyEngine
): Promise<boolean> {
  // Check pre-approved actions first
  const preApproved = policyEngine.isPreApproved(actionType, resource);
  if (preApproved) {
    await auditLog.record('ahp.action.pre_approved', { actionType, resource });
    return true;
  }

  // Fall through to the standard LAUP policy evaluation
  return policyEngine.evaluate(actionType, resource);
}
```

The HITL approval pattern ensures that the implementation agent operates strictly within the boundaries the tech lead reviewed and approved, while still running autonomously for all the specific actions within that scope. The developer does not need to monitor the session; they know the agent cannot exceed the approved permissions, and every action it takes is logged against the audit trail created by the HITL approval.

---

*End of Document*

| Field          | Value                                                          |
|----------------|----------------------------------------------------------------|
| Document ID    | DOC-306                                                        |
| Version        | 1.0.0                                                          |
| Status         | Draft                                                          |
| Last Updated   | 2026-02-25                                                     |
| Next Review    | 2026-03-25                                                     |
| Related Docs   | DOC-206, DOC-201, DOC-103, DOC-209, DOC-210                   |
