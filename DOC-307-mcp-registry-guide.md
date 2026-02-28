# DOC-307: MCP Registry Integration Guide

# LAUP — LLM Agent Unification Provider

| Field          | Value                                                       |
|----------------|-------------------------------------------------------------|
| Document ID    | DOC-307                                                     |
| Version        | 1.0.0                                                       |
| Status         | Draft                                                       |
| Date           | 2026-02-25                                                  |
| Authors        | Platform Engineering Team                                   |
| Audience       | Developers, Team Leads, Platform Operators                  |
| Classification | Internal — Phase 3 Development                              |
| Related Docs   | DOC-207: MCP Registry Design, DOC-305: Access Control Guide |

---

## Table of Contents

1. [Overview](#1-overview)
2. [Prerequisites](#2-prerequisites)
3. [Registering an MCP Server](#3-registering-an-mcp-server)
4. [Verifying Propagation](#4-verifying-propagation)
5. [Managing Credentials](#5-managing-credentials)
6. [Managing Access Control](#6-managing-access-control)
7. [Troubleshooting Propagation Failures](#7-troubleshooting-propagation-failures)
8. [MCP Server Health Monitoring](#8-mcp-server-health-monitoring)
9. [Importing from Existing Tool Configs](#9-importing-from-existing-tool-configs)
10. [Deregistering an MCP Server](#10-deregistering-an-mcp-server)

---

## 1. Overview

### 1.1 The MCP Re-Configuration Problem

Model Context Protocol (MCP) has established itself as the cross-vendor runtime standard for connecting AI coding agents to external capabilities: databases, file systems, APIs, code analysis services, and more. As of February 2026, six major AI coding tools support MCP: Claude Code, Cursor, Windsurf, Gemini CLI, OpenCode, and GitHub Copilot (preview). The standard is genuinely useful — write one MCP server and any conformant tool can call its tools, fetch its resources, and use its prompts.

The problem is that MCP standardizes the runtime protocol between a tool and a server, but says nothing about configuration management. Every tool that supports MCP maintains its own configuration file, in its own location on disk, in its own format. If you want a single MCP server available in all six tools, you must configure it six times, in six separate files, each with different syntax.

Consider a team that wants to use a shared database inspection MCP server. Before LAUP, the configuration must be maintained separately in every tool:

**Claude Code** — `~/.claude/settings.json`:

```json
{
  "mcpServers": {
    "db-inspector": {
      "command": "npx",
      "args": ["-y", "@acme/db-inspector-mcp"],
      "env": {
        "DATABASE_URL": "postgres://db.acme.internal:5432/prod",
        "DB_PASSWORD": "s3cr3t"
      }
    }
  }
}
```

**Cursor** — `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "db-inspector": {
      "command": "npx",
      "args": ["-y", "@acme/db-inspector-mcp"],
      "env": {
        "DATABASE_URL": "postgres://db.acme.internal:5432/prod",
        "DB_PASSWORD": "s3cr3t"
      }
    }
  }
}
```

**Windsurf** — `~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "db-inspector": {
      "command": "npx",
      "args": ["-y", "@acme/db-inspector-mcp"],
      "env": {
        "DATABASE_URL": "postgres://db.acme.internal:5432/prod",
        "DB_PASSWORD": "s3cr3t"
      }
    }
  }
}
```

**Gemini CLI** — `~/.gemini/settings.json`:

```json
{
  "mcpServers": {
    "db-inspector": {
      "command": "npx",
      "args": ["-y", "@acme/db-inspector-mcp"],
      "env": {
        "DATABASE_URL": "postgres://db.acme.internal:5432/prod",
        "DB_PASSWORD": "s3cr3t"
      }
    }
  }
}
```

**OpenCode** — `~/.config/opencode/config.toml`:

```toml
[[mcp]]
name = "db-inspector"
type = "local"
command = "npx"
args = ["-y", "@acme/db-inspector-mcp"]

[mcp.env]
DATABASE_URL = "postgres://db.acme.internal:5432/prod"
DB_PASSWORD = "s3cr3t"
```

**GitHub Copilot** — VS Code `settings.json`:

```json
{
  "github.copilot.chat.mcp.servers": {
    "db-inspector": {
      "command": "npx",
      "args": ["-y", "@acme/db-inspector-mcp"],
      "env": {
        "DATABASE_URL": "postgres://db.acme.internal:5432/prod",
        "DB_PASSWORD": "s3cr3t"
      }
    }
  }
}
```

That is six files to create, keep synchronized, and update whenever the server changes. On a team of ten developers each running three tools, that is 30 configuration entries for a single MCP server. With five shared MCP servers, that becomes 150 entries. Any time a server command changes, an argument is added, or a credential is rotated, all 150 entries need to be updated manually. In practice, they drift: some developers have the latest configuration, others are running stale entries, and diagnosing why an agent cannot reach a shared service becomes an exercise in comparing dotfiles.

Beyond the operational burden, the inline credential pattern shown above is a security hazard. Raw database passwords, API tokens, and authentication secrets live in configuration files on every developer's machine, potentially committed to dotfile repositories, and visible to anyone who can read those files.

### 1.2 LAUP's Solution: Register Once, Propagate Everywhere

LAUP eliminates both problems. You register an MCP server once in LAUP's canonical registry. LAUP automatically renders the correct native configuration for each supported tool and propagates it to every developer's machine within 60 seconds. When the server changes, you update the single canonical registration and LAUP re-propagates. Credentials are stored as references to your secrets manager — never as raw values in any config file or LAUP's own database.

The before/after comparison makes the value concrete.

**Before LAUP** — adding a new MCP server to your team:

```text
1. Edit ~/.claude/settings.json
2. Edit ~/.cursor/mcp.json
3. Edit ~/.codeium/windsurf/mcp_config.json
4. Edit ~/.gemini/settings.json
5. Edit ~/.config/opencode/config.toml
6. Edit ~/Library/Application Support/Code/User/settings.json
7. Communicate the changes to every other developer on the team
8. Wait for each developer to manually update their six files
9. Hope nobody makes a typo or forgets a file
```

**After LAUP** — adding the same MCP server:

```bash
laup mcp register --file db-inspector.json
```

That command registers the server in LAUP's catalog and immediately propagates the correct native configuration to all six tools on every developer's machine in scope. No additional steps. No manual coordination. No configuration drift.

The rest of this guide walks through every aspect of the LAUP MCP Registry: how to register servers, how to verify propagation, how to manage credentials securely, how to control access, and how to handle problems when they arise.

---

## 2. Prerequisites

Before registering your first MCP server with LAUP, verify that the following are in place.

### 2.1 Install the LAUP CLI

The LAUP CLI (`laup`) is the primary interface for all MCP Registry operations. Install it globally via npm:

```bash
npm install -g @laup/cli
```

Verify the installation succeeded and confirm the version:

```bash
laup --version
# laup/2.4.1 darwin-arm64 node-v22.11.0
```

You need CLI version 2.3.0 or later for the MCP Registry features described in this guide. If you have an older version installed, upgrade with `npm install -g @laup/cli@latest`.

### 2.2 Authenticate

All CLI operations require an authenticated session. Log in with:

```bash
laup login
```

This opens your default browser to the LAUP authentication page. After you complete authentication (SSO, OAuth, or username/password depending on your organization's configuration), the CLI stores a short-lived token in `~/.laup/credentials`. The token is refreshed automatically; you do not need to log in again for routine use.

To verify you are authenticated and see which organization and roles are active:

```bash
laup whoami
# Authenticated as: alice@acme.com
# Organization:     Acme Corp (acme)
# Roles:            developer, team-lead (platform-engineering)
# Token expires:    2026-02-25T22:15:00Z (auto-refresh enabled)
```

You need at minimum the `developer` role to list and view MCP servers. To register new servers at team scope, you need the `team-lead` role for the relevant team. Platform-wide registrations at org scope require the `platform-admin` role. If you need a role assignment, contact your LAUP organization administrator.

### 2.3 Ensure Your MCP Server is Running and Tested

LAUP registers the configuration for an MCP server — it does not host or manage the server process itself. Before registering, confirm that your MCP server is working correctly:

For a `stdio`-transport server installed via npm, verify it starts and responds:

```bash
npx -y @acme/db-inspector-mcp --version
# @acme/db-inspector-mcp version 2.3.1
```

For an `http`- or `sse`-transport server, verify the endpoint is reachable and returns a valid MCP response:

```bash
curl -s https://mcp.acme.internal/db-inspector/health
# {"status": "healthy", "version": "2.3.1"}
```

Registering a server that is not functional will result in a failed health check shortly after registration. It is better to confirm the server works before registering it.

### 2.4 Store Credentials in a Secrets Manager

If your MCP server requires credentials (API keys, database passwords, authentication tokens), store them in a secrets manager before registering. LAUP supports HashiCorp Vault, AWS Secrets Manager, AWS Systems Manager Parameter Store, Google Cloud Secret Manager, and Azure Key Vault.

Storing credentials in a secrets manager before registration is the recommended approach. LAUP can also accept a raw credential value at registration time and forward it to Vault on your behalf (see Section 3.3), but the secrets manager path is preferable for production servers.

For a Vault-based setup, store the credential:

```bash
vault kv put secret/laup/mcp/db-inspector \
  db_password="your-database-password" \
  ssl_cert="$(cat /path/to/client.crt)"
```

For AWS Secrets Manager:

```bash
aws secretsmanager create-secret \
  --name "laup/mcp/db-inspector" \
  --secret-string '{"db_password":"your-database-password"}'
```

You will reference these paths in the `credentials` array of your registration JSON using the `secret_ref` syntax described in Section 3.3.

---

## 3. Registering an MCP Server

### 3.1 Quickstart: Interactive Wizard

The fastest way to register your first MCP server is the interactive wizard. Run:

```bash
laup mcp register
```

The wizard prompts you for each required field, shows current values and defaults, and validates your input before submitting:

```text
LAUP MCP Server Registration Wizard
─────────────────────────────────────────────────────────────────────────────

Server name (display name): ACME Database Inspector

Description (what does this server do?):
  Read-only SQL inspection, schema introspection, and query analysis
  for ACME production and staging PostgreSQL databases.

Version (semver): 2.3.1

Transport [stdio/http/sse]: stdio

Command to launch the server: npx
Arguments (comma-separated): -y, @acme/db-inspector-mcp@2.3.1

Environment variables:
  Add env var? [y/N]: y
  Name: DATABASE_URL
  Value (or secret reference): ${env:ACME_DB_URL}
  Add another? [y/N]: y
  Name: DB_PASSWORD
  Value (or secret reference): vault://secret/laup/mcp/db-inspector#db_password
  Add another? [y/N]: n

Tools to configure [claude-code,cursor,windsurf,gemini-cli,opencode,github-copilot]:
  (Press Enter for all MCP-capable tools)
  > claude-code,cursor,windsurf

Scope [org/team/project]: team
Team(s) (comma-separated): platform-engineering, backend-services

─────────────────────────────────────────────────────────────────────────────
Registration summary:
  ID (auto-generated):  acme/db-inspector
  Name:                 ACME Database Inspector
  Transport:            stdio
  Command:              npx -y @acme/db-inspector-mcp@2.3.1
  Credentials:          1 (vault://secret/laup/mcp/db-inspector#db_password)
  Tools:                claude-code, cursor, windsurf
  Scope:                team (platform-engineering, backend-services)

Proceed with registration? [y/N]: y

  Validating schema...               done
  Storing credential references...   done
  Writing to registry catalog...     done
  Publishing propagation event...    done

  Server registered: acme/db-inspector
  Propagating to 3 tools on 8 developer machines...

  Run 'laup mcp status acme/db-inspector' to monitor propagation.
```

The wizard is the right choice when you are registering a server for the first time and want guidance through each field. For repeatable registrations — deploying a pre-tested server JSON definition, or scripting registration in CI/CD — use the `--file` flag instead.

### 3.2 CLI: Register from a JSON File

For production use, define the registration in a JSON file and submit it:

```bash
laup mcp register --file mcp-server.json
```

This command validates the file against the registration schema, forwards any inline credential values to Vault (if provided), writes the canonical record to the registry, and initiates propagation. It is idempotent if the `server_id` already exists and the `--update` flag is passed; without `--update`, attempting to register an existing `server_id` returns an error.

A complete example of `mcp-server.json` for a stdio-transport server is shown in the next section.

### 3.3 Registration Schema Reference

Every MCP server registration is a JSON document conforming to the schema below. This section documents every field. See Section 3.4 for complete worked examples.

#### Top-Level Identity Fields

**`server_id`** (string, optional at registration time — auto-generated if omitted)
A stable, unique identifier for this registration within your organization. Format: `{org-slug}/{server-slug}`. Once assigned, `server_id` never changes even if the server's name, command, or endpoint changes. All downstream references — tool configs, audit logs, policy rules, health check records — use this ID. If you omit it at registration time, LAUP generates one from `{org-slug}/{name-slugified}`. You may always specify your own to ensure a predictable ID.

**`name`** (string, required)
A human-readable display name shown in the web UI catalog, CLI output, and tool-native MCP server lists where available. Should be descriptive enough that a developer browsing the catalog understands what the server does. Example: `"ACME Database Inspector"`.

**`description`** (string, required)
A prose description of what this server provides: which tools, resources, and prompts it exposes; which external systems it connects to; and any usage notes developers should be aware of. This field is indexed for full-text search in the discovery interface, so including relevant keywords improves discoverability. Example: `"Provides read-only SQL inspection, schema introspection, and query analysis for ACME's production and staging PostgreSQL databases."`.

**`version`** (string, required, semver format)
The version of the MCP server software or package. Used to detect when a registration is out of date relative to a deployed server binary or package version. Example: `"2.3.1"`.

#### Endpoint Configuration

The `endpoint` object configures how the MCP server process is started or connected to.

**`endpoint.transport`** (string, required, one of: `stdio`, `http`, `sse`)
The transport protocol used to communicate with the MCP server.

- `stdio`: The MCP server runs as a child process. The tool spawns the process using `command` and `args` and communicates over standard input/output streams. This is the most common transport for locally-installed MCP servers distributed as npm or Python packages.
- `http`: The MCP server exposes an HTTP endpoint. The tool sends JSON-RPC requests to `url`. Used for remotely-hosted or containerized MCP servers.
- `sse`: The MCP server uses Server-Sent Events over HTTP for streaming responses. The tool establishes a persistent connection to `url`. Used when the server pushes large or incremental results.

**`endpoint.command`** (string, required for `stdio`)
The executable to launch the MCP server process. Common values: `npx`, `uvx`, `node`, `python`, `/usr/local/bin/my-mcp-server`. For npm packages, `npx` is standard. For Python packages in isolated virtual environments, `uvx` is preferred.

**`endpoint.args`** (array of strings, optional)
Arguments passed to `command` at launch time. For `npx`-style invocations, the first argument is typically the package name with an optional version pin. For direct binary invocations, this is the full argument list.

**`endpoint.url`** (string, required for `http` and `sse`)
The full base URL of the MCP server endpoint, including scheme, host, port, and any necessary path prefix. Must use HTTPS for any server that handles sensitive data.

**`endpoint.env`** (object, optional)
Environment variable key-value pairs to set when launching a `stdio` process. Three value formats are supported:

- Literal string: `"30000"` — injected verbatim into the child process environment.
- Local environment reference: `"${env:VARIABLE_NAME}"` — preserved as-is in the rendered tool config. The tool passes the entire `env` block to the spawned process, which resolves the reference from the developer's local environment. Use this for values that differ between developers' machines (such as local database URLs for development workflows).
- Credential reference: Use the `credentials` array (described below) rather than embedding a credential reference in `endpoint.env` directly. The rendering engine injects resolved credential values into the `env` block of the rendered config automatically, keyed by the credential's `name` field.

#### Credential Configuration

**`credentials`** (array of credential reference objects, optional)
Each object in this array describes one secret that the MCP server needs to function. Credentials are stored as references only — never as raw values — in compliance with LAUP's Architecture Principle 3 (secrets never transit the platform in plaintext). The LAUP local agent resolves the actual secret value ephemerally at sync time by fetching it from the secrets manager, injecting it into the rendered tool config, and then immediately zeroing it from memory. Raw credential values are never stored in LAUP's database, never written to LAUP's own logs, and never sent back to the LAUP platform.

Each credential object has two fields:

- **`name`** (string): The logical name of this credential. This becomes the environment variable key in the rendered tool config. For a credential named `"db_password"`, LAUP injects `DB_PASSWORD=<resolved-value>` into the tool's native `env` block.
- **`secret_ref`** (string): The reference path identifying the secret in your secrets manager. Supported formats:

| Secrets Manager | Reference Format | Example |
|---|---|---|
| HashiCorp Vault (KV v2) | `vault://{mount}/{path}#{field}` | `vault://secret/laup/mcp/db-inspector#db_password` |
| AWS Secrets Manager | `awssecrets://{secret-name}#{json-key}` | `awssecrets://laup/mcp/db-inspector#db_password` |
| AWS SSM Parameter Store | `awsssm://{parameter-path}` | `awsssm:///laup/mcp/db-inspector/db-password` |
| GCP Secret Manager | `gcpsm://{project}/{secret-name}` | `gcpsm://acme-prod/laup-mcp-db-inspector-password` |
| Azure Key Vault | `azurekv://{vault-name}/{secret-name}` | `azurekv://acme-vault/laup-mcp-db-inspector-password` |
| Local env variable (dev only) | `env:{VARIABLE_NAME}` | `env:ACME_DB_PASSWORD` |

The `env:` format is supported for local development and rapid iteration. It is not recommended for shared team or org-scope servers because it requires every developer on the team to have the same environment variable set. For any server intended for team-wide or org-wide use, store credentials in a centralized secrets manager.

#### Tool Compatibility

**`tool_compatibility.supported_tools`** (array of strings, required)
The tools that should receive this server's configuration. Propagation is scoped strictly to the tools in this list. Valid values: `claude-code`, `cursor`, `windsurf`, `gemini-cli`, `opencode`, `github-copilot`. Passing `["*"]` or omitting the list propagates to all MCP-capable tools.

**`tool_compatibility.rendering_hints`** (object, optional)
A map from tool ID to a hints object. Rendering hints allow you to specify tool-specific adjustments that are not captured by the canonical schema. The most common use case is OpenCode's required `type` field, which must be set to `"local"` for stdio servers. Hints are applied after the base rendering for each tool; all other fields in the canonical registration remain authoritative. Recognized hint fields per tool are documented in DOC-207, Section 3.

#### Scope and Access Control

**`scope`** (string, required, one of: `org`, `team`, `project`)
Determines the default visibility and propagation eligibility for this registration.

- `org`: All teams and projects in the organization are eligible to receive this server's configuration. The server appears in the discovery catalog for all authenticated users. Subject to `access_control` restrictions.
- `team`: Only members of the teams listed in `access_control.allowed_teams` receive this server's configuration. The server is visible in the catalog only to members of those teams.
- `project`: Only developers whose active project matches one of the projects in `access_control.allowed_projects` receive this server's configuration.

**`access_control.allowed_teams`** (array of team IDs)
Required when `scope` is `team`. The team IDs whose members receive this server's configuration. Team IDs correspond to the slugs shown in `laup teams list`.

**`access_control.allowed_projects`** (array of project IDs)
Required when `scope` is `project`. The project IDs whose registered tool adapters receive this server's configuration.

**`access_control.denied_tools`** (array of tool IDs, optional)
Tools that must not receive this server's configuration, regardless of what `supported_tools` specifies. Use this when an org-wide server should be excluded from specific tools for policy reasons — for example, preventing a production database server from being configured in tools used for exploratory or untrusted workflows.

**`access_control.policy_ref`** (string, optional)
A Cedar policy reference for fine-grained access control evaluated by LAUP's Policy Evaluation Engine. When set, the policy is evaluated for every propagation request. See Section 6 and DOC-305 for details.

### 3.4 Complete JSON Example: Stdio MCP Server (Filesystem)

The following is a complete, ready-to-submit registration JSON for a filesystem MCP server installed as an npm package, available to all members of the `platform-engineering` team across Claude Code, Cursor, and Windsurf:

```json
{
  "name": "Local Filesystem Server",
  "description": "Provides file read, write, directory listing, and glob search capabilities for the developer's local project directories. Scope is restricted to paths explicitly listed in ALLOWED_PATHS. Do not add sensitive system directories to ALLOWED_PATHS.",
  "version": "1.0.0",

  "endpoint": {
    "transport": "stdio",
    "command": "npx",
    "args": ["-y", "@modelcontextprotocol/server-filesystem@1.0.0"],
    "env": {
      "ALLOWED_PATHS": "${env:HOME}/projects",
      "READ_ONLY": "false"
    }
  },

  "credentials": [],

  "tool_compatibility": {
    "supported_tools": [
      "claude-code",
      "cursor",
      "windsurf"
    ]
  },

  "scope": "team",

  "access_control": {
    "allowed_teams": ["platform-engineering"],
    "denied_tools": []
  },

  "metadata": {
    "tags": ["filesystem", "local", "read-write"]
  }
}
```

Register this file:

```bash
laup mcp register --file filesystem-server.json
# Validating schema...               done
# Writing to registry catalog...     done
# Publishing propagation event...    done
#
# Server registered: acme/local-filesystem-server
# Propagating to 3 tools on 8 developer machines...
#
# Run 'laup mcp status acme/local-filesystem-server' to monitor propagation.
```

### 3.5 Complete JSON Example: HTTP-Based MCP Server with Credentials

The following registers a remotely-hosted Jira integration MCP server, available org-wide to all MCP-capable tools, with an API token stored in AWS Secrets Manager:

```json
{
  "server_id": "acme/jira-mcp",
  "name": "Jira Integration Server",
  "description": "Provides read and write access to Acme's Jira instance. Supports creating issues, updating status, adding comments, searching by JQL, and reading sprint boards. Requires JIRA_SITE to be set to your Jira Cloud site URL.",
  "version": "3.1.0",

  "endpoint": {
    "transport": "http",
    "url": "https://mcp.acme.internal/jira",
    "env": {
      "JIRA_SITE": "https://acme.atlassian.net",
      "JIRA_MAX_RESULTS": "50"
    }
  },

  "credentials": [
    {
      "name": "jira_api_token",
      "secret_ref": "awssecrets://laup/mcp/jira#api_token"
    },
    {
      "name": "jira_user_email",
      "secret_ref": "awssecrets://laup/mcp/jira#user_email"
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
      "opencode": {
        "type_override": "remote"
      },
      "github-copilot": {
        "note": "Requires Copilot MCP preview feature flag in VS Code settings"
      }
    }
  },

  "scope": "org",

  "access_control": {
    "denied_tools": []
  },

  "health": {
    "check_interval_seconds": 60,
    "timeout_seconds": 10,
    "alert_after_failures": 3
  },

  "metadata": {
    "tags": ["jira", "project-management", "issue-tracking", "org-wide"]
  }
}
```

Register and verify:

```bash
laup mcp register --file jira-server.json

# Validating schema...               done
# Resolving AWS Secrets Manager references...
#   awssecrets://laup/mcp/jira#api_token     found
#   awssecrets://laup/mcp/jira#user_email    found
# Writing to registry catalog...     done
# Publishing propagation event...    done
#
# Server registered: acme/jira-mcp
# Propagating to 6 tools on 47 developer machines...
#
# Run 'laup mcp status acme/jira-mcp' to monitor propagation.
```

---

## 4. Verifying Propagation

After registering a server, LAUP immediately publishes a propagation event to all configured tool adapters. The standard SLO is 60 seconds from registration commit to all active developer machines having the updated config written to disk. There are several ways to verify that propagation has completed.

### 4.1 `laup mcp status [server_id]`

The primary propagation verification command. Shows propagation status per tool, with timestamps and any errors:

```bash
laup mcp status acme/jira-mcp
```

```text
Server:  Jira Integration Server (acme/jira-mcp)
As of:   2026-02-25T14:35:22Z

TOOL            STATUS      LAST SYNC                  MACHINES
─────────────────────────────────────────────────────────────────────────
claude-code     synced      2026-02-25 14:34:58 UTC    47/47
cursor          synced      2026-02-25 14:35:01 UTC    47/47
windsurf        synced      2026-02-25 14:35:03 UTC    47/47
gemini-cli      synced      2026-02-25 14:35:07 UTC    44/47 (3 pending)
opencode        synced      2026-02-25 14:35:09 UTC    12/47 (35 not installed)
github-copilot  pending     —                          0/47

  3 machines pending for gemini-cli (developer laptops currently offline)
  47 machines do not have opencode installed (normal — not an error)
  github-copilot propagation not yet started

Run 'laup mcp logs acme/jira-mcp' for detailed per-machine sync logs.
```

The status output distinguishes between three outcomes that might look like problems but are normal:

- **`pending`** — the machine is offline and will receive the update on next reconnect. This is expected for laptops that are closed or disconnected from the network.
- **`not installed`** — the tool is not installed on the machine, so there is nothing to configure. This is not an error.
- **`failed`** — the adapter is installed and the machine is online, but the config write failed. This requires investigation (see Section 7).

Add `--machine=[machine-id]` to see the propagation status for a specific developer's machine, or `--json` for machine-readable output suitable for scripting.

### 4.2 `laup mcp logs [server_id]`

When you need to understand what happened during a propagation cycle — especially after a failure — the logs command shows the detailed per-adapter sync record:

```bash
laup mcp logs acme/jira-mcp
```

```text
Propagation Log: acme/jira-mcp
Last 50 sync events (newest first)

2026-02-25 14:35:09 UTC   opencode    machine:bob-mbp-arm     synced       14ms
2026-02-25 14:35:09 UTC   opencode    machine:carol-mbp       synced       16ms
2026-02-25 14:35:07 UTC   gemini-cli  machine:alice-mbp       synced       11ms
2026-02-25 14:35:03 UTC   windsurf    machine:alice-mbp       synced        9ms
2026-02-25 14:35:01 UTC   cursor      machine:alice-mbp       synced        8ms
2026-02-25 14:34:58 UTC   claude-code machine:alice-mbp       synced        7ms
2026-02-25 14:34:55 UTC   claude-code machine:dave-mbp        FAILED       credential resolution failed: awssecrets://laup/mcp/jira — access denied (IAM)
```

The log shows the exact failure reason, which is the starting point for troubleshooting. The failure modes and their resolutions are described in Section 7.

Add `--tail` to stream live events as propagation happens, which is useful immediately after registering a server or triggering a forced re-sync.

### 4.3 Manual Verification in Tool Config Files

You can verify propagation by checking the tool's native config file directly on your own machine.

**Claude Code** — open `~/.claude/settings.json` and confirm the `mcpServers` section contains the newly registered server:

```json
{
  "_laup": {
    "managed_servers": ["acme/jira-mcp", "acme/db-inspector"],
    "last_sync": "2026-02-25T14:35:01Z"
  },
  "mcpServers": {
    "jira-mcp": {
      "command": "npx",
      "args": ["-y", "@acme/jira-mcp@3.1.0"]
    }
  }
}
```

Note that for HTTP-transport servers, the rendered Claude Code config does not include `command` or `args` — it uses a URL-based connection format.

**Cursor** — open `~/.cursor/mcp.json` and confirm the entry:

```json
{
  "mcpServers": {
    "jira-mcp": {
      "url": "https://mcp.acme.internal/jira"
    }
  }
}
```

**OpenCode** — open `~/.config/opencode/config.toml` and find the LAUP-managed section:

```toml
# BEGIN LAUP MANAGED SECTION — do not edit manually
[[mcp]]
name = "jira-mcp"
type = "remote"
url = "https://mcp.acme.internal/jira"
# END LAUP MANAGED SECTION
```

If the server does not appear in the config file within 90 seconds of registration (allowing for the 60-second SLO plus a margin), consult Section 7 for troubleshooting steps.

---

## 5. Managing Credentials

### 5.1 Security Model

LAUP's credential management architecture enforces one absolute rule: raw credential values never transit the LAUP platform in plaintext, are never stored in LAUP's database, and never appear in LAUP's logs or audit records. LAUP stores only opaque reference paths that point to secrets in your external secrets manager.

At sync time, the LAUP local agent running on each developer's machine resolves credentials directly from your secrets manager using a short-lived machine identity token. The resolved value is held in memory only for the duration of writing the tool config file, then immediately zeroed. The credential appears in plaintext only in the rendered tool config file on disk — which is unavoidable because the tools need the plaintext value to pass it to the spawned MCP server process. The security benefit of LAUP's approach is that a breach of LAUP's own database exposes nothing more than opaque Vault paths or AWS ARNs.

### 5.2 Storing Credentials in HashiCorp Vault (Recommended)

Vault KV v2 is the recommended secrets manager for LAUP credential management.

Store the credential:

```bash
vault kv put secret/laup/mcp/my-server \
  api_key="sk-live-abc123def456" \
  db_password="correct-horse-battery-staple"
```

Reference it in your registration JSON:

```json
{
  "credentials": [
    {
      "name": "api_key",
      "secret_ref": "vault://secret/laup/mcp/my-server#api_key"
    },
    {
      "name": "db_password",
      "secret_ref": "vault://secret/laup/mcp/my-server#db_password"
    }
  ]
}
```

The `#field` suffix identifies which key within the KV secret to use. When the LAUP local agent resolves these credentials, it fetches the KV secret at the given path and extracts the named field. The Vault access policy for the machine identity must allow `read` on the path.

A minimal Vault policy for LAUP machine identities:

```hcl
path "secret/data/laup/mcp/*" {
  capabilities = ["read"]
}
```

### 5.3 Storing Credentials in AWS Secrets Manager

Store the credential:

```bash
aws secretsmanager create-secret \
  --name "laup/mcp/my-server" \
  --secret-string '{
    "api_key": "sk-live-abc123def456",
    "db_password": "correct-horse-battery-staple"
  }'
```

Reference it in your registration JSON using the secret name and an optional JSON key:

```json
{
  "credentials": [
    {
      "name": "api_key",
      "secret_ref": "awssecrets://laup/mcp/my-server#api_key"
    },
    {
      "name": "db_password",
      "secret_ref": "awssecrets://laup/mcp/my-server#db_password"
    }
  ]
}
```

If the secret value is a plain string (not JSON), omit the `#key` suffix:

```json
{
  "name": "api_key",
  "secret_ref": "awssecrets://laup/mcp/my-server-api-key"
}
```

The IAM policy for the LAUP machine identity must include `secretsmanager:GetSecretValue` on the relevant secret ARNs or path prefixes.

### 5.4 Storing Credentials as Environment Variables (Development Only)

For local development and rapid iteration, you can reference a credential as a local environment variable. This avoids setting up Vault or AWS for a server you are testing on your own machine before sharing it with your team.

Set the variable in your shell profile:

```bash
export MY_SERVER_API_KEY="sk-dev-xyz789"
```

Reference it in the registration:

```json
{
  "credentials": [
    {
      "name": "api_key",
      "secret_ref": "env:MY_SERVER_API_KEY"
    }
  ]
}
```

When the LAUP local agent resolves this credential, it reads the value from the developer's local environment. Because the value comes from the local environment rather than a centralized secrets manager, this only works on machines where the environment variable is set. This approach is explicitly not recommended for any server registered at `team` or `org` scope — every developer on the team would need to set the same environment variable with the same value, which defeats the purpose of centralized secret management.

Use environment variable credentials only for `project`-scope or personal servers during development. Migrate to Vault or AWS Secrets Manager before promoting a server to team scope.

### 5.5 Rotating Credentials

Because LAUP stores references rather than values, rotating a credential requires only updating the secret in your secrets manager. No LAUP re-registration or update is needed.

For Vault:

```bash
vault kv put secret/laup/mcp/my-server \
  api_key="sk-live-newkey987"
```

For AWS Secrets Manager:

```bash
aws secretsmanager update-secret \
  --secret-id "laup/mcp/my-server" \
  --secret-string '{"api_key": "sk-live-newkey987"}'
```

On the next sync cycle (default: 60 seconds), every LAUP local agent that has this server in its active configuration re-fetches the credential from the secrets manager. Because the reference path is unchanged, the agent transparently picks up the new value, re-renders the tool configs with the updated credential, and writes them to disk. Developers experience no interruption and perform no manual steps.

For zero-downtime rotation of credentials used by long-running or high-availability MCP servers, use your secrets manager's versioning capabilities to keep the old value valid briefly while the new value propagates:

```bash
# Vault: write new version while old lease runs out
vault kv put secret/laup/mcp/my-server api_key="sk-live-newkey987"
# Old leases for the previous version remain valid until they expire
```

### 5.6 Emergency Credential Revocation

If you believe a credential has been compromised, you can remove it from all tool configurations immediately:

```bash
laup mcp revoke-credential acme/my-server
```

To revoke a specific named credential within a registration that has multiple credentials:

```bash
laup mcp revoke-credential acme/my-server --credential api_key
```

The revocation flow is:

1. LAUP marks the credential reference as revoked in the registry catalog and publishes a high-priority revocation event, bypassing the normal batch propagation queue.
2. All active LAUP local agents with this server in their configuration receive the revocation event within seconds.
3. Each local agent re-renders the tool's native config file for the affected server with the credential field removed or set to an empty value.
4. The updated config file is written to disk atomically.
5. Most tools detect the config change and restart the affected MCP server process, which then fails to authenticate to the backend service — effectively cutting off access.

The propagation SLO for credential revocation is 30 seconds from command invocation to all active tool adapters having written the updated config.

After LAUP has revoked the credential reference, separately revoke the actual credential value in your secrets manager:

```bash
# Vault: delete the secret version
vault kv delete secret/laup/mcp/my-server

# AWS Secrets Manager: schedule deletion
aws secretsmanager delete-secret \
  --secret-id "laup/mcp/my-server" \
  --recovery-window-in-days 0
```

If the credential was compromised rather than merely expired, generate a new credential value, store it at a new path in your secrets manager, and update the registration with the new `secret_ref`:

```bash
laup mcp update acme/my-server \
  --credential name=api_key,secret-ref=vault://secret/laup/mcp/my-server-v2#api_key
```

---

## 6. Managing Access Control

### 6.1 Default Access: Scope-Based

When you register a server, its default access rules come from the `scope` field and the `access_control` object in the registration. A server registered at `team` scope with `allowed_teams: ["platform-engineering"]` is automatically available to all members of the `platform-engineering` team and to no one else. No additional configuration is needed to enforce this boundary — it is the default behavior.

### 6.2 Restricting to a Specific Team After Registration

To change the team restriction on an existing registration:

```bash
laup mcp update acme/db-inspector --access-team=security-team
```

This replaces the `allowed_teams` list with `["security-team"]`. The server immediately becomes unavailable to members of previously-listed teams on their next sync cycle. Their tool config files are updated to remove the server.

To add an additional team without removing existing ones:

```bash
laup mcp update acme/db-inspector --add-access-team=backend-services
```

To view the current access configuration for a server:

```bash
laup mcp show acme/db-inspector
```

```text
Server ID:    acme/db-inspector
Name:         ACME Database Inspector
Scope:        team
Access Teams: platform-engineering, backend-services
Denied Tools: (none)
Policy Ref:   (none)
...
```

### 6.3 Restricting to Specific Tools

To prevent a server from being propagated to certain tools, add those tools to the `denied_tools` list:

```bash
laup mcp update acme/db-inspector --denied-tools=gemini-cli,github-copilot
```

Tools in the `denied_tools` list never receive this server's configuration, even if they are listed in `supported_tools`. This is useful when an organization's security policy prohibits connecting certain servers to particular tools — for example, preventing a production database server from being available in tools used for exploratory or less-controlled workflows.

To remove a tool from the deny list:

```bash
laup mcp update acme/db-inspector --remove-denied-tool=gemini-cli
```

### 6.4 Policy-Based Control with Cedar

For access control requirements that cannot be expressed by scope, team membership, or tool denial lists alone, LAUP integrates with Cedar-based policy rules via the Policy Evaluation Engine. Cedar policies are the appropriate tool when you need to express conditions like "only members of the `security-team` group who are accessing from a managed corporate device may receive this server's configuration."

Attach a Cedar policy to an existing registration:

```bash
laup mcp update acme/prod-db-inspector \
  --policy-ref=cedar://policies/acme/mcp/prod-db-access
```

A Cedar policy that restricts a production database server to the `security-team` group only:

```cedar
permit(
  principal in Group::"security-team",
  action == Action::"mcp:receive-config",
  resource == McpServer::"acme/prod-db-inspector"
);
```

A more complex policy that further restricts access to Claude Code only, and only from managed devices:

```cedar
permit(
  principal in Group::"security-team",
  action == Action::"mcp:receive-config",
  resource == McpServer::"acme/prod-db-inspector"
) when {
  context.tool_id == "claude-code" &&
  context.device_managed == true
};
```

Cedar policies for MCP server access are managed by users with the `security-admin` role. Policy changes are versioned and audited. For a comprehensive guide to Cedar policy syntax and examples for MCP access scenarios, see DOC-305.

---

## 7. Troubleshooting Propagation Failures

When `laup mcp status` shows a failed propagation, the error shown in `laup mcp logs` is the starting point for diagnosis. The following table covers the most common failure modes and their resolutions.

| Error Message | Cause | Resolution |
|---|---|---|
| `Claude Code config directory not found` | The `~/.claude/` directory does not exist on the machine | Run `laup adapter status claude-code` on the affected machine to check if the Claude Code adapter is properly installed. The adapter must be running for config writes to succeed. See below. |
| `Credential resolution failed: vault://... — 403 Forbidden` | The machine identity token does not have read permission on the Vault path | Check the Vault policy attached to the machine identity. The policy must allow `read` on the `secret/data/laup/mcp/*` path. |
| `Credential resolution failed: awssecrets://... — access denied (IAM)` | The IAM role or user associated with the machine does not have `secretsmanager:GetSecretValue` permission | Update the IAM policy to include the relevant secret ARN. If using instance roles, verify the machine is using the correct role. |
| `Credential resolution failed: secret not found` | The `secret_ref` path does not exist in the secrets manager, or the field name after `#` does not match a key in the secret | Verify the exact path and field name in your secrets manager. Run `vault kv get secret/laup/mcp/my-server` or `aws secretsmanager get-secret-value --secret-id ...` to confirm the path and keys. |
| `Tool not in supported_tools` | A tool adapter on the machine is trying to receive a server whose `supported_tools` list does not include that tool | Update the registration to add the tool: `laup mcp update [server_id] --add-tool=[tool-id]` |
| `Config format validation error: unexpected token at line N` | The rendered native config file has a JSON or TOML syntax error, likely caused by a `rendering_hint` that produces invalid output | Review the `rendering_hints` in your registration JSON for the affected tool. Test the rendered output with `laup mcp render [server_id] --tool=[tool-id]` to inspect the generated config before the next sync. |
| `Config file locked by another process` | Another process (often the tool itself during startup) has an exclusive lock on the config file at the moment the adapter tries to write | The adapter retries automatically on an exponential backoff: 5s, 30s, 2m, 10m. If the issue persists, manually close the tool and re-sync with `laup mcp sync [server_id] --force`. |
| `Adapter process not running` | The LAUP local agent is not running on the affected machine | Run `laup agent status` to check the local agent's state. Start it with `laup agent start`. If it does not start, review the agent logs at `~/.laup/logs/agent.log`. |

### 7.1 Diagnosing with `laup adapter status`

When a tool consistently fails to receive propagation events, check whether the tool's adapter is properly installed and connected:

```bash
laup adapter status claude-code
```

```text
Claude Code Adapter
  Status:          running
  Version:         2.4.1
  Config location: ~/.claude/settings.json
  Config exists:   yes
  Last sync:       2026-02-25 14:35:01 UTC
  Last error:      (none)
  Connection:      connected to laup.acme.internal:443
```

A `not running` or `connection refused` status indicates the local agent is not running. Start it:

```bash
laup agent start
```

A `config location not found` status means the tool has not been run yet and has not created its configuration directory. Open the tool at least once to initialize it, then re-sync.

### 7.2 Replaying a Failed Sync

After resolving the underlying issue, trigger an immediate re-sync rather than waiting for the next automatic cycle:

```bash
laup mcp sync acme/jira-mcp --force
```

To re-sync for a specific tool only:

```bash
laup mcp sync acme/jira-mcp --tool=claude-code --force
```

To re-sync for a specific machine (useful when one developer's machine is consistently failing):

```bash
laup mcp sync acme/jira-mcp --machine=alice-mbp --force
```

The `--force` flag bypasses the normal propagation event queue and triggers an immediate synchronous sync. The command returns after all targeted adapters have acknowledged the sync (or failed), so you can confirm the result in a single command invocation.

### 7.3 Inspecting Rendered Config Without Writing

Before triggering a sync for a server that has been experiencing format validation errors, inspect what the rendered native config would look like without actually writing it to disk:

```bash
laup mcp render acme/jira-mcp --tool=opencode
```

```toml
# LAUP rendered config for: opencode
# Server: acme/jira-mcp (Jira Integration Server)
# Rendered at: 2026-02-25T15:00:00Z
# Credentials: resolved (values redacted in this output)

[[mcp]]
name = "jira-mcp"
type = "remote"
url = "https://mcp.acme.internal/jira"

[mcp.env]
JIRA_SITE = "https://acme.atlassian.net"
JIRA_MAX_RESULTS = "50"
JIRA_API_TOKEN = "***REDACTED***"
JIRA_USER_EMAIL = "***REDACTED***"
```

The render command shows exactly what would be written to the config file, with credential values redacted. This lets you verify format correctness before committing to a sync.

---

## 8. MCP Server Health Monitoring

### 8.1 Health States

Every registered MCP server is continuously monitored by LAUP's health monitor. At any point in time, a server is in one of three health states:

**`healthy`** — The server responded successfully to the most recent health check. All tool configs remain active. No action needed.

**`degraded`** — The server has failed at least one recent health check but has not yet exceeded the alert threshold. The server remains in all tool configs and developers can continue using it. The `degraded` state is surfaced as a warning in `laup mcp list` and the web UI health dashboard. No alert is fired. If the server recovers before the threshold, it returns to `healthy` automatically.

**`unreachable`** — The server has failed three or more consecutive health checks (configurable via `health.alert_after_failures`). An alert is fired to the configured notification channels. The server remains in all tool configs — LAUP does not automatically deregister unreachable servers by default, to prevent accidental mass-removal due to transient network issues. Only an explicit `laup mcp deregister` command or the optional `auto_deregister_after_failures` setting can remove the server from tool configs.

The rationale for keeping unreachable servers in tool configs is that a network blip, a brief maintenance window, or a VPN connectivity issue should not cause LAUP to remove a server from 50 developer machines. The operator is alerted and can decide whether to investigate, wait for recovery, or manually deregister.

### 8.2 Checking Health Status

Check the current health status of a specific server:

```bash
laup mcp health acme/jira-mcp
```

```text
Server:         Jira Integration Server (acme/jira-mcp)
Transport:      http
Endpoint:       https://mcp.acme.internal/jira

Health Status:  healthy
Last check:     2026-02-25T14:48:00Z (42 seconds ago)
Response time:  87ms
Uptime (24h):   99.8%
Failures (24h): 1 (recovered automatically)

Check interval: 60 seconds
Alert threshold: 3 consecutive failures
```

To run an immediate out-of-cycle health check:

```bash
laup mcp health acme/jira-mcp --ping
```

```text
Pinging acme/jira-mcp...
  Transport:     http
  Endpoint:      https://mcp.acme.internal/jira
  Protocol:      MCP initialize
  Response time: 91ms
  Result:        healthy (MCP initialize response valid)
```

To test reachability from your own machine specifically (rather than from the LAUP platform's network perspective):

```bash
laup mcp ping acme/jira-mcp
```

```text
Local connectivity check: acme/jira-mcp
  Connecting to https://mcp.acme.internal/jira...
  Response time: 94ms
  Result:        reachable from this machine
```

The distinction between `laup mcp health` and `laup mcp ping` matters in split-tunnel VPN environments. A server may be reported as `healthy` by the platform monitor but unreachable from a specific developer's machine if VPN routing does not include the server's subnet.

### 8.3 Setting Up Health Alerts

Configure alert notifications for when a server transitions to `unreachable`:

```bash
# Slack webhook
laup mcp alerts acme/jira-mcp \
  --slack-webhook=https://hooks.slack.com/services/T00000000/B00000000/XXXXXXXXXXXXXXXXXXXXXXXX

# Email (to the registration owner by default; add additional recipients)
laup mcp alerts acme/jira-mcp \
  --email=oncall@acme.com,platform-team@acme.com

# PagerDuty integration
laup mcp alerts acme/jira-mcp \
  --pagerduty-key=abc123def456
```

View current alert configuration:

```bash
laup mcp alerts acme/jira-mcp --show
```

```text
Alert configuration: acme/jira-mcp

Alert threshold:   3 consecutive failures
  Slack webhook:   https://hooks.slack.com/services/... (configured)
  Email:           oncall@acme.com, platform-team@acme.com (configured)
  PagerDuty:       not configured
  Web UI:          always active

Last alert:        never
```

Alert suppression is automatic: once an alert fires for a given server, subsequent failures do not produce additional alerts until the server recovers to `healthy` and fails again. This prevents alert fatigue during extended outages.

### 8.4 What LAUP Does in Each Health State

The following table summarizes LAUP's behavior and your recommended actions for each health state:

| State | Tool Configs | Alert Fired | Automatic Action | Recommended Response |
|---|---|---|---|---|
| `healthy` | Active, serving normally | No | None | None required |
| `degraded` | Active, serving normally | No | None | Monitor; investigate the server if degraded state persists more than a few minutes |
| `unreachable` | Active (server left in configs by default) | Yes | None unless `auto_deregister_after_failures` is set | Investigate the server. If it cannot be recovered promptly, consider `laup mcp deregister --tool=...` to remove it from specific tools while preserving the registration for other tools |

---

## 9. Importing from Existing Tool Configs

### 9.1 When to Use Import

If your team has already been configuring MCP servers manually across individual tool config files, the import command provides a migration path that does not require you to re-enter every existing registration from scratch. The `laup mcp import` command reads a tool's native MCP configuration, converts each entry to LAUP's canonical registration format, optionally moves inline credentials to Vault, and registers the servers in the MCP Registry.

Import is also the right starting point when you are onboarding to LAUP mid-project: run the import to bring your existing configuration into LAUP's catalog, then let LAUP take over ongoing management.

### 9.2 Importing from Claude Code

Read the MCP servers currently configured in Claude Code and register them in LAUP:

```bash
laup mcp import --from=claude-code
```

```text
Reading Claude Code MCP configuration from ~/.claude/settings.json...

Found 3 MCP server(s):

  1. db-inspector
     Command:  npx -y @acme/db-inspector-mcp
     WARNING: Inline credentials detected in env block:
       DB_PASSWORD = "s3cr3t"
     Move DB_PASSWORD to Vault? [y/N]: y
     Suggested Vault path: vault://secret/laup/mcp/db-inspector#db_password
     Confirm path (Enter to accept, or type new path):
     Writing to vault://secret/laup/mcp/db-inspector#db_password... done

  2. github-actions
     Command:  npx -y @modelcontextprotocol/server-github
     WARNING: Inline credentials detected in env block:
       GITHUB_TOKEN = "ghp_xxxxxxxxxxxxxxxxxxxx"
     Move GITHUB_TOKEN to Vault? [y/N]: y
     Suggested Vault path: vault://secret/laup/mcp/github-actions#token
     Confirm path (Enter to accept, or type new path):
     Writing to vault://secret/laup/mcp/github-actions#token... done

  3. filesystem
     Command:  npx -y @modelcontextprotocol/server-filesystem /home/alice/projects
     No credentials detected.

─────────────────────────────────────────────────────────────────────────────
Import summary:
  3 servers to import
  2 credentials to move to Vault
  Target scope for all imports [org/team/project]: team
  Team(s): platform-engineering

Proceed? [y/N]: y

  Registering db-inspector...     done → acme/db-inspector
  Registering github-actions...   done → acme/github-actions
  Registering filesystem...       done → acme/filesystem
  Moving credentials to Vault...  done
  Updating ~/.claude/settings.json to remove inline credentials...  done

  All 3 servers registered and propagated.
  Run 'laup mcp list' to verify.
```

After a successful import, LAUP updates the source tool's config file to mark the entries as LAUP-managed and removes the inline credential values. The `_laup` key in the settings file records which entries are now managed by LAUP so that subsequent syncs can correctly identify them.

### 9.3 Importing from Other Tools

The same import command works for all supported tools. The process is identical; only the file path differs:

```bash
# Import from Cursor (~/.cursor/mcp.json)
laup mcp import --from=cursor

# Import from Windsurf (~/.codeium/windsurf/mcp_config.json)
laup mcp import --from=windsurf

# Import from Gemini CLI (~/.gemini/settings.json)
laup mcp import --from=gemini-cli

# Import from OpenCode (~/.config/opencode/config.toml)
laup mcp import --from=opencode
```

### 9.4 De-Duplication Across Tools

A common scenario is that you have been configuring the same MCP server independently in multiple tools. Running successive imports from each tool would ordinarily create duplicate registrations. LAUP detects potential duplicates before creating a new registration.

De-duplication is based on command identity: two entries are considered potential duplicates if they share the same `command` and the same primary argument (for `npx`-style invocations, the package name; for direct binary invocations, the executable path). When a duplicate is detected, you are prompted to choose between three options:

```text
WARNING: Server 'db-inspector' in Cursor config appears to duplicate
an existing LAUP registration 'acme/db-inspector'
(same command: npx -y @acme/db-inspector-mcp).

Options:
  1. Skip this server (keep existing LAUP registration, do nothing)
  2. Merge: add 'cursor' to supported_tools of existing registration
  3. Import as a new separate registration

Choice [1/2/3]: 2

  Adding cursor to supported_tools for acme/db-inspector... done
  cursor will now receive propagation for acme/db-inspector
```

Option 2 (merge) is the correct choice in most cases. It adds the new tool to the `supported_tools` list of the existing canonical registration, so the server propagates to that tool going forward. The result is a single registration that covers all tools, with no duplicate registrations.

### 9.5 Credential Detection and Migration

The import command performs automatic credential detection on every `env` block it encounters. A field is flagged as a credential if:

- Its name matches common naming patterns: fields ending in `_TOKEN`, `_KEY`, `_PASSWORD`, `_SECRET`, `_CREDENTIAL`, `API_KEY`, `AUTH_TOKEN`, and similar suffixes.
- Its value matches known credential formats: GitHub personal access tokens (`ghp_*`, `github_pat_*`), npm tokens, and other provider-specific patterns.

When a credential is detected, the import command always offers to migrate it to Vault. You should accept this offer for any server that will be registered at `team` or `org` scope. Leaving credentials inline in the LAUP registration is technically permitted but produces a persistent warning in `laup mcp list` output and is flagged in security audits.

### 9.6 Preview Before Importing

Before committing to an import, use `--dry-run` to see exactly what would be imported without actually writing anything:

```bash
laup mcp import --from=claude-code --dry-run
```

```text
DRY RUN — no changes will be made

Would import 3 servers from Claude Code:

  1. db-inspector
     → Would register as: acme/db-inspector
     → Scope: team / platform-engineering
     → Credentials: DB_PASSWORD (would offer to move to Vault)

  2. github-actions
     → Would register as: acme/github-actions
     → Scope: team / platform-engineering
     → Credentials: GITHUB_TOKEN (would offer to move to Vault)

  3. filesystem
     → Would register as: acme/filesystem
     → Scope: team / platform-engineering
     → No credentials

Run without --dry-run to proceed with import.
```

The dry run output is also useful for scripting: pipe it to a file, review it, and proceed only when the list of servers and proposed credential paths match your expectations.

---

## 10. Deregistering an MCP Server

### 10.1 Removing a Server from All Tools

When a server is being decommissioned, migrated to a different registration, or should no longer be available to your team, deregister it:

```bash
laup mcp deregister acme/db-inspector
```

```text
Deregistering: acme/db-inspector (ACME Database Inspector)
This server will be removed from:
  - claude-code (47 machines)
  - cursor      (47 machines)
  - windsurf    (47 machines)

The deregistration will take effect in 5 minutes.
Cancel with: laup mcp deregister acme/db-inspector --cancel

Proceed? [y/N]: y

  Deregistration scheduled for 2026-02-25T15:05:00Z
  The server will remain active in all tool configs until that time.
  Audit log entry written.
```

A 5-minute grace period is enforced before deregistration takes effect. This window allows you to cancel if you deregistered by mistake — a common scenario when a server ID is typed incorrectly. During the grace period, the server continues functioning normally in all tool configs.

Cancel within the grace period:

```bash
laup mcp deregister acme/db-inspector --cancel

  Deregistration cancelled.
  Server acme/db-inspector remains active.
```

After the grace period expires, LAUP sends removal events to all tool adapters. Each adapter removes the server's entry from the tool's native config file within the standard 60-second propagation SLO.

### 10.2 Removing from a Specific Tool Only

To remove a server from a single tool while keeping it in all others:

```bash
laup mcp deregister acme/db-inspector --tool=cursor
```

```text
Removing acme/db-inspector from cursor only (47 machines).
This does NOT deregister the server from other tools.
The server remains active in: claude-code, windsurf

Proceed? [y/N]: y

  Removal from cursor scheduled for 2026-02-25T15:10:00Z (5-minute grace period)
  Cancel with: laup mcp deregister acme/db-inspector --tool=cursor --cancel
```

This is equivalent to removing `cursor` from the server's `supported_tools` list. The canonical registration record remains in the LAUP catalog, and the server continues propagating to all other configured tools.

### 10.3 Bypassing the Grace Period

For situations where immediate removal is required — for example, a security incident requiring rapid containment — the grace period can be bypassed with the `--now` flag:

```bash
laup mcp deregister acme/db-inspector --now
```

```text
WARNING: --now bypasses the 5-minute grace period. This cannot be undone.
The server will be removed from all tool configs immediately.

Are you sure? [y/N]: y

  Deregistration initiated immediately.
  Sending removal events to 3 tools on 47 machines...
  Done. 141/141 machines acknowledged removal.
  Audit log entry written.
```

Use `--now` only when the normal grace period is genuinely too slow for the situation. For credential compromise specifically, `laup mcp revoke-credential` (Section 5.6) is often more appropriate than full deregistration, as it removes the credential from tool configs without removing the server itself.

### 10.4 Audit Trail

All deregistrations — including the actor, timestamp, affected tools, and machines — are written to LAUP's immutable audit log. You can retrieve the deregistration record:

```bash
laup audit log --filter=mcp.server.deregistered --server=acme/db-inspector
```

```text
Audit Events: mcp.server.deregistered / acme/db-inspector

2026-02-25 15:05:00 UTC
  Event:   mcp.server.deregistered
  Server:  acme/db-inspector
  Actor:   alice@acme.com
  Reason:  Server decommissioned — migrated to acme/db-inspector-v2
  Tools:   claude-code, cursor, windsurf
  Machines removed: 141
  Previous version: 2.3.1
```

Audit log entries are retained for a minimum of 13 months. For compliance or security investigations, the full history of every registration, update, credential revocation, and deregistration is available in the audit log.

---

*DOC-307 end — for the underlying registry design and schema specification, see DOC-207. For Cedar policy syntax and advanced access control examples for MCP servers, see DOC-305.*
