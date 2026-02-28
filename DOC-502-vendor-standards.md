# DOC-502 — Tool Vendor Partnership & Integration Standards

**Document ID:** DOC-502
**Title:** Tool Vendor Partnership & Integration Standards
**Platform:** LLM Agent Unification Provider (LAUP)
**Status:** Approved
**Version:** 1.0.0
**Effective Date:** 2026-02-25
**Owner:** TWG-Adapters, Platform Steering Committee (PSC)
**Review Cycle:** Annual; mandatory re-review upon major Adapter SDK version release

**Related Documents:**

- DOC-202 — Configuration Hub Architecture
- DOC-203 — Skill Library Architecture
- DOC-205 — Permission Framework
- DOC-206 — Agent Handoff Protocol (AHP) Architecture
- DOC-302 — Tool Adapter Developer Guide
- DOC-501 — Governance Model
- DOC-503 — Instruction Schema Standard
- DOC-504 — Skill Schema Standard
- DOC-505 — Agent Handoff Standard

---

## Table of Contents

1. [Overview](#1-overview)
2. [Adapter Integration Standard](#2-adapter-integration-standard)
3. [Configuration File Format Compatibility](#3-configuration-file-format-compatibility)
4. [MCP Server Integration Standard](#4-mcp-server-integration-standard)
5. [Skill & Prompt Template Integration Standard](#5-skill--prompt-template-integration-standard)
6. [Agent Handoff Integration Standard](#6-agent-handoff-integration-standard)
7. [Observability & Telemetry Standard](#7-observability--telemetry-standard)
8. [Vendor Partnership Tiers](#8-vendor-partnership-tiers)
9. [Adapter Certification Process](#9-adapter-certification-process)
10. [Deprecation and Compatibility Commitments](#10-deprecation-and-compatibility-commitments)

---

## 1. Overview

### 1.1 Purpose and Scope

This document defines the technical and partnership standards that AI tool vendors must meet to be integrated into the LLM Agent Unification Provider (LAUP), and that any adapter author — whether employed by LAUP, a commercial vendor, or the open-source community — must satisfy to publish an adapter to the LAUP Adapter Registry.

LAUP unifies configuration, skills, memory and context management, permissions, agent handoff, MCP server registration, and cost observability across nine AI coding tools: Claude Code, GitHub Copilot, Gemini CLI, OpenCode, Cursor, Windsurf, Aider, Continue.dev, and Devin. Each tool has its own native configuration file format, skill surface, and capability set. The Adapter pattern is LAUP's architectural answer to this fragmentation: every tool is represented by an adapter — a well-defined software module that translates between a tool's native configuration format and LAUP's canonical internal representation.

This document governs:

- The technical requirements all adapters must satisfy regardless of tier
- The partnership tiers (Tier 1, Tier 2, Tier 3) that determine maintenance responsibility, marketplace visibility, and compliance obligations
- The process by which new adapters are reviewed, certified, and published
- LAUP's commitments to adapter authors regarding API stability, deprecation notice, and migration support

### 1.2 The Integration Problem LAUP Solves

Two structural hurdles motivate the entire adapter architecture.

The first is **configuration fragmentation**. Each of the nine supported tools stores its operating instructions in a different file format and schema. Claude Code uses a Markdown file named `CLAUDE.md`. GitHub Copilot uses `.github/copilot-instructions.md`. Gemini CLI uses `GEMINI.md`. OpenCode uses `opencode.md`. Cursor uses `.cursorrules` and `.cursor/rules/*.mdc` files. Windsurf uses `.windsurfrules`. Aider uses `.aider.conf.yml`, a YAML document with a richer structured schema than the Markdown-based tools. Continue.dev uses `.continue/config.json`. Devin is configured exclusively through a web UI. Without LAUP, a developer who wants a consistent system prompt, a shared code style guideline, or a common set of tool-use rules across even three of these tools must maintain three separate configuration files in three different formats. Changes must be applied redundantly. Drift is inevitable.

The second hurdle is **skill lock-in**. A "skill" in LAUP terminology is a portable unit of instruction: a named, versioned prompt template that can be rendered for a specific tool and injected into that tool's configuration. Without LAUP, a skill written for Cursor's MDC format cannot be used in Aider's YAML-based configuration without manual rewriting. The Adapter layer solves this by providing a `renderSkill` method that each adapter implements to translate a `PortableSkill` record into whatever format the target tool expects.

### 1.3 The Adapter Pattern

Every tool integration in LAUP is implemented as an adapter: a TypeScript module that lives in `packages/adapters/<tool-name>/` within the LAUP monorepo (for Tier 1 adapters) or in the vendor's own repository (for Tier 2 adapters). Each adapter must implement the `ToolAdapter<TConfig>` interface defined in `@laup/adapter-sdk`. The five methods of this interface — `read`, `write`, `watch`, `validate`, and `status` — are the only integration surface the LAUP Configuration Hub (DOC-202) and related subsystems use. No adapter may expose additional surface to the LAUP core runtime; all tool-specific behavior must be encapsulated within these five methods and the optional extension interfaces described in later sections of this document.

### 1.4 Governance

The LAUP Platform Steering Committee (PSC), described in DOC-501, retains final authority over the tier assignment of every adapter and over any changes to the standards defined in this document. The PSC has delegated day-to-day management of the adapter ecosystem to the **TWG-Adapters** working group. TWG-Adapters is a standing technical working group with the following responsibilities:

- Reviewing and approving Tier 2 adapter submissions
- Publishing and maintaining the LAUP Adapter SDK and its conformance test suite
- Maintaining the public Adapter Registry and marketplace metadata
- Issuing compatibility certification renewals
- Escalating security vulnerabilities in Tier 3 adapters to the PSC when the 30-day community resolution window expires

Any developer or vendor wishing to integrate a tool with LAUP should first read DOC-302 (Tool Adapter Developer Guide), which provides a hands-on walkthrough. This document (DOC-502) is the normative standard that DOC-302 is derived from. In the event of a conflict, DOC-502 takes precedence.

### 1.5 Partnership Tier Summary

LAUP organizes adapter authors and their adapters into three tiers. A detailed breakdown appears in Section 8; the summary here is sufficient for understanding the scope of requirements in Sections 2 through 7.

**Tier 1 adapters** are built-in adapters maintained directly by the LAUP core team. All nine currently supported tools — Claude Code, GitHub Copilot, Gemini CLI, OpenCode, Cursor, Windsurf, Aider, Continue.dev, and Devin — have Tier 1 adapters. Adding a new Tier 1 adapter or removing an existing one requires a PSC approval vote. Tier 1 adapters must implement all features in Sections 2 through 7, without exception.

**Tier 2 adapters** are developed and maintained by the tool vendor using the LAUP Adapter SDK. They undergo a technical review by TWG-Adapters and, upon approval, are featured in the LAUP Marketplace. They are subject to annual re-certification and quarterly compatibility checks.

**Tier 3 adapters** are community-developed adapters that any developer may publish to the LAUP Adapter Registry. They must pass automated conformance tests but are not subject to a manual technical review. They are not featured in the Marketplace. Agent Handoff Protocol (AHP) support is optional for Tier 3 adapters.

---

## 2. Adapter Integration Standard

### 2.1 The ToolAdapter Interface

Every LAUP adapter must implement the following TypeScript interface, exported by `@laup/adapter-sdk`:

```typescript
/**
 * The core integration contract between a tool adapter and the LAUP runtime.
 *
 * @template TConfig - The adapter's typed representation of the tool's
 *   native configuration. This type must be JSON-serializable.
 */
export interface ToolAdapter<TConfig = unknown> {
  /**
   * Read the tool's current configuration from disk (or from a remote source
   * for UI-driven tools like Devin) and return it in the tool's native typed
   * form. The LAUP Configuration Hub (DOC-202) calls this method during
   * synchronization to obtain the current tool state before normalization.
   *
   * Implementations must be idempotent: calling read() multiple times without
   * an intervening write() must return equivalent values.
   *
   * @throws {AdapterReadError} if the configuration file is missing,
   *   unreadable, or cannot be parsed.
   */
  read(): Promise<TConfig>;

  /**
   * Write a normalized LAUP configuration back to the tool's native format
   * on disk (or via the tool's API). The Configuration Hub calls this method
   * after merging all applicable LAUP configuration layers.
   *
   * Implementations must guarantee a lossless round-trip: writing a config
   * that was just read must produce a file equivalent to the original (see
   * Section 3.1 for the full round-trip requirement).
   *
   * @param config - The merged configuration to write, expressed in the
   *   tool's native typed form (after denormalization from LAUP canonical
   *   format by the adapter).
   * @throws {AdapterWriteError} if the file cannot be written, or if
   *   validation fails prior to writing.
   */
  write(config: TConfig): Promise<void>;

  /**
   * Begin watching the tool's configuration file(s) for external changes
   * and invoke the provided callback when a change is detected. The returned
   * disposable must stop the watch when its dispose() method is called.
   *
   * Adapters for UI-driven tools that have no local config file (e.g., Devin)
   * must implement watch() as a polling mechanism or return a no-op disposable
   * if polling is not feasible, but must not throw.
   *
   * @param onChange - Callback invoked with the new configuration whenever
   *   an external change is detected.
   * @returns A Disposable whose dispose() method stops the watch.
   */
  watch(onChange: (config: TConfig) => void): Disposable;

  /**
   * Validate a configuration value against the tool's schema and LAUP's
   * adapter conformance rules. Returns a ValidationResult containing any
   * errors or warnings. This method must not perform I/O; it operates
   * entirely on the provided value.
   *
   * @param config - The configuration to validate, in the tool's native
   *   typed form.
   * @returns A ValidationResult with zero or more diagnostics.
   */
  validate(config: TConfig): ValidationResult;

  /**
   * Return a point-in-time status snapshot for this adapter. The LAUP
   * Observability subsystem calls this method every 60 seconds to populate
   * the adapter health dashboard.
   *
   * @returns An AdapterStatus record including connectivity state, last
   *   successful sync timestamp, and any active error conditions.
   */
  status(): Promise<AdapterStatus>;
}
```

All five methods are required. An adapter that does not implement any one of them will fail the automated conformance tests and cannot be published to the registry.

### 2.2 Supporting Types

The `@laup/adapter-sdk` package exports the following supporting types that adapters must use. Adapters must not define their own parallel versions of these types.

```typescript
/** Returned by validate(). */
export interface ValidationResult {
  /** True if the configuration is valid (no errors; warnings are allowed). */
  valid: boolean;
  /** Zero or more diagnostic messages. */
  diagnostics: ValidationDiagnostic[];
}

export interface ValidationDiagnostic {
  /** 'error' indicates the configuration cannot be used; 'warning' is advisory. */
  severity: 'error' | 'warning';
  /** A human-readable description of the issue. */
  message: string;
  /**
   * An optional JSON Pointer (RFC 6901) indicating which field within the
   * configuration the diagnostic applies to.
   */
  path?: string;
  /** An optional LAUP error code from the standard error code registry. */
  code?: AdapterErrorCode;
}

/** Returned by status(). */
export interface AdapterStatus {
  /** Unique tool identifier matching adapterManifest.json "toolId". */
  toolId: string;
  /** Current operational state of the adapter. */
  state: 'healthy' | 'degraded' | 'error' | 'unknown';
  /** ISO-8601 timestamp of the last successful read() or write(). */
  lastSyncAt: string | null;
  /**
   * For adapters that connect to an external service (e.g., Devin), the
   * connectivity state of that service. Omit for file-based adapters.
   */
  connectivity?: 'connected' | 'disconnected' | 'unknown';
  /** Any active error condition. Null when state is 'healthy'. */
  error: AdapterError | null;
}

export interface AdapterError {
  code: AdapterErrorCode;
  message: string;
  /** ISO-8601 timestamp when this error first occurred. */
  since: string;
  /** Number of consecutive failures since the last healthy state. */
  consecutiveFailures: number;
}

/** A handle returned by watch() that cleans up the watcher when disposed. */
export interface Disposable {
  dispose(): void;
}
```

### 2.3 The adapterManifest.json Schema

Every adapter must include an `adapterManifest.json` file at the root of its package. This file is the primary metadata record used by the LAUP Adapter Registry, the TWG-Adapters review process, the conformance test harness, and the LAUP runtime's dynamic adapter loader. The manifest is validated against the JSON Schema published at `https://schema.laup.dev/adapter-manifest/v1`.

The following annotated example shows every required and optional field:

```jsonc
{
  // Required. The LAUP-assigned identifier for this tool. Must be lowercase
  // alphanumeric with hyphens only. For Tier 1 adapters, this value is
  // assigned by the PSC. For Tier 2/3 adapters, vendors choose a value
  // that must not collide with any existing registered toolId.
  "toolId": "claude-code",

  // Required. Human-readable display name for the tool, used in the
  // LAUP UI and Marketplace.
  "toolDisplayName": "Claude Code",

  // Required. Semver version of this adapter release.
  "adapterVersion": "1.4.2",

  // Required. The minimum version of the LAUP Adapter SDK this adapter
  // requires. The LAUP runtime uses this to enforce the N-2 support policy
  // described in Section 10.
  "sdkVersion": ">=2.1.0 <3.0.0",

  // Required. The tier under which this adapter is registered.
  // One of: "tier1", "tier2", "tier3".
  "tier": "tier1",

  // Required. The range of the tool's own versions this adapter supports.
  // Must be a semver range or the string "all" for tools without discrete
  // versioning (e.g., web-UI tools).
  "toolVersionRange": ">=1.0.0",

  // Required. The primary author or maintainer of this adapter.
  "maintainer": {
    "name": "LAUP Core Team",
    "email": "adapters@laup.dev",
    "url": "https://laup.dev"
  },

  // Required. Lists all configuration file paths this adapter reads and
  // writes, relative to the project root. Glob patterns are supported.
  "configFilePaths": [
    "CLAUDE.md"
  ],

  // Required. Declares which optional LAUP features this adapter supports.
  // The presence of a feature key with value true commits the adapter to
  // implementing the corresponding interface extension.
  "features": {
    // Required for all adapters. Must always be true.
    "configReadWrite": true,

    // Required for all adapters. Must always be true.
    "validation": true,

    // Optional. Set to true if the tool supports MCP server configuration
    // and the adapter implements McpAwareAdapter (Section 4).
    "mcpSupport": true,

    // Optional. Set to true if the adapter implements the memory context
    // hooks defined in @laup/adapter-sdk/memory.
    "memoryHooks": false,

    // Optional. Set to true if the adapter implements initiateHandoff()
    // and receiveHandoff() per DOC-206 / Section 6.
    "handoffSupport": true,

    // Optional. Set to true if the adapter can observe and report token
    // usage, enabling CostEvent emission (Section 7.3).
    "costTelemetry": true
  },

  // Optional. Declares the MCP capabilities this adapter exposes, used
  // by the LAUP MCP Registry to route server registrations. Required if
  // features.mcpSupport is true.
  "mcpCapabilities": {
    "serverRegistration": true,
    "resourceSubscription": true,
    "toolInvocation": true
  },

  // Optional. Declares the rendering hint keys this adapter recognizes
  // in PortableSkill.renderingHints (Section 5.2). The LAUP Skill Library
  // (DOC-203) uses this to surface tool-specific hint fields in the skill
  // authoring UI.
  "skillRenderingHints": [
    "claude-code:placement",
    "claude-code:section"
  ],

  // Optional but recommended. A URL pointing to the adapter's changelog,
  // used by the registry to display release notes.
  "changelogUrl": "https://github.com/laup-platform/laup/blob/main/packages/adapters/claude-code/CHANGELOG.md",

  // Optional. SHA-256 fingerprint of the adapter package tarball, used
  // by the registry to verify integrity on install.
  "packageChecksum": "sha256:a3f1..."
}
```

### 2.4 Required vs. Optional Features

The following table summarizes which features are required at each tier. "Required" means the adapter must implement the feature and set the corresponding flag to `true` in `adapterManifest.json`. "Optional" means the adapter may implement the feature; if it does, the flag must be set to `true` and the full implementation requirements apply. "N/A" means the feature does not apply at that tier and the flag must be omitted or set to `false`.

| Feature         | Tier 1                            | Tier 2   | Tier 3   |
|-----------------|-----------------------------------|----------|----------|
| configReadWrite | Required                          | Required | Required |
| validation      | Required                          | Required | Required |
| mcpSupport      | Required if tool supports MCP     | Optional | Optional |
| memoryHooks     | Required if tool supports memory  | Optional | Optional |
| handoffSupport  | Required                          | Optional | Optional |
| costTelemetry   | Required if observable            | Optional | Optional |

### 2.5 Standard Error Codes

All `AdapterError` and `ValidationDiagnostic` records must use error codes from the LAUP Adapter Error Code Registry, maintained at `https://docs.laup.dev/adapter-error-codes`. The most commonly used codes are:

| Code                                         | Meaning                                                             |
|----------------------------------------------|---------------------------------------------------------------------|
| `LAUP_ADAPTER_READ_MISSING`                  | The configuration file does not exist.                              |
| `LAUP_ADAPTER_READ_PARSE_FAILURE`            | The file was found but could not be parsed.                         |
| `LAUP_ADAPTER_WRITE_PERMISSION_DENIED`       | The file system denied the write operation.                         |
| `LAUP_ADAPTER_VALIDATE_SCHEMA_VIOLATION`     | The configuration does not conform to the tool's schema.            |
| `LAUP_ADAPTER_VALIDATE_LAUP_VIOLATION`       | The configuration violates a LAUP canonical schema requirement.     |
| `LAUP_ADAPTER_MCP_UNREACHABLE`               | An MCP server registered to this tool is unreachable.               |
| `LAUP_ADAPTER_HANDOFF_SERIALIZATION_FAILURE` | The adapter could not serialize its agent state for handoff.        |
| `LAUP_ADAPTER_TIMEOUT`                       | An operation exceeded its maximum allowed duration.                 |

### 2.6 Retry Semantics and Timeout Requirements

Adapters must not implement their own retry loops inside the five core interface methods. Retry logic is the responsibility of the LAUP Configuration Hub (DOC-202), which uses an exponential backoff policy with a maximum of five retries. Adapters must surface transient failures by throwing the appropriate `AdapterError` (with `code: 'LAUP_ADAPTER_TIMEOUT'` or the underlying cause code) and allow the caller to decide whether to retry.

Timeout requirements by operation:

| Method                                               | Maximum allowed duration       |
|------------------------------------------------------|--------------------------------|
| `read()`                                             | 5,000 ms                       |
| `write()`                                            | 10,000 ms                      |
| `watch()` (setup only; ongoing callbacks are exempt) | 2,000 ms                       |
| `validate()`                                         | 500 ms (must not perform I/O)  |
| `status()`                                           | 3,000 ms                       |

Adapters must enforce these timeouts internally using `AbortSignal` or equivalent mechanisms and throw `LAUP_ADAPTER_TIMEOUT` if they are exceeded. The LAUP runtime will also enforce these timeouts at the call site as a backstop, but reliance on the runtime's enforcement alone is not sufficient for certification.

### 2.7 Security Requirements

All adapters, regardless of tier, must comply with the following security requirements. These requirements complement the LAUP Permission Framework (DOC-205) and do not supersede it.

**No credential storage.** Adapters must never write API keys, tokens, passwords, or any other secrets to disk in any file they manage, including the tool's native configuration file. Credentials required by tool APIs (for UI-driven tools like Devin) are injected at runtime from the LAUP Secret Store. The mechanism for receiving injected credentials is described in Section 4.3.

**mTLS for server-mode adapters.** Adapters that operate in a long-running server mode (as opposed to being invoked per-operation) and that accept inbound network connections from the LAUP runtime must authenticate using mutual TLS. The CA certificate bundle for the LAUP runtime is distributed with the Adapter SDK.

**Input sanitization.** Before writing any string value from the LAUP canonical configuration into a tool's native configuration file, the adapter must strip or escape any content that could be interpreted as a command injection, prompt injection, or file path traversal. The Adapter SDK provides `sanitize(value: string, format: 'markdown' | 'yaml' | 'json'): string` for this purpose. Use of this utility is mandatory; adapters may not implement their own sanitization in place of it.

**Filesystem scope.** Adapters must only read from and write to the files declared in `adapterManifest.json#configFilePaths`. Any attempt to access files outside the declared scope will be blocked by the LAUP sandbox and will cause the adapter to be suspended.

### 2.8 Testing Requirements

Adapters must include a test suite that satisfies the following minimum coverage requirements, verified by the LAUP conformance test harness as part of the certification process:

- **Unit test coverage:** 80% line coverage across all adapter source files, measured by the test runner configured in the adapter's package.
- **Conformance tests:** All adapters must pass 100% of the automated conformance tests provided by the `@laup/adapter-conformance` package. These tests exercise the five interface methods against a standardized set of fixture configurations and assert correct behavior including error handling and timeout compliance.
- **Integration tests:** At least one integration test that writes a configuration to the tool's actual configuration file path (in a temporary directory) and then reads it back, asserting that the round-trip produces an equivalent result.
- **Handoff integration test (Tier 1 and Tier 2 with handoffSupport):** At least one cross-tool handoff integration test using the LAUP integration test harness, as described in Section 6.5.

The conformance test harness is installed via `npm install --save-dev @laup/adapter-conformance` and is invoked with `laup-conformance run --adapter <path-to-adapter>`. Conformance test failures are blocking: an adapter cannot be certified if any conformance test fails.

---

## 3. Configuration File Format Compatibility

### 3.1 The Lossless Round-Trip Requirement

The most fundamental correctness requirement for any adapter is the **lossless round-trip**: the sequence `read() → normalize → denormalize → write()` must produce a configuration file that is semantically equivalent to the original. For text-based formats (Markdown, YAML, JSON), "semantically equivalent" means that the normalized representation of the written file is identical to the normalized representation of the original file. It does not require byte-for-byte identity; reformatting whitespace, reordering YAML keys into canonical order, or normalizing Markdown heading levels are all acceptable as long as the semantic content is preserved.

In practice, this requirement means:

1. All fields present in the tool's native configuration that LAUP recognizes must be preserved without data loss through normalization and denormalization.
2. All fields present in the tool's native configuration that LAUP does not recognize (tool-specific extensions) must be preserved in `x-<toolId>` extension fields during normalization and written back verbatim during denormalization. Extension field handling is described in Section 3.3.
3. Adapters must not silently discard any content. If a field cannot be round-tripped because of an incompatibility between the tool's schema and the LAUP canonical schema (DOC-503), the adapter must surface a `warning`-severity `ValidationDiagnostic` rather than silently dropping the data.

The conformance test harness includes a round-trip test fixture for every tool. Adapters must pass the round-trip test with zero data loss warnings for the provided fixtures to achieve certification.

### 3.2 Mapping to the LAUP Canonical Instruction Schema

The LAUP canonical instruction schema is defined in DOC-503. It provides a JSON representation of an agent's operating instructions that is tool-agnostic. Every adapter must implement a normalization function that maps the tool's native configuration to this canonical schema, and a denormalization function that maps the canonical schema back to the tool's native format.

The canonical schema's top-level structure is:

```typescript
/**
 * The LAUP canonical representation of a tool's configuration.
 * Defined in full in DOC-503; this excerpt shows the fields most
 * relevant to adapter implementation.
 */
export interface LaupCanonicalConfig {
  /** The schema version. Currently "1.0". */
  $schema: string;

  /** The tool this configuration was normalized from. */
  toolId: string;

  /**
   * The primary instruction text. For Markdown-based tools, this is the
   * full Markdown content of the instruction file. For YAML/JSON tools,
   * this is the value of the tool's primary instruction field.
   */
  instructions: string;

  /**
   * Structured memory items injected by the LAUP Memory subsystem.
   * Adapters that support memoryHooks must persist these across reads.
   */
  memoryItems: MemoryItem[];

  /**
   * Skills injected into this configuration by the Skill Library (DOC-203).
   * Each entry records the skill ID, version, and rendered output as
   * injected into this tool's format.
   */
  injectedSkills: InjectedSkillRecord[];

  /**
   * MCP server registrations that have been propagated to this tool's
   * configuration by the MCP Registry.
   */
  mcpServers: McpServerRegistration[];

  /**
   * Tool-specific fields that have no counterpart in the canonical schema.
   * Keys are prefixed with "x-<toolId>-". Adapters must populate this
   * object during normalization and write these fields back during
   * denormalization.
   */
  extensions: Record<string, unknown>;
}
```

The normalization and denormalization logic must be implemented in `src/normalize.ts` and `src/denormalize.ts` within the adapter package (per the layout convention in DOC-302). These functions are not part of the `ToolAdapter` interface itself; they are internal implementation details called by the `read()` and `write()` methods respectively.

### 3.3 Handling Tool-Specific Extensions

Many tools support configuration fields that have no direct counterpart in the LAUP canonical schema. The CLAUDE.md format, for example, supports arbitrary Markdown headings and content sections that may include Claude Code-specific directives such as `## Bash commands` or `## Code style`. The YAML-based `.aider.conf.yml` format supports dozens of CLI flags (e.g., `auto-commits`, `dirty-commits`, `model`) that are entirely specific to Aider.

Adapters must preserve these fields rather than discard them. During normalization, tool-specific fields that are not mapped to a canonical schema field must be stored in the `extensions` object with keys of the form `x-<toolId>-<fieldName>`. During denormalization, these extension fields must be written back to the tool's native configuration in their original form.

For example, the Aider adapter normalizes the `auto-commits` field as follows:

```typescript
// In packages/adapters/aider/src/normalize.ts

function normalizeAiderConfig(raw: AiderNativeConfig): LaupCanonicalConfig {
  return {
    $schema: "1.0",
    toolId: "aider",
    instructions: raw.message ?? "",
    memoryItems: [],
    injectedSkills: [],
    mcpServers: [],
    extensions: {
      // Tool-specific fields are preserved here with the x-aider- prefix.
      "x-aider-auto-commits": raw["auto-commits"],
      "x-aider-dirty-commits": raw["dirty-commits"],
      "x-aider-model": raw.model,
      "x-aider-architect": raw.architect,
      // ... all other Aider-specific fields
    },
  };
}
```

And during denormalization:

```typescript
// In packages/adapters/aider/src/denormalize.ts

function denormalizeAiderConfig(canonical: LaupCanonicalConfig): AiderNativeConfig {
  return {
    message: canonical.instructions || undefined,
    // Restore all extension fields, stripping the "x-aider-" prefix.
    "auto-commits": canonical.extensions["x-aider-auto-commits"] as boolean | undefined,
    "dirty-commits": canonical.extensions["x-aider-dirty-commits"] as boolean | undefined,
    model: canonical.extensions["x-aider-model"] as string | undefined,
    architect: canonical.extensions["x-aider-architect"] as boolean | undefined,
    // ... all other Aider-specific fields
  };
}
```

Adapters must never discard an extension value even if its type has changed between tool versions. If the type of an extension field changes in a new tool version, the adapter must surface a `warning`-severity diagnostic rather than silently coercing the value.

### 3.4 Version Compatibility Documentation

Every adapter must declare in `adapterManifest.json#toolVersionRange` the range of the target tool's versions it supports. This is a semver range (or the string `"all"` for tools without discrete versioning). The adapter must be tested against every minor version within its declared range as part of the certification process.

When a new version of the target tool introduces breaking changes to its configuration file format, the adapter author must:

1. Publish a new adapter version with an updated `toolVersionRange` that covers the new tool version.
2. If the new tool version's format is backward-incompatible with the previous format, the adapter must detect the format version at read time (using the tool's own version declaration if available, or by inspecting field signatures) and apply the appropriate parsing logic.
3. Document the breaking change in the adapter's changelog and notify TWG-Adapters by emailing `adapters@laup.dev`.

### 3.5 Concrete Round-Trip Example: Claude Code

The following example demonstrates the full normalization and denormalization cycle for a Claude Code `CLAUDE.md` file. Claude Code uses a Markdown file as its primary configuration format. The adapter reads the Markdown content, normalizes it to the LAUP canonical schema, and can write it back as Markdown.

**Input `CLAUDE.md`:**

```markdown
# Project Instructions

You are a senior TypeScript engineer working on the LAUP platform.
Always use strict TypeScript with no implicit `any`.

## Bash commands

- Use `pnpm` for package management, never `npm` or `yarn`
- Run `pnpm test` before committing
- Use `pnpm build` to verify the TypeScript compilation

## Code style

- Follow the project's ESLint configuration strictly
- Prefer `const` over `let`; never use `var`
- Use named exports; avoid default exports

## Important notes

- Never commit secrets or credentials to the repository
- Always run the full test suite before opening a pull request
```

**Normalized `LaupCanonicalConfig`:**

```json
{
  "$schema": "1.0",
  "toolId": "claude-code",
  "instructions": "# Project Instructions\n\nYou are a senior TypeScript engineer working on the LAUP platform.\nAlways use strict TypeScript with no implicit `any`.\n\n## Bash commands\n\n- Use `pnpm` for package management, never `npm` or `yarn`\n- Run `pnpm test` before committing\n- Use `pnpm build` to verify the TypeScript compilation\n\n## Code style\n\n- Follow the project's ESLint configuration strictly\n- Prefer `const` over `let`; never use `var`\n- Use named exports; avoid default exports\n\n## Important notes\n\n- Never commit secrets or credentials to the repository\n- Always run the full test suite before opening a pull request",
  "memoryItems": [],
  "injectedSkills": [],
  "mcpServers": [],
  "extensions": {
    "x-claude-code-sections": [
      { "heading": "Bash commands", "level": 2 },
      { "heading": "Code style", "level": 2 },
      { "heading": "Important notes", "level": 2 }
    ]
  }
}
```

The `x-claude-code-sections` extension field preserves metadata about the Markdown structure that is meaningful to Claude Code (it uses heading names as hints for how to apply different instruction sets) but is not part of the canonical schema. The Claude Code adapter populates this field during normalization and uses it during denormalization to reconstruct the original heading structure.

**Denormalized output written to `CLAUDE.md`:**

```markdown
# Project Instructions

You are a senior TypeScript engineer working on the LAUP platform.
Always use strict TypeScript with no implicit `any`.

## Bash commands

- Use `pnpm` for package management, never `npm` or `yarn`
- Run `pnpm test` before committing
- Use `pnpm build` to verify the TypeScript compilation

## Code style

- Follow the project's ESLint configuration strictly
- Prefer `const` over `let`; never use `var`
- Use named exports; avoid default exports

## Important notes

- Never commit secrets or credentials to the repository
- Always run the full test suite before opening a pull request
```

The output is semantically identical to the input. The Claude Code adapter passes the round-trip test for this fixture without any data-loss warnings.

---

## 4. MCP Server Integration Standard

### 4.1 Scope

The Model Context Protocol (MCP) provides a standardized mechanism for connecting AI tools to external data sources, APIs, and capabilities via a server-client architecture. Of the nine tools currently integrated with LAUP, six support MCP configuration: Claude Code, GitHub Copilot, Gemini CLI, OpenCode, Cursor, and Continue.dev. Aider, Windsurf, and Devin do not currently support MCP server configuration at the adapter level.

Adapters for MCP-capable tools must implement the `McpAwareAdapter` extension interface in addition to the base `ToolAdapter` interface, and must declare `features.mcpSupport: true` in `adapterManifest.json`.

### 4.2 The McpAwareAdapter Extension Interface

```typescript
/**
 * Extension interface that adapters for MCP-capable tools must implement.
 * This interface is exported from @laup/adapter-sdk/mcp.
 */
export interface McpAwareAdapter {
  /**
   * Register an MCP server with the tool's configuration. Called by the
   * LAUP MCP Registry when a new server is added to the workspace's MCP
   * server set. The adapter must write the server's connection parameters
   * to the tool's native MCP configuration section.
   *
   * Credentials are never included in the McpServerRegistration record;
   * they are injected separately via injectMcpCredentials() below.
   *
   * @param registration - The server to register.
   */
  registerMcpServer(registration: McpServerRegistration): Promise<void>;

  /**
   * Remove an MCP server from the tool's configuration. Called when a
   * server is removed from the workspace's MCP server set.
   *
   * @param serverId - The LAUP-assigned ID of the server to remove.
   */
  unregisterMcpServer(serverId: string): Promise<void>;

  /**
   * Inject credentials for a registered MCP server. Credentials are
   * obtained from the LAUP Secret Store and passed to the adapter at
   * runtime; the adapter must pass them to the tool via whatever
   * mechanism the tool supports (environment variable injection, keychain
   * entry, etc.) without writing them to any file.
   *
   * @param serverId - The LAUP-assigned ID of the server.
   * @param credentials - Opaque credential bundle from the Secret Store.
   */
  injectMcpCredentials(serverId: string, credentials: McpCredentialBundle): Promise<void>;

  /**
   * Check the health of all MCP servers currently registered with this
   * tool and return their status. Called every 60 seconds by the LAUP
   * MCP Registry health monitor.
   *
   * @returns A map from serverId to health status.
   */
  getMcpServerHealth(): Promise<Map<string, McpServerHealth>>;
}

export interface McpServerRegistration {
  /** LAUP-assigned unique identifier for this MCP server. */
  serverId: string;
  /** Human-readable display name. */
  displayName: string;
  /** The transport type used to connect to the server. */
  transport: 'stdio' | 'sse' | 'http';
  /** For stdio transport: the command to launch the server process. */
  command?: string;
  /** For stdio transport: arguments to the launch command. */
  args?: string[];
  /** For SSE/HTTP transport: the base URL of the server. */
  url?: string;
  /** Tool-specific configuration fields, if any. */
  toolConfig?: Record<string, unknown>;
}

export interface McpServerHealth {
  status: 'healthy' | 'degraded' | 'unreachable';
  lastCheckedAt: string;
  latencyMs?: number;
  error?: string;
}
```

### 4.3 Credential Injection

MCP servers frequently require authentication — API keys for external services, bearer tokens for proprietary backends, or client certificates for enterprise deployments. Adapters must never store these credentials in the tool's configuration file or in any other persistent storage medium managed by the adapter. The LAUP Secret Store is the sole credential management layer.

The flow is as follows:

1. When a user registers an MCP server with LAUP (via the Configuration Hub UI or CLI), they provide credentials through the LAUP Secret Store interface.
2. The Secret Store encrypts and stores the credentials, associating them with the `serverId`.
3. When the LAUP MCP Registry instructs an adapter to register an MCP server (by calling `registerMcpServer()`), the registry simultaneously calls `injectMcpCredentials()` with the decrypted credential bundle.
4. The adapter passes the credentials to the tool using the tool's supported mechanism — typically environment variable injection or a tool-managed keychain — without writing them to disk.
5. When the adapter's process exits, any in-memory credential references must be zeroed out.

The `McpCredentialBundle` type is an opaque wrapper; adapters must not attempt to inspect or cache its internal structure. They must pass it as-is to the tool's credential injection API.

### 4.4 MCP Server Health Propagation

The LAUP MCP Registry maintains a global health view of all MCP servers registered across all tools in the workspace. Adapters contribute to this view by implementing `getMcpServerHealth()`. The registry calls this method every 60 seconds. If an adapter reports a server as `unreachable`, the registry will:

1. Log the event with full context to the LAUP observability pipeline.
2. Emit an `AdapterError` with code `LAUP_ADAPTER_MCP_UNREACHABLE`.
3. Notify any subscribed dashboard consumers.
4. After three consecutive `unreachable` reports, escalate to the LAUP alert channel configured by the workspace administrator.

### 4.5 Graceful Degradation

Adapters must not fail their `read()` or `write()` operations because an MCP server is unavailable. The MCP configuration is a section of the tool's overall configuration, and the adapter must treat MCP server unreachability as an operational condition separate from configuration I/O. If an MCP server cannot be reached during a `status()` call, the adapter must report `state: 'degraded'` (not `state: 'error'`) and include an `AdapterError` with code `LAUP_ADAPTER_MCP_UNREACHABLE` in the status response. The `read()` and `write()` methods must succeed regardless of MCP server availability.

For tool-specific MCP configuration formats, the following table summarizes how each MCP-capable Tier 1 adapter maps LAUP's `McpServerRegistration` to the tool's native MCP configuration section:

| Tool | Native MCP Config Location | Transport Formats Supported |
| --- | --- | --- |
| Claude Code | `.claude/settings.json` → `mcpServers` block | stdio, SSE, HTTP |
| GitHub Copilot | `.github/copilot-settings.json` → `mcp.servers` | stdio, HTTP |
| Gemini CLI | `GEMINI.md` frontmatter → `mcpServers` | stdio, SSE |
| OpenCode | `opencode.json` → `mcp` block | stdio, SSE, HTTP |
| Cursor | `.cursor/mcp.json` → `mcpServers` | stdio, SSE |
| Continue.dev | `.continue/config.json` → `experimental.modelContextProtocolServers` | stdio |

---

## 5. Skill & Prompt Template Integration Standard

### 5.1 Overview

The LAUP Skill Library (DOC-203) stores portable skill definitions conforming to the Skill Schema Standard (DOC-504). A skill is a named, versioned unit of instruction — a prompt template that can be rendered for any tool that supports it. The primary challenge is that each tool expects skills to be injected in a different format: Cursor uses MDC front-matter and fenced code blocks, Aider expects YAML entries in its configuration, Continue.dev expects JSON-serialized prompt objects, and the Markdown-based tools (Claude Code, GitHub Copilot, Gemini CLI, Windsurf, OpenCode) simply expect Markdown sections appended to their instruction file.

Adapters solve this by implementing `renderSkill()`, a method that accepts a `PortableSkill` and a `RenderContext` and returns a string in the tool's native skill format.

### 5.2 The PortableSkill and RenderContext Types

```typescript
/**
 * A portable skill definition, conforming to DOC-504.
 * This is the form in which the Skill Library (DOC-203) delivers
 * skills to adapters for rendering.
 */
export interface PortableSkill {
  /** Globally unique skill identifier (UUID v4). */
  id: string;
  /** Human-readable skill name. */
  name: string;
  /** Semantic version of the skill definition. */
  version: string;
  /**
   * The canonical, tool-agnostic Markdown template for this skill.
   * Used as the fallback when no tool-specific rendering hint is present.
   */
  template: string;
  /**
   * Tool-specific rendering hints, keyed by toolId or by a compound key
   * of the form "<toolId>:<hintKey>". Adapters declare which hint keys
   * they recognize in adapterManifest.json#skillRenderingHints.
   */
  renderingHints: Record<string, unknown>;
  /** Metadata about the skill's origin and governance. */
  metadata: SkillMetadata;
}

/**
 * Contextual information available to the adapter during skill rendering.
 */
export interface RenderContext {
  /** The toolId of the adapter performing the rendering. */
  toolId: string;
  /**
   * The project root directory. Available for adapters that need to
   * resolve relative paths in skill templates.
   */
  projectRoot: string;
  /**
   * Key-value pairs that can be interpolated into the skill template.
   * The template may reference these with {{variableName}} syntax.
   */
  variables: Record<string, string>;
  /**
   * The current LAUP canonical configuration for this tool, before
   * skill injection. Available so that adapters can position the
   * rendered skill relative to existing content.
   */
  currentConfig: LaupCanonicalConfig;
}
```

### 5.3 Implementing renderSkill

Every adapter must implement the `renderSkill` method as a standalone exported function in `src/renderSkill.ts`. This function is not part of the `ToolAdapter` interface (it is not called by the Configuration Hub directly) but is invoked by the Skill Library subsystem through the adapter's dynamic module API, and it is tested by the conformance test harness.

```typescript
/**
 * Render a portable skill into the tool's native skill format.
 *
 * Adapters must:
 * 1. Check renderingHints for a hint keyed by their toolId.
 * 2. If a tool-specific hint is present, use it to render the skill.
 * 3. If no tool-specific hint is present, use skill.template as-is.
 * 4. Interpolate any {{variableName}} placeholders in the rendered
 *    output using context.variables.
 * 5. Return the rendered string.
 *
 * Adapters must not throw; if rendering fails for any reason, they
 * must return the raw skill.template as a safe fallback.
 *
 * @param skill - The portable skill to render.
 * @param context - The rendering context.
 * @returns The rendered skill in the tool's native format.
 */
export type RenderSkillFn = (
  skill: PortableSkill,
  context: RenderContext
) => string;
```

A concrete example for the Claude Code adapter:

```typescript
// packages/adapters/claude-code/src/renderSkill.ts

import type { PortableSkill, RenderContext, RenderSkillFn } from "@laup/adapter-sdk";
import { interpolate } from "@laup/adapter-sdk/template";

export const renderSkill: RenderSkillFn = (
  skill: PortableSkill,
  context: RenderContext
): string => {
  // Check for a Claude Code-specific rendering hint.
  const placement = skill.renderingHints["claude-code:placement"] as
    | "top"
    | "bottom"
    | "section"
    | undefined;
  const section = skill.renderingHints["claude-code:section"] as
    | string
    | undefined;

  // Use the canonical template regardless of placement — placement is
  // handled at injection time by the adapter's write() method, not here.
  // renderSkill() is only responsible for the content of the skill block.
  const content = interpolate(skill.template, context.variables);

  // Wrap the rendered skill in a Markdown section with a standard heading
  // so it can be identified and updated on subsequent writes.
  return [
    `<!-- laup:skill:begin id="${skill.id}" version="${skill.version}" -->`,
    `## ${skill.name}`,
    "",
    content,
    "",
    `<!-- laup:skill:end id="${skill.id}" -->`,
  ].join("\n");
};
```

### 5.4 Rendering Hint Keys

Adapters declare the rendering hint keys they recognize in `adapterManifest.json#skillRenderingHints`. The key names are namespaced by toolId using the format `<toolId>:<hintKey>`. The following table lists the hint keys defined for Tier 1 adapters:

| Tool | Hint Key | Type | Description |
|------|----------|------|-------------|
| claude-code | `claude-code:placement` | `'top' \| 'bottom' \| 'section'` | Where to inject the skill in CLAUDE.md |
| claude-code | `claude-code:section` | `string` | The section heading to inject the skill under (when placement is 'section') |
| cursor | `cursor:ruleType` | `'always' \| 'auto' \| 'manual' \| 'agentRequested'` | The MDC `ruleType` front-matter field |
| cursor | `cursor:globs` | `string[]` | File glob patterns for auto-application |
| continue | `continue:scope` | `'global' \| 'project'` | Whether to add to global or project config |
| aider | `aider:placement` | `'message' \| 'read-files'` | Whether to inject as the `message` field or a read-files entry |

### 5.5 Fallback Rendering

If an adapter's `renderSkill()` implementation receives a `PortableSkill` with no rendering hints for the adapter's `toolId`, the adapter must use the skill's `template` field as-is. This fallback behavior ensures that any skill authored in the LAUP Skill Library will produce usable output for every tool, even if the skill author did not provide tool-specific hints.

The fallback output must still be wrapped in the adapter's standard skill delimiters (the HTML comment boundary markers for Markdown tools, or the equivalent structural delimiters for JSON/YAML tools) so that the skill can be identified and updated on subsequent writes. An adapter must never silently omit a skill from the configuration because rendering hints are absent.

### 5.6 Skill Injection into Tool Configuration

When the Skill Library instructs an adapter to inject a skill into a tool's configuration, the sequence is:

1. The Skill Library calls `renderSkill(skill, context)` to obtain the rendered skill string.
2. The Skill Library calls `adapter.read()` to get the current tool configuration.
3. The Skill Library calls the adapter's internal `injectSkill(rendered, config)` function (not part of the public interface) with the rendered string and the current configuration.
4. The adapter inserts the rendered skill into the appropriate location in the configuration (using placement hints from `renderingHints` if available).
5. The Skill Library calls `adapter.write(updatedConfig)` to persist the change.

For Markdown-based tools, skill injection uses HTML comment delimiters (`<!-- laup:skill:begin ... -->` and `<!-- laup:skill:end ... -->`) to mark skill boundaries. This allows subsequent writes to locate and update existing skill blocks rather than duplicating them.

For structured-format tools (Aider, Continue.dev), skill injection uses the tool's native array/object structure. Continue.dev adapters, for example, inject skills as entries in the `systemMessage` or `rules` array of `.continue/config.json`.

---

## 6. Agent Handoff Integration Standard

### 6.1 Overview and Optionality

The Agent Handoff Protocol (AHP), defined in DOC-206 and standardized in DOC-505, provides a mechanism for transferring agent control — along with context, task state, and conversation history — from one AI coding tool to another. A developer might start a task with Claude Code, hand off to Devin for a long-running autonomous execution, and then receive the result back in Cursor for review. The AHP makes these cross-tool transfers structured, reliable, and auditable.

AHP participation is graded by tier:

- **Tier 1 adapters** must fully implement AHP. This is a hard requirement with no exceptions. Given that all nine currently supported tools have Tier 1 adapters, the LAUP platform guarantees full cross-tool handoff capability among all supported tools.
- **Tier 2 adapters** are strongly encouraged to implement AHP and must do so to qualify for the "AHP-Certified" badge in the LAUP Marketplace.
- **Tier 3 adapters** may implement AHP but are not required to. A Tier 3 adapter that does not implement AHP will receive an `LAUP_AHP_NOT_SUPPORTED` error when the LAUP runtime attempts to initiate a handoff involving it.

Adapters that implement AHP must declare `features.handoffSupport: true` in `adapterManifest.json`.

### 6.2 The AgentHandoffAdapter Extension Interface

```typescript
/**
 * Extension interface for adapters participating in the Agent Handoff
 * Protocol. Exported from @laup/adapter-sdk/handoff.
 */
export interface AgentHandoffAdapter {
  /**
   * Initiate a handoff from this tool to another. Called by the AHP
   * Coordinator when the user or an autonomous agent requests a handoff.
   *
   * The adapter must:
   * 1. Serialize the tool's current agent state to the AHP agentState field.
   * 2. Capture any in-flight context (open files, cursor position, pending
   *    tasks) and include it in the HandoffPackage.
   * 3. Return the completed HandoffPackage to the AHP Coordinator.
   *
   * @param request - Parameters for the handoff, including the target toolId.
   * @returns A HandoffPackage ready for transmission to the target adapter.
   * @throws {AdapterError} with code LAUP_ADAPTER_HANDOFF_SERIALIZATION_FAILURE
   *   if the agent state cannot be serialized.
   */
  initiateHandoff(request: HandoffRequest): Promise<HandoffPackage>;

  /**
   * Receive a handoff from another tool. Called by the AHP Coordinator
   * when this adapter is the target of a handoff.
   *
   * The adapter must:
   * 1. Deserialize the HandoffPackage.agentState field into the tool's
   *    native state representation.
   * 2. Restore the tool's context from the deserialized state.
   * 3. Return a HandoffReceipt confirming successful receipt and restoration.
   *
   * @param pkg - The HandoffPackage received from the source adapter.
   * @returns A HandoffReceipt.
   * @throws {AdapterError} with code LAUP_ADAPTER_HANDOFF_DESERIALIZATION_FAILURE
   *   if the package cannot be processed.
   */
  receiveHandoff(pkg: HandoffPackage): Promise<HandoffReceipt>;
}

export interface HandoffRequest {
  /** The LAUP-assigned ID of the target tool. */
  targetToolId: string;
  /** Optional natural language description of the reason for the handoff. */
  reason?: string;
  /** The conversation or task context to transfer. */
  context: AgentContext;
}

export interface HandoffPackage {
  /** Unique identifier for this handoff event (UUID v4). */
  handoffId: string;
  /** The toolId of the adapter that initiated the handoff. */
  sourceToolId: string;
  /** The toolId of the target adapter. */
  targetToolId: string;
  /** ISO-8601 timestamp when the handoff was initiated. */
  initiatedAt: string;
  /** The conversation and task context. */
  context: AgentContext;
  /**
   * Tool-specific agent state, serialized to a JSON-compatible value by
   * the source adapter's initiateHandoff() implementation.
   */
  agentState: Record<string, unknown>;
  /** Cryptographic signature over the package, computed by the AHP Coordinator. */
  signature: string;
}

export interface HandoffReceipt {
  handoffId: string;
  receivedAt: string;
  status: 'accepted' | 'rejected';
  reason?: string;
}
```

### 6.3 Agent State Serialization

The `agentState` field in `HandoffPackage` is the adapter's opportunity to capture whatever tool-specific state is meaningful for the handoff. Different tools have very different state models:

- **Claude Code** captures the conversation history as a JSON array of `{role, content}` objects, the set of files currently open in the editor context, and any pending bash command outputs.
- **Cursor** captures the active composer session ID, the set of attached context files, and the current codebase indexing state.
- **Devin** captures the active session URL, the current task description, and the list of completed subtasks.
- **GitHub Copilot** captures the active workspace context and any pending inline suggestions.

The target adapter's `receiveHandoff()` implementation is responsible for deserializing the `agentState` and restoring whatever aspects of the state are meaningful to the target tool. A handoff from Claude Code to Cursor, for example, would result in Cursor receiving Claude Code's conversation history and open files. Cursor's `receiveHandoff()` would translate the conversation history into a Cursor composer session and open the transferred files in the editor.

Adapters must document their `agentState` schema in a JSON Schema file at `src/handoff-state-schema.json` within the adapter package. This schema is used by the AHP Coordinator for validation and by the LAUP documentation system to generate interoperability matrices.

### 6.4 Handoff Sequence

The following pseudocode illustrates the complete handoff flow between two adapters, mediated by the AHP Coordinator:

```text
User requests handoff from Claude Code to Cursor
  │
  ▼
AHP Coordinator calls claudeCodeAdapter.initiateHandoff({
  targetToolId: "cursor",
  context: { ... }
})
  │
  ▼
Claude Code adapter serializes state:
  - Conversation history
  - Open file paths
  - Pending outputs
Returns HandoffPackage { agentState: { ... }, ... }
  │
  ▼
AHP Coordinator signs the HandoffPackage and calls:
  cursorAdapter.receiveHandoff(signedPackage)
  │
  ▼
Cursor adapter deserializes state:
  - Reconstructs conversation as Composer session
  - Opens transferred files
Returns HandoffReceipt { status: "accepted", ... }
  │
  ▼
AHP Coordinator logs the completed handoff event
and notifies the LAUP Observability pipeline
```

### 6.5 Handoff Testing Requirements

Adapters that declare `features.handoffSupport: true` must include at least one integration test that exercises a full handoff cycle with at least one other AHP-capable adapter. The `@laup/adapter-conformance` package provides a `HandoffTestHarness` that simulates the AHP Coordinator and allows adapters to perform handoffs against mock or real counterpart adapters.

```typescript
// Example from packages/adapters/claude-code/src/__tests__/handoff.test.ts
import { HandoffTestHarness } from "@laup/adapter-conformance/handoff";
import { ClaudeCodeAdapter } from "../index";
import { CursorAdapter } from "@laup/adapter-cursor"; // Tier 1 adapter

describe("Claude Code to Cursor handoff", () => {
  it("should transfer conversation context and open files", async () => {
    const harness = new HandoffTestHarness({
      sourceAdapter: new ClaudeCodeAdapter({ projectRoot: "/tmp/test-project" }),
      targetAdapter: new CursorAdapter({ projectRoot: "/tmp/test-project" }),
    });

    const receipt = await harness.executeHandoff({
      context: {
        conversationHistory: [
          { role: "user", content: "Refactor the auth module" },
          { role: "assistant", content: "I'll start by reading the current implementation..." },
        ],
        openFiles: ["src/auth/index.ts", "src/auth/types.ts"],
      },
    });

    expect(receipt.status).toBe("accepted");
    // Assert that Cursor's state reflects the transferred context.
    const cursorState = harness.targetAdapter.getInternalStateForTest();
    expect(cursorState.composerHistory).toHaveLength(2);
    expect(cursorState.openFiles).toContain("src/auth/index.ts");
  });
});
```

---

## 7. Observability & Telemetry Standard

### 7.1 OpenTelemetry Instrumentation Requirements

All adapters must instrument their five core interface methods with OpenTelemetry (OTEL) spans. The `@laup/adapter-sdk` re-exports the OpenTelemetry API from `@laup/adapter-sdk/telemetry` to ensure version consistency across all adapters. Adapters must use this re-export and must not declare `@opentelemetry/*` as direct dependencies.

Every span created by an adapter must include the following required attributes:

| Attribute Name | Type | Description |
|----------------|------|-------------|
| `laup.adapter.tool` | string | The `toolId` from `adapterManifest.json` |
| `laup.adapter.version` | string | The `adapterVersion` from `adapterManifest.json` |
| `laup.operation` | string | The name of the interface method being executed |
| `laup.duration_ms` | number | Duration of the operation in milliseconds |

Additional recommended attributes for specific operations:

| Attribute Name | Applicable Operation | Description |
|----------------|---------------------|-------------|
| `laup.config.file_path` | `read`, `write` | The resolved path of the config file |
| `laup.config.byte_size` | `read`, `write` | The size of the config in bytes |
| `laup.mcp.server_id` | `registerMcpServer`, `unregisterMcpServer` | The serverId being operated on |
| `laup.handoff.id` | `initiateHandoff`, `receiveHandoff` | The `handoffId` from the HandoffPackage |
| `laup.handoff.target_tool` | `initiateHandoff` | The `targetToolId` |
| `laup.handoff.source_tool` | `receiveHandoff` | The `sourceToolId` |
| `laup.validation.error_count` | `validate` | Number of error-severity diagnostics |
| `laup.validation.warning_count` | `validate` | Number of warning-severity diagnostics |

### 7.2 Span Implementation Example

The following example shows a correctly instrumented `read()` implementation for the Claude Code adapter:

```typescript
// packages/adapters/claude-code/src/index.ts (excerpt)

import {
  trace,
  SpanStatusCode,
  type Span,
} from "@laup/adapter-sdk/telemetry";
import { readFile } from "node:fs/promises";
import { resolve } from "node:path";
import { ADAPTER_MANIFEST } from "./manifest";
import { parseClaudeCodeConfig } from "./parse";
import type { ClaudeCodeConfig } from "./types";

const tracer = trace.getTracer(
  `laup.adapter.${ADAPTER_MANIFEST.toolId}`,
  ADAPTER_MANIFEST.adapterVersion
);

export class ClaudeCodeAdapter implements ToolAdapter<ClaudeCodeConfig> {
  private readonly configFilePath: string;

  constructor(private readonly options: { projectRoot: string }) {
    this.configFilePath = resolve(options.projectRoot, "CLAUDE.md");
  }

  async read(): Promise<ClaudeCodeConfig> {
    return tracer.startActiveSpan("laup.adapter.read", async (span: Span) => {
      const startMs = Date.now();
      try {
        span.setAttributes({
          "laup.adapter.tool": ADAPTER_MANIFEST.toolId,
          "laup.adapter.version": ADAPTER_MANIFEST.adapterVersion,
          "laup.operation": "read",
          "laup.config.file_path": this.configFilePath,
        });

        const raw = await readFile(this.configFilePath, "utf-8");

        span.setAttributes({
          "laup.config.byte_size": Buffer.byteLength(raw, "utf-8"),
          "laup.duration_ms": Date.now() - startMs,
        });
        span.setStatus({ code: SpanStatusCode.OK });

        return parseClaudeCodeConfig(raw);
      } catch (err) {
        span.setAttributes({ "laup.duration_ms": Date.now() - startMs });
        span.recordException(err as Error);
        span.setStatus({
          code: SpanStatusCode.ERROR,
          message: (err as Error).message,
        });
        throw new AdapterReadError(
          "LAUP_ADAPTER_READ_MISSING",
          `Failed to read CLAUDE.md at ${this.configFilePath}: ${(err as Error).message}`
        );
      } finally {
        span.end();
      }
    });
  }

  // ... other methods
}
```

### 7.3 Cost Event Emission

Adapters that can observe token usage from the underlying tool must emit `CostEvent` records to the LAUP Cost Observability pipeline. This applies to adapters for tools that expose token consumption metrics in their API or log output — currently Claude Code, Gemini CLI, and GitHub Copilot among the Tier 1 set.

```typescript
import { CostEventEmitter } from "@laup/adapter-sdk/cost";

// Emitting a cost event from within a write() or watch() callback:
const emitter = CostEventEmitter.getInstance();

emitter.emit({
  /** ISO-8601 timestamp of when the tokens were consumed. */
  timestamp: new Date().toISOString(),
  /** The toolId of the adapter reporting the usage. */
  toolId: "claude-code",
  /** The LAUP workspace ID. */
  workspaceId: context.workspaceId,
  /** The model name as reported by the tool. */
  model: "claude-opus-4-6",
  /** Number of input/prompt tokens consumed. */
  inputTokens: 1240,
  /** Number of output/completion tokens consumed. */
  outputTokens: 387,
  /**
   * The cost in USD, if the adapter can compute it.
   * Null if the adapter cannot determine the cost directly.
   */
  costUsd: null,
});
```

Adapters that declare `features.costTelemetry: true` in their manifest are contractually required to emit `CostEvent` records whenever they can observe token usage. Adapters must not emit fabricated or estimated token counts; they must only emit counts that are directly observable from the tool's output.

### 7.4 Adapter Heartbeat

Every adapter must emit a heartbeat metric every 60 seconds. The heartbeat is a gauge metric named `laup.adapter.heartbeat` with the following dimensions:

| Attribute | Value |
|-----------|-------|
| `laup.adapter.tool` | The `toolId` |
| `laup.adapter.version` | The `adapterVersion` |
| `laup.adapter.state` | Current state from `status().state` |
| `laup.adapter.last_sync_at` | Unix timestamp (seconds) of last successful sync |

The heartbeat must be emitted using the OpenTelemetry Metrics API re-exported from `@laup/adapter-sdk/telemetry`. The `@laup/adapter-sdk` base class `BaseAdapter` (which adapters may optionally extend) provides a `startHeartbeat()` method that handles the 60-second interval automatically. Adapters that do not extend `BaseAdapter` must implement the heartbeat loop themselves.

```typescript
import { metrics } from "@laup/adapter-sdk/telemetry";

const meter = metrics.getMeter(
  `laup.adapter.${ADAPTER_MANIFEST.toolId}`,
  ADAPTER_MANIFEST.adapterVersion
);

const heartbeatGauge = meter.createObservableGauge("laup.adapter.heartbeat", {
  description: "Adapter liveness heartbeat. Value is always 1.",
});

heartbeatGauge.addCallback(async (result) => {
  const adapterStatus = await adapter.status();
  result.observe(1, {
    "laup.adapter.tool": ADAPTER_MANIFEST.toolId,
    "laup.adapter.version": ADAPTER_MANIFEST.adapterVersion,
    "laup.adapter.state": adapterStatus.state,
    "laup.adapter.last_sync_at": adapterStatus.lastSyncAt
      ? Math.floor(new Date(adapterStatus.lastSyncAt).getTime() / 1000)
      : 0,
  });
});
```

### 7.5 Annotated OTEL Span Example

The following JSON represents a complete OTEL span as it would appear in the LAUP telemetry backend after a successful `write()` operation by the Aider adapter. This format is used by the LAUP observability dashboard and is stored in the LAUP telemetry store for 90 days.

```json
{
  "traceId": "4bf92f3577b34da6a3ce929d0e0e4736",
  "spanId": "00f067aa0ba902b7",
  "parentSpanId": "b9c7c989f97918e1",
  "operationName": "laup.adapter.write",
  "startTimeUnixNano": "1740441600000000000",
  "endTimeUnixNano": "1740441601234000000",
  "status": {
    "code": "OK"
  },
  "attributes": {
    "laup.adapter.tool": "aider",
    "laup.adapter.version": "2.0.1",
    "laup.operation": "write",
    "laup.duration_ms": 1234,
    "laup.config.file_path": "/home/user/project/.aider.conf.yml",
    "laup.config.byte_size": 842
  },
  "resource": {
    "service.name": "laup-config-hub",
    "service.version": "3.1.0",
    "deployment.environment": "production"
  },
  "events": [],
  "links": []
}
```

The `parentSpanId` field links this span to the Configuration Hub's synchronization span, allowing the full sync operation to be traced end-to-end across all adapters involved in a single sync cycle.

---

## 8. Vendor Partnership Tiers

### 8.1 Tier 1 — LAUP-Maintained Adapters

Tier 1 adapters are the built-in adapters that ship with the LAUP platform and are maintained directly by the LAUP core engineering team. At the time of this document's publication (version 1.0.0), the following nine tools have Tier 1 adapters:

1. **Claude Code** (`packages/adapters/claude-code/`) — reads and writes `CLAUDE.md`
2. **GitHub Copilot** (`packages/adapters/github-copilot/`) — reads and writes `.github/copilot-instructions.md`
3. **Gemini CLI** (`packages/adapters/gemini-cli/`) — reads and writes `GEMINI.md`
4. **OpenCode** (`packages/adapters/opencode/`) — reads and writes `opencode.md`
5. **Cursor** (`packages/adapters/cursor/`) — reads and writes `.cursorrules` and `.cursor/rules/*.mdc`
6. **Windsurf** (`packages/adapters/windsurf/`) — reads and writes `.windsurfrules`
7. **Aider** (`packages/adapters/aider/`) — reads and writes `.aider.conf.yml`
8. **Continue.dev** (`packages/adapters/continue/`) — reads and writes `.continue/config.json`
9. **Devin** (`packages/adapters/devin/`) — interfaces with the Devin API (no local configuration file)

Adding a new Tier 1 adapter requires a PSC approval vote with at least a two-thirds supermajority, as defined in DOC-501. Removing an existing Tier 1 adapter is subject to the deprecation and notice requirements in Section 10. Tier 1 adapters must implement all requirements in Sections 2 through 7 without exception or waiver.

The LAUP core team commits to the following Tier 1 service levels:

- Adapter bugs affecting configuration correctness will be fixed within 5 business days of confirmed report.
- Adapter updates required by changes to the tool's native configuration format will be shipped within 30 days of the tool releasing the format change.
- Tier 1 adapters undergo automated end-to-end testing in the LAUP CI pipeline on every commit to the main branch.

### 8.2 Tier 2 — Vendor-Maintained Adapters

Tier 2 adapters are developed and maintained by the AI tool vendor using the LAUP Adapter SDK. They represent an official partnership between the vendor and the LAUP project. To become a Tier 2 adapter, a vendor must submit their adapter for review by TWG-Adapters (see Section 9 for the full certification process). Upon approval, Tier 2 adapters receive:

- A "LAUP Partner" badge on the tool's landing page and in the LAUP Marketplace listing.
- Priority placement in the LAUP Marketplace search results.
- Access to the LAUP Partner Developer Portal, including beta SDK releases, a dedicated support channel, and direct access to TWG-Adapters for technical questions.
- Inclusion in LAUP's official compatibility matrix, published at `https://laup.dev/compat`.

Tier 2 vendor responsibilities include:

- Maintaining the adapter's compatibility with new LAUP Adapter SDK versions within the N-2 support window (see Section 10.1).
- Passing quarterly automated compatibility checks run by the LAUP Adapter Registry.
- Passing annual re-certification (see Section 9.9).
- Responding to security vulnerability disclosures within 14 days.
- Providing a support contact at `adapters@laup.dev` for integration issues.

### 8.3 Tier 3 — Community Adapters

Tier 3 adapters are developed by any individual or organization and published to the LAUP Adapter Registry without a formal technical review. They must pass the automated conformance test suite (the same suite used in Tier 2 certification, without the manual review steps) to be listed in the registry. They are not featured in the LAUP Marketplace and do not display a partner badge.

Tier 3 adapters operate under a community support model. Security vulnerabilities in Tier 3 adapters are handled as follows:

1. The reporter discloses the vulnerability to `security@laup.dev`.
2. LAUP notifies the adapter's registered maintainer.
3. The maintainer has 30 days to publish a fix or retire the affected adapter version.
4. If no fix is published within 30 days, TWG-Adapters escalates to the PSC, which may remove the affected adapter version from the registry.

The LAUP project does not warrant the correctness, security, or compatibility of Tier 3 adapters. Users who install Tier 3 adapters accept that they are doing so at their own risk.

### 8.4 Tier Comparison Table

The following table provides a complete side-by-side comparison of all tier requirements and benefits:

| Attribute | Tier 1 | Tier 2 | Tier 3 |
|-----------|--------|--------|--------|
| **Maintainer** | LAUP core team | Tool vendor | Community / individual |
| **Approval authority** | PSC supermajority | TWG-Adapters | Automated only |
| **Marketplace listing** | Featured (built-in) | Featured with partner badge | Registry only (no Marketplace) |
| **configReadWrite** | Required | Required | Required |
| **validation** | Required | Required | Required |
| **mcpSupport** | Required (if tool supports MCP) | Optional | Optional |
| **memoryHooks** | Required (if tool supports memory) | Optional | Optional |
| **handoffSupport (AHP)** | Required | Optional (AHP-Certified badge if implemented) | Optional |
| **costTelemetry** | Required (if observable) | Optional | Optional |
| **Manual technical review** | PSC review | TWG-Adapters 2-week review | None |
| **Security review** | Yes | Yes (for credential-handling adapters) | None |
| **Annual re-certification** | Yes (core team performs) | Yes (vendor performs, LAUP validates) | No |
| **Quarterly compat check** | Yes | Yes | No |
| **Bug fix SLA** | 5 business days | Vendor responsibility; 14-day escalation | Community; 30-day PSC escalation |
| **SDK support policy** | N-2 guaranteed | N-2 guaranteed | Best-effort |
| **Removal notice** | 12 months (if > 10K users) | 6 months | 30 days |
| **SDK beta access** | Yes | Yes (Partner Portal) | No |
| **Partner contact at LAUP** | N/A | Dedicated TWG-Adapters channel | `adapters@laup.dev` (community) |

---

## 9. Adapter Certification Process

### 9.1 Overview

The certification process is the formal gate through which a new Tier 2 adapter is reviewed, tested, and approved for publication to the LAUP Adapter Registry with Marketplace featuring. The process is designed to be thorough enough to protect LAUP users from poorly implemented or insecure adapters while being fast enough — the target end-to-end timeline for a well-prepared submission is six weeks — to not deter vendors from pursuing Tier 2 status.

The steps below apply to Tier 2 adapter submissions. Tier 3 adapters follow a streamlined path consisting only of Steps 3 (automated conformance tests) and 7 (registry publication), with no manual review, security review, or PSC vote.

### 9.2 Step 1 — Initial Submission

The vendor submits the following artifacts to `adapters@laup.dev`:

1. The completed `adapterManifest.json` for the adapter.
2. A link to the adapter's source repository (which must be publicly accessible for open source adapters, or shared with TWG-Adapters under NDA for proprietary adapters).
3. The adapter's published npm package name and version (the package must already be published to a public or private npm registry accessible to LAUP's CI infrastructure).
4. A completed Adapter Submission Checklist (template available at `https://docs.laup.dev/adapter-submission-checklist`), confirming that the vendor has read this document (DOC-502), DOC-302, and DOC-503.
5. Contact information for the vendor's technical point of contact during the review.

Upon receipt, TWG-Adapters assigns the submission a tracking number of the form `CERT-YYYYMM-NNN` and acknowledges receipt within 2 business days.

### 9.3 Step 2 — TWG-Adapters Technical Review

TWG-Adapters conducts a manual technical review of the adapter within 2 weeks of the acknowledgement. The review covers:

- **Manifest completeness and correctness:** All required fields are present; `toolVersionRange` is accurate; declared features match the implementation.
- **Interface implementation quality:** All five `ToolAdapter` methods are correctly implemented; error handling uses the standard error codes; timeout requirements are met.
- **Round-trip fidelity:** The reviewer performs a manual inspection of the normalization and denormalization logic to confirm that no data loss occurs for the tool's representative configuration files.
- **Extension field handling:** Tool-specific fields that are not in the canonical schema are correctly preserved in `x-<toolId>` extension fields.
- **Security:** No credentials are stored in configuration files; input sanitization uses the SDK-provided `sanitize()` function; filesystem scope is limited to declared paths.
- **Telemetry:** All five interface methods are instrumented with OTEL spans; required attributes are present; heartbeat is implemented.

The reviewer may request changes (an "Awaiting Changes" status). The vendor has 30 days to address reviewer feedback. If changes are not submitted within 30 days, the submission is automatically closed and must be re-submitted.

### 9.4 Step 3 — Automated Conformance Test Suite

Independently of the manual review, the LAUP CI system runs the full automated conformance test suite against the submitted adapter package. The conformance suite runs in an isolated environment with access to a standard set of fixture project directories and tests:

- All five interface methods against valid and invalid configuration fixtures.
- Round-trip fidelity for 10 representative configurations per tool.
- Timeout compliance: all operations must complete within their declared limits.
- Error handling: invalid input configurations must produce validation errors, not exceptions.
- Heartbeat emission: the adapter must emit a heartbeat within 70 seconds of startup.
- OTEL span emission: spans must include all required attributes.

A conformance test report is generated and attached to the certification tracking record. A passing conformance run is a prerequisite for proceeding to Step 4; adapters with conformance failures are returned to the vendor for remediation.

### 9.5 Step 4 — Security Review

Adapters that declare `features.mcpSupport: true` or that interface with tool APIs requiring authentication (as is the case for the Devin adapter) undergo a security review conducted by the LAUP Security Working Group. The security review examines:

- **Credential handling:** Credentials are received via `injectMcpCredentials()` and are not written to any file or logged.
- **Input sanitization:** All string values from LAUP canonical configuration are sanitized before being written to tool files.
- **Filesystem scope:** The adapter does not attempt to access files outside its declared `configFilePaths`.
- **Dependency audit:** The adapter's npm dependency tree is scanned for known vulnerabilities using `npm audit --audit-level=high`. Any high or critical severity vulnerabilities must be resolved before certification can proceed.
- **Supply chain:** The adapter package must declare its dependencies with pinned or narrow version ranges to reduce supply chain risk.

The security review has a 2-week SLA from the date it is initiated. Adapters that do not handle credentials and do not support MCP may waive the security review at TWG-Adapters' discretion, with the waiver documented in the certification record.

### 9.6 Step 5 — Integration Testing in LAUP Staging Environment

Once the manual review, conformance tests, and security review are complete, the LAUP team installs the adapter into the LAUP staging environment and runs a set of end-to-end integration tests. These tests exercise the adapter in the context of a full LAUP workspace:

1. **Configuration sync:** The LAUP Configuration Hub (DOC-202) synchronizes a test configuration to the adapter's tool and back. The resulting file is compared to the expected output.
2. **Skill injection:** The Skill Library (DOC-203) injects a set of test skills and verifies that the rendered output matches the expected format.
3. **MCP server registration (if applicable):** The LAUP MCP Registry registers a test MCP server, verifies that the adapter writes the correct configuration, and checks the server health propagation.
4. **Handoff (if applicable):** The AHP Coordinator performs a handoff from this adapter to a Tier 1 adapter and back, verifying that the agent state round-trips correctly.
5. **Observability:** The LAUP telemetry dashboard is inspected to confirm that spans, cost events, and heartbeats are appearing correctly.

Integration test results are shared with the vendor within 5 business days. Failed integration tests are returned to the vendor for remediation with a detailed report.

### 9.7 Step 6 — PSC Approval Vote

After all previous steps pass, TWG-Adapters prepares a Certification Recommendation memo and submits it to the PSC for a formal approval vote. The PSC votes within 1 week of receiving the memo. Tier 2 adapter approvals require a simple majority of PSC members present at the vote. The PSC may reject a Certification Recommendation only if it identifies a material concern that was not surfaced during the technical review, conformance testing, or security review — for example, a conflict of interest, a policy violation, or a marketplace integrity concern.

In practice, if an adapter has passed all prior steps successfully, PSC approval is expected to be routine. The PSC vote is a governance checkpoint, not a second technical review.

### 9.8 Step 7 — Publication to Adapter Registry

Following PSC approval, TWG-Adapters publishes the adapter to the LAUP Adapter Registry:

1. The adapter's `adapterManifest.json` is added to the registry's index at `https://registry.laup.dev/adapters/<toolId>/<version>/manifest.json`.
2. The adapter is assigned a Marketplace listing with the vendor-provided description, logo, and documentation links.
3. The adapter's `tier` field in the registry is set to `"tier2"`.
4. The vendor is notified by email and via the Partner Developer Portal.
5. The adapter appears in LAUP Marketplace search results within 24 hours of registry publication.

### 9.9 Certification Renewal and Mandatory Re-Certification

Tier 2 adapters are subject to annual re-certification. The annual re-certification consists of:

- Re-running the automated conformance test suite against the current adapter version.
- A lightweight technical review confirming that the adapter's `toolVersionRange` is current.
- Confirmation from the vendor that no new security vulnerabilities have been identified.

If an adapter passes annual re-certification without issues, the certification is renewed automatically; no PSC vote is required for renewal.

**Mandatory re-certification** — which does require a full TWG-Adapters review and PSC vote — is triggered by any of the following events:

1. **Major LAUP Adapter SDK version release:** When the LAUP Adapter SDK advances to a new major version (e.g., from `2.x` to `3.x`), all Tier 2 adapters must re-certify against the new SDK version within 6 months of the SDK release. Adapters that do not re-certify within this window are automatically downgraded to Tier 3.
2. **Breaking changes to the tool's native configuration format:** When the target tool releases a version that changes its configuration format in a backward-incompatible way, the adapter must re-certify a new version that supports the updated format within 90 days.
3. **Material security vulnerability disclosure:** If a security vulnerability is discovered in the adapter that affects LAUP users' security or data, the adapter is suspended from the Marketplace until a fixed version passes security review and re-certification.

---

## 10. Deprecation and Compatibility Commitments

### 10.1 Adapter SDK Semantic Versioning and the N-2 Support Policy

The LAUP Adapter SDK (`@laup/adapter-sdk`) follows strict semantic versioning (semver). Breaking changes to the SDK's public API — including the `ToolAdapter` interface, any of its method signatures, the `adapterManifest.json` schema, and the extension interfaces defined in Sections 4, 5, and 6 — are only permitted in major version releases.

LAUP commits to an **N-2 support policy**: the LAUP runtime will simultaneously support adapters built against the current major SDK version and the two preceding major versions. For example, when SDK version 4.0.0 is released, the LAUP runtime will continue to support adapters built against SDK versions 3.x and 2.x, but will no longer support adapters built against SDK version 1.x.

The N-2 policy applies from the date of the new major version's release. Adapters built against the oldest supported SDK version (N-2) have 12 months from the release of a new major version to migrate before the N-2 version falls out of support.

### 10.2 Advance Notice Before Breaking SDK Changes

LAUP commits to providing **6 months of advance notice** before releasing a new major SDK version that introduces breaking changes. The notice is provided through the following channels simultaneously:

1. A deprecation notice published to the LAUP developer blog at `https://laup.dev/blog`.
2. A `deprecation` advisory filed against the current SDK version in the npm registry.
3. A direct email notification to all registered Tier 2 vendors via the Partner Developer Portal.
4. An announcement in the `#adapters` channel of the LAUP Developer Discord.

The notice will include:

- The planned release date of the new major SDK version.
- A summary of all breaking changes.
- A migration guide.
- The target date after which the N-3 SDK version will no longer be supported by the LAUP runtime.

### 10.3 Migration Tooling

At the start of the 6-month notice period — not at the time of the major version release — LAUP will publish a migration tool (`laup-adapter-migrate`) that automates the mechanical aspects of updating an adapter from the previous SDK major version to the new one. This tool performs codemods on the adapter's source files and updates dependency declarations in `package.json`.

The migration tool is provided on a best-effort basis; it handles common patterns but cannot automatically resolve cases where the adapter's implementation has diverged significantly from SDK conventions. In such cases, the tool produces a migration report identifying the code locations that require manual attention.

### 10.4 Automatic Downgrade to Tier 3

Adapters that fail the quarterly automated compatibility check for a given SDK version, or that fail to re-certify within the mandatory re-certification window, are automatically downgraded to Tier 3 by the LAUP Adapter Registry. The downgrade has the following effects:

- The adapter's `tier` field in the registry is changed from `"tier2"` to `"tier3"`.
- The adapter's Marketplace listing is removed (it remains in the registry search results but is not featured).
- The vendor's "LAUP Partner" badge is suspended.
- The vendor is notified by email and via the Partner Developer Portal.

A downgraded adapter can be restored to Tier 2 by submitting an updated version for re-certification through the full certification process in Section 9. There is no expedited re-certification path for previously certified adapters; the full process applies.

### 10.5 Tier 1 Adapter Deprecation Policy

The LAUP core team may deprecate a Tier 1 adapter — that is, remove it from the set of built-in adapters and cease maintaining it — only under the following conditions and with the following notice requirements:

**For tools with fewer than 10,000 active users** (as measured by the LAUP telemetry aggregate across the preceding 90 days): the PSC may vote to deprecate the Tier 1 adapter with 6 months of advance notice, following the same notice channels described in Section 10.2.

**For tools with 10,000 or more active users:** the PSC may vote to deprecate the Tier 1 adapter with **12 months of advance notice** and only by a two-thirds supermajority vote, as defined in DOC-501. The 12-month notice period must include:

1. A public deprecation announcement through all channels listed in Section 10.2.
2. A migration guide for users who rely on the deprecated tool.
3. A call for community members or the tool vendor to take over the adapter as a Tier 2 or Tier 3 adapter before the deprecation takes effect.

If a Tier 2 or Tier 3 adapter for the deprecated tool is published and passes certification before the deprecation date, the LAUP Configuration Hub will automatically migrate existing users to the community-maintained adapter.

**Force majeure exceptions:** If a tool is being deprecated because the underlying AI tool has been discontinued by its vendor, or because a critical security vulnerability in the adapter cannot be fixed within 30 days, the PSC may vote to suspend (not permanently deprecate) the Tier 1 adapter immediately with a public explanation. A suspended adapter can be re-activated by PSC vote once the underlying issue is resolved.

### 10.6 Canonical Schema and Skill Schema Compatibility

This document's compatibility commitments extend to the LAUP canonical instruction schema (DOC-503) and the Skill Schema Standard (DOC-504). Both schemas follow semver. LAUP commits to:

- Maintaining backward compatibility within a canonical schema major version. New fields may be added to the canonical schema as optional fields without a major version bump.
- Providing the same 6-month advance notice for breaking canonical schema changes as for SDK changes.
- Ensuring that the SDK's normalization and denormalization utilities handle schemas from the current and N-1 major versions simultaneously, to ease migration.

The canonical schema version in use by the LAUP runtime is exposed via the `LaupRuntime.getSchemaVersion()` API. Adapters that need to handle multiple schema versions must check this value and apply version-appropriate normalization logic.

---

## Appendix A — Adapter Package Layout Reference

The following directory structure is the canonical layout for a LAUP adapter package, as defined in DOC-302. Adapter authors should adhere to this layout to ensure compatibility with the conformance test harness and the LAUP Adapter Registry tooling.

```text
packages/adapters/<tool-name>/
├── adapterManifest.json          # Required: adapter metadata (Section 2.3)
├── package.json                  # npm package descriptor
├── tsconfig.json                 # TypeScript configuration
├── src/
│   ├── index.ts                  # Main entry point; exports the adapter class
│   ├── types.ts                  # Tool-specific TypeScript types for TConfig
│   ├── parse.ts                  # Parsing logic for the tool's native format
│   ├── normalize.ts              # Normalization to LaupCanonicalConfig
│   ├── denormalize.ts            # Denormalization from LaupCanonicalConfig
│   ├── renderSkill.ts            # RenderSkillFn implementation (Section 5.3)
│   ├── handoff.ts                # AgentHandoffAdapter implementation (Section 6, if applicable)
│   ├── mcp.ts                    # McpAwareAdapter implementation (Section 4, if applicable)
│   ├── manifest.ts               # Typed re-export of adapterManifest.json
│   └── telemetry.ts              # OTEL instrumentation helpers (Section 7)
├── src/__tests__/
│   ├── read.test.ts              # Unit tests for read()
│   ├── write.test.ts             # Unit tests for write()
│   ├── validate.test.ts          # Unit tests for validate()
│   ├── roundtrip.test.ts         # Round-trip integration test (Section 3.1)
│   ├── renderSkill.test.ts       # Skill rendering tests (Section 5)
│   └── handoff.test.ts           # Handoff integration test (Section 6.5, if applicable)
├── fixtures/
│   ├── valid/                    # Valid configuration fixtures for testing
│   └── invalid/                  # Invalid configuration fixtures for error handling tests
├── handoff-state-schema.json     # JSON Schema for agentState (Section 6.3, if applicable)
└── CHANGELOG.md                  # Adapter version history
```

---

## Appendix B — Conformance Test Suite Quick Reference

The following commands are the most frequently used conformance test invocations. Full documentation for the `@laup/adapter-conformance` package is available at `https://docs.laup.dev/adapter-conformance`.

```bash
# Install the conformance test harness as a dev dependency
npm install --save-dev @laup/adapter-conformance

# Run the full conformance suite against the built adapter
npx laup-conformance run --adapter ./dist/index.js --manifest ./adapterManifest.json

# Run only the round-trip tests
npx laup-conformance run --adapter ./dist/index.js --suite round-trip

# Run conformance tests with verbose output for debugging
npx laup-conformance run --adapter ./dist/index.js --verbose

# Generate a conformance report in JUnit XML format for CI integration
npx laup-conformance run --adapter ./dist/index.js --reporter junit --output ./conformance-report.xml

# Run the handoff test harness with a specific counterpart adapter
npx laup-conformance handoff \
  --source-adapter ./dist/index.js \
  --target-adapter @laup/adapter-cursor \
  --fixture fixtures/handoff/claude-to-cursor.json
```

---

## Appendix C — Contact and Escalation Reference

| Purpose | Contact |
|---------|---------|
| New adapter submission (Tier 2) | `adapters@laup.dev` |
| Technical questions (Tier 2 Partner Portal) | `partner-support@laup.dev` |
| Security vulnerability disclosure | `security@laup.dev` |
| PSC governance questions | `psc@laup.dev` |
| TWG-Adapters public mailing list | `twg-adapters@laup.dev` |
| General developer community | `https://discord.laup.dev` in `#adapters` |
| Adapter Registry | `https://registry.laup.dev` |
| SDK documentation | `https://docs.laup.dev/adapter-sdk` |
| Canonical schema reference (DOC-503) | `https://docs.laup.dev/schema/canonical/v1` |
| Skill schema reference (DOC-504) | `https://docs.laup.dev/schema/skill/v1` |

---

## Revision History

| Version | Date | Author | Summary |
|---------|------|--------|---------|
| 1.0.0 | 2026-02-25 | LAUP Core Team / TWG-Adapters | Initial approved version |

---

*This document is maintained by TWG-Adapters under the authority of the LAUP Platform Steering Committee. Proposed changes must be submitted as pull requests to the LAUP documentation repository and reviewed per the governance process defined in DOC-501.*
