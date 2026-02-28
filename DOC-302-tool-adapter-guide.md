# DOC-302: Tool Adapter Development Guide

# LAUP — LLM Agent Unification Provider

| Field          | Value                                            |
|----------------|--------------------------------------------------|
| Document ID    | DOC-302                                          |
| Version        | 1.0.0                                            |
| Status         | Draft                                            |
| Date           | 2026-02-25                                       |
| Authors        | Platform Engineering Team                        |
| Audience       | Platform Engineers, Tool Vendor Engineers, Third-Party Integrators |
| Classification | External — Phase 3 Development                   |
| Parent Doc     | DOC-202 Configuration Hub Technical Design       |
| Related Docs   | DOC-201 System Architecture, DOC-103 Capability Requirements |

---

## Table of Contents

1. [Overview](#1-overview)
2. [Adapter Interface Specification](#2-adapter-interface-specification)
3. [Adapter Capabilities](#3-adapter-capabilities)
4. [Step-by-Step Implementation Tutorial](#4-step-by-step-implementation-tutorial)
5. [Tool-Specific Adapter Guides](#5-tool-specific-adapter-guides)
6. [Testing Your Adapter](#6-testing-your-adapter)
7. [Publishing Your Adapter](#7-publishing-your-adapter)

---

## 1. Overview

### 1.1 Purpose and Audience

This document is the primary development guide for building tool adapters for the LLM Agent Unification Provider (LAUP). It is written for three audiences.

**Platform engineers** at the LAUP organization who are building or maintaining official adapters for the nine launch tools will find this document to be the authoritative specification for adapter behavior, error handling, and lifecycle management. Sections 2 through 5 are essential reading before implementing any adapter.

**Tool vendor engineers** at companies whose products are already integrated into LAUP — or who wish to build first-party adapters for their own tools — will use this document to understand the exact interface contract they must satisfy, the capabilities their adapter should declare, and how LAUP interacts with their tool at runtime. Sections 2, 3, and 5 are the most relevant.

**Third-party integrators** who want to build community adapters for tools not supported at launch will use this document as a complete implementation guide. Section 4 provides a worked example, and Section 7 describes the process for publishing and certifying a community adapter.

### 1.2 What a LAUP Tool Adapter Does

LAUP eliminates configuration fragmentation across the AI coding tool ecosystem. As of early 2026, each AI coding assistant — Claude Code, Cursor, Windsurf, GitHub Copilot, Gemini CLI, and others — maintains its own proprietary instruction file format. A team using three tools simultaneously must manually maintain three instruction files, keeping them synchronized by hand. Adding a fourth tool means authoring a fourth file from scratch. Updating a coding convention means making the same edit in every file.

LAUP solves this by maintaining a single canonical instruction store and automatically propagating its content to every tool's native configuration file. The canonical store is format-neutral: it represents instruction content — project context, coding conventions, workflow rules, agent behavior guidelines — in a structured schema that is a superset of every tool-specific format. When a developer edits the canonical instruction document, LAUP translates it into each tool's native format and writes it to disk.

A tool adapter is the translation layer between the canonical schema and one tool's native format. It is a software module that knows two things: how to read a tool's native configuration files and convert them to canonical format, and how to receive a canonical document and render it into the tool's native format. Every tool that LAUP supports has exactly one adapter. Every new tool that joins the ecosystem requires exactly one new adapter.

### 1.3 The Adapter-as-Bridge Concept

The adapter pattern used by LAUP follows the classical Gang of Four Adapter (also called Wrapper) design pattern, applied at the configuration translation layer. The canonical instruction schema is the universal interface. Each tool's native format is an incompatible interface. The adapter is the bridge between them.

```text
  ┌─────────────────────────────────────────────────────────────────────┐
  │                         LAUP Platform                               │
  │                                                                     │
  │   ┌───────────────────┐      ┌────────────────────────────────┐    │
  │   │  Canonical Store  │      │      Config Sync Engine        │    │
  │   │  (YAML / JSON)    │─────►│  merge → render → deliver      │    │
  │   └───────────────────┘      └────────────┬───────────────────┘    │
  │                                           │                         │
  └───────────────────────────────────────────┼─────────────────────────┘
                                              │
                    ┌─────────────────────────┼─────────────────────────┐
                    │                         │                         │
                    ▼                         ▼                         ▼
             ┌────────────┐           ┌────────────┐           ┌────────────┐
             │  Adapter A │           │  Adapter B │           │  Adapter C │
             │ claude-code│           │   cursor   │           │   aider    │
             └─────┬──────┘           └─────┬──────┘           └─────┬──────┘
                   │                        │                         │
                   ▼                        ▼                         ▼
             ┌────────────┐           ┌────────────┐           ┌────────────┐
             │  CLAUDE.md │           │.cursor/    │           │CONVENTIONS │
             │ .claude/   │           │  rules/    │           │.md         │
             │settings.json│          │  *.mdc     │           │.aider.conf │
             └────────────┘           └────────────┘           └────────────┘
```

Each adapter runs in two runtime environments, and this split is important to understand before writing any code. The **rendering and validation logic** runs server-side within the Config Sync Engine on the LAUP platform. This code has no filesystem access; it receives a canonical document object in memory and produces a rendered output object. The **delivery, watch, and write logic** runs client-side within the Local Adapter Agent on the developer's machine. This code writes files to disk, monitors those files for out-of-band changes, and maintains a local cache for graceful degradation when the platform is unreachable.

The `ToolAdapter` interface defined in Section 2 unifies both sides. When implementing an adapter, you will implement all interface methods; the LAUP runtime determines which methods are invoked on the platform side versus the client side based on the method's functional category.

---

## 2. Adapter Interface Specification

### 2.1 The Full Interface

Every LAUP tool adapter must implement the `ToolAdapter` interface, defined in the `@laup/adapter-sdk` package. The complete interface is:

```typescript
import {
  AdapterCapability,
  AdapterConfig,
  AdapterStatus,
  AgentContext,
  AgentHandoffPacket,
  CanonicalInstruction,
  ChangeHandler,
  ConfigScope,
  CostEvent,
  HealthStatus,
  InstalledSkill,
  McpServerRegistration,
  Memory,
  MemoryQuery,
  PolicyDecision,
  PolicyRequest,
  PortableSkill,
  SkillInstallResult,
  Unsubscribe,
  ValidationResult,
  WriteResult,
} from '@laup/adapter-sdk';

interface ToolAdapter {
  // ---------------------------------------------------------------------------
  // Adapter metadata (read-only properties)
  // ---------------------------------------------------------------------------

  readonly toolId: string;
  readonly toolVersion: string;
  readonly adapterVersion: string;
  readonly supportedCapabilities: AdapterCapability[];

  // ---------------------------------------------------------------------------
  // Lifecycle
  // ---------------------------------------------------------------------------

  initialize(config: AdapterConfig): Promise<void>;
  healthCheck(): Promise<HealthStatus>;
  shutdown(): Promise<void>;

  // ---------------------------------------------------------------------------
  // Configuration Hub integration (required)
  // ---------------------------------------------------------------------------

  read(scope: ConfigScope): Promise<CanonicalInstruction>;
  write(instruction: CanonicalInstruction, scope: ConfigScope): Promise<WriteResult>;
  watch(scope: ConfigScope, onChange: ChangeHandler): Promise<Unsubscribe>;
  validate(instruction: CanonicalInstruction): Promise<ValidationResult>;
  status(): Promise<AdapterStatus>;

  // ---------------------------------------------------------------------------
  // Skill Library integration (required)
  // ---------------------------------------------------------------------------

  installSkill(skill: PortableSkill): Promise<SkillInstallResult>;
  removeSkill(skillId: string): Promise<void>;
  listInstalledSkills(): Promise<InstalledSkill[]>;

  // ---------------------------------------------------------------------------
  // Memory Layer integration (optional)
  // ---------------------------------------------------------------------------

  readMemory?(query: MemoryQuery): Promise<Memory[]>;
  writeMemory?(memory: Memory): Promise<void>;

  // ---------------------------------------------------------------------------
  // Handoff Protocol integration (optional)
  // ---------------------------------------------------------------------------

  packageAhp?(context: AgentContext): Promise<AgentHandoffPacket>;
  receiveAhp?(packet: AgentHandoffPacket): Promise<void>;

  // ---------------------------------------------------------------------------
  // Policy enforcement integration (optional)
  // ---------------------------------------------------------------------------

  evaluatePolicy?(request: PolicyRequest): Promise<PolicyDecision>;

  // ---------------------------------------------------------------------------
  // Cost event emission (optional)
  // ---------------------------------------------------------------------------

  emitCostEvent?(event: CostEvent): Promise<void>;

  // ---------------------------------------------------------------------------
  // MCP Registry integration (optional)
  // ---------------------------------------------------------------------------

  registerMcpServer?(registration: McpServerRegistration): Promise<void>;
  removeMcpServer?(serverId: string): Promise<void>;
}
```

The sections below document every method in detail.

### 2.2 Metadata Properties

#### `toolId: string`

A stable, lowercase, hyphenated identifier for the tool this adapter manages. This identifier is used throughout LAUP to route canonical documents to the correct adapter, to namespace tool-specific extension data in the canonical schema (`extensions.tool:{toolId}`), and to register the adapter in the adapter registry. The value must be unique across all registered adapters and must never change after an adapter is published.

Examples: `"claude-code"`, `"cursor"`, `"windsurf"`, `"gemini-cli"`, `"github-copilot"`, `"opencode"`, `"aider"`, `"continue-dev"`, `"devin"`.

#### `toolVersion: string`

The version range of the target tool that this adapter supports, expressed as a semantic version range string compatible with the `semver` specification. This allows the LAUP registry to warn developers when a newer version of the tool is installed that may not be covered by the adapter's tested range.

Examples: `">=1.0.0 <2.0.0"`, `">=0.40.0"`, `"*"` (any version).

#### `adapterVersion: string`

The semantic version of this adapter implementation itself. This is independent of the tool version. Increment the patch version for bug fixes, the minor version for new optional capabilities, and the major version for breaking changes to the adapter's behavior or interface.

Example: `"1.2.3"`.

#### `supportedCapabilities: AdapterCapability[]`

An array of `AdapterCapability` enum values declaring which optional integration points this adapter implements. The LAUP runtime inspects this array at registration time to determine which optional methods to invoke. If a method is declared as a capability but not implemented (i.e., the method throws `NotImplementedError`), the LAUP runtime will mark the adapter as misconfigured and refuse to register it.

See Section 3 for the full list of capabilities and what each one requires.

### 2.3 Lifecycle Methods

#### `initialize(config: AdapterConfig): Promise<void>`

Called by the LAUP runtime as the first method invocation after the adapter is instantiated. The adapter must use this method to perform all startup work: reading configuration values, establishing connections to external services, verifying that required directories and files are accessible, and preparing any internal state the adapter needs before it can serve requests.

`config` is an `AdapterConfig` object containing:

```typescript
interface AdapterConfig {
  // The root directory of the project for which this adapter is being activated.
  // All relative file paths in subsequent operations are resolved relative to this.
  projectRoot: string;

  // The path to the LAUP home directory on the developer's machine.
  // Typically ~/.laup; used for storing the local graceful degradation cache.
  laupHome: string;

  // A key-value map of adapter-specific configuration values from the
  // developer's laup.config.json or from LAUP environment variables.
  // Adapter-specific keys are namespaced: e.g., { "cursor.rulesDir": ".cursor/rules" }
  adapterConfig: Record<string, string>;

  // The logger instance the adapter must use for all log output.
  // Do not use console.log directly; use this logger so that LAUP can
  // control log levels and direct output to the correct destination.
  logger: AdapterLogger;
}
```

If initialization fails for any reason (for example, the tool is not installed or the configuration directory does not exist), `initialize` must throw an `AdapterInitializationError` with a descriptive message. An adapter that fails to initialize is placed in the `error` state and excluded from sync operations until the underlying problem is resolved and the adapter is re-initialized.

`initialize` must be idempotent: calling it multiple times on the same instance (for example, after a configuration change) must leave the adapter in a clean, consistent state.

**Example:**

```typescript
async initialize(config: AdapterConfig): Promise<void> {
  this.projectRoot = config.projectRoot;
  this.logger = config.logger;
  this.rulesDir = path.resolve(
    config.projectRoot,
    config.adapterConfig['cursor.rulesDir'] ?? '.cursor/rules'
  );

  // Verify the tool is installed by checking for a known binary or directory.
  const cursorSettingsDir = path.join(os.homedir(), '.cursor');
  if (!fs.existsSync(cursorSettingsDir)) {
    throw new AdapterInitializationError(
      'Cursor settings directory not found at ~/.cursor. ' +
      'Ensure Cursor is installed before registering this adapter.'
    );
  }

  this.logger.info('Cursor adapter initialized', { projectRoot: this.projectRoot });
}
```

#### `healthCheck(): Promise<HealthStatus>`

Called periodically by the LAUP sync engine (approximately every 30 seconds) to verify that the adapter is operational. The health check must be fast (complete within 2 seconds) and must not perform any writes or make any changes to the tool's configuration.

The adapter must return a `HealthStatus` object:

```typescript
interface HealthStatus {
  healthy: boolean;

  // A short human-readable message describing the current health state.
  // Shown in `laup config status` output.
  message: string;

  // Optional structured details for diagnostic purposes.
  details?: Record<string, unknown>;
}
```

A healthy adapter returns `{ healthy: true, message: 'OK' }`. An unhealthy adapter returns `{ healthy: false, message: '<reason>' }`. The health check should verify conditions that are necessary for the adapter to function: that required directories exist and are readable/writable, that any external connections are live, and that the tool's configuration file has not been corrupted or moved.

**Example:**

```typescript
async healthCheck(): Promise<HealthStatus> {
  try {
    await fs.promises.access(
      this.projectRoot,
      fs.constants.R_OK | fs.constants.W_OK
    );
    return { healthy: true, message: 'OK', details: { projectRoot: this.projectRoot } };
  } catch (err) {
    return {
      healthy: false,
      message: `Project root is not accessible: ${(err as Error).message}`,
    };
  }
}
```

#### `shutdown(): Promise<void>`

Called by the LAUP runtime when the Local Adapter Agent is stopping — for example, when the developer runs `laup stop`, logs out, or uninstalls the CLI. The adapter must use this method to perform a clean shutdown: stop all file system watchers, flush any pending writes, close connections, and release resources.

`shutdown` must complete within 5 seconds. If the shutdown takes longer, the LAUP runtime will forcibly terminate the adapter process. The adapter must not delete any files it manages during shutdown; those files persist to ensure the tool continues operating after LAUP stops.

After `shutdown` is called, the adapter instance must not be used again. The LAUP runtime will create a new instance if the adapter is re-started.

**Example:**

```typescript
async shutdown(): Promise<void> {
  this.logger.info('Shutting down Cursor adapter');

  if (this.watcher) {
    await this.watcher.close();
    this.watcher = null;
  }

  this.logger.info('Cursor adapter shut down cleanly');
}
```

### 2.4 Configuration Hub Integration Methods

These five methods form the core of the adapter interface. They enable the Configuration Hub to read from and write to the tool's native configuration format, watch for out-of-band changes, validate proposed writes before they happen, and report sync status.

#### `read(scope: ConfigScope): Promise<CanonicalInstruction>`

Reads the tool's current native configuration files and returns their content converted to the canonical instruction schema. This method is used by the `laup config import` command to bootstrap the canonical store from existing tool-specific files, and it is used by the sync engine's conflict detection pipeline to determine whether a locally detected change conflicts with the canonical version.

`scope` is a `ConfigScope` object:

```typescript
interface ConfigScope {
  // The organizational scope of the read: 'project', 'team', 'org', or 'developer'
  level: 'project' | 'team' | 'org' | 'developer';

  // The path on the developer's filesystem at which the project is rooted.
  // Only meaningful when level is 'project' or 'developer'.
  projectPath?: string;
}
```

The adapter must read the tool's native configuration files, parse them, and populate the relevant fields of a `CanonicalInstruction` object. Not all tools store content in a format that maps cleanly to every canonical section; the adapter should make a best-effort extraction and leave unmapped content in the appropriate `extensions.tool:{toolId}` block rather than discarding it.

The method must throw `AdapterReadError` if the configuration files do not exist (e.g., the tool has never been configured for this project), with the `notFound` property set to `true`. It must throw `AdapterReadError` with `notFound: false` if the files exist but cannot be read or parsed.

**Example (Windsurf adapter):**

```typescript
async read(scope: ConfigScope): Promise<CanonicalInstruction> {
  const rulesPath = path.join(scope.projectPath ?? this.projectRoot, '.windsurfrules');

  let rawContent: string;
  try {
    rawContent = await fs.promises.readFile(rulesPath, 'utf-8');
  } catch (err) {
    if ((err as NodeJS.ErrnoException).code === 'ENOENT') {
      throw new AdapterReadError('No .windsurfrules file found', { notFound: true });
    }
    throw new AdapterReadError(`Failed to read .windsurfrules: ${(err as Error).message}`);
  }

  // .windsurfrules is plain Markdown. Extract sections by heading.
  const sections = parseMarkdownSections(rawContent);

  return {
    schema: { version: '1.0.0' },
    metadata: {
      title: 'Imported from .windsurfrules',
      importedFrom: { tool: this.toolId, path: rulesPath, at: new Date().toISOString() },
    },
    content: {
      project_context: sections['Project Context'] ?? '',
      coding_conventions: sections['Coding Conventions'] ?? '',
      workflow: sections['Workflow'] ?? '',
      agent_behavior: sections['Agent Behavior'] ?? '',
      knowledge: sections['Knowledge'] ?? '',
      security: sections['Security'] ?? '',
    },
    extensions: {},
  };
}
```

#### `write(instruction: CanonicalInstruction, scope: ConfigScope): Promise<WriteResult>`

Receives a canonical instruction document and writes it to the tool's native configuration files on the developer's filesystem. This is the most critical method in the adapter. Every instruction change propagated from the canonical store passes through this method.

The write must be **atomic** where possible. The recommended pattern is to write to a temporary file in the same directory, then rename it to the final destination. On most operating systems, the rename operation is atomic with respect to readers: a process reading the file at the moment of the write will see either the old content or the new content, never a partial write.

The write must be **idempotent**: calling `write` with the same instruction twice must produce the same result and must not modify files if the content has not changed.

The adapter is responsible for transforming every canonical content section into the tool's native representation. Canonical sections that the tool cannot represent must be noted in the write result's `warnings` array — they must never be silently discarded. The `security` section in particular must produce a warning if it cannot be represented, as silently discarding security instructions creates a safety gap.

`WriteResult` is:

```typescript
interface WriteResult {
  success: boolean;

  // Paths of all files written, relative to projectRoot.
  filesWritten: string[];

  // Non-fatal issues encountered during the write. For example: a section
  // that could not be represented in the tool's native format.
  warnings: string[];

  // The hash of the written content, used by the watch logic to distinguish
  // adapter-initiated writes from out-of-band writes.
  contentHash: string;
}
```

After a successful write, the adapter must record the content hash of the file it wrote. This hash is used in the `watch()` implementation to suppress change events that the adapter itself generated (preventing a feedback loop).

**Example (GitHub Copilot adapter):**

```typescript
async write(
  instruction: CanonicalInstruction,
  scope: ConfigScope
): Promise<WriteResult> {
  const outputDir = path.join(
    scope.projectPath ?? this.projectRoot,
    '.github'
  );
  const outputPath = path.join(outputDir, 'copilot-instructions.md');
  const warnings: string[] = [];

  // Render the canonical instruction to the Copilot flat Markdown format.
  const rendered = renderToMarkdown(instruction, {
    sectionOrder: [
      'project_context',
      'coding_conventions',
      'workflow',
      'agent_behavior',
      'knowledge',
      'security',
    ],
    headerComment:
      '<!-- This file is managed by LAUP. Do not edit manually. -->\n<!-- Run `laup config edit` to modify instructions. -->\n',
  });

  // Warn if any extension blocks were present for other tools but not Copilot.
  if (instruction.extensions?.['tool:github-copilot'] === undefined &&
      Object.keys(instruction.extensions ?? {}).length > 0) {
    warnings.push(
      'Tool-specific extension blocks for other tools are not rendered ' +
      'to copilot-instructions.md.'
    );
  }

  const contentHash = computeHash(rendered);

  // Atomic write: temp file + rename.
  await fs.promises.mkdir(outputDir, { recursive: true });
  const tmpPath = `${outputPath}.laup.tmp`;
  await fs.promises.writeFile(tmpPath, rendered, 'utf-8');
  await fs.promises.rename(tmpPath, outputPath);

  // Record hash to suppress the resulting watch event.
  this.lastWrittenHash = contentHash;

  return {
    success: true,
    filesWritten: ['.github/copilot-instructions.md'],
    warnings,
    contentHash,
  };
}
```

#### `watch(scope: ConfigScope, onChange: ChangeHandler): Promise<Unsubscribe>`

Sets up a file system watch on the tool's native configuration files. When a change is detected that was not caused by the adapter's own `write()` call, the adapter must invoke the `onChange` callback with a `ChangeEvent` describing what changed.

The `watch` method must not block. It sets up the watch infrastructure and returns an `Unsubscribe` function that, when called, tears down the watcher. The watcher runs continuously until `Unsubscribe` is called or until `shutdown()` is invoked.

```typescript
type ChangeHandler = (event: ChangeEvent) => void;

interface ChangeEvent {
  // The tool that detected the change.
  toolId: string;

  // The files that changed, relative to projectRoot.
  changedFiles: string[];

  // How the change was made.
  changeType: 'manual_edit' | 'tool_rewrite' | 'external_process';

  detectedAt: string; // ISO 8601 timestamp

  // The content hash of the changed file(s). Used by the sync engine to
  // determine whether the change is trivial (e.g., whitespace only) or
  // substantive.
  contentHash: string;
}

type Unsubscribe = () => Promise<void>;
```

The adapter must suppress change events for writes it performed itself. The mechanism is to compare the content hash of the changed file against the hash recorded in `this.lastWrittenHash` when `write()` last succeeded. If they match, the event is an echo of the adapter's own write and must be dropped.

**Example (using chokidar):**

```typescript
async watch(scope: ConfigScope, onChange: ChangeHandler): Promise<Unsubscribe> {
  const watchPath = path.join(
    scope.projectPath ?? this.projectRoot,
    '.windsurfrules'
  );

  const watcher = chokidar.watch(watchPath, {
    persistent: true,
    ignoreInitial: true,
    awaitWriteFinish: { stabilityThreshold: 300, pollInterval: 100 },
  });

  watcher.on('change', async (filePath) => {
    const content = await fs.promises.readFile(filePath, 'utf-8').catch(() => '');
    const hash = computeHash(content);

    // Suppress the echo of our own write.
    if (hash === this.lastWrittenHash) {
      return;
    }

    onChange({
      toolId: this.toolId,
      changedFiles: [path.relative(this.projectRoot, filePath)],
      changeType: 'manual_edit',
      detectedAt: new Date().toISOString(),
      contentHash: hash,
    });
  });

  this.watcher = watcher;

  return async () => {
    await watcher.close();
    this.watcher = null;
  };
}
```

#### `validate(instruction: CanonicalInstruction): Promise<ValidationResult>`

Validates a canonical instruction document before it is written to the tool's native format. This method is called by the sync engine after `render()` (the platform-side transformation) and before `write()` to catch format errors before they reach the filesystem.

`validate` must operate entirely on the in-memory `instruction` object. It must not access the filesystem or make any writes. It must return a `ValidationResult` even when validation fails; it must not throw.

```typescript
interface ValidationResult {
  valid: boolean;

  // Each error describes a specific problem. Errors are fatal: a document
  // with any errors must not be written.
  errors: ValidationError[];

  // Warnings are non-fatal: they are recorded and surfaced to the developer
  // but do not prevent the write.
  warnings: ValidationWarning[];
}

interface ValidationError {
  field: string;       // The canonical field path that has the problem.
  message: string;     // Human-readable description.
  code: string;        // Machine-readable error code.
}

interface ValidationWarning {
  field: string;
  message: string;
}
```

Validation logic is adapter-specific. Some examples of what adapters should validate:

- The combined rendered size does not exceed the tool's known context-window limit (if applicable).
- Required fields are present (for example, a Cursor MDC rule must have a `description`).
- Extension-block values conform to the tool's expected schema.
- No content contains characters or sequences that are invalid in the tool's native format.

**Example:**

```typescript
async validate(instruction: CanonicalInstruction): Promise<ValidationResult> {
  const errors: ValidationError[] = [];
  const warnings: ValidationWarning[] = [];

  // Validate Cursor-specific extension block if present.
  const cursorExt = instruction.extensions?.['tool:cursor'];
  if (cursorExt?.rules) {
    for (let i = 0; i < cursorExt.rules.length; i++) {
      const rule = cursorExt.rules[i];
      if (!rule.description || typeof rule.description !== 'string') {
        errors.push({
          field: `extensions.tool:cursor.rules[${i}].description`,
          message: 'Cursor MDC rule must have a non-empty string description.',
          code: 'CURSOR_RULE_MISSING_DESCRIPTION',
        });
      }
      if (rule.globs && !Array.isArray(rule.globs)) {
        errors.push({
          field: `extensions.tool:cursor.rules[${i}].globs`,
          message: 'Cursor MDC rule globs must be an array of strings.',
          code: 'CURSOR_RULE_INVALID_GLOBS',
        });
      }
    }
  }

  // Warn if the rendered output would exceed a conservative size limit.
  const estimatedSize = estimateRenderedSize(instruction);
  if (estimatedSize > 100_000) {
    warnings.push({
      field: 'content',
      message: `Estimated rendered output is ${estimatedSize} characters, ` +
               'which may exceed Cursor\'s effective context window.',
    });
  }

  return { valid: errors.length === 0, errors, warnings };
}
```

#### `status(): Promise<AdapterStatus>`

Returns the current health and synchronization state of this adapter instance. Called by the LAUP sync engine to determine whether this adapter is included in the next propagation batch, and by `laup config status` to present per-adapter state to the developer.

```typescript
interface AdapterStatus {
  // Current operational state of the adapter.
  state: 'healthy' | 'degraded' | 'offline' | 'error' | 'read-only';

  // ISO 8601 timestamp of the most recent successful sync.
  lastSuccessfulSync: string | null;

  // ISO 8601 timestamp of the most recent sync attempt (whether or not it succeeded).
  lastAttemptedSync: string | null;

  // The version hash of the canonical document most recently successfully applied.
  syncedCanonicalVersion: string | null;

  // The version hash of the next canonical document version awaiting delivery,
  // if a delivery is in progress or queued. Null if in sync.
  pendingVersion: string | null;

  // Populated when state is 'error'. Human-readable description of the error.
  errorMessage: string | null;

  // How old (in seconds) the graceful degradation cache is.
  // A value of null means no cache has been written yet.
  cacheAgeSeconds: number | null;
}
```

**Example:**

```typescript
async status(): Promise<AdapterStatus> {
  return {
    state: this.lastError ? 'error' : 'healthy',
    lastSuccessfulSync: this.lastSuccessfulSync?.toISOString() ?? null,
    lastAttemptedSync: this.lastAttemptedSync?.toISOString() ?? null,
    syncedCanonicalVersion: this.syncedVersion ?? null,
    pendingVersion: this.pendingVersion ?? null,
    errorMessage: this.lastError?.message ?? null,
    cacheAgeSeconds: this.cacheWrittenAt
      ? Math.floor((Date.now() - this.cacheWrittenAt.getTime()) / 1000)
      : null,
  };
}
```

### 2.5 Skill Library Integration Methods

These three methods allow the LAUP Skill Library to install, remove, and enumerate portable skill definitions in the tool's native skill format. All three are required for a conformant adapter.

#### `installSkill(skill: PortableSkill): Promise<SkillInstallResult>`

Installs a portable skill into the tool's native skill storage location. A portable skill is a format-neutral definition of an agent skill — a named, reusable capability with a prompt template, a set of parameters, and optional configuration metadata. The adapter is responsible for converting this format-neutral definition into whatever format the target tool uses to represent skills or slash commands.

```typescript
interface PortableSkill {
  skillId: string;
  name: string;
  description: string;
  version: string;

  // The prompt template for this skill. May contain placeholder variables
  // in the format {{variableName}}.
  promptTemplate: string;

  // Parameter definitions for the prompt template variables.
  parameters: SkillParameter[];

  // Tool-specific extension data, namespaced as extensions.tool:{toolId}.
  extensions?: Record<string, unknown>;
}

interface SkillParameter {
  name: string;
  description: string;
  required: boolean;
  type: 'string' | 'number' | 'boolean' | 'filepath' | 'selection';
  options?: string[]; // For 'selection' type.
  defaultValue?: string;
}

interface SkillInstallResult {
  success: boolean;
  installedPath: string; // Where the skill was written.
  warnings: string[];
}
```

**Example (Claude Code adapter):**

```typescript
async installSkill(skill: PortableSkill): Promise<SkillInstallResult> {
  const skillsDir = path.join(os.homedir(), '.claude', 'skills');
  await fs.promises.mkdir(skillsDir, { recursive: true });

  const skillFileName = `${skill.skillId}.md`;
  const skillPath = path.join(skillsDir, skillFileName);

  // Render the portable skill to Claude Code's slash command Markdown format.
  const content = [
    `# ${skill.name}`,
    '',
    skill.description,
    '',
    '## Prompt',
    '',
    skill.promptTemplate,
    '',
    '## Parameters',
    '',
    ...skill.parameters.map(
      (p) =>
        `- **${p.name}** (${p.type}${p.required ? ', required' : ''}): ${p.description}`
    ),
  ].join('\n');

  await fs.promises.writeFile(skillPath, content, 'utf-8');

  return {
    success: true,
    installedPath: skillPath,
    warnings: [],
  };
}
```

#### `removeSkill(skillId: string): Promise<void>`

Removes a previously installed skill. The adapter must locate and delete the skill file using the same `skillId` that was used in `installSkill`. If the skill is not found, the method must throw `SkillNotFoundError`. If the skill exists but cannot be removed (for example, due to a file permission error), the method must throw `AdapterWriteError`.

**Example:**

```typescript
async removeSkill(skillId: string): Promise<void> {
  const skillPath = path.join(os.homedir(), '.claude', 'skills', `${skillId}.md`);

  try {
    await fs.promises.unlink(skillPath);
  } catch (err) {
    if ((err as NodeJS.ErrnoException).code === 'ENOENT') {
      throw new SkillNotFoundError(`Skill '${skillId}' not found at ${skillPath}`);
    }
    throw new AdapterWriteError(`Failed to remove skill '${skillId}': ${(err as Error).message}`);
  }
}
```

#### `listInstalledSkills(): Promise<InstalledSkill[]>`

Returns the list of LAUP-managed skills currently installed in the tool. The adapter must enumerate the skill files in its native storage location and return metadata for each one.

```typescript
interface InstalledSkill {
  skillId: string;
  name: string;
  version: string;
  installedAt: string; // ISO 8601 timestamp
  installedPath: string;
}
```

**Example:**

```typescript
async listInstalledSkills(): Promise<InstalledSkill[]> {
  const skillsDir = path.join(os.homedir(), '.claude', 'skills');

  let entries: fs.Dirent[];
  try {
    entries = await fs.promises.readdir(skillsDir, { withFileTypes: true });
  } catch {
    return []; // Skills directory doesn't exist yet; no skills installed.
  }

  const skills: InstalledSkill[] = [];
  for (const entry of entries) {
    if (!entry.isFile() || !entry.name.endsWith('.md')) continue;

    const fullPath = path.join(skillsDir, entry.name);
    const stat = await fs.promises.stat(fullPath);
    const content = await fs.promises.readFile(fullPath, 'utf-8');
    const name = extractMarkdownH1(content) ?? entry.name.replace(/\.md$/, '');

    skills.push({
      skillId: entry.name.replace(/\.md$/, ''),
      name,
      version: '1.0.0', // Skills don't yet store version metadata in Claude Code format.
      installedAt: stat.birthtime.toISOString(),
      installedPath: fullPath,
    });
  }

  return skills;
}
```

### 2.6 Memory Layer Integration Methods (Optional)

These two methods integrate the adapter with LAUP's Memory Layer — the subsystem that stores persistent agent memory across sessions. They are optional; declare `MEMORY_READ` and/or `MEMORY_WRITE` in `supportedCapabilities` only if the target tool has a persistent memory mechanism that LAUP should manage.

#### `readMemory?(query: MemoryQuery): Promise<Memory[]>`

Reads persistent memories from the tool's native memory storage, filtered by the provided query. The adapter must translate the query into the tool's native query format and return matching memories as `Memory` objects.

```typescript
interface MemoryQuery {
  tags?: string[];
  createdAfter?: string;  // ISO 8601
  createdBefore?: string;
  limit?: number;
  searchText?: string;
}

interface Memory {
  memoryId: string;
  content: string;
  tags: string[];
  createdAt: string;
  updatedAt: string;
  sourceToolId: string;
}
```

#### `writeMemory?(memory: Memory): Promise<void>`

Writes a memory to the tool's native memory storage. If a memory with the same `memoryId` already exists, the adapter must update it in place. If it does not exist, the adapter must create it.

### 2.7 Handoff Protocol Integration Methods (Optional)

These two methods implement LAUP's Agent Handoff Protocol (AHP), which enables context transfer when work is handed off from one agent tool to another. They are optional; declare `HANDOFF_SEND` and/or `HANDOFF_RECEIVE` in `supportedCapabilities` to participate.

#### `packageAhp?(context: AgentContext): Promise<AgentHandoffPacket>`

Packages the agent's current context — active task, open files, tool state, accumulated knowledge — into a structured `AgentHandoffPacket` that can be delivered to another tool's adapter. The adapter must extract whatever context is available from the tool's runtime state.

#### `receiveAhp?(packet: AgentHandoffPacket): Promise<void>`

Receives an `AgentHandoffPacket` from another tool's adapter and applies it to this tool's state, priming the tool with the transferred context before the developer begins their next session. The adapter must translate the generic packet format into whatever mechanism the target tool uses to accept pre-loaded context.

### 2.8 Policy Enforcement Integration (Optional)

#### `evaluatePolicy?(request: PolicyRequest): Promise<PolicyDecision>`

Evaluates a policy request against the tool's native policy engine. This integration point is used by LAUP's Policy Gateway to ask individual tools whether a proposed action (for example, a file write or a network call) is permitted under the active policy set.

```typescript
interface PolicyRequest {
  action: string;
  resource: string;
  context: Record<string, unknown>;
}

interface PolicyDecision {
  permitted: boolean;
  reason: string;
  appliedPolicies: string[];
}
```

### 2.9 Cost Event Emission (Optional)

#### `emitCostEvent?(event: CostEvent): Promise<void>`

Emits a cost event to the LAUP Cost Tracker, reporting token usage, compute time, or other billable resource consumption associated with a tool operation.

```typescript
interface CostEvent {
  toolId: string;
  operationId: string;
  model?: string;
  inputTokens?: number;
  outputTokens?: number;
  computeMs?: number;
  metadata?: Record<string, unknown>;
  timestamp: string;
}
```

### 2.10 MCP Registry Integration (Optional)

These two methods allow the adapter to participate in LAUP's Model Context Protocol (MCP) server registry. Declare `MCP_REGISTER` in `supportedCapabilities` to enable this integration.

#### `registerMcpServer?(registration: McpServerRegistration): Promise<void>`

Registers an MCP server with the tool, writing the server configuration into the tool's native MCP settings file or API.

```typescript
interface McpServerRegistration {
  serverId: string;
  displayName: string;
  command: string;
  args: string[];
  env?: Record<string, string>;
}
```

#### `removeMcpServer?(serverId: string): Promise<void>`

Removes a previously registered MCP server from the tool's configuration. Must throw `McpServerNotFoundError` if the server is not registered.

---

## 3. Adapter Capabilities

### 3.1 The `AdapterCapability` Enum

The `AdapterCapability` enum is defined in the `@laup/adapter-sdk` package:

```typescript
enum AdapterCapability {
  // Configuration Hub integration
  CONFIG_READ   = 'CONFIG_READ',
  CONFIG_WRITE  = 'CONFIG_WRITE',
  CONFIG_WATCH  = 'CONFIG_WATCH',

  // Skill Library integration
  SKILL_INSTALL = 'SKILL_INSTALL',

  // Memory Layer integration
  MEMORY_READ   = 'MEMORY_READ',
  MEMORY_WRITE  = 'MEMORY_WRITE',

  // Agent Handoff Protocol integration
  HANDOFF_SEND    = 'HANDOFF_SEND',
  HANDOFF_RECEIVE = 'HANDOFF_RECEIVE',

  // Policy enforcement integration
  POLICY_ENFORCE = 'POLICY_ENFORCE',

  // Cost event emission
  COST_EMIT = 'COST_EMIT',

  // MCP Registry integration
  MCP_REGISTER = 'MCP_REGISTER',
}
```

### 3.2 Capability Descriptions

**`CONFIG_READ`** declares that the adapter implements `read()`. Required for conformance. This capability enables the Configuration Hub's import workflow (`laup config import`) and the conflict detection pipeline. An adapter without `CONFIG_READ` can receive instructions from LAUP but cannot contribute existing tool configurations back to the canonical store.

**`CONFIG_WRITE`** declares that the adapter implements `write()`. Required for conformance. Without this capability, the adapter cannot receive propagated instructions and is functionally a read-only observer. A read-only adapter (such as the Phase 1 Devin adapter) explicitly declares only `CONFIG_READ` and omits `CONFIG_WRITE`.

**`CONFIG_WATCH`** declares that the adapter implements `watch()`. Required for conformance. Without this capability, the sync engine cannot detect out-of-band changes to the tool's configuration files. Adapters for tools where the native configuration is never edited by the developer directly may omit this capability, though this is uncommon.

**`SKILL_INSTALL`** declares that the adapter implements `installSkill()`, `removeSkill()`, and `listInstalledSkills()`. Required for conformance. The Skill Library cannot distribute portable skills to a tool that lacks this capability. Adapters for tools with no skill or slash command mechanism must implement stub methods that throw `CapabilityNotSupportedError` and must not declare this capability.

**`MEMORY_READ`** declares that the adapter implements `readMemory()`. Optional. Declare this capability only if the tool has a persistent, structured memory mechanism that LAUP should be able to read. Do not declare this capability for tools where "memory" is implicit in conversation history or context files — that is handled by `CONFIG_READ`.

**`MEMORY_WRITE`** declares that the adapter implements `writeMemory()`. Optional. Declare this capability only if the tool provides a writable memory API. Having `MEMORY_WRITE` without `MEMORY_READ` is valid (write-only memory sinks are unusual but possible) but the converse (`MEMORY_READ` without `MEMORY_WRITE`) is common for tools whose memory is read-only from the adapter's perspective.

**`HANDOFF_SEND`** declares that the adapter implements `packageAhp()`. Optional. Declare this capability for tools that can export their current agent state in a structured format. Tools with rich, queryable runtime state (such as tools with running session APIs) are good candidates.

**`HANDOFF_RECEIVE`** declares that the adapter implements `receiveAhp()`. Optional. Declare this capability for tools that can accept pre-loaded context before a session begins. Tools that read a context file at session startup are natural candidates for `HANDOFF_RECEIVE`.

**`POLICY_ENFORCE`** declares that the adapter implements `evaluatePolicy()`. Optional. Declare this capability for tools that have a native policy or permission model that LAUP's Policy Gateway should consult. Tools that run as autonomous agents with filesystem access or network access are strong candidates.

**`COST_EMIT`** declares that the adapter implements `emitCostEvent()`. Optional. Declare this capability for tools that can report their token usage or compute costs programmatically. When declared, the LAUP Cost Tracker will invoke `emitCostEvent` after each significant operation and aggregate the data into usage dashboards.

**`MCP_REGISTER`** declares that the adapter implements `registerMcpServer()` and `removeMcpServer()`. Optional. Declare this capability for tools that support MCP server registration in their configuration. The Claude Code and Cursor adapters declare this capability.

### 3.3 Required vs. Optional Capabilities

For an adapter to pass LAUP conformance testing and receive any certification tier (including Community), it must declare and correctly implement all four of the following required capabilities:

| Capability      | Required? | Reason                                                                          |
|-----------------|-----------|---------------------------------------------------------------------------------|
| `CONFIG_READ`   | Required  | Import and conflict detection depend on this.                                   |
| `CONFIG_WRITE`  | Required  | Instruction propagation depends on this. (Exception: Devin Phase 1 adapter.)   |
| `CONFIG_WATCH`  | Required  | Sync engine conflict resolution depends on this.                                |
| `SKILL_INSTALL` | Required  | Skill Library distribution depends on this.                                     |
| `MEMORY_READ`   | Optional  | Declare only if the tool has a structured, readable persistent memory store.    |
| `MEMORY_WRITE`  | Optional  | Declare only if the tool has a writable memory API.                             |
| `HANDOFF_SEND`  | Optional  | Declare only if the tool can export agent state for handoff.                    |
| `HANDOFF_RECEIVE` | Optional| Declare only if the tool can receive and apply a handoff packet.                |
| `POLICY_ENFORCE` | Optional | Declare only if the tool has a native policy/permission model.                  |
| `COST_EMIT`     | Optional  | Declare only if the tool can report token or compute costs programmatically.    |
| `MCP_REGISTER`  | Optional  | Declare only if the tool supports MCP server registration in its config.        |

The exception for `CONFIG_WRITE` applies only to tools where write-back is explicitly not yet supported. Such an adapter must document the missing capability prominently in its README and must report `state: 'read-only'` from `status()`.

---

## 4. Step-by-Step Implementation Tutorial

This section walks through building a complete, working adapter for `mock-tool` — a minimal fictional AI coding tool used as the reference implementation for adapter development. The `mock-tool` adapter serves as the pattern for all production adapters. By the end of this section, you will have a fully functional adapter that reads and writes a `mock-tool` configuration file, watches for changes, installs skills, and passes the LAUP conformance test suite.

### 4.1 Step 1: Project Setup

Create a new directory for your adapter and initialize an npm package.

```bash
mkdir @laup-adapter/mock-tool
cd @laup-adapter/mock-tool
npm init -y
```

Install the LAUP adapter SDK and the dependencies you will need:

```bash
npm install @laup/adapter-sdk
npm install chokidar js-yaml
npm install --save-dev typescript @types/node @types/js-yaml ts-jest jest
```

Create a `tsconfig.json`:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "commonjs",
    "lib": ["ES2022"],
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "resolveJsonModule": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist", "**/*.test.ts"]
}
```

Update `package.json` to add the scripts and the LAUP adapter manifest fields:

```json
{
  "name": "@laup-adapter/mock-tool",
  "version": "1.0.0",
  "description": "LAUP adapter for mock-tool",
  "main": "dist/index.js",
  "types": "dist/index.d.ts",
  "scripts": {
    "build": "tsc",
    "test": "jest",
    "prepublishOnly": "npm run build"
  },
  "laup": {
    "adapterManifest": "dist/adapter.manifest.json",
    "toolId": "mock-tool",
    "minSchemaVersion": "1.0.0",
    "maxSchemaVersion": "1.x"
  },
  "keywords": ["laup", "laup-adapter", "mock-tool"],
  "license": "MIT"
}
```

Create the source directory and the main entry point:

```bash
mkdir src
touch src/index.ts src/MockToolAdapter.ts src/renderer.ts src/utils.ts
```

### 4.2 Step 2: Implement the `ToolAdapter` Interface

Create the adapter class skeleton in `src/MockToolAdapter.ts`. This establishes the structure you will fill in during the subsequent steps.

```typescript
import * as fs from 'fs';
import * as path from 'path';
import * as os from 'os';
import {
  AdapterCapability,
  AdapterConfig,
  AdapterInitializationError,
  AdapterLogger,
  AdapterReadError,
  AdapterStatus,
  AdapterWriteError,
  CanonicalInstruction,
  ChangeEvent,
  ChangeHandler,
  ConfigScope,
  HealthStatus,
  InstalledSkill,
  PortableSkill,
  SkillInstallResult,
  ToolAdapter,
  Unsubscribe,
  ValidationResult,
  WriteResult,
} from '@laup/adapter-sdk';
import * as chokidar from 'chokidar';
import { computeHash, renderToMarkdown, parseMarkdownSections } from './utils';
import { renderSkill } from './renderer';

export class MockToolAdapter implements ToolAdapter {
  // ---------------------------------------------------------------------------
  // Metadata
  // ---------------------------------------------------------------------------

  readonly toolId = 'mock-tool';
  readonly toolVersion = '>=1.0.0';
  readonly adapterVersion = '1.0.0';
  readonly supportedCapabilities: AdapterCapability[] = [
    AdapterCapability.CONFIG_READ,
    AdapterCapability.CONFIG_WRITE,
    AdapterCapability.CONFIG_WATCH,
    AdapterCapability.SKILL_INSTALL,
  ];

  // ---------------------------------------------------------------------------
  // Internal state
  // ---------------------------------------------------------------------------

  private projectRoot!: string;
  private logger!: AdapterLogger;
  private lastWrittenHash: string | null = null;
  private lastSuccessfulSync: Date | null = null;
  private lastAttemptedSync: Date | null = null;
  private syncedVersion: string | null = null;
  private pendingVersion: string | null = null;
  private lastError: Error | null = null;
  private cacheWrittenAt: Date | null = null;
  private watcher: chokidar.FSWatcher | null = null;

  // The path to the mock-tool configuration file this adapter manages.
  private get configFilePath(): string {
    return path.join(this.projectRoot, '.mock-tool-rules.md');
  }

  // The path to mock-tool's skills directory.
  private get skillsDir(): string {
    return path.join(os.homedir(), '.mock-tool', 'skills');
  }

  // ---------------------------------------------------------------------------
  // Lifecycle (implementations follow in subsequent steps)
  // ---------------------------------------------------------------------------

  async initialize(config: AdapterConfig): Promise<void> { /* Step 1 impl below */ }
  async healthCheck(): Promise<HealthStatus> { /* Step 6 impl below */ }
  async shutdown(): Promise<void> { /* cleanup impl below */ }

  // ---------------------------------------------------------------------------
  // Config Hub (implementations follow in subsequent steps)
  // ---------------------------------------------------------------------------

  async read(scope: ConfigScope): Promise<CanonicalInstruction> { /* Step 3 */ }
  async write(instruction: CanonicalInstruction, scope: ConfigScope): Promise<WriteResult> { /* Step 4 */ }
  async watch(scope: ConfigScope, onChange: ChangeHandler): Promise<Unsubscribe> { /* Step 5 */ }
  async validate(instruction: CanonicalInstruction): Promise<ValidationResult> { /* Step 4 */ }
  async status(): Promise<AdapterStatus> { /* Step 6 */ }

  // ---------------------------------------------------------------------------
  // Skill Library (implementation in Step 7)
  // ---------------------------------------------------------------------------

  async installSkill(skill: PortableSkill): Promise<SkillInstallResult> { /* Step 7 */ }
  async removeSkill(skillId: string): Promise<void> { /* Step 7 */ }
  async listInstalledSkills(): Promise<InstalledSkill[]> { /* Step 7 */ }
}
```

Export the adapter from `src/index.ts`:

```typescript
export { MockToolAdapter } from './MockToolAdapter';
export * from './renderer';
export * from './utils';
```

### 4.3 Step 3: Implement `read()`

`mock-tool` uses a single Markdown file, `.mock-tool-rules.md`, at the project root. Its format is identical to most other flat-Markdown tools: sections are separated by `##` headings. The adapter reads this file and parses the sections into the canonical schema.

Add the following utility to `src/utils.ts` first:

```typescript
import * as crypto from 'crypto';

/**
 * Computes the SHA-256 hash of a string. Used to detect whether file content
 * has changed and to identify the adapter's own writes in the watch handler.
 */
export function computeHash(content: string): string {
  return crypto.createHash('sha256').update(content, 'utf-8').digest('hex');
}

/**
 * Parses a Markdown document into a map of section heading text to section
 * body content. Only top-level (##) headings are used as section boundaries.
 * The heading text is used as the key; leading/trailing whitespace is trimmed.
 */
export function parseMarkdownSections(markdown: string): Record<string, string> {
  const sections: Record<string, string> = {};
  const lines = markdown.split('\n');

  let currentHeading: string | null = null;
  const bodyLines: string[] = [];

  for (const line of lines) {
    const headingMatch = line.match(/^##\s+(.+)/);
    if (headingMatch) {
      if (currentHeading !== null) {
        sections[currentHeading] = bodyLines.join('\n').trim();
      }
      currentHeading = headingMatch[1].trim();
      bodyLines.length = 0;
    } else {
      bodyLines.push(line);
    }
  }

  if (currentHeading !== null) {
    sections[currentHeading] = bodyLines.join('\n').trim();
  }

  return sections;
}

/**
 * Renders a CanonicalInstruction to a flat Markdown string in the format
 * used by most file-based tools: a header comment followed by ##-delimited
 * sections for each canonical content field.
 */
export function renderToMarkdown(
  instruction: CanonicalInstruction,
  options: {
    sectionOrder: string[];
    headerComment?: string;
  }
): string {
  const parts: string[] = [];

  if (options.headerComment) {
    parts.push(options.headerComment);
  }

  const sectionTitles: Record<string, string> = {
    project_context: 'Project Context',
    coding_conventions: 'Coding Conventions',
    workflow: 'Workflow',
    agent_behavior: 'Agent Behavior',
    knowledge: 'Knowledge',
    security: 'Security',
  };

  for (const sectionKey of options.sectionOrder) {
    const content = instruction.content?.[sectionKey as keyof typeof instruction.content];
    if (content && content.trim().length > 0) {
      const title = sectionTitles[sectionKey] ?? sectionKey;
      parts.push(`## ${title}\n\n${content.trim()}`);
    }
  }

  return parts.join('\n\n') + '\n';
}
```

Now implement `read()` in `MockToolAdapter`:

```typescript
async read(scope: ConfigScope): Promise<CanonicalInstruction> {
  const filePath = scope.projectPath
    ? path.join(scope.projectPath, '.mock-tool-rules.md')
    : this.configFilePath;

  let rawContent: string;
  try {
    rawContent = await fs.promises.readFile(filePath, 'utf-8');
  } catch (err) {
    if ((err as NodeJS.ErrnoException).code === 'ENOENT') {
      throw new AdapterReadError(
        `No .mock-tool-rules.md file found at ${filePath}`,
        { notFound: true }
      );
    }
    throw new AdapterReadError(
      `Failed to read .mock-tool-rules.md: ${(err as Error).message}`
    );
  }

  const sections = parseMarkdownSections(rawContent);

  this.logger.debug('Read mock-tool config', {
    path: filePath,
    sectionsFound: Object.keys(sections),
  });

  return {
    schema: { version: '1.0.0' },
    metadata: {
      title: 'Imported from .mock-tool-rules.md',
      importedFrom: {
        tool: this.toolId,
        path: filePath,
        at: new Date().toISOString(),
      },
    },
    scopes: scope.projectPath ? [{ project_id: scope.projectPath }] : [],
    content: {
      project_context:    sections['Project Context']    ?? '',
      coding_conventions: sections['Coding Conventions'] ?? '',
      workflow:           sections['Workflow']           ?? '',
      agent_behavior:     sections['Agent Behavior']     ?? '',
      knowledge:          sections['Knowledge']          ?? '',
      security:           sections['Security']           ?? '',
    },
    extensions: {},
  };
}
```

### 4.4 Step 4: Implement `write()` and `validate()`

The `write()` implementation renders the canonical instruction to the flat Markdown format used by `mock-tool` and writes it atomically:

```typescript
async validate(instruction: CanonicalInstruction): Promise<ValidationResult> {
  const errors: ValidationError[] = [];
  const warnings: ValidationWarning[] = [];

  // Estimate rendered size and warn if it's very large.
  const allContent = Object.values(instruction.content ?? {}).join('\n');
  if (allContent.length > 200_000) {
    warnings.push({
      field: 'content',
      message:
        `Total instruction content is ${allContent.length} characters. ` +
        'Very large instruction sets may reduce model effectiveness.',
    });
  }

  // Security section must be present.
  if (!instruction.content?.security || instruction.content.security.trim().length === 0) {
    warnings.push({
      field: 'content.security',
      message:
        'No security instructions were provided. ' +
        'It is strongly recommended to include security directives for all projects.',
    });
  }

  return { valid: errors.length === 0, errors, warnings };
}

async write(
  instruction: CanonicalInstruction,
  scope: ConfigScope
): Promise<WriteResult> {
  const filePath = scope.projectPath
    ? path.join(scope.projectPath, '.mock-tool-rules.md')
    : this.configFilePath;

  const warnings: string[] = [];

  this.lastAttemptedSync = new Date();

  // Render canonical to mock-tool's flat Markdown format.
  const rendered = renderToMarkdown(instruction, {
    sectionOrder: [
      'project_context',
      'coding_conventions',
      'workflow',
      'agent_behavior',
      'knowledge',
      'security',
    ],
    headerComment:
      '<!-- Managed by LAUP. To edit, run: laup config edit -->\n' +
      '<!-- Manual edits will be overwritten on the next sync. -->\n',
  });

  // Note any tool-specific extension blocks that won't be represented.
  for (const key of Object.keys(instruction.extensions ?? {})) {
    if (key !== `tool:${this.toolId}`) {
      warnings.push(
        `Extension block '${key}' is for another tool and will not be ` +
        'rendered in .mock-tool-rules.md.'
      );
    }
  }

  const contentHash = computeHash(rendered);

  try {
    // Ensure the directory exists.
    await fs.promises.mkdir(path.dirname(filePath), { recursive: true });

    // Atomic write via temp file + rename.
    const tmpPath = `${filePath}.laup.tmp`;
    await fs.promises.writeFile(tmpPath, rendered, 'utf-8');
    await fs.promises.rename(tmpPath, filePath);

    // Record hash so the watch handler can suppress this event.
    this.lastWrittenHash = contentHash;

    this.lastSuccessfulSync = new Date();
    this.lastError = null;

    this.logger.info('Wrote mock-tool config', { path: filePath });

    return {
      success: true,
      filesWritten: [path.relative(this.projectRoot, filePath)],
      warnings,
      contentHash,
    };
  } catch (err) {
    this.lastError = err as Error;
    throw new AdapterWriteError(
      `Failed to write .mock-tool-rules.md: ${(err as Error).message}`
    );
  }
}
```

### 4.5 Step 5: Implement `watch()`

The `watch()` implementation uses `chokidar` to monitor `.mock-tool-rules.md` for changes not caused by the adapter itself:

```typescript
async watch(scope: ConfigScope, onChange: ChangeHandler): Promise<Unsubscribe> {
  const filePath = scope.projectPath
    ? path.join(scope.projectPath, '.mock-tool-rules.md')
    : this.configFilePath;

  this.logger.debug('Starting watch on mock-tool config', { path: filePath });

  // chokidar's awaitWriteFinish prevents duplicate events for a single save.
  const watcher = chokidar.watch(filePath, {
    persistent: true,
    ignoreInitial: true,
    awaitWriteFinish: {
      stabilityThreshold: 300,
      pollInterval: 100,
    },
  });

  const handleChange = async (changedPath: string) => {
    let content = '';
    try {
      content = await fs.promises.readFile(changedPath, 'utf-8');
    } catch {
      // File was deleted; emit a change event with empty content.
    }

    const hash = computeHash(content);

    // Suppress the echo of our own write.
    if (hash === this.lastWrittenHash) {
      this.logger.debug('Suppressing self-write echo', { path: changedPath });
      return;
    }

    this.logger.info('Detected out-of-band change to mock-tool config', {
      path: changedPath,
    });

    const event: ChangeEvent = {
      toolId: this.toolId,
      changedFiles: [path.relative(this.projectRoot, changedPath)],
      changeType: 'manual_edit',
      detectedAt: new Date().toISOString(),
      contentHash: hash,
    };

    onChange(event);
  };

  watcher.on('change', handleChange);
  watcher.on('unlink', handleChange);

  this.watcher = watcher;

  return async () => {
    this.logger.debug('Stopping watch on mock-tool config', { path: filePath });
    await watcher.close();
    this.watcher = null;
  };
}
```

### 4.6 Step 6: Implement `healthCheck()`, `initialize()`, and `status()`

```typescript
async initialize(config: AdapterConfig): Promise<void> {
  this.projectRoot = config.projectRoot;
  this.logger = config.logger;

  // Verify the project root is accessible.
  try {
    await fs.promises.access(
      config.projectRoot,
      fs.constants.R_OK | fs.constants.W_OK
    );
  } catch (err) {
    throw new AdapterInitializationError(
      `Project root is not accessible: ${config.projectRoot}. ` +
      `Error: ${(err as Error).message}`
    );
  }

  this.logger.info('MockToolAdapter initialized', {
    projectRoot: this.projectRoot,
    adapterVersion: this.adapterVersion,
  });
}

async healthCheck(): Promise<HealthStatus> {
  try {
    await fs.promises.access(
      this.projectRoot,
      fs.constants.R_OK | fs.constants.W_OK
    );

    // Check that the skills directory is writable (or can be created).
    const skillsDirParent = path.dirname(this.skillsDir);
    await fs.promises.access(skillsDirParent, fs.constants.R_OK | fs.constants.W_OK);

    return {
      healthy: true,
      message: 'OK',
      details: {
        projectRoot: this.projectRoot,
        configFileExists: fs.existsSync(this.configFilePath),
        lastSuccessfulSync: this.lastSuccessfulSync?.toISOString() ?? null,
      },
    };
  } catch (err) {
    return {
      healthy: false,
      message: `Health check failed: ${(err as Error).message}`,
    };
  }
}

async status(): Promise<AdapterStatus> {
  return {
    state: this.lastError ? 'error' : 'healthy',
    lastSuccessfulSync: this.lastSuccessfulSync?.toISOString() ?? null,
    lastAttemptedSync: this.lastAttemptedSync?.toISOString() ?? null,
    syncedCanonicalVersion: this.syncedVersion,
    pendingVersion: this.pendingVersion,
    errorMessage: this.lastError?.message ?? null,
    cacheAgeSeconds: this.cacheWrittenAt
      ? Math.floor((Date.now() - this.cacheWrittenAt.getTime()) / 1000)
      : null,
  };
}

async shutdown(): Promise<void> {
  this.logger.info('Shutting down MockToolAdapter');
  if (this.watcher) {
    await this.watcher.close();
    this.watcher = null;
  }
  this.logger.info('MockToolAdapter shut down cleanly');
}
```

### 4.7 Step 7: Implement `installSkill()`

`mock-tool` stores skills as Markdown files in `~/.mock-tool/skills/`. Each skill file is named `{skillId}.md` and contains the skill's name as the document title, a description section, the prompt template, and a list of parameters.

Add the skill renderer in `src/renderer.ts`:

```typescript
import { PortableSkill } from '@laup/adapter-sdk';

/**
 * Renders a PortableSkill to mock-tool's native skill Markdown format.
 * mock-tool's skill format is:
 *
 *   # {name}
 *
 *   {description}
 *
 *   ## Prompt
 *
 *   {promptTemplate}
 *
 *   ## Parameters
 *
 *   - **{name}** ({type}, {required?}): {description}
 *
 *   <!-- laup:skill-id:{skillId} -->
 *   <!-- laup:skill-version:{version} -->
 */
export function renderSkill(skill: PortableSkill): string {
  const paramLines = skill.parameters.map((p) => {
    const requiredLabel = p.required ? 'required' : 'optional';
    const optionsNote =
      p.type === 'selection' && p.options
        ? ` — options: ${p.options.join(', ')}`
        : '';
    return `- **${p.name}** (${p.type}, ${requiredLabel}${optionsNote}): ${p.description}`;
  });

  return [
    `# ${skill.name}`,
    '',
    skill.description,
    '',
    '## Prompt',
    '',
    skill.promptTemplate,
    '',
    '## Parameters',
    '',
    ...paramLines,
    '',
    `<!-- laup:skill-id:${skill.skillId} -->`,
    `<!-- laup:skill-version:${skill.version} -->`,
    '',
  ].join('\n');
}
```

Now implement the skill methods in `MockToolAdapter`:

```typescript
async installSkill(skill: PortableSkill): Promise<SkillInstallResult> {
  await fs.promises.mkdir(this.skillsDir, { recursive: true });

  const skillPath = path.join(this.skillsDir, `${skill.skillId}.md`);
  const content = renderSkill(skill);

  const tmpPath = `${skillPath}.laup.tmp`;
  await fs.promises.writeFile(tmpPath, content, 'utf-8');
  await fs.promises.rename(tmpPath, skillPath);

  this.logger.info('Installed skill', { skillId: skill.skillId, path: skillPath });

  return {
    success: true,
    installedPath: skillPath,
    warnings: [],
  };
}

async removeSkill(skillId: string): Promise<void> {
  const skillPath = path.join(this.skillsDir, `${skillId}.md`);

  try {
    await fs.promises.unlink(skillPath);
    this.logger.info('Removed skill', { skillId, path: skillPath });
  } catch (err) {
    if ((err as NodeJS.ErrnoException).code === 'ENOENT') {
      throw new SkillNotFoundError(
        `Skill '${skillId}' not found at ${skillPath}`
      );
    }
    throw new AdapterWriteError(
      `Failed to remove skill '${skillId}': ${(err as Error).message}`
    );
  }
}

async listInstalledSkills(): Promise<InstalledSkill[]> {
  let entries: fs.Dirent[];
  try {
    entries = await fs.promises.readdir(this.skillsDir, { withFileTypes: true });
  } catch (err) {
    if ((err as NodeJS.ErrnoException).code === 'ENOENT') {
      return [];
    }
    throw err;
  }

  const skills: InstalledSkill[] = [];

  for (const entry of entries) {
    if (!entry.isFile() || !entry.name.endsWith('.md')) continue;

    const fullPath = path.join(this.skillsDir, entry.name);
    const content = await fs.promises.readFile(fullPath, 'utf-8');
    const stat = await fs.promises.stat(fullPath);

    // Extract the laup:skill-id comment to confirm LAUP-managed status.
    const idMatch = content.match(/<!-- laup:skill-id:(.+?) -->/);
    const versionMatch = content.match(/<!-- laup:skill-version:(.+?) -->/);

    if (!idMatch) continue; // Not a LAUP-managed skill file.

    const titleMatch = content.match(/^# (.+)/m);

    skills.push({
      skillId: idMatch[1],
      name: titleMatch?.[1] ?? entry.name.replace(/\.md$/, ''),
      version: versionMatch?.[1] ?? 'unknown',
      installedAt: stat.birthtime.toISOString(),
      installedPath: fullPath,
    });
  }

  return skills;
}
```

### 4.8 Step 8: Register the Adapter with LAUP

Build the adapter and register it with a local LAUP instance for testing:

```bash
npm run build
laup adapter register --path ./dist/index.js --tool-id mock-tool
```

The `laup adapter register` command:

1. Loads the adapter module from the specified path.
2. Instantiates the adapter class.
3. Calls `initialize()` with the current project's configuration.
4. Calls `healthCheck()` to verify the adapter is operational.
5. Calls `status()` to record the initial sync state.
6. Adds the adapter to the active adapter fleet for the current project.

If registration succeeds, you will see output similar to:

```text
Adapter registered successfully.
  Tool ID:        mock-tool
  Adapter:        @laup-adapter/mock-tool v1.0.0
  Capabilities:   CONFIG_READ, CONFIG_WRITE, CONFIG_WATCH, SKILL_INSTALL
  Health:         healthy
  Config file:    .mock-tool-rules.md (not yet written)

Run `laup config sync` to push the current canonical instruction to this adapter.
```

To verify the adapter is receiving instructions, trigger a sync:

```bash
laup config sync
```

Inspect the written file:

```bash
cat .mock-tool-rules.md
```

### 4.9 Step 9: Run the LAUP Conformance Test Suite

The LAUP conformance test suite verifies that your adapter correctly implements all required methods and produces output that the sync engine can work with. Run it with:

```bash
npx laup-adapter-test --adapter ./dist/index.js --tool-id mock-tool
```

The conformance test suite runs the following checks:

1. **Metadata validation**: verifies that `toolId`, `toolVersion`, `adapterVersion`, and `supportedCapabilities` are populated and well-formed.
2. **Initialize / healthCheck / shutdown**: exercises the full lifecycle with a temporary project directory.
3. **Write roundtrip**: writes a reference canonical instruction and verifies the output file matches the expected native format.
4. **Read roundtrip**: reads the file written in the previous step and verifies the canonical structure matches expectations.
5. **Write-read-write idempotency**: verifies that writing, reading, and writing again produces identical file content.
6. **Watch suppression**: verifies that the adapter's `watch()` does not emit events for its own `write()` calls.
7. **Watch detection**: verifies that `watch()` emits a change event when the file is modified externally.
8. **Skill install / list / remove**: verifies the full skill lifecycle.
9. **Validate errors**: verifies that `validate()` correctly rejects a malformed canonical instruction.
10. **Security section warning**: verifies that `validate()` emits a warning when no security section is present.
11. **Atomic write**: verifies that `write()` does not leave a partial file if interrupted.

A passing run produces:

```text
LAUP Adapter Conformance Test Suite v1.0.0
Adapter: @laup-adapter/mock-tool v1.0.0 (mock-tool)

  Metadata .......................... PASS
  Lifecycle ......................... PASS
  Write roundtrip ................... PASS
  Read roundtrip .................... PASS
  Idempotency ....................... PASS
  Watch suppression ................. PASS
  Watch detection ................... PASS
  Skill lifecycle ................... PASS
  Validate errors ................... PASS
  Security warning .................. PASS
  Atomic write ...................... PASS

11 tests passed, 0 failed.
Coverage: 94%
Conformance status: PASS — adapter is eligible for Community certification.
```

---

## 5. Tool-Specific Adapter Guides

### 5.1 Claude Code Adapter (`claude-code`)

The Claude Code adapter is the most capable adapter in the fleet. Claude Code's `CLAUDE.md` format supports `@include` directives for modular instruction composition, and its settings infrastructure supports MCP server references. This adapter declares `CONFIG_READ`, `CONFIG_WRITE`, `CONFIG_WATCH`, `SKILL_INSTALL`, and `MCP_REGISTER` capabilities.

**Managed files:**

- `{projectRoot}/CLAUDE.md` — project-level instructions
- `~/.claude/CLAUDE.md` — global (org-level) instructions
- `.claude/settings.json` — MCP server configuration

**`read()` implementation:**

The adapter reads `CLAUDE.md` and parses its sections. It handles `@include` directives by resolving and inlining the referenced files' content into the appropriate canonical section. The presence of `@include` lines is preserved in the `extensions.tool:claude-code.include_files` block so that `write()` can reconstruct them.

```typescript
async read(scope: ConfigScope): Promise<CanonicalInstruction> {
  const claudeMdPath = scope.level === 'org'
    ? path.join(os.homedir(), '.claude', 'CLAUDE.md')
    : path.join(scope.projectPath ?? this.projectRoot, 'CLAUDE.md');

  const rawContent = await fs.promises.readFile(claudeMdPath, 'utf-8');

  // Separate @include directives from section content.
  const includeLines: string[] = [];
  const contentLines: string[] = [];

  for (const line of rawContent.split('\n')) {
    if (line.trim().startsWith('@include ') || line.trim().startsWith('@file ')) {
      includeLines.push(line.trim());
    } else {
      contentLines.push(line);
    }
  }

  const sections = parseMarkdownSections(contentLines.join('\n'));

  const instruction: CanonicalInstruction = {
    schema: { version: '1.0.0' },
    metadata: { title: 'Imported from CLAUDE.md', importedFrom: { tool: 'claude-code', path: claudeMdPath, at: new Date().toISOString() } },
    scopes: [],
    content: {
      project_context: sections['Project Context'] ?? '',
      coding_conventions: sections['Coding Conventions'] ?? '',
      workflow: sections['Workflow'] ?? '',
      agent_behavior: sections['Agent Behavior'] ?? '',
      knowledge: sections['Knowledge'] ?? '',
      security: sections['Security'] ?? '',
    },
    extensions: {},
  };

  if (includeLines.length > 0) {
    instruction.extensions['tool:claude-code'] = {
      include_files: includeLines.map((line) =>
        line.replace(/^@(include|file)\s+/, '').trim()
      ),
    };
  }

  return instruction;
}
```

**`write()` implementation:**

The adapter renders all canonical content sections to `CLAUDE.md`, then appends `@include` directives at the bottom of the file for each file path listed in `extensions.tool:claude-code.include_files`. It also processes `extensions.tool:claude-code.mcp_refs`, resolving each reference against the MCP Registry and writing the resolved `mcpServers` block to `.claude/settings.json`.

```typescript
async write(
  instruction: CanonicalInstruction,
  scope: ConfigScope
): Promise<WriteResult> {
  const filesWritten: string[] = [];
  const warnings: string[] = [];

  // --- Write CLAUDE.md ---
  const claudeMdPath = scope.level === 'org'
    ? path.join(os.homedir(), '.claude', 'CLAUDE.md')
    : path.join(scope.projectPath ?? this.projectRoot, 'CLAUDE.md');

  let rendered = renderToMarkdown(instruction, {
    sectionOrder: ['project_context', 'coding_conventions', 'workflow', 'agent_behavior', 'knowledge', 'security'],
    headerComment: '<!-- Managed by LAUP. Run `laup config edit` to modify. -->\n',
  });

  // Append @include directives if present.
  const includeFiles: string[] =
    (instruction.extensions?.['tool:claude-code'] as any)?.include_files ?? [];

  if (includeFiles.length > 0) {
    rendered += '\n' + includeFiles.map((f) => `@include ${f}`).join('\n') + '\n';
  }

  const contentHash = computeHash(rendered);
  const tmpClaude = `${claudeMdPath}.laup.tmp`;
  await fs.promises.mkdir(path.dirname(claudeMdPath), { recursive: true });
  await fs.promises.writeFile(tmpClaude, rendered, 'utf-8');
  await fs.promises.rename(tmpClaude, claudeMdPath);
  this.lastWrittenHash = contentHash;
  filesWritten.push(path.relative(this.projectRoot, claudeMdPath));

  // --- Write .claude/settings.json if MCP refs are present ---
  const mcpRefs: string[] =
    (instruction.extensions?.['tool:claude-code'] as any)?.mcp_refs ?? [];

  if (mcpRefs.length > 0) {
    const settingsPath = path.join(this.projectRoot, '.claude', 'settings.json');
    const resolvedServers = await this.resolveMcpRefs(mcpRefs);

    let existingSettings: Record<string, unknown> = {};
    try {
      const raw = await fs.promises.readFile(settingsPath, 'utf-8');
      existingSettings = JSON.parse(raw);
    } catch { /* settings.json may not exist yet */ }

    const updatedSettings = {
      ...existingSettings,
      mcpServers: resolvedServers,
    };

    await fs.promises.mkdir(path.dirname(settingsPath), { recursive: true });
    const tmpSettings = `${settingsPath}.laup.tmp`;
    await fs.promises.writeFile(tmpSettings, JSON.stringify(updatedSettings, null, 2) + '\n', 'utf-8');
    await fs.promises.rename(tmpSettings, settingsPath);
    filesWritten.push('.claude/settings.json');
  }

  return { success: true, filesWritten, warnings, contentHash };
}
```

**Skill installation:**

Skills are written to `~/.claude/skills/{skillId}.md`. Claude Code renders skills as Markdown documents with a `#`-level title, a body, and a prompt section. The skill's parameters are rendered as a structured list.

**MCP registration:**

When `registerMcpServer()` is called, the adapter reads `.claude/settings.json`, adds the new server to the `mcpServers` object, and writes the updated settings back atomically. `removeMcpServer()` removes the corresponding key from `mcpServers`.

### 5.2 Cursor Adapter (`cursor`)

The Cursor adapter supports two configuration formats and must detect which one to use at initialization time. It declares `CONFIG_READ`, `CONFIG_WRITE`, `CONFIG_WATCH`, `SKILL_INSTALL`, and `MCP_REGISTER` capabilities.

**Managed files (MDC mode):**

- `.cursor/rules/laup-base.mdc` — the base rule file containing core canonical sections
- `.cursor/rules/laup-{rule-slug}.mdc` — one file per extension-defined rule
- `~/.cursor/mcp.json` — MCP server configuration

**Managed files (legacy mode):**

- `.cursorrules` — the single flat rule file

**Format detection in `initialize()`:**

```typescript
async initialize(config: AdapterConfig): Promise<void> {
  this.projectRoot = config.projectRoot;
  this.logger = config.logger;

  const rulesDir = path.join(config.projectRoot, '.cursor', 'rules');
  const legacyFile = path.join(config.projectRoot, '.cursorrules');

  if (fs.existsSync(rulesDir)) {
    this.mode = 'mdc';
    this.rulesDir = rulesDir;
    this.logger.info('Cursor adapter: using MDC format', { rulesDir });
  } else if (fs.existsSync(legacyFile)) {
    this.mode = 'legacy';
    this.logger.info('Cursor adapter: using legacy .cursorrules format');
  } else {
    // No existing config: default to MDC format for new projects.
    this.mode = 'mdc';
    this.rulesDir = rulesDir;
    this.logger.info('Cursor adapter: no existing config, defaulting to MDC format');
  }
}
```

**MDC file rendering:**

Each MDC file has YAML frontmatter followed by Markdown content. The LAUP base rule applies to all files (`alwaysApply: true`, no `globs`). Extension-defined rules apply to specific glob patterns.

```typescript
function renderMdcFile(options: {
  description: string;
  globs?: string[];
  alwaysApply: boolean;
  content: string;
}): string {
  const frontmatterLines = [
    '---',
    `description: ${JSON.stringify(options.description)}`,
  ];

  if (options.globs && options.globs.length > 0) {
    frontmatterLines.push(`globs: [${options.globs.map((g) => JSON.stringify(g)).join(', ')}]`);
  }

  frontmatterLines.push(`alwaysApply: ${options.alwaysApply}`);
  frontmatterLines.push('---');

  return frontmatterLines.join('\n') + '\n\n' + options.content.trim() + '\n';
}
```

**`write()` in MDC mode:**

The adapter writes `laup-base.mdc` with the core canonical content sections, then writes one `.mdc` file per extension-defined rule. It does not modify any files in `.cursor/rules/` whose names do not start with the `laup-` prefix — those are developer-managed.

```typescript
async write(instruction: CanonicalInstruction, scope: ConfigScope): Promise<WriteResult> {
  if (this.mode === 'legacy') {
    return this.writeLegacy(instruction, scope);
  }

  const filesWritten: string[] = [];
  const warnings: string[] = [];

  await fs.promises.mkdir(this.rulesDir, { recursive: true });

  // Write the base rule file with all canonical content.
  const baseContent = renderToMarkdown(instruction, {
    sectionOrder: ['project_context', 'coding_conventions', 'workflow', 'agent_behavior', 'knowledge', 'security'],
  });

  const baseMdc = renderMdcFile({
    description: 'LAUP base instructions',
    alwaysApply: true,
    content: baseContent,
  });

  const basePath = path.join(this.rulesDir, 'laup-base.mdc');
  const tmpBase = `${basePath}.laup.tmp`;
  await fs.promises.writeFile(tmpBase, baseMdc, 'utf-8');
  await fs.promises.rename(tmpBase, basePath);
  filesWritten.push('.cursor/rules/laup-base.mdc');

  // Write extension-defined rules.
  const cursorExt = instruction.extensions?.['tool:cursor'] as any;
  if (cursorExt?.rules) {
    for (const rule of cursorExt.rules) {
      const slug = slugify(rule.description);
      const rulePath = path.join(this.rulesDir, `laup-${slug}.mdc`);
      const ruleContent = renderMdcFile({
        description: rule.description,
        globs: rule.globs,
        alwaysApply: rule.always_apply ?? false,
        content: rule.additional_content ?? '',
      });
      const tmpRule = `${rulePath}.laup.tmp`;
      await fs.promises.writeFile(tmpRule, ruleContent, 'utf-8');
      await fs.promises.rename(tmpRule, rulePath);
      filesWritten.push(`.cursor/rules/laup-${slug}.mdc`);
    }
  }

  const contentHash = computeHash(filesWritten.join(':'));
  this.lastWrittenHash = contentHash;

  return { success: true, filesWritten, warnings, contentHash };
}
```

**Skill installation:**

Cursor does not have a dedicated skill format. Skills are installed as Notepads: Markdown files in `~/.cursor/notepads/`, accessible through the Notepads panel in the Cursor UI.

### 5.3 Windsurf Adapter (`windsurf`)

The Windsurf adapter is the simplest adapter in the fleet. Windsurf uses a single instruction file with no special features beyond plain Markdown. The adapter declares `CONFIG_READ`, `CONFIG_WRITE`, `CONFIG_WATCH`, and `SKILL_INSTALL` capabilities.

**Managed files:**

- `{projectRoot}/.windsurfrules` — project-level instructions

**Key behavior notes:**

Windsurf's Cascade agent re-reads `.windsurfrules` before every action, so instruction changes take effect immediately in an active Cascade session without requiring a restart. This makes the Windsurf adapter particularly effective: a canonical instruction change propagates to running agent sessions with no developer intervention.

The adapter writes all six canonical content sections to a single flat Markdown file. There are no extension blocks defined for Windsurf in Phase 1 of the schema, so the adapter's `write()` is straightforward:

```typescript
async write(instruction: CanonicalInstruction, scope: ConfigScope): Promise<WriteResult> {
  const rulesPath = path.join(scope.projectPath ?? this.projectRoot, '.windsurfrules');

  const rendered = renderToMarkdown(instruction, {
    sectionOrder: ['project_context', 'coding_conventions', 'workflow', 'agent_behavior', 'knowledge', 'security'],
    headerComment: '<!-- Managed by LAUP. Run `laup config edit` to modify. -->\n',
  });

  const contentHash = computeHash(rendered);
  const tmpPath = `${rulesPath}.laup.tmp`;
  await fs.promises.mkdir(path.dirname(rulesPath), { recursive: true });
  await fs.promises.writeFile(tmpPath, rendered, 'utf-8');
  await fs.promises.rename(tmpPath, rulesPath);

  this.lastWrittenHash = contentHash;

  return {
    success: true,
    filesWritten: ['.windsurfrules'],
    warnings: [],
    contentHash,
  };
}
```

**Skill installation:**

Windsurf supports skill-like constructs through its Flows feature. Skills are written to `~/.windsurf/flows/{skillId}.md` in Windsurf's Flow definition format.

### 5.4 Gemini CLI Adapter (`gemini-cli`)

Gemini CLI mirrors Claude Code's naming convention, using `GEMINI.md` at the project root for project-level instructions and `~/.gemini/GEMINI.md` for global instructions. The adapter declares `CONFIG_READ`, `CONFIG_WRITE`, `CONFIG_WATCH`, and `SKILL_INSTALL` capabilities.

**Managed files:**

- `{projectRoot}/GEMINI.md` — project-level instructions
- `~/.gemini/GEMINI.md` — global instructions (org scope)

**Key behavior notes:**

Unlike Claude Code, Gemini CLI does not support `@include` directives or MCP server configuration through `GEMINI.md`. The adapter produces a self-contained single file. Because Gemini CLI reads `GEMINI.md` at session start rather than dynamically during a session, instruction changes take effect at the next session launch.

The adapter enforces a configurable maximum rendered size (default 50,000 characters) and emits a validation warning if the combined canonical content exceeds this limit, since very large instruction files reduce Gemini CLI's effective context budget:

```typescript
async validate(instruction: CanonicalInstruction): Promise<ValidationResult> {
  const rendered = renderToMarkdown(instruction, {
    sectionOrder: ['project_context', 'coding_conventions', 'workflow', 'agent_behavior', 'knowledge', 'security'],
  });

  const warnings: ValidationWarning[] = [];
  if (rendered.length > this.maxRenderedSize) {
    warnings.push({
      field: 'content',
      message:
        `Rendered GEMINI.md would be ${rendered.length} characters, ` +
        `exceeding the recommended maximum of ${this.maxRenderedSize}. ` +
        'Consider reducing instruction length or splitting into multiple scope levels.',
    });
  }

  return { valid: true, errors: [], warnings };
}
```

The `write()` method for org-level scope writes to `~/.gemini/GEMINI.md`, creating the directory if it does not exist. For project-level scope, it writes to `{projectRoot}/GEMINI.md`.

### 5.5 GitHub Copilot Adapter (`github-copilot`)

GitHub Copilot uses `.github/copilot-instructions.md` as its single instruction file. The adapter declares `CONFIG_READ`, `CONFIG_WRITE`, `CONFIG_WATCH`, and `SKILL_INSTALL` capabilities.

**Managed files:**

- `{projectRoot}/.github/copilot-instructions.md`

**Key behavior notes:**

GitHub Copilot's instruction file is typically committed to the project repository. This means it is subject to normal git workflows: teammates see it in PRs, it is versioned in git history, and it is subject to branch protection rules. The LAUP watch logic must account for this: changes detected by the watcher may arrive via `git pull` rather than direct manual edits. The adapter detects this by checking whether a `git pull` event precedes the file change event. If it does, the change is classified as `tool_rewrite` rather than `manual_edit` in the `ChangeEvent.changeType` field.

There are no GitHub Copilot-specific extension blocks defined in Phase 1. The adapter's render output is a clean flat Markdown file with no tool-specific features.

**Skill installation:**

GitHub Copilot does not have a dedicated skill or slash command format accessible through configuration files. When `installSkill()` is called, the Copilot adapter appends the skill prompt to `.github/copilot-instructions.md` under a designated `## Skills` heading that it manages. The skill is formatted as a `###`-level subsection within the Skills heading:

```typescript
async installSkill(skill: PortableSkill): Promise<SkillInstallResult> {
  const instructionsPath = path.join(this.projectRoot, '.github', 'copilot-instructions.md');
  let content = '';

  try {
    content = await fs.promises.readFile(instructionsPath, 'utf-8');
  } catch { /* file may not exist yet */ }

  const skillEntry =
    `### ${skill.name} (skill:${skill.skillId})\n\n` +
    `${skill.description}\n\n` +
    `**Prompt template:**\n\n${skill.promptTemplate}\n`;

  // Replace the existing skill entry if present, or append it.
  const skillPattern = new RegExp(
    `### [^\n]+ \\(skill:${escapeRegex(skill.skillId)}\\)[\\s\\S]*?(?=### |$)`,
    'g'
  );

  let updatedContent: string;
  if (skillPattern.test(content)) {
    updatedContent = content.replace(skillPattern, skillEntry);
  } else {
    const skillsHeading = '## Skills\n\n';
    if (content.includes(skillsHeading)) {
      updatedContent = content.replace(skillsHeading, skillsHeading + skillEntry + '\n');
    } else {
      updatedContent = content + '\n\n' + skillsHeading + skillEntry;
    }
  }

  const tmpPath = `${instructionsPath}.laup.tmp`;
  await fs.promises.mkdir(path.dirname(instructionsPath), { recursive: true });
  await fs.promises.writeFile(tmpPath, updatedContent, 'utf-8');
  await fs.promises.rename(tmpPath, instructionsPath);

  return {
    success: true,
    installedPath: instructionsPath,
    warnings: [
      'GitHub Copilot does not have a dedicated skills directory. ' +
      'Skill installed as a section in copilot-instructions.md.',
    ],
  };
}
```

### 5.6 OpenCode Adapter (`opencode`)

OpenCode uses `opencode.md` at the project root for instruction content and `~/.config/opencode/config.toml` for global settings. OpenCode is the only tool in the Phase 1 fleet that uses TOML for its global configuration. The adapter declares `CONFIG_READ`, `CONFIG_WRITE`, `CONFIG_WATCH`, and `SKILL_INSTALL` capabilities.

**Managed files:**

- `{projectRoot}/opencode.md` — project-level instructions
- `~/.config/opencode/config.toml` — global tool configuration (if extension block present)

**Key behavior notes:**

The `opencode.md` format is plain Markdown, identical to Windsurf and GitHub Copilot. The TOML configuration file is rendered using the `@iarna/toml` library (never string interpolation) to avoid injection vulnerabilities. The adapter performs a structured merge of the `extensions.tool:opencode` block into `config.toml`: it replaces LAUP-managed keys (such as `model`, `temperature`, and `system_prompt_prefix`) while preserving user-managed keys (such as API key references and personal endpoint overrides).

```typescript
import * as TOML from '@iarna/toml';

async writeTomlConfig(openCodeExt: Record<string, unknown>): Promise<void> {
  const configPath = path.join(os.homedir(), '.config', 'opencode', 'config.toml');

  let existing: Record<string, unknown> = {};
  try {
    const raw = await fs.promises.readFile(configPath, 'utf-8');
    existing = TOML.parse(raw) as Record<string, unknown>;
  } catch { /* config may not exist */ }

  // Deep merge: extension block values override existing values for the same keys.
  const merged = deepMerge(existing, openCodeExt);

  const tmpPath = `${configPath}.laup.tmp`;
  await fs.promises.mkdir(path.dirname(configPath), { recursive: true });
  await fs.promises.writeFile(tmpPath, TOML.stringify(merged as TOML.JsonMap), 'utf-8');
  await fs.promises.rename(tmpPath, configPath);
}
```

The adapter also checks for the existence of a `.opencode/` directory at initialization time. If that directory exists, the adapter uses a multi-file layout within it rather than the single `opencode.md` file.

**Skill installation:**

Skills are written to `~/.config/opencode/skills/{skillId}.md` in OpenCode's prompt template format.

### 5.7 Aider Adapter (`aider`)

Aider's configuration is split across two files: `.aider.conf.yml` for structured YAML configuration and `CONVENTIONS.md` for instruction content loaded via the `--read` flag. The adapter declares `CONFIG_READ`, `CONFIG_WRITE`, `CONFIG_WATCH`, and `SKILL_INSTALL` capabilities.

**Managed files:**

- `{projectRoot}/.aider.conf.yml` — Aider configuration (YAML)
- `{projectRoot}/CONVENTIONS.md` — instruction content (Markdown, referenced by config)

**Key behavior notes:**

The adapter always includes `read: CONVENTIONS.md` in the generated `.aider.conf.yml` so that Aider automatically loads the conventions file on startup. The `extensions.tool:aider` block maps to the YAML configuration file:

```typescript
function renderAiderConfig(ext: Record<string, unknown>): Record<string, unknown> {
  // Always include the read directive so Aider loads CONVENTIONS.md.
  const config: Record<string, unknown> = {
    read: 'CONVENTIONS.md',
    ...ext,
  };

  // Rename canonical field names to Aider's CLI flag names.
  // The extension block uses 'architect_model' and 'editor_model' as keys,
  // which map to Aider's --architect-model and --editor-model flags.
  if (config.architect_model) {
    config['architect-model'] = config.architect_model;
    delete config.architect_model;
  }
  if (config.editor_model) {
    config['editor-model'] = config.editor_model;
    delete config.editor_model;
  }
  if (config.auto_commit !== undefined) {
    config['auto-commits'] = config.auto_commit;
    delete config.auto_commit;
  }

  return config;
}
```

When the adapter first registers for a project that already has a `CONVENTIONS.md`, it creates a backup at `CONVENTIONS.md.laup-backup` before overwriting. This preserves the original content in case the import was not desired.

Because Aider reads its configuration files at startup and not dynamically, instruction changes take effect at the beginning of the next Aider session.

**Skill installation:**

Aider does not have a native skill format. Skills are written as additional Markdown files in a `~/.aider/skills/` directory and referenced via `--read` flags in a skills section of `.aider.conf.yml`. The adapter maintains a `read` key in `.aider.conf.yml` as a list, appending each new skill's path.

### 5.8 Continue.dev Adapter (`continue-dev`)

Continue.dev uses `.continue/config.json` at the project root. Its configuration schema is the most expressive in the fleet, covering models, slash commands, context providers, embeddings, and UI settings. The adapter declares `CONFIG_READ`, `CONFIG_WRITE`, `CONFIG_WATCH`, and `SKILL_INSTALL` capabilities.

**Managed files:**

- `{projectRoot}/.continue/config.json`

**Key behavior notes:**

The canonical content sections are not mapped to top-level JSON fields. Instead, they are rendered into the `systemMessage` field of each configured model entry. The adapter injects the rendered Markdown into the system message, sandwiched between LAUP start and end markers to allow precise replacement on subsequent writes:

```typescript
const LAUP_START = '<!-- laup:instructions:start -->';
const LAUP_END = '<!-- laup:instructions:end -->';

function injectIntoSystemMessage(
  existingSystemMessage: string,
  instructionMarkdown: string
): string {
  const injected =
    `${LAUP_START}\n${instructionMarkdown.trim()}\n${LAUP_END}`;

  // If LAUP markers already exist, replace the content between them.
  if (existingSystemMessage.includes(LAUP_START)) {
    return existingSystemMessage.replace(
      new RegExp(`${escapeRegex(LAUP_START)}[\\s\\S]*?${escapeRegex(LAUP_END)}`),
      injected
    );
  }

  // Otherwise, prepend the LAUP block to the existing system message.
  return injected + '\n\n' + existingSystemMessage;
}
```

The adapter uses `_laup_managed: true` markers on all JSON objects it owns. During every `write()`, it removes all `_laup_managed: true` objects and replaces them with the freshly rendered values, while leaving all user-authored objects untouched. This two-pass merge strategy (remove LAUP-owned, then insert new LAUP-owned) ensures idempotence even when the canonical document changes significantly:

```typescript
function stripLaupManaged(obj: unknown): unknown {
  if (Array.isArray(obj)) {
    return obj
      .filter((item) => !(item && typeof item === 'object' && (item as any)._laup_managed))
      .map(stripLaupManaged);
  }
  if (obj && typeof obj === 'object') {
    return Object.fromEntries(
      Object.entries(obj as Record<string, unknown>)
        .filter(([, v]) => !(v && typeof v === 'object' && (v as any)._laup_managed))
        .map(([k, v]) => [k, stripLaupManaged(v)])
    );
  }
  return obj;
}
```

**Skill installation:**

Continue.dev supports slash commands defined in configuration. Skills are installed as slash command entries in `.continue/config.json`:

```typescript
async installSkill(skill: PortableSkill): Promise<SkillInstallResult> {
  const configPath = path.join(this.projectRoot, '.continue', 'config.json');
  let config: Record<string, unknown> = {};

  try {
    config = JSON.parse(await fs.promises.readFile(configPath, 'utf-8'));
  } catch { /* config may not exist */ }

  // Remove the existing entry for this skill (if any).
  const existingCommands = (config.slashCommands as any[] ?? [])
    .filter((cmd: any) => cmd._laup_skill_id !== skill.skillId);

  const newCommand = {
    name: skill.skillId,
    description: skill.description,
    prompt: skill.promptTemplate,
    _laup_managed: true,
    _laup_skill_id: skill.skillId,
  };

  config.slashCommands = [...existingCommands, newCommand];

  const tmpPath = `${configPath}.laup.tmp`;
  await fs.promises.mkdir(path.dirname(configPath), { recursive: true });
  await fs.promises.writeFile(
    tmpPath,
    JSON.stringify(config, null, 2) + '\n',
    'utf-8'
  );
  await fs.promises.rename(tmpPath, configPath);

  return {
    success: true,
    installedPath: configPath,
    warnings: [],
  };
}
```

### 5.9 Devin Adapter (`devin`)

The Devin adapter is a read-only adapter in Phase 1. Devin is a cloud-based agent with no configuration files on the developer's filesystem. All project instructions are stored in Devin's Knowledge Base, managed through Devin's web UI and API. The adapter declares only `CONFIG_READ` in Phase 1.

**Managed files:** None (Phase 1 is read-only via API).

**`read()` implementation:**

The adapter calls Devin's API to retrieve Knowledge Base entries and converts them to canonical format. Each Knowledge Base entry is mapped to the canonical section that best represents its content (heuristic matching based on entry title and tags):

```typescript
async read(scope: ConfigScope): Promise<CanonicalInstruction> {
  const entries = await this.devinApiClient.listKnowledgeBaseEntries();

  const sections: Partial<CanonicalInstruction['content']> = {
    project_context: '',
    coding_conventions: '',
    workflow: '',
    agent_behavior: '',
    knowledge: '',
    security: '',
  };

  for (const entry of entries) {
    const targetSection = classifyKnowledgeEntry(entry.title, entry.tags);
    sections[targetSection] = (sections[targetSection] ?? '') +
      (sections[targetSection] ? '\n\n' : '') + entry.body;
  }

  return {
    schema: { version: '1.0.0' },
    metadata: {
      title: 'Imported from Devin Knowledge Base',
      importedFrom: { tool: 'devin', at: new Date().toISOString() },
    },
    scopes: [],
    content: sections as CanonicalInstruction['content'],
    extensions: {
      'tool:devin': {
        knowledgeBaseEntryIds: entries.map((e) => e.id),
      },
    },
  };
}
```

**`write()` stub:**

In Phase 1, `write()` is not implemented. The adapter throws a `CapabilityNotSupportedError` with a clear message directing the developer to use Devin's web UI:

```typescript
async write(instruction: CanonicalInstruction, scope: ConfigScope): Promise<WriteResult> {
  throw new CapabilityNotSupportedError(
    'The Devin adapter does not support write-back in Phase 1. ' +
    'To update Devin\'s Knowledge Base, use the Devin web UI directly. ' +
    'Write-back support is planned for Phase 2 pending Devin API availability.'
  );
}
```

**`status()` output:**

The Devin adapter always reports `state: 'read-only'` to indicate to the sync engine that it should be excluded from the propagation fan-out:

```typescript
async status(): Promise<AdapterStatus> {
  return {
    state: 'read-only',
    lastSuccessfulSync: this.lastRead?.toISOString() ?? null,
    lastAttemptedSync: this.lastAttemptedSync?.toISOString() ?? null,
    syncedCanonicalVersion: null,
    pendingVersion: null,
    errorMessage: null,
    cacheAgeSeconds: null,
  };
}
```

---

## 6. Testing Your Adapter

Thorough testing is the most important factor in achieving LAUP adapter certification. This section describes the three-tier testing strategy: unit tests, conformance tests, and integration tests.

### 6.1 Unit Tests

Unit tests validate each interface method in isolation using mocked dependencies. The goal of unit testing is to verify the logic of each method — the rendering logic, the merge logic, the skill format conversion — without exercising the filesystem or any external services.

Use Jest and the mock utilities provided by `@laup/adapter-sdk/testing`:

```typescript
import { MockFilesystem, MockLogger, buildTestInstruction } from '@laup/adapter-sdk/testing';
import { MockToolAdapter } from '../src/MockToolAdapter';

describe('MockToolAdapter', () => {
  let adapter: MockToolAdapter;
  let mockFs: MockFilesystem;

  beforeEach(async () => {
    mockFs = new MockFilesystem();
    adapter = new MockToolAdapter({ filesystem: mockFs });
    await adapter.initialize({
      projectRoot: '/test/project',
      laupHome: '/test/.laup',
      adapterConfig: {},
      logger: new MockLogger(),
    });
  });

  describe('write()', () => {
    it('writes all canonical sections to .mock-tool-rules.md', async () => {
      const instruction = buildTestInstruction({
        content: {
          project_context: 'A test project.',
          coding_conventions: 'Always write tests.',
          workflow: 'Use GitHub Flow.',
          agent_behavior: 'Be careful.',
          knowledge: 'Use snake_case.',
          security: 'Never log secrets.',
        },
      });

      const result = await adapter.write(instruction, {
        level: 'project',
        projectPath: '/test/project',
      });

      expect(result.success).toBe(true);
      expect(result.filesWritten).toContain('.mock-tool-rules.md');

      const written = mockFs.readFile('/test/project/.mock-tool-rules.md');
      expect(written).toContain('## Project Context');
      expect(written).toContain('A test project.');
      expect(written).toContain('## Security');
      expect(written).toContain('Never log secrets.');
    });

    it('is idempotent: writing the same instruction twice produces identical files', async () => {
      const instruction = buildTestInstruction({
        content: { project_context: 'Same content.' },
      });

      await adapter.write(instruction, { level: 'project', projectPath: '/test/project' });
      const firstWrite = mockFs.readFile('/test/project/.mock-tool-rules.md');

      await adapter.write(instruction, { level: 'project', projectPath: '/test/project' });
      const secondWrite = mockFs.readFile('/test/project/.mock-tool-rules.md');

      expect(firstWrite).toBe(secondWrite);
    });

    it('records lastWrittenHash to suppress watch self-echo', async () => {
      const instruction = buildTestInstruction({
        content: { project_context: 'Content.' },
      });

      await adapter.write(instruction, { level: 'project', projectPath: '/test/project' });

      // Access the private field for testing purposes via a type cast.
      expect((adapter as any).lastWrittenHash).not.toBeNull();
    });
  });

  describe('read()', () => {
    it('parses all sections from an existing .mock-tool-rules.md', async () => {
      mockFs.writeFile(
        '/test/project/.mock-tool-rules.md',
        [
          '## Project Context',
          '',
          'A test project.',
          '',
          '## Coding Conventions',
          '',
          'Always write tests.',
        ].join('\n')
      );

      const result = await adapter.read({
        level: 'project',
        projectPath: '/test/project',
      });

      expect(result.content.project_context).toContain('A test project.');
      expect(result.content.coding_conventions).toContain('Always write tests.');
    });

    it('throws AdapterReadError with notFound: true when file is absent', async () => {
      await expect(
        adapter.read({ level: 'project', projectPath: '/test/project' })
      ).rejects.toMatchObject({
        name: 'AdapterReadError',
        notFound: true,
      });
    });
  });

  describe('validate()', () => {
    it('returns valid: true for a well-formed instruction', async () => {
      const instruction = buildTestInstruction({
        content: {
          project_context: 'A test project.',
          security: 'Never log secrets.',
        },
      });

      const result = await adapter.validate(instruction);
      expect(result.valid).toBe(true);
      expect(result.errors).toHaveLength(0);
    });

    it('warns when no security section is present', async () => {
      const instruction = buildTestInstruction({
        content: { project_context: 'A test project.' },
      });

      const result = await adapter.validate(instruction);
      expect(result.warnings.some((w) => w.field === 'content.security')).toBe(true);
    });
  });

  describe('installSkill()', () => {
    it('writes a skill file to the skills directory', async () => {
      const skill: PortableSkill = {
        skillId: 'test-skill',
        name: 'Test Skill',
        description: 'A test skill.',
        version: '1.0.0',
        promptTemplate: 'Do {{action}} on {{target}}.',
        parameters: [
          { name: 'action', description: 'The action', required: true, type: 'string' },
          { name: 'target', description: 'The target', required: true, type: 'string' },
        ],
      };

      const result = await adapter.installSkill(skill);

      expect(result.success).toBe(true);
      const content = mockFs.readFile(result.installedPath);
      expect(content).toContain('# Test Skill');
      expect(content).toContain('Do {{action}} on {{target}}.');
      expect(content).toContain('<!-- laup:skill-id:test-skill -->');
    });
  });
});
```

### 6.2 Conformance Test Suite

The LAUP conformance test suite is the authoritative tool for verifying that your adapter satisfies the interface contract. Every adapter must pass the conformance suite before being submitted for certification. Run it with:

```bash
npx laup-adapter-test --adapter ./dist/index.js --tool-id mock-tool
```

The conformance suite exercises your adapter with a real temporary filesystem (not mocks) to verify behavior that unit tests cannot fully simulate, including atomic write behavior, file permission handling, and watch event correctness.

The suite runs eleven standardized tests (described in Section 4.9). A passing score requires all eleven tests to pass. The suite also measures code coverage using the test execution as the coverage driver and requires a minimum of 80% statement coverage for the `PASS` rating.

If any test fails, the suite provides a detailed error message and a suggested fix. Common failure modes include:

- **Watch suppression test fails**: The adapter is not recording `lastWrittenHash` in `write()`, or the comparison logic in the `watch()` handler is incorrect.
- **Idempotency test fails**: The `write()` method is adding a timestamp or UUID to the rendered output, making each write unique even for identical input.
- **Read roundtrip test fails**: The section heading names in the rendered Markdown do not exactly match the heading names that `parseMarkdownSections()` expects, causing `read()` to return empty sections.
- **Atomic write test fails**: The adapter is writing directly to the destination path instead of using the temp-file-plus-rename pattern.

### 6.3 Integration Tests

After your adapter passes the conformance suite, register it with a local LAUP instance and verify end-to-end behavior:

```bash
# Start a local LAUP instance (requires laup CLI v1.0.0 or later).
laup dev start

# Register your adapter.
laup adapter register --path ./dist/index.js --tool-id mock-tool

# Push a canonical instruction and verify the output file.
laup config set --section project_context --value "Integration test project."
cat .mock-tool-rules.md

# Manually edit the file and verify that LAUP detects the change.
echo "## Manual Addition" >> .mock-tool-rules.md
# Wait 5 seconds, then check the LAUP conflict log.
laup config status --show-conflicts

# Install a skill and verify it appears in the skills directory.
laup skill install @laup/skill-conventional-commits
ls ~/.mock-tool/skills/
```

Integration tests should cover:

1. The complete write-then-inspect cycle: pushing a canonical update and verifying the native file.
2. The watch-then-conflict cycle: manually editing the native file and verifying LAUP detects it.
3. The skill install cycle: installing a published skill and verifying it in the native format.
4. The graceful degradation cycle: stopping the LAUP daemon, verifying the native file persists unchanged, then restarting and verifying the adapter catches up.

### 6.4 Required Coverage for Conformance Certification

| Certification Tier | Required Test Coverage | Conformance Suite | Integration Tests |
|---------------------|------------------------|-------------------|-------------------|
| Community           | 80% statement coverage | All tests pass    | Not required      |
| Certified           | 90% statement coverage | All tests pass    | Documented        |
| Official (LAUP)     | 95% statement coverage | All tests pass    | Full CI suite     |

---

## 7. Publishing Your Adapter

### 7.1 Package Naming Convention

All LAUP adapter packages must use the `@laup-adapter/` npm scope, with the tool identifier as the package name:

```text
@laup-adapter/claude-code
@laup-adapter/cursor
@laup-adapter/mock-tool
@laup-adapter/my-new-tool
```

The package name must be lowercase and hyphenated. It must match the `toolId` declared in the adapter's metadata exactly.

### 7.2 Required `package.json` Fields

Your `package.json` must include the following fields for the adapter to be accepted by the LAUP adapter registry:

```json
{
  "name": "@laup-adapter/mock-tool",
  "version": "1.0.0",
  "description": "LAUP adapter for mock-tool",
  "main": "dist/index.js",
  "types": "dist/index.d.ts",
  "files": ["dist/", "README.md"],
  "engines": {
    "node": ">=20.0.0"
  },
  "peerDependencies": {
    "@laup/adapter-sdk": ">=1.0.0"
  },
  "keywords": [
    "laup",
    "laup-adapter",
    "mock-tool"
  ],
  "laup": {
    "adapterManifest": "dist/adapter.manifest.json",
    "toolId": "mock-tool",
    "toolDisplayName": "mock-tool",
    "minSchemaVersion": "1.0.0",
    "maxSchemaVersion": "1.x",
    "capabilities": [
      "CONFIG_READ",
      "CONFIG_WRITE",
      "CONFIG_WATCH",
      "SKILL_INSTALL"
    ],
    "certificationTier": "community"
  }
}
```

The `laup` block is machine-read by the LAUP adapter registry to populate the registry catalog. All fields within it are required. The `adapterManifest` field points to a JSON file generated at build time by the adapter SDK's manifest builder tool:

```bash
# Generate the adapter manifest as part of the build.
npx laup-adapter-manifest generate --output dist/adapter.manifest.json
```

The manifest file contains the full adapter metadata, including the runtime-computed content hash of the adapter bundle, used by the registry to detect tampering.

### 7.3 Certification Tiers

LAUP maintains three certification tiers for adapters. The tier determines how prominently the adapter appears in the registry UI and how much trust the LAUP runtime extends to it.

**Official** adapters are maintained directly by the LAUP engineering team. All nine Phase 1 tool adapters carry this tier. Official adapters are bundled with the LAUP CLI and do not require a separate install step. They are held to the highest testing standards (95% coverage, full CI test suite including integration and load tests), and they are updated by the LAUP team when the target tool releases a breaking format change.

**Certified** adapters are built and maintained by third parties but have passed LAUP's certification review. A certified adapter must meet the following criteria: 90% code coverage across the conformance and unit test suites, documented integration test results, a public GitHub repository with a CI pipeline, a maintained changelog, and a signed certification agreement with the LAUP organization. Certified adapters appear in the main adapter registry catalog with a "Certified" badge. The LAUP team reviews certified adapters for security issues on a quarterly basis but does not maintain them.

**Community** adapters are published by individuals and organizations without formal certification review. They must pass the conformance test suite (the `PASS` rating in `npx laup-adapter-test`) and be published under the `@laup-adapter/` npm scope with the required `package.json` fields. Community adapters appear in the registry with a "Community" label and a disclaimer that they have not been security-reviewed by the LAUP team. Developers installing community adapters are prompted to confirm their intent.

### 7.4 Submission Process

To register your adapter in the LAUP adapter registry, open an issue on the LAUP GitHub repository at `https://github.com/laup-platform/laup` using the "Adapter Submission" issue template. The template will prompt you for:

1. The adapter's npm package name.
2. The tool it integrates with, including the tool's name, homepage, and version range.
3. The adapter's certification tier request (Community or Certified — Official is not self-requested).
4. A link to the adapter's GitHub repository.
5. The conformance test suite output (paste the full output of `npx laup-adapter-test`).
6. For Certified tier: a link to the CI pipeline showing a passing build, and the integration test documentation.

The LAUP team will review the submission within five business days for Community tier and within fifteen business days for Certified tier. For Community tier, the review is automated: the LAUP registry bot will install the package, run the conformance suite, verify the `package.json` fields, and close the issue with an approval or a list of required fixes. For Certified tier, a human reviewer from the LAUP team will conduct a security and code review in addition to the automated checks.

Once approved, the adapter is listed in the LAUP adapter registry and becomes installable via:

```bash
laup adapter install @laup-adapter/mock-tool
```

The adapter registry catalog is available at `https://registry.laup.dev/adapters`.

---

*This document is part of the LAUP Phase 3 Development documentation series. The adapter SDK (`@laup/adapter-sdk`), conformance test suite (`laup-adapter-test`), and manifest builder are available in the `@laup` npm scope. For questions, open a discussion on the LAUP GitHub repository.*
