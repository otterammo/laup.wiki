# DOC-207: MCP Registry — Technical Design Document

# LAUP — LLM Agent Unification Provider

| Field          | Value                                              |
|----------------|----------------------------------------------------|
| Document ID    | DOC-207                                            |
| Version        | 1.0.0                                              |
| Status         | Draft                                              |
| Date           | 2026-02-25                                         |
| Authors        | Platform Architecture Team                        |
| Audience       | Engineering, Platform Operations, Security         |
| Classification | Internal — Phase 2 Architecture                   |
| Parent Doc     | DOC-201: System Architecture Document              |

---

## Table of Contents

1. [Overview](#1-overview)
2. [MCP Server Registration Schema](#2-mcp-server-registration-schema)
3. [Tool-Specific Config Rendering](#3-tool-specific-config-rendering)
4. [Credential Management](#4-credential-management)
5. [Discovery Interface](#5-discovery-interface)
6. [Health Monitoring](#6-health-monitoring)
7. [Access Control Integration](#7-access-control-integration)
8. [Propagation Lifecycle](#8-propagation-lifecycle)
9. [MCP Server Import](#9-mcp-server-import)
10. [Observability](#10-observability)

---

## 1. Overview

### 1.1 The MCP Re-Configuration Problem

Model Context Protocol (MCP) has emerged as the cross-vendor tool standard for extending AI coding agents with external capabilities — databases, APIs, file systems, code analysis services, and more. As documented in the source analysis (`llm-agent-ecosystem.md`, section 2.4), six of nine major AI coding tools support MCP as of February 2026: Claude Code, Gemini CLI, Cursor, Windsurf, OpenCode, and GitHub Copilot (preview). Three tools — Aider, Continue.dev, and Devin — do not use MCP, relying instead on proprietary extension mechanisms.

The adoption of MCP as a cross-vendor standard is genuinely positive: a single MCP server binary or service can be consumed by any conformant tool. However, the standard addresses only the runtime protocol between a tool and a server. It does not address configuration management. Every tool that supports MCP requires its own separate configuration entry in its own format. A developer who wants to use a custom database inspection MCP server in Claude Code, Cursor, and Windsurf must register that server in three separate configuration files, each with a different schema, in a different location on disk.

The following examples illustrate the divergence concretely.

**Claude Code** uses a `mcpServers` block inside `~/.claude/settings.json` (user-global) or `.claude/settings.json` (project-scoped):

```json
{
  "mcpServers": {
    "db-inspector": {
      "command": "npx",
      "args": ["-y", "@acme/db-inspector-mcp"],
      "env": {
        "DATABASE_URL": "postgres://localhost:5432/mydb",
        "DB_PASSWORD": "s3cr3t"
      }
    }
  }
}
```

**Cursor** stores MCP server registrations in a separate JSON file at `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "db-inspector": {
      "command": "npx",
      "args": ["-y", "@acme/db-inspector-mcp"],
      "env": {
        "DATABASE_URL": "postgres://localhost:5432/mydb",
        "DB_PASSWORD": "s3cr3t"
      }
    }
  }
}
```

**Windsurf** uses a file at `~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "db-inspector": {
      "command": "npx",
      "args": ["-y", "@acme/db-inspector-mcp"],
      "env": {
        "DATABASE_URL": "postgres://localhost:5432/mydb",
        "DB_PASSWORD": "s3cr3t"
      }
    }
  }
}
```

**Gemini CLI** uses a `~/.gemini/settings.json` file:

```json
{
  "mcpServers": {
    "db-inspector": {
      "command": "npx",
      "args": ["-y", "@acme/db-inspector-mcp"],
      "env": {
        "DATABASE_URL": "postgres://localhost:5432/mydb",
        "DB_PASSWORD": "s3cr3t"
      }
    }
  }
}
```

**OpenCode** uses TOML syntax in `~/.config/opencode/config.toml`:

```toml
[[mcp]]
name = "db-inspector"
type = "local"
command = "npx"
args = ["-y", "@acme/db-inspector-mcp"]

[mcp.env]
DATABASE_URL = "postgres://localhost:5432/mydb"
DB_PASSWORD = "s3cr3t"
```

**GitHub Copilot (preview)** uses VS Code's `settings.json`:

```json
{
  "github.copilot.chat.mcp.servers": {
    "db-inspector": {
      "command": "npx",
      "args": ["-y", "@acme/db-inspector-mcp"],
      "env": {
        "DATABASE_URL": "postgres://localhost:5432/mydb",
        "DB_PASSWORD": "s3cr3t"
      }
    }
  }
}
```

The structural problem compounds rapidly. A team of ten developers each running three MCP-capable tools with five shared MCP servers must maintain 150 separate configuration entries across the team (10 developers × 3 tools × 5 servers). Any change to a server — a new argument, a rotated credential, an updated command path — must be propagated manually to all 150 entries. In practice, configurations drift: some developers have the latest version, others do not, and diagnosing why an agent cannot reach a shared service requires comparing configuration files across team members.

Beyond the operational burden, the inline credential pattern visible in all examples above is a security hazard. Raw credential values embedded in config files on developer workstations are exposed to anyone who can read those files, and they appear in dotfiles that developers may inadvertently commit to version control.

### 1.2 LAUP's Solution: Register Once, Propagate to All

The LAUP MCP Registry eliminates both the duplication problem and the credential hazard. An operator or developer registers an MCP server once in LAUP using the canonical registration schema defined in Section 2. LAUP then automatically renders and propagates the appropriate tool-native configuration to every registered tool adapter on every developer machine in scope — without requiring developers to edit any tool configuration files directly.

The registration flow is:

1. An operator registers the MCP server via `laup mcp register` or the Admin Web UI, providing server metadata, endpoint configuration, and a credential reference (a Vault path or KMS key ID — never the raw credential value).
2. LAUP validates the registration, stores it in the versioned MCP Registry catalog, and publishes a propagation event to the Orchestration Bus.
3. Each tool adapter receives the propagation event, renders the server into the tool's native configuration format, and writes the rendered config to the appropriate location on disk (or communicates with the tool's extension API).
4. Developers can immediately use the server in all registered tools without any manual configuration.

When the server changes — a new command argument, a credential rotation, a new supported tool — the operator updates the single canonical registration. LAUP re-propagates to all tools automatically. Developers experience no interruption and perform no manual steps.

The MCP Registry is described at the architectural level in DOC-201, Section 4.6. This document specifies the complete design of the registry: its canonical schema, rendering logic for each supported tool, credential management architecture, discovery interface, health monitoring, access control integration, propagation lifecycle, import tooling, and observability instrumentation.

---

## 2. MCP Server Registration Schema

### 2.1 Canonical Registration Format

Every MCP server registered in LAUP is stored as a canonical registration record conforming to the schema below. This schema is tool-neutral: it captures all information needed to generate the correct native configuration for every supported tool, without being shaped by the idiosyncrasies of any single tool's format.

The schema is defined in JSON Schema (Draft 2020-12) and enforced at registration time by the MCP Registry's validation layer. Registration attempts that fail schema validation are rejected with a structured error response before any state is written.

```json
{
  "server_id": "acme/db-inspector",
  "name": "ACME Database Inspector",
  "description": "Provides read-only SQL inspection, schema introspection, and query analysis for ACME's production and staging PostgreSQL databases.",
  "version": "2.3.1",

  "endpoint": {
    "transport": "stdio",
    "command": "npx",
    "args": ["-y", "@acme/db-inspector-mcp@2.3.1"],
    "url": null,
    "env": {
      "DATABASE_URL": "${env:ACME_DB_URL}",
      "QUERY_TIMEOUT_MS": "30000",
      "MAX_ROWS": "500"
    }
  },

  "credentials": [
    {
      "name": "db-read-password",
      "secret_ref": "vault://secret/acme/mcp/db-inspector/read-password"
    },
    {
      "name": "db-ssl-cert",
      "secret_ref": "vault://secret/acme/mcp/db-inspector/ssl-client-cert"
    }
  ],

  "tool_compatibility": {
    "supported_tools": [
      "claude-code",
      "cursor",
      "windsurf",
      "gemini-cli",
      "opencode",
      "github-copilot"
    ],
    "rendering_hints": {
      "github-copilot": {
        "note": "Requires Copilot MCP preview feature flag enabled in VS Code settings"
      },
      "opencode": {
        "type_override": "local"
      }
    }
  },

  "scope": "team",

  "access_control": {
    "allowed_teams": ["platform-engineering", "backend-services"],
    "allowed_projects": ["acme-core", "acme-migrations"],
    "denied_tools": [],
    "policy_ref": "cedar://policies/acme/mcp/db-inspector-access"
  },

  "metadata": {
    "registered_by": "user:alice@acme.com",
    "registered_at": "2026-02-25T10:15:00Z",
    "last_updated_at": "2026-02-25T10:15:00Z",
    "last_updated_by": "user:alice@acme.com",
    "version_history": [
      {
        "version": "2.3.1",
        "changed_at": "2026-02-25T10:15:00Z",
        "changed_by": "user:alice@acme.com",
        "change_summary": "Upgraded to MCP server package 2.3.1; added ssl-cert credential ref"
      }
    ],
    "tags": ["database", "postgres", "read-only", "production"]
  }
}
```

### 2.2 Field Reference

#### Top-Level Identity Fields

**`server_id`** (string, required, unique within org)
A stable, opaque identifier for this MCP server registration. Format: `{org-slug}/{server-slug}`. Once assigned, `server_id` never changes even if the server's name, command, or endpoint changes. All downstream references — in tool configs, audit logs, policy rules, and health check records — use `server_id` to identify the registration.

**`name`** (string, required)
A human-readable display name shown in the web UI catalog, CLI output, and tool-native displays where the tool surfaces MCP server names.

**`description`** (string, required)
A prose description of what this server provides: what tools, resources, and prompts it exposes; what external systems it connects to; and any usage notes developers should be aware of. Indexed for full-text search in the discovery interface.

**`version`** (string, required, semver)
The version of the MCP server software. Used to detect when a registration is out of date relative to the deployed server binary or package.

#### Endpoint Configuration

The `endpoint` object configures how the MCP server process is started or connected to. The `transport` field is the primary discriminator.

**`endpoint.transport`** (string, required, enum: `stdio` | `http` | `sse`)

- `stdio`: The MCP server is launched as a child process. The tool spawns the process using `command` and `args`, and communicates over the process's standard input and output streams. This is the most common transport for locally-installed MCP servers.
- `http`: The MCP server exposes an HTTP endpoint. The tool sends requests to `url`. Used for remotely-hosted or containerized MCP servers.
- `sse`: The MCP server uses Server-Sent Events over HTTP for streaming responses. The tool connects to `url` and receives events over a persistent HTTP connection.

**`endpoint.command`** (string, required for `stdio`)
The executable or package manager command used to launch the MCP server process. Common values: `npx`, `uvx`, `node`, `/usr/local/bin/my-mcp-server`, `python`.

**`endpoint.args`** (array of strings, optional)
Arguments passed to `command` when launching the server process. For `npx`-style invocations, this typically includes the package name and version pin.

**`endpoint.url`** (string, required for `http` and `sse`)
The full URL of the MCP server endpoint, including scheme, host, port, and path. Must use HTTPS for any server carrying sensitive data.

**`endpoint.env`** (object, optional)
Environment variable values to set when launching the stdio process. Values may be:

- A literal string: `"30000"` — injected as-is into the child process environment.
- An environment variable reference: `"${env:ACME_DB_URL}"` — resolved from the developer's local environment at propagation time. The reference is rendered verbatim into the tool config; the actual resolution happens when the tool spawns the server process.
- A credential reference placeholder: the MCP Registry renders this separately using the `credentials` array (see below). Raw credential values are never stored in `endpoint.env`.

#### Credential Configuration

**`credentials`** (array of credential reference objects)
Each object in this array describes one secret that the MCP server needs to function. Credentials are stored as references only — never as raw values — in compliance with Architecture Principle 3 (Secrets Never Transit the Platform in Plaintext).

Each credential reference object has:

- **`name`** (string): A logical name for this credential, used in rendering and audit records. This name is how the credential is identified within the server's configuration.
- **`secret_ref`** (string): An opaque reference to the actual secret value in an external secrets manager. Supported reference formats:
  - `vault://{mount}/{path}` — HashiCorp Vault KV secret path
  - `awsssm://{parameter-name}` — AWS Systems Manager Parameter Store
  - `awssecrets://{secret-name}` — AWS Secrets Manager
  - `gcpsm://{project}/{secret-name}` — Google Cloud Secret Manager
  - `azurekv://{vault-name}/{secret-name}` — Azure Key Vault

At sync time, the LAUP credential resolver fetches the actual secret value from the referenced secrets manager and injects it into the rendered tool config. The resolved value is held in memory only for the duration of the file write operation; it is never written to LAUP's own database, never appears in LAUP logs, and is not retained in the adapter's local cache in plaintext. This ephemeral injection model is described in detail in Section 4.

#### Tool Compatibility

**`tool_compatibility.supported_tools`** (array of strings)
The list of LAUP tool IDs for which this server should be configured. Propagation is limited to the tools in this list. Valid values: `claude-code`, `cursor`, `windsurf`, `gemini-cli`, `opencode`, `github-copilot`.

If a developer's machine has registered tool adapters for tools not in this list, those adapters will not receive this server's configuration. This allows operators to make a server available in some tools but not others — for example, making a sensitive production database server available only in Claude Code for security-team members.

**`tool_compatibility.rendering_hints`** (object, optional)
A map from tool ID to a hints object containing tool-specific adjustments to the rendered output. Rendering hints are used when a tool has a behavioral quirk, a required additional field, or a format variation not captured by the canonical schema. The rendering engine applies these hints after generating the base native config for each tool. Common hint fields include `type_override` (for OpenCode's `type` field), `note` (informational, not written to the tool config), and `extra_env` (additional environment variables for this tool only).

#### Scope and Access Control

**`scope`** (string, required, enum: `org` | `team` | `project`)
Determines the visibility of this registration in the discovery interface and which entities are eligible to use it.

- `org`: All teams and projects in the organization can use this server (subject to `access_control` restrictions).
- `team`: Only the teams listed in `access_control.allowed_teams` can use this server.
- `project`: Only the projects listed in `access_control.allowed_projects` can use this server.

**`access_control.allowed_teams`** (array of team IDs)
Teams whose members receive this server's configuration. Evaluated when `scope` is `team` or `org`.

**`access_control.allowed_projects`** (array of project IDs)
Projects whose registered tool adapters receive this server's configuration. Evaluated when `scope` is `project` or `org`.

**`access_control.denied_tools`** (array of tool IDs)
Tools that must NOT receive this server's configuration, regardless of the `supported_tools` list. This allows an org-wide server to be excluded from specific tools for policy reasons.

**`access_control.policy_ref`** (string, optional)
A Cedar policy reference that governs fine-grained access to this server. When set, the Policy Evaluation Engine (DOC-205) evaluates this policy on every propagation and access request. See Section 7 for details.

---

## 3. Tool-Specific Config Rendering

### 3.1 Rendering Architecture

Each registered tool adapter in LAUP's Tool Adapter Layer (DOC-201, Section 4.9) implements the `render_mcp_config(mcp_registrations) -> native_mcp_config` method of the standard adapter interface. The MCP Registry calls this method with the full set of canonical registration records applicable to a given tool and developer context. The adapter transforms those records into the exact JSON, TOML, or other structured format that the tool expects.

The rendering process is:

1. Filter: from the full set of canonical registrations, select those where the tool ID is in `supported_tools` and not in `denied_tools`, and where the requesting developer/team/project satisfies the `access_control` constraints.
2. Resolve credentials: for each registration, invoke the credential resolver to fetch actual secret values from the referenced secrets manager (see Section 4).
3. Transform: call the tool-specific renderer to produce the native config structure.
4. Merge: if the tool already has a native config file, merge the LAUP-managed entries into the file, preserving any non-LAUP-managed entries (if the tool config contains other entries that LAUP did not create, those are left untouched).
5. Write: atomically write the resulting config to the tool's expected location.

Steps 2–5 are performed by the adapter's local agent process running on the developer's machine. The credential resolution (step 2) happens entirely within the local trust boundary; resolved secret values are never sent back to the LAUP platform.

### 3.2 Claude Code

**Config file location:**

- User-global: `~/.claude/settings.json`
- Project-scoped: `{project-root}/.claude/settings.json`

LAUP writes to the user-global file by default. If the registration has `scope: project`, LAUP writes to the project-scoped file instead.

**Native format rendered by LAUP:**

```json
{
  "mcpServers": {
    "acme-db-inspector": {
      "command": "npx",
      "args": ["-y", "@acme/db-inspector-mcp@2.3.1"],
      "env": {
        "DATABASE_URL": "${env:ACME_DB_URL}",
        "QUERY_TIMEOUT_MS": "30000",
        "MAX_ROWS": "500",
        "DB_PASSWORD": "<resolved-from-vault>"
      }
    }
  }
}
```

The key in `mcpServers` is derived from `server_id` by stripping the org-slug prefix and replacing `/` with `-`. Credential values resolved from Vault are injected directly into the `env` object. Environment variable references (`${env:...}` syntax) are preserved verbatim, as Claude Code passes the `env` block directly to the spawned process's environment, where the shell or the process itself resolves them.

LAUP manages a specific section of `settings.json` and preserves all fields it did not create. The LAUP-managed `mcpServers` block is tracked via a `_laup_managed` metadata annotation written in a separate `_laup` key in the settings file, allowing LAUP to distinguish its own entries from manually created ones when merging on subsequent syncs.

### 3.3 Cursor

**Config file location:** `~/.cursor/mcp.json`

Cursor uses a dedicated top-level `mcp.json` file separate from its main settings. If this file does not exist, LAUP creates it. If it does exist, LAUP merges its managed entries into it.

**Native format rendered by LAUP:**

```json
{
  "mcpServers": {
    "acme-db-inspector": {
      "command": "npx",
      "args": ["-y", "@acme/db-inspector-mcp@2.3.1"],
      "env": {
        "DATABASE_URL": "${env:ACME_DB_URL}",
        "QUERY_TIMEOUT_MS": "30000",
        "MAX_ROWS": "500",
        "DB_PASSWORD": "<resolved-from-vault>"
      }
    }
  }
}
```

The schema is structurally identical to Claude Code's `mcpServers` block. Cursor does not have a project-level MCP config; all registrations are user-global.

### 3.4 Windsurf

**Config file location:** `~/.codeium/windsurf/mcp_config.json`

Windsurf uses a dedicated `mcp_config.json` file in its global configuration directory. LAUP creates or merges this file.

**Native format rendered by LAUP:**

```json
{
  "mcpServers": {
    "acme-db-inspector": {
      "command": "npx",
      "args": ["-y", "@acme/db-inspector-mcp@2.3.1"],
      "env": {
        "DATABASE_URL": "${env:ACME_DB_URL}",
        "QUERY_TIMEOUT_MS": "30000",
        "MAX_ROWS": "500",
        "DB_PASSWORD": "<resolved-from-vault>"
      }
    }
  }
}
```

Windsurf's MCP config structure is parallel to Cursor's. The Cascade agent re-reads its configuration before each action, which means MCP server changes propagated by LAUP take effect on the next Cascade action without requiring a tool restart.

### 3.5 Gemini CLI

**Config file location:** `~/.gemini/settings.json`

Gemini CLI stores its MCP configuration as a `mcpServers` block within its general settings file. LAUP merges its managed entries into this file, preserving any Gemini-specific non-MCP settings (such as model preferences and API keys).

**Native format rendered by LAUP:**

```json
{
  "mcpServers": {
    "acme-db-inspector": {
      "command": "npx",
      "args": ["-y", "@acme/db-inspector-mcp@2.3.1"],
      "env": {
        "DATABASE_URL": "${env:ACME_DB_URL}",
        "QUERY_TIMEOUT_MS": "30000",
        "MAX_ROWS": "500",
        "DB_PASSWORD": "<resolved-from-vault>"
      }
    }
  }
}
```

The `mcpServers` structure matches Claude Code's format. LAUP only writes to the `mcpServers` section; all other Gemini settings are left unmodified.

### 3.6 OpenCode

**Config file location:** `~/.config/opencode/config.toml`

OpenCode is the only tool in LAUP's supported set that uses TOML as its primary configuration format. LAUP's OpenCode adapter includes a TOML renderer that generates the correct `[[mcp]]` array-of-tables syntax. Each registered MCP server is rendered as a separate `[[mcp]]` block appended to the LAUP-managed section of the config file.

**Native format rendered by LAUP:**

```toml
# BEGIN LAUP MANAGED SECTION — do not edit manually
[[mcp]]
name = "acme-db-inspector"
type = "local"
command = "npx"
args = ["-y", "@acme/db-inspector-mcp@2.3.1"]

[mcp.env]
DATABASE_URL = "${ACME_DB_URL}"
QUERY_TIMEOUT_MS = "30000"
MAX_ROWS = "500"
DB_PASSWORD = "<resolved-from-vault>"
# END LAUP MANAGED SECTION
```

LAUP wraps its managed TOML entries in comment-delimited markers (`# BEGIN LAUP MANAGED SECTION` / `# END LAUP MANAGED SECTION`). On subsequent syncs, LAUP replaces only the content between these markers, preserving any manually configured entries outside them.

The `type` field defaults to `"local"` for `stdio` transport. For `http` and `sse` transports, the OpenCode rendering hint `type_override` in the registration schema is used to set the correct value.

Environment variable syntax in OpenCode's TOML format uses bare `${VAR_NAME}` placeholders (without the `env:` prefix used in Claude Code and Cursor). The OpenCode renderer normalizes LAUP's canonical `${env:VAR_NAME}` syntax to `${VAR_NAME}` automatically.

### 3.7 GitHub Copilot (Preview)

**Config file location:** VS Code `settings.json` — typically `~/Library/Application Support/Code/User/settings.json` on macOS, `%APPDATA%\Code\User\settings.json` on Windows, `~/.config/Code/User/settings.json` on Linux.

GitHub Copilot's MCP support is in preview as of February 2026 and is gated by a feature flag in VS Code settings. The LAUP Copilot adapter checks for the presence of the feature flag before attempting to write MCP configuration. If the feature flag is not enabled, the adapter logs a warning and skips configuration for this tool without failing the overall propagation.

**Native format rendered by LAUP:**

```json
{
  "github.copilot.chat.mcp.servers": {
    "acme-db-inspector": {
      "command": "npx",
      "args": ["-y", "@acme/db-inspector-mcp@2.3.1"],
      "env": {
        "DATABASE_URL": "${env:ACME_DB_URL}",
        "QUERY_TIMEOUT_MS": "30000",
        "MAX_ROWS": "500",
        "DB_PASSWORD": "<resolved-from-vault>"
      }
    }
  }
}
```

LAUP merges its Copilot MCP entries under the `github.copilot.chat.mcp.servers` key, leaving all other VS Code settings intact. The rendering hint `note` field (see Section 2.2) surfaces as a warning in the `laup mcp show` output, reminding operators that the Copilot preview feature flag must be enabled separately.

---

## 4. Credential Management

### 4.1 Security Model

Credential management in the MCP Registry operates under the absolute constraint of Architecture Principle 3 (DOC-201, Section 2): raw credential values must never transit the LAUP platform in plaintext, must never be stored in LAUP's own database, and must never appear in LAUP logs or audit records.

This principle is motivated by LAUP's position in the developer toolchain. The platform holds MCP server registrations for potentially dozens of servers across an entire organization. A breach that exposed API keys, database passwords, and SSL certificates for all registered MCP servers would have catastrophic consequences. The credential management architecture is designed so that even a complete compromise of LAUP's database would expose only opaque reference identifiers — not the secrets themselves.

### 4.2 Registration Flow: Credential Intake

When an operator registers an MCP server and provides a credential value (for example, a database password), the intake flow is as follows:

1. The operator invokes `laup mcp register` with the `--credential name=db-password,value=s3cr3t` flag, or provides credential values through the Admin Web UI's secure credential form.
2. The LAUP API Gateway receives the registration request over TLS. The credential value is present in the request body at this point.
3. Before any state is written to the MCP Registry's own database, the API Gateway forwards the credential value to the configured secrets manager (HashiCorp Vault, AWS Secrets Manager, etc.) via a secure, mutually-authenticated connection.
4. The secrets manager stores the value and returns an opaque reference identifier — for example, a Vault path such as `vault://secret/acme/mcp/db-inspector/read-password`.
5. The API Gateway stores the opaque reference identifier in the `credentials` array of the canonical registration record. The raw credential value is not stored anywhere in LAUP's own data plane.
6. The API Gateway's request handler zeroes the credential value from memory after the secrets manager write completes.
7. The registration record (containing only the opaque reference) is written to the MCP Registry catalog.

From this point forward, the credential exists only in the secrets manager. LAUP stores only the reference.

### 4.3 Sync-Time: Ephemeral Credential Injection

At propagation time — when a tool adapter renders and writes an MCP server's native configuration to a developer's machine — the adapter must inject the actual credential value into the rendered config. The ephemeral injection flow is:

1. The tool adapter's local agent process receives the canonical registration record from the LAUP platform. The registration contains only the opaque credential reference (`vault://secret/acme/mcp/db-inspector/read-password`), not the credential value.
2. The local agent, running on the developer's machine within the developer's trust boundary, authenticates to the secrets manager using a per-machine, short-lived token provisioned by LAUP's Identity and Auth Service (DOC-209).
3. The agent fetches the credential value from the secrets manager. This call is logged in the secrets manager's own audit trail, attributed to the machine identity and the originating registration.
4. The agent holds the credential value in memory only. It is never written to disk, never sent to the LAUP platform, and never included in any log statement.
5. The agent renders the tool's native config file, substituting the resolved credential value into the appropriate `env` field.
6. The agent writes the rendered config file to disk atomically (write-temp, rename).
7. The agent zeroes the credential value from memory after the file write completes.

The credential value exists on the developer's machine in plaintext in the rendered tool config file. This is unavoidable — the tools require plaintext credentials in their config files to pass them to the spawned MCP server process. However, by resolving credentials ephemerally rather than storing them in LAUP's database, the attack surface for a platform-level breach is eliminated. An attacker who compromises LAUP's database sees only opaque Vault paths, not credential values.

### 4.4 Credential Rotation

Because LAUP stores references rather than values, credential rotation requires no changes to any LAUP registration record. The rotation flow is:

1. An operator rotates the credential in the secrets manager (for example, by writing a new value to the Vault path `vault://secret/acme/mcp/db-inspector/read-password`).
2. On the next sync cycle (default interval: 60 seconds, configurable per registration), the tool adapters' local agents re-fetch the credential from the secrets manager. Because the Vault path is unchanged, no LAUP configuration update is required.
3. The agents render updated tool config files with the new credential value and write them to disk atomically.
4. The MCP server process picks up the new credential on its next restart (most tools restart the MCP server process on config file change detection).

For zero-downtime rotation, operators can use the secrets manager's versioning or lease features to keep the old credential valid for a brief overlap window while rolling out the new value.

### 4.5 Emergency Credential Revocation

In the event of a suspected credential compromise, operators can immediately remove a credential from all tool configurations using:

```text
laup mcp revoke-credential acme/db-inspector
```

Or, to revoke a specific named credential within a registration:

```text
laup mcp revoke-credential acme/db-inspector --credential db-read-password
```

The revocation flow is:

1. LAUP marks the credential reference as revoked in the MCP Registry catalog and publishes a high-priority revocation event to the Orchestration Bus.
2. The Orchestration Bus delivers the revocation event to all tool adapter local agents that have this server in their active configuration.
3. Each local agent re-renders the tool's native config file for the affected server with the credential field removed (replaced with an empty string or omitted, depending on the tool's tolerance for absent credentials).
4. The local agent writes the updated config atomically.
5. Most tools will detect the config change and restart the MCP server process, which will then fail to authenticate to the backend service — effectively cutting off access.

The propagation SLO for credential revocation is 30 seconds from command invocation to all active tool adapters having written the updated config. This is enforced by the high-priority routing of revocation events on the Orchestration Bus, which bypasses the normal batch propagation queue.

After revocation, the operator should separately revoke the credential in the secrets manager itself and, if the credential is compromised, rotate it and re-register it under a new `secret_ref`.

### 4.6 Security Controls Summary

| Requirement | Implementation |
|---|---|
| Raw credential values must not be stored in LAUP's database | Values are forwarded to secrets manager at intake; only opaque references stored |
| Raw credential values must not appear in LAUP logs | Log sanitization middleware strips any value matching known secret_ref patterns; all log fields are allowlisted |
| Credential access must be auditable | Secrets manager audit trail records every fetch, attributed to machine identity and registration |
| Credentials must be rotatable without LAUP config changes | Rotation is performed in secrets manager; LAUP references remain stable |
| Revocation must propagate within 30 seconds | High-priority revocation events on Orchestration Bus; SLO enforced and monitored |
| Credentials must not be cached in LAUP's local state store in plaintext | Local graceful degradation cache stores rendered config without credentials; on reconnect, credentials are re-fetched and re-injected before writing |

The local graceful degradation cache behavior (last item) warrants elaboration. When the LAUP platform is unreachable, the local agent continues to serve the cached tool configuration, including credential values that were previously injected into the config file on disk. This is necessary for Principle 1 (Tool Continuity Under Platform Unavailability). The credential value on disk is protected by the developer machine's filesystem permissions. The cache does not store a separate copy of the credential in LAUP's own cache store — the on-disk tool config file is the only location.

---

## 5. Discovery Interface

The discovery interface gives developers and operators visibility into what MCP servers are registered, which tools they support, and what capabilities they expose.

### 5.1 CLI: `laup mcp list`

Lists all MCP servers accessible to the authenticated user, filtered by the user's team and project memberships.

```text
$ laup mcp list

  ID                         NAME                        SCOPE   TOOLS                          STATUS
  ─────────────────────────────────────────────────────────────────────────────────────────────────────
  acme/db-inspector          ACME Database Inspector     team    claude-code, cursor, windsurf  healthy
  acme/github-actions        GitHub Actions MCP          org     all MCP-capable               healthy
  acme/jira-reader           Jira Reader                 org     all MCP-capable               degraded
  acme/code-search           Code Search Server          project claude-code                   healthy
  acme/sentry-mcp            Sentry Error Inspector      team    claude-code, cursor            unreachable

  5 servers registered. 3 healthy, 1 degraded, 1 unreachable.
  Run 'laup mcp show <server-id>' for details.
```

Flags:

- `--scope org|team|project` — filter by scope
- `--tool claude-code|cursor|...` — filter by supported tool
- `--status healthy|degraded|unreachable` — filter by health status
- `--json` — emit JSON output for scripting
- `--all` — show servers from all accessible scopes (org-admin only)

### 5.2 CLI: `laup mcp show [server_id]`

Shows the full details of a specific registration: connection parameters, supported tools, propagation status per tool, last health check result, and credential references (not values).

```text
$ laup mcp show acme/db-inspector

  Server ID:    acme/db-inspector
  Name:         ACME Database Inspector
  Description:  Provides read-only SQL inspection, schema introspection, and query
                analysis for ACME's production and staging PostgreSQL databases.
  Version:      2.3.1
  Scope:        team (platform-engineering, backend-services)
  Registered:   2026-02-25 10:15 UTC by alice@acme.com

  Endpoint
    Transport:  stdio
    Command:    npx -y @acme/db-inspector-mcp@2.3.1

  Credentials
    db-read-password   vault://secret/acme/mcp/db-inspector/read-password   active
    db-ssl-cert        vault://secret/acme/mcp/db-inspector/ssl-client-cert  active

  Tool Propagation Status
    claude-code        propagated   last sync: 2026-02-25 14:32:01 UTC
    cursor             propagated   last sync: 2026-02-25 14:32:03 UTC
    windsurf           propagated   last sync: 2026-02-25 14:32:04 UTC
    github-copilot     propagated   last sync: 2026-02-25 14:32:05 UTC
                                    NOTE: Copilot MCP preview flag required

  Health
    Status:         healthy
    Last check:     2026-02-25 14:35:00 UTC
    Response time:  42ms
    Consecutive failures: 0

  Tags: database, postgres, read-only, production
```

The `show` command never outputs raw credential values. It shows only the `secret_ref` path, the name, and the status (`active` | `revoked`).

### 5.3 CLI: `laup mcp capabilities [server_id]`

Queries the registered MCP server to list the tools, resources, and prompts it exposes. This command contacts the live server to retrieve its capability manifest.

```text
$ laup mcp capabilities acme/db-inspector

  Server:  ACME Database Inspector (acme/db-inspector)

  Tools (5)
    ─────────────────────────────────────────────────────
    inspect_schema        List all tables and columns in a database
    run_query             Execute a read-only SQL query
    explain_query         Get the EXPLAIN plan for a SQL query
    list_indexes          List indexes on a table
    check_constraints     Show constraints and foreign keys for a table

  Resources (2)
    ─────────────────────────────────────────────────────
    db://schema           Full schema definition (read-only)
    db://stats            Table row counts and index usage statistics

  Prompts (1)
    ─────────────────────────────────────────────────────
    optimize-query        Suggest performance improvements for a given SQL query
```

### 5.4 Web UI Catalog

The Admin Web UI provides a browsable, searchable catalog of all registered MCP servers accessible to the authenticated user. The catalog displays:

- A card-style grid or table view of all accessible servers, sorted by name with filter controls for scope, tool compatibility, health status, and tags.
- Per-server detail pages showing the information surfaced by `laup mcp show`, with additional UI for editing the registration, revoking credentials, and viewing propagation history.
- A health status dashboard (see Section 6.4) showing aggregate health across all registered servers.
- An audit history tab per server, showing the full change log with diffs.

The catalog is powered by the MCP Registry's search index, which supports full-text search over `name`, `description`, and `tags` fields. Search results are filtered by the authenticated user's access scope before being returned.

---

## 6. Health Monitoring

### 6.1 Health Check Mechanism

The MCP Registry's health monitor is a background service that periodically probes each registered MCP server to determine whether it is reachable and responding correctly.

For `stdio` transport servers, the health monitor launches the server process using the registered `command` and `args`, sends an MCP protocol `initialize` request, and waits for a valid `initialize` response. A valid response confirms that the server binary is installed, executable, and able to start. The monitor then sends an `exit` notification and terminates the process. The full check completes within a 10-second timeout.

For `http` and `sse` transport servers, the health monitor sends an HTTP `GET` request to the server's root or a configured health path. A `2xx` HTTP response is treated as healthy. If the server exposes an MCP `initialize` endpoint, the monitor uses that instead of a plain HTTP check to confirm the MCP protocol is functioning correctly.

Health checks are performed from the LAUP platform's health monitor agent, not from developer machines. This means the health monitor sees the server's availability from the platform's network perspective. A server that is reachable from the platform but not from a specific developer's machine (for example, due to a VPN split-tunnel configuration) will be reported as healthy by the platform monitor. Developers can run a local availability check with `laup mcp ping [server_id]` to test reachability from their own machine.

### 6.2 Check Interval and Configuration

The default health check interval is 60 seconds. This interval is configurable per registration:

```json
{
  "health": {
    "check_interval_seconds": 30,
    "timeout_seconds": 10,
    "alert_after_failures": 3,
    "auto_deregister_after_failures": null
  }
}
```

- **`check_interval_seconds`** (default: 60): How often the health monitor probes the server. Minimum: 15 seconds. Maximum: 3600 seconds.
- **`timeout_seconds`** (default: 10): How long the health monitor waits for a response before treating the check as failed.
- **`alert_after_failures`** (default: 3): How many consecutive failed checks trigger an alert.
- **`auto_deregister_after_failures`** (default: null — disabled): If set to a positive integer, the server is automatically removed from all tool configs after this many consecutive failures. This option is off by default to prevent accidental mass-deregistration due to transient network issues.

### 6.3 Health States

Each registered server is in one of three health states at any given time:

**`healthy`**
The server responded successfully to the most recent health check. All tool configs remain active.

**`degraded`**
The server failed at least one recent health check but has not yet exceeded the `alert_after_failures` threshold. The server remains in all tool configs. A `degraded` status is surfaced in `laup mcp list` output and in the health dashboard as a warning. No alert is fired.

**`unreachable`**
The server has failed `alert_after_failures` or more consecutive health checks. An alert is fired (see Section 6.4). The server remains in tool configs by default unless `auto_deregister_after_failures` is configured. Operators are notified so they can investigate and either restore the server or manually deregister it.

State transitions:

```text
  healthy ──── check fails ──────────────► degraded
     ▲                                         │
     │                                   check fails ≥
     │                                   alert_after_failures
  check passes                                 │
     │                                         ▼
     └─────────────────────────────────── unreachable
                                               │
                                     auto_deregister threshold
                                     (if configured)
                                               │
                                               ▼
                                          deregistered
```

### 6.4 Alerting

When a server transitions to `unreachable`, the health monitor emits an alert event to the Orchestration Bus. Alert delivery targets are configured per organization and may include:

- Email notification to the registration owner and designated on-call contact.
- Slack or Microsoft Teams webhook message.
- PagerDuty or Opsgenie alert (via webhook integration).
- LAUP Admin Web UI notification (always active; appears as a badge on the health dashboard).

The alert payload includes: `server_id`, `name`, the number of consecutive failures, the last error message from the health check, and a direct link to the server's detail page in the Admin Web UI.

Alert suppression: once an alert has been fired for a given server, subsequent check failures do not produce additional alerts until the server recovers to `healthy` and fails again. This prevents alert storms during extended outages.

### 6.5 Health Dashboard

The Admin Web UI health dashboard provides a real-time view of all registered server health states. The dashboard shows:

- An aggregate status bar: count of `healthy`, `degraded`, and `unreachable` servers.
- A sortable table of all servers with their current state, last check time, response time, and consecutive failure count.
- A 24-hour availability chart per server showing uptime percentage and failure incidents.
- A filter for servers by health state, scope, and supporting tool.
- Direct action buttons: `Ping Now` (trigger an immediate out-of-cycle health check), `View Logs` (last 50 health check log entries), `Deregister` (manually remove from all tool configs).

The dashboard auto-refreshes every 30 seconds. WebSocket push is used to deliver state change notifications in real time when a server's health state changes between refresh intervals.

---

## 7. Access Control Integration

### 7.1 Server-Level Access Policy

Every MCP server registration has an access policy that determines which users, teams, and projects can receive its configuration. The `scope` and `access_control` fields in the canonical schema (Section 2.2) define the coarse-grained access boundaries.

The three scope levels behave as follows:

**`org` scope:** The server is eligible to be propagated to all tool adapters across the entire organization, subject to `denied_tools` and any Cedar policy attached via `policy_ref`. Org-scope servers appear in the discovery catalog for all authenticated users in the organization.

**`team` scope:** The server is eligible to be propagated only to tool adapters registered to developers who are members of at least one of the `allowed_teams`. Developers outside those teams do not see the server in `laup mcp list` and do not receive its configuration.

**`project` scope:** The server is eligible to be propagated only to tool adapters whose project registration matches one of the `allowed_projects`. Only developers actively working on a matching project (as defined by their project membership in LAUP) receive the configuration.

### 7.2 Integration with the Permission Framework (DOC-205)

For fine-grained access control beyond scope and team/project membership, MCP server access is governed by Cedar policy rules evaluated by the Policy Evaluation Engine. The `access_control.policy_ref` field in the registration schema links the server to a specific Cedar policy document.

When a propagation event is triggered for a server with a `policy_ref`, the MCP Registry calls the Policy Evaluation Engine with a structured evaluation request before dispatching the configuration to each tool adapter. If the policy denies propagation to a given developer/tool combination, the adapter for that combination is skipped in the propagation fan-out.

**Example policy:** Only members of the `security-team` group may receive the configuration for the production database MCP server.

```cedar
permit(
  principal in Group::"security-team",
  action == Action::"mcp:receive-config",
  resource == McpServer::"acme/prod-db-inspector"
);
```

This policy, referenced from the registration as `policy_ref: "cedar://policies/acme/mcp/prod-db-access"`, causes the Policy Evaluation Engine to deny propagation for any developer who is not a member of `security-team`, regardless of their scope, team, or project membership.

Cedar policies for MCP server access are managed by users with the `security-admin` role. Policy changes are versioned and audited.

### 7.3 Tool-Level Access Control

An organization may permit an MCP server to be available in certain tools but not others, independent of who the requesting developer is. This is configured via the `access_control.denied_tools` field in the registration schema.

For example, if the organization's security policy prohibits connecting production database servers to Aider (which does not support MCP), but this is enforced as an explicit deny rather than relying on Aider's absence from `supported_tools`:

```json
{
  "access_control": {
    "denied_tools": ["aider", "continue-dev"]
  }
}
```

For more complex tool-level control, Cedar policies can include tool identity as a condition:

```cedar
forbid(
  principal,
  action == Action::"mcp:receive-config",
  resource == McpServer::"acme/prod-db-inspector"
) when {
  context.tool_id != "claude-code"
};
```

This policy restricts the production database MCP server to Claude Code only, regardless of which developer is requesting it.

### 7.4 Role Requirements for Registry Operations

MCP Registry operations are governed by LAUP's RBAC model (DOC-205, Section 4.4). The following role assignments apply:

| Operation | Minimum Required Role |
|---|---|
| `laup mcp list` (own scope) | `developer` |
| `laup mcp show [server_id]` (own scope) | `developer` |
| `laup mcp capabilities [server_id]` | `developer` |
| `laup mcp register` (team scope) | `team-lead` |
| `laup mcp register` (org scope) | `platform-admin` |
| `laup mcp update [server_id]` | `team-lead` (own team servers) or `platform-admin` |
| `laup mcp deregister [server_id]` | `team-lead` (own team servers) or `platform-admin` |
| `laup mcp revoke-credential [server_id]` | `security-admin` or registration owner |
| `laup mcp import` | `team-lead` |
| View health dashboard | `developer` |
| Manage alert configuration | `platform-admin` |
| `laup mcp list --all` (all org servers) | `platform-admin` |

---

## 8. Propagation Lifecycle

### 8.1 End-to-End Flow Diagram

The following diagram traces the complete propagation path from a developer registering a new MCP server through to the server becoming available in all configured tools.

```text
  Developer / Operator
       │
       │  laup mcp register \
       │    --name "ACME DB Inspector" \
       │    --transport stdio \
       │    --command npx \
       │    --args "-y @acme/db-inspector-mcp@2.3.1" \
       │    --credential name=db-password,vault-path=vault://secret/acme/mcp/db/pw \
       │    --scope team \
       │    --teams platform-engineering \
       │    --tools claude-code,cursor,windsurf
       │
       ▼
  ┌──────────────────────────────────────────────────────────────────┐
  │  API Gateway / Auth Layer                                        │
  │  1. Validate OAuth 2.0 token — confirm identity                  │
  │  2. Check RBAC: caller has team-lead role for platform-eng team  │
  │  3. Validate canonical registration schema                       │
  │  4. Forward credential value to HashiCorp Vault                  │
  │     → Store at vault://secret/acme/mcp/db/pw                     │
  │     → Replace value with opaque reference in request body        │
  └────────────────────────────┬─────────────────────────────────────┘
                               │  Validated registration (no raw credentials)
                               ▼
  ┌──────────────────────────────────────────────────────────────────┐
  │  MCP Registry Service                                            │
  │  5. Write canonical registration to versioned catalog            │
  │  6. Write audit log entry (actor, timestamp, full registration)  │
  │  7. Validate supported_tools list against known adapter registry  │
  │  8. Emit mcp.registered event to Orchestration Bus               │
  └────────────────────────────┬─────────────────────────────────────┘
                               │  mcp.registered event
                               ▼
  ┌──────────────────────────────────────────────────────────────────┐
  │  Orchestration Bus                                               │
  │  9. Route event to all tool adapter local agents registered      │
  │     for developers in the platform-engineering team              │
  │  10. Fan out: deliver event to claude-code, cursor, windsurf     │
  │      adapters concurrently                                       │
  └────────────┬─────────────────────┬──────────────────┬────────────┘
               │                     │                  │
               ▼                     ▼                  ▼
  ┌────────────────────┐ ┌────────────────────┐ ┌────────────────────┐
  │ Claude Code Adapter│ │   Cursor Adapter   │ │ Windsurf Adapter   │
  │ (local agent,      │ │ (local agent,      │ │ (local agent,      │
  │  developer machine)│ │  developer machine)│ │  developer machine)│
  │                    │ │                    │ │                    │
  │ 11a. Evaluate      │ │ 11b. Evaluate      │ │ 11c. Evaluate      │
  │  access policy     │ │  access policy     │ │  access policy     │
  │  (Cedar, local)    │ │  (Cedar, local)    │ │  (Cedar, local)    │
  │                    │ │                    │ │                    │
  │ 12a. Fetch cred    │ │ 12b. Fetch cred    │ │ 12c. Fetch cred    │
  │  from Vault        │ │  from Vault        │ │  from Vault        │
  │  (ephemeral)       │ │  (ephemeral)       │ │  (ephemeral)       │
  │                    │ │                    │ │                    │
  │ 13a. Render native │ │ 13b. Render native │ │ 13c. Render native │
  │  settings.json     │ │  mcp.json block    │ │  mcp_config.json   │
  │  mcpServers block  │ │                    │ │  block             │
  │                    │ │                    │ │                    │
  │ 14a. Atomic write  │ │ 14b. Atomic write  │ │ 14c. Atomic write  │
  │  to disk           │ │  to disk           │ │  to disk           │
  │                    │ │                    │ │                    │
  │ 15a. Acknowledge   │ │ 15b. Acknowledge   │ │ 15c. Acknowledge   │
  │  delivery to Bus   │ │  delivery to Bus   │ │  delivery to Bus   │
  └────────┬───────────┘ └─────────┬──────────┘ └──────────┬─────────┘
           │                       │                        │
           └───────────────────────┴────────────────────────┘
                                   │
                                   ▼
  ┌──────────────────────────────────────────────────────────────────┐
  │  MCP Registry Service                                            │
  │  16. Receive acknowledgment from all adapters                    │
  │  17. Update propagation state: all adapters → "propagated"       │
  │  18. Record propagation latency per adapter                      │
  │  19. Surface any adapter failures to observability system        │
  └────────────────────────────┬─────────────────────────────────────┘
                               │
                               ▼
  ┌──────────────────────────────────────────────────────────────────┐
  │  Health Monitor                                                  │
  │  20. First health check fires within 60 seconds of registration  │
  │  21. If healthy: server status → "healthy" in catalog            │
  │  22. Health state visible in laup mcp list and web UI dashboard  │
  └────────────────────────────┬─────────────────────────────────────┘
                               │
                               ▼
     Server available in Claude Code, Cursor, and Windsurf
     for all developers in the platform-engineering team.
     Total elapsed time from step 5 to step 15: ≤ 60 seconds (SLO)
```

### 8.2 Propagation Timing SLO

The propagation SLO is: a newly registered or updated MCP server must be available in all configured tools on all active developer machines within 60 seconds of the write being committed to the MCP Registry catalog.

This SLO is monitored as a metric (`mcp_registry.propagation_latency_seconds`, see Section 10) and alerted on when the p95 exceeds 60 seconds or when any single propagation exceeds 120 seconds.

The 60-second SLO is achievable because:

- The Orchestration Bus delivers events via persistent WebSocket connections with typical delivery latency under 1 second.
- Credential resolution from a well-configured secrets manager completes in under 5 seconds under normal conditions.
- File I/O on a local disk is milliseconds.
- The primary latency variable is the time for the developer's machine's local agent to process the event and write the config.

For machines that are offline at the time of propagation (the developer's laptop is closed, or the machine is disconnected from the network), the local agent receives the update as a catch-up sync when it reconnects. The SLO applies only to active (online) machines.

### 8.3 Partial Failure Handling

If one tool adapter fails to accept and write the new MCP configuration — for example, because the tool's config file is locked by another process, or because the adapter's local agent crashes — the other tool adapters in the same propagation fan-out are not rolled back. Partial propagation is recorded: the MCP Registry marks the failed adapter with a `propagation_failed` status for the affected server, which is surfaced in `laup mcp show` output and in the web UI.

The failed adapter is retried on an exponential back-off schedule: 5 seconds, 30 seconds, 2 minutes, 10 minutes. After four failed retry attempts, the failure is escalated to an alert. The developer can also manually trigger a re-sync with `laup mcp sync`.

The guiding principle is that partial success is better than a global rollback. If nine out of ten developers receive the updated config, the one who did not should be corrected through targeted retry, not by rolling back all nine.

---

## 9. MCP Server Import

### 9.1 Purpose

Developers and teams who begin adopting LAUP after they have already established MCP server registrations in one or more tools will need a migration path that does not require manually re-entering every existing server registration. The `laup mcp import` command reads the existing native MCP configuration of a specified tool, converts each entry to the canonical LAUP registration format, and registers the servers in the MCP Registry.

### 9.2 `laup mcp import --from claude-code`

Reads Claude Code's `mcpServers` configuration from `~/.claude/settings.json` and any active project-level `.claude/settings.json` files in the current directory tree.

```text
$ laup mcp import --from claude-code

  Reading Claude Code MCP configuration from ~/.claude/settings.json...

  Found 3 server(s):

    1. db-inspector     (stdio: npx -y @acme/db-inspector-mcp)
       ⚠  Inline credentials detected in env: DB_PASSWORD
       → Offer: move DB_PASSWORD to Vault? [y/N]: y
       → Vault path: vault://secret/acme/mcp/db-inspector/db-password  (auto-suggested)
       → Confirm path [Enter to accept]:

    2. github-actions   (stdio: npx -y @modelcontextprotocol/server-github)
       ⚠  Inline credentials detected in env: GITHUB_TOKEN
       → Offer: move GITHUB_TOKEN to Vault? [y/N]: y
       → Vault path: vault://secret/acme/mcp/github-actions/token  (auto-suggested)
       → Confirm path [Enter to accept]:

    3. filesystem       (stdio: npx -y @modelcontextprotocol/server-filesystem /home/user/projects)
       ✓  No credentials detected

  Import summary:
    3 servers to import
    2 credentials to move to Vault
    Scope for all imports [org/team/project]: team
    Team: platform-engineering

  Proceed? [y/N]: y

  ✓ db-inspector     registered as acme/db-inspector
  ✓ github-actions   registered as acme/github-actions
  ✓ filesystem       registered as acme/filesystem
  ✓ Credentials moved to Vault and replaced with references

  All 3 servers propagated to registered tools.
  Run 'laup mcp list' to verify.
```

After a successful import, LAUP updates the source tool's config file to replace the inline credentials with a note indicating they are now managed by LAUP. The original inline values are removed from the config file.

### 9.3 `laup mcp import --from cursor`

Reads Cursor's MCP configuration from `~/.cursor/mcp.json`. The import process is identical to the Claude Code import, adapted to read Cursor's file location and key format.

### 9.4 `laup mcp import --from windsurf`

Reads Windsurf's MCP configuration from `~/.codeium/windsurf/mcp_config.json`.

### 9.5 `laup mcp import --from gemini-cli`

Reads Gemini CLI's MCP configuration from `~/.gemini/settings.json`. Only the `mcpServers` section is imported; other Gemini settings are ignored.

### 9.6 `laup mcp import --from opencode`

Reads OpenCode's MCP configuration from `~/.config/opencode/config.toml`. The TOML parser extracts all `[[mcp]]` array entries and converts them to the canonical JSON registration format.

### 9.7 Cross-Tool De-duplication

When a developer has registered the same MCP server independently in multiple tools (a common scenario before adopting LAUP), running successive imports from each tool would produce duplicate registrations. The import command detects potential duplicates before creating new registrations.

De-duplication is based on command identity: two registrations are considered duplicates if they have the same `command` and the same first positional argument in `args` (the package name for `npx`-style invocations, or the binary path for direct invocations). If a potential duplicate is detected, the import command prompts the operator:

```text
  ⚠  Server 'db-inspector' from cursor appears to duplicate existing
     registration 'acme/db-inspector' (same command: npx -y @acme/db-inspector-mcp).

  Options:
    1. Skip this server (keep existing LAUP registration)
    2. Merge: add cursor to supported_tools of existing registration
    3. Import as a new separate registration

  Choice [1/2/3]: 2

  ✓ cursor added to supported_tools for acme/db-inspector
```

Option 2 (merge) is the most common choice: it adds the new tool to the `supported_tools` list of the existing registration, resulting in the server being propagated to that tool as well.

### 9.8 Credential Detection and Extraction

The import command performs credential detection on every `env` block it encounters. Credentials are identified by:

- Key name patterns that match common credential naming conventions: `*_TOKEN`, `*_KEY`, `*_PASSWORD`, `*_SECRET`, `*_CREDENTIAL`, `API_KEY`, `AUTH_TOKEN`, etc.
- Value patterns that match known credential formats: GitHub personal access tokens (`ghp_*`), npm tokens, and other provider-specific patterns.

When a credential is detected, the import command always offers to move it to Vault rather than storing it inline in the LAUP registration. Operators can decline this offer, in which case the credential is stored inline in the LAUP database (with a warning that this violates the recommended security posture). The recommended response is always to accept the Vault migration.

---

## 10. Observability

### 10.1 Metrics

The MCP Registry emits the following metrics via OpenTelemetry (OTEL), consistent with Architecture Principle 7 (Standards-First).

**Registry State Metrics**

| Metric Name | Type | Description |
|---|---|---|
| `mcp_registry.servers.total` | Gauge | Total number of registered MCP servers in the catalog, by scope (`org`/`team`/`project`) |
| `mcp_registry.servers.by_health_state` | Gauge | Count of registered servers by health state (`healthy`/`degraded`/`unreachable`), by scope |
| `mcp_registry.servers.by_transport` | Gauge | Count of registered servers by transport type (`stdio`/`http`/`sse`) |
| `mcp_registry.credentials.active` | Gauge | Count of active credential references across all registrations |
| `mcp_registry.credentials.revoked` | Counter | Cumulative count of revoked credential references |

**Propagation Metrics**

| Metric Name | Type | Description |
|---|---|---|
| `mcp_registry.propagation.success_total` | Counter | Total successful propagation events, by tool adapter |
| `mcp_registry.propagation.failure_total` | Counter | Total failed propagation events, by tool adapter and failure reason |
| `mcp_registry.propagation.latency_seconds` | Histogram | End-to-end propagation latency (registration committed → adapter acknowledged), by tool adapter |
| `mcp_registry.propagation.retry_total` | Counter | Total propagation retry attempts, by tool adapter |

**Health Check Metrics**

| Metric Name | Type | Description |
|---|---|---|
| `mcp_registry.health_check.pass_total` | Counter | Total successful health checks, by server ID |
| `mcp_registry.health_check.fail_total` | Counter | Total failed health checks, by server ID and failure reason |
| `mcp_registry.health_check.pass_rate` | Gauge | Rolling 1-hour health check pass rate (0.0–1.0), by server ID |
| `mcp_registry.health_check.latency_seconds` | Histogram | Health check response time, by server ID and transport type |
| `mcp_registry.health_check.state_transitions_total` | Counter | State transition events (`healthy→degraded`, `degraded→unreachable`, `unreachable→healthy`), by server ID |

**Credential Access Metrics (for Audit)**

| Metric Name | Type | Description |
|---|---|---|
| `mcp_registry.credential.resolve_total` | Counter | Total credential resolution requests (tool adapter fetching from secrets manager), by server ID and tool adapter |
| `mcp_registry.credential.resolve_latency_seconds` | Histogram | Time taken to resolve a credential from the secrets manager, by secrets manager backend |
| `mcp_registry.credential.resolve_error_total` | Counter | Failed credential resolution attempts, by error type (not-found, permission-denied, timeout) |
| `mcp_registry.credential.revocation_total` | Counter | Cumulative credential revocations, by server ID |

**Discovery and Import Metrics**

| Metric Name | Type | Description |
|---|---|---|
| `mcp_registry.discovery.list_requests_total` | Counter | Total `laup mcp list` requests, by actor scope |
| `mcp_registry.import.servers_imported_total` | Counter | Total servers imported via `laup mcp import`, by source tool |
| `mcp_registry.import.credentials_migrated_total` | Counter | Total credentials moved to Vault during import, by source tool |
| `mcp_registry.import.duplicates_detected_total` | Counter | Total de-duplication events detected during import |

### 10.2 Traces

All MCP Registry service operations are instrumented with OTEL distributed traces. The following operations produce trace spans:

- `mcp.register` — full registration flow from API intake through Vault credential store to catalog write and propagation event emission
- `mcp.update` — registration update flow
- `mcp.deregister` — deregistration and tool config removal flow
- `mcp.propagate` — per-adapter propagation span, including credential resolution and file write
- `mcp.health_check` — per-server health check probe span
- `mcp.revoke_credential` — revocation flow span
- `mcp.import` — import session span, including sub-spans per server imported

Trace context is propagated using W3C Trace Context headers (`traceparent`/`tracestate`) on all inter-service calls, enabling end-to-end trace correlation from CLI invocation through to secrets manager call and disk write.

### 10.3 Audit Log Events

Every state-mutating operation in the MCP Registry writes an immutable audit log entry as a precondition of completing successfully (write-ahead audit logging, per Architecture Principle 4). Audit entries are written to the LAUP Audit Log pipeline and are retained for a minimum of 13 months (configurable, up to indefinite retention).

| Event Type | Trigger | Included Fields |
|---|---|---|
| `mcp.server.registered` | New server registration | `server_id`, `actor`, `registration_snapshot` (no raw creds), `timestamp` |
| `mcp.server.updated` | Registration update | `server_id`, `actor`, `field_diff`, `previous_version`, `new_version`, `timestamp` |
| `mcp.server.deregistered` | Server deregistration | `server_id`, `actor`, `reason`, `timestamp` |
| `mcp.credential.registered` | New credential reference added | `server_id`, `credential_name`, `secret_ref`, `actor`, `timestamp` |
| `mcp.credential.revoked` | Credential revocation | `server_id`, `credential_name`, `actor`, `timestamp` |
| `mcp.credential.resolved` | Credential fetched from secrets manager at sync time | `server_id`, `credential_name`, `machine_id`, `tool_id`, `timestamp` |
| `mcp.propagation.success` | Successful propagation to tool adapter | `server_id`, `tool_id`, `developer_id`, `latency_ms`, `timestamp` |
| `mcp.propagation.failure` | Failed propagation to tool adapter | `server_id`, `tool_id`, `developer_id`, `error`, `timestamp` |
| `mcp.health_check.state_change` | Server health state transition | `server_id`, `previous_state`, `new_state`, `consecutive_failures`, `timestamp` |
| `mcp.import.completed` | Import session completed | `source_tool`, `actor`, `servers_imported`, `credentials_migrated`, `timestamp` |

Audit records never include raw credential values. The `registration_snapshot` field in `mcp.server.registered` includes the full canonical registration record with all credential values replaced by their `secret_ref` paths.

### 10.4 Alerting Rules

The following alerting rules are pre-configured in the MCP Registry's observability integration:

| Alert Name | Condition | Severity | Channel |
|---|---|---|---|
| `MCPServerUnreachable` | `mcp_registry.servers.by_health_state{state="unreachable"} > 0` | warning | admin-notifications |
| `MCPPropagationLatencyHigh` | `p95(mcp_registry.propagation.latency_seconds) > 60` over 5 minutes | warning | platform-oncall |
| `MCPPropagationFailureRateHigh` | `rate(mcp_registry.propagation.failure_total[5m]) / rate(mcp_registry.propagation.success_total[5m]) > 0.05` | critical | platform-oncall |
| `MCPCredentialResolutionErrors` | `rate(mcp_registry.credential.resolve_error_total[5m]) > 0` for 3 minutes | critical | security-oncall |
| `MCPHealthCheckPassRateLow` | `avg(mcp_registry.health_check.pass_rate) < 0.8` over 10 minutes | warning | admin-notifications |

---

## Appendix A: Supported Tool ID Reference

The following tool IDs are used in `supported_tools`, `denied_tools`, and all other fields that reference specific tools by identifier:

| Tool ID | Tool Name | MCP Support Status |
|---|---|---|
| `claude-code` | Claude Code (Anthropic) | Full |
| `cursor` | Cursor | Full |
| `windsurf` | Windsurf | Full |
| `gemini-cli` | Gemini CLI (Google DeepMind) | Full |
| `opencode` | OpenCode | Full |
| `github-copilot` | GitHub Copilot (Microsoft/GitHub) | Preview |
| `aider` | Aider | Not supported |
| `continue-dev` | Continue.dev | Not supported |
| `devin` | Devin (Cognition AI) | Not supported |

Tools with `Not supported` MCP status are excluded from MCP Registry propagation entirely. They may still receive other types of LAUP-managed configuration (instructions, skills) via their own adapters.

---

## Appendix B: Secrets Manager Reference Format Summary

| Provider | Reference Format | Example |
|---|---|---|
| HashiCorp Vault | `vault://{mount}/{path}` | `vault://secret/acme/mcp/db/password` |
| AWS Secrets Manager | `awssecrets://{secret-name}` | `awssecrets://acme/mcp/db-password` |
| AWS Systems Manager Parameter Store | `awsssm://{parameter-name}` | `awsssm:///acme/mcp/db/password` |
| Google Cloud Secret Manager | `gcpsm://{project}/{secret-name}` | `gcpsm://acme-prod/mcp-db-password` |
| Azure Key Vault | `azurekv://{vault-name}/{secret-name}` | `azurekv://acme-prod/mcp-db-password` |

---

## Appendix C: Config File Locations by Tool

| Tool | MCP Config File | Notes |
|---|---|---|
| Claude Code | `~/.claude/settings.json` (global) or `.claude/settings.json` (project) | `mcpServers` key |
| Cursor | `~/.cursor/mcp.json` | Dedicated MCP file; user-global only |
| Windsurf | `~/.codeium/windsurf/mcp_config.json` | Dedicated MCP file |
| Gemini CLI | `~/.gemini/settings.json` | `mcpServers` key within general settings |
| OpenCode | `~/.config/opencode/config.toml` | `[[mcp]]` TOML array-of-tables |
| GitHub Copilot | VS Code `settings.json` (platform-dependent path) | `github.copilot.chat.mcp.servers` key; preview feature |

---

*Document ID: DOC-207 | Version: 1.0.0 | Status: Draft | Date: 2026-02-25*
*Part of the LAUP Phase 2 Architecture document series. Parent: DOC-201 System Architecture Document.*
