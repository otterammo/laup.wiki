# DOC-301: Developer Setup & Contribution Guide

# LAUP — LLM Agent Unification Provider

| Field          | Value                                              |
|----------------|----------------------------------------------------|
| Document ID    | DOC-301                                            |
| Version        | 1.0.0                                              |
| Status         | Draft                                              |
| Date           | 2026-02-25                                         |
| Authors        | Platform Engineering Team                         |
| Audience       | Platform Engineers, Open Source Contributors       |
| Classification | Internal — Phase 3 Development                    |

---

## Table of Contents

1. [Overview](#1-overview)
2. [Prerequisites](#2-prerequisites)
3. [Repository Structure](#3-repository-structure)
4. [Local Environment Setup](#4-local-environment-setup)
5. [Running the Services](#5-running-the-services)
6. [Working with Mock Tool Adapters](#6-working-with-mock-tool-adapters)
7. [Development Workflow](#7-development-workflow)
8. [Adding a New Tool Adapter](#8-adding-a-new-tool-adapter)
9. [Debugging](#9-debugging)
10. [Code Style & Standards](#10-code-style--standards)

---

## 1. Overview

### 1.1 Purpose

This guide gets you from a bare machine to a fully running local LAUP development environment. It covers everything you need: installing the required tools, cloning and configuring the monorepo, standing up the infrastructure dependencies, running all services in development mode with hot-reload, and exercising the platform end-to-end with mock tool adapters. By following this guide in order you will have a working environment in under 30 minutes.

LAUP is the LLM Agent Unification Provider — a system that manages canonical AI agent configurations (instruction files, portable skills, MCP server registrations, permission policies) and synchronizes them across every registered AI coding tool in an organization. The platform consists of a fleet of backend services, a CLI tool, TypeScript and Python SDKs, a suite of per-tool adapters, and supporting infrastructure. All of these components live together in a single monorepo, which makes local development straightforward once the environment is set up.

### 1.2 Audience

This document is written for two groups:

**Platform engineers** at LAUP who are building or maintaining the platform's core services, adapters, CLI, or SDKs. You have a development machine and access to the private GitHub organization. Follow this guide end-to-end before writing your first line of code.

**Open source contributors** who want to contribute to the parts of LAUP that are open (the adapter layer, the SDKs, the CLI, and the documentation). You will need a GitHub account with a fork of the public repository. Differences between the internal and contributor workflows are called out inline.

### 1.3 What You Will Have at the End

After completing this guide you will have:

- All platform services running locally on fixed ports, with hot-reload on file change
- A local PostgreSQL database with migrations applied
- A local Redis instance for session and cache state
- A Vault dev server for secrets management
- All nine mock tool adapters running and ready to simulate config sync operations
- The `laup` CLI installed and pointed at your local environment
- VS Code configured with the recommended extensions for the codebase

---

## 2. Prerequisites

Install every tool in this section before proceeding. The version requirements are not suggestions — the monorepo's toolchain is pinned to specific minimum versions and will fail in ways that are difficult to diagnose if you use older releases.

### 2.1 Docker Desktop (or Podman) 4.x+

Docker Desktop is used to run PostgreSQL, Redis, and the Vault dev server locally via Docker Compose. Any 4.x release works. The Compose plugin must be available as `docker compose` (v2 syntax, not the legacy `docker-compose` v1).

Download Docker Desktop from https://www.docker.com/products/docker-desktop/. After installing, verify:

```sh
docker --version
# Docker version 4.x.x, build ...

docker compose version
# Docker Compose version v2.x.x
```

If you prefer Podman, install Podman Desktop 1.x+ with the `podman-compose` plugin. The Compose files in this repo are compatible with both. Substitute `podman compose` for `docker compose` throughout this guide.

### 2.2 Node.js 22 (LTS) and npm 10+

LAUP's API and most of its backend services are written in TypeScript running on Node.js. The monorepo uses npm workspaces to manage packages. You must use Node.js 22 LTS — do not use an older LTS or any odd-numbered (development) release.

We recommend using `nvm` to manage Node versions:

```sh
# Install nvm if you don't have it
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash

# Install and activate Node 22 LTS
nvm install 22
nvm use 22
nvm alias default 22
```

Verify:

```sh
node --version
# v22.x.x

npm --version
# 10.x.x
```

### 2.3 Python 3.12+ and Poetry

The Python SDK (`/packages/sdk-python`) is managed with Poetry. You need Python 3.12 or newer and Poetry 1.8+.

```sh
# On macOS with Homebrew:
brew install python@3.12

# Install Poetry
curl -sSL https://install.python-poetry.org | python3 -
```

Add Poetry to your shell's PATH as directed by the installer output (typically `~/.local/bin`). Then verify:

```sh
python3 --version
# Python 3.12.x

poetry --version
# Poetry (version 1.8.x)
```

### 2.4 Go 1.22+

The `laup` CLI tool (`/packages/cli`) is written in Go. Install Go 1.22 or newer from https://go.dev/dl/.

```sh
go version
# go version go1.22.x darwin/arm64
```

Make sure `$GOPATH/bin` (typically `~/go/bin`) is on your `PATH`. The CLI build process places the compiled binary there.

### 2.5 Git 2.40+

```sh
git --version
# git version 2.40.x
```

On macOS, Git 2.40+ ships with the Xcode Command Line Tools (`xcode-select --install`). On Linux, use your distribution's package manager and verify the version afterward.

### 2.6 Vault CLI (for the Vault Dev Server)

The local environment uses HashiCorp Vault's development mode as the secrets backend. The Vault dev server runs as a Docker container (started by Docker Compose), but the Vault CLI is useful for inspecting secrets during development.

```sh
# On macOS with Homebrew:
brew tap hashicorp/tap
brew install hashicorp/tap/vault

vault version
# Vault v1.x.x
```

You do not strictly need the CLI to run the environment — the dev server container is fully managed by Docker Compose — but several debugging workflows reference the CLI.

### 2.7 GitHub Account with Repository Access

**Internal engineers** need to be added to the `laup-platform` GitHub organization by your engineering lead. Once added, you will have access to the private `laup-platform/laup` repository.

**Open source contributors** should fork the public `laup-platform/laup` repository to your personal GitHub account and clone your fork. Pull request instructions in Section 7 apply to both internal and external contributors, with the distinction that external contributors target their fork's branch before opening a PR to `laup-platform/laup`.

Configure your Git identity and SSH key before cloning:

```sh
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

# Generate an SSH key if you don't already have one
ssh-keygen -t ed25519 -C "you@example.com"
# Add the public key to your GitHub account at https://github.com/settings/keys
```

### 2.8 Optional: VS Code with Recommended Extensions

The monorepo ships a `.vscode/extensions.json` file that VS Code will offer to install automatically when you open the workspace. We strongly recommend accepting those suggestions. The recommended extensions at the time of writing are:

| Extension                        | Purpose                                          |
|----------------------------------|--------------------------------------------------|
| `dbaeumer.vscode-eslint`         | ESLint integration with inline error reporting   |
| `esbenp.prettier-vscode`         | Prettier formatting on save                      |
| `ms-vscode.vscode-typescript-next` | Latest TypeScript language service             |
| `golang.go`                      | Go language support, debugging, test runner      |
| `ms-python.python`               | Python language support for the SDK              |
| `ms-python.black-formatter`      | Black formatter for Python                       |
| `redhat.vscode-yaml`             | YAML schema validation (Kubernetes, Docker Compose) |
| `42crunch.vscode-openapi`        | OpenAPI spec editing and validation              |
| `eamodio.gitlens`                | Enhanced Git history and blame annotations       |
| `ms-azuretools.vscode-docker`    | Docker Compose and container management          |

The `.vscode/launch.json` file in the repo also contains pre-configured debug launch configurations for every service, which are covered in Section 9.

---

## 3. Repository Structure

LAUP uses a monorepo layout. All packages, services, infrastructure code, and documentation live under a single repository root. Understanding the layout before you start will save you significant time when navigating the codebase.

```text
laup/
├── packages/
│   ├── api/                   # LAUP REST API gateway (Node.js/TypeScript)
│   ├── config-sync/           # Config Sync Engine (Node.js/TypeScript)
│   ├── skill-registry/        # Skill Registry Service (Node.js/TypeScript)
│   ├── memory-store/          # Memory/Context Store (Node.js/TypeScript)
│   ├── policy-engine/         # Policy Evaluation Engine — Cedar (Node.js/TypeScript)
│   ├── orchestration-bus/     # Agent Orchestration Bus (Node.js/TypeScript)
│   ├── mcp-registry/          # MCP Registry Service (Node.js/TypeScript)
│   ├── cost-aggregator/       # Cost Aggregator Service (Node.js/TypeScript)
│   ├── adapters/              # Tool adapter implementations (one directory per tool)
│   │   ├── _template/         # Adapter template — copy this to create a new adapter
│   │   ├── claude-code/
│   │   ├── cursor/
│   │   ├── windsurf/
│   │   ├── gemini-cli/
│   │   ├── github-copilot/
│   │   ├── opencode/
│   │   ├── aider/
│   │   ├── continue-dev/
│   │   └── devin/
│   ├── cli/                   # `laup` CLI tool (Go)
│   ├── sdk-typescript/        # TypeScript SDK
│   └── sdk-python/            # Python SDK (Poetry-managed)
├── infra/
│   ├── docker/                # Dockerfiles for all services
│   ├── compose/               # Docker Compose files
│   │   ├── docker-compose.yml            # Base compose file (all services)
│   │   └── docker-compose.infra.yml      # Infrastructure only (Postgres, Redis, Vault)
│   ├── k8s/                   # Kubernetes manifests
│   └── terraform/             # Terraform for cloud provisioning
├── docs/
│   ├── laup/
│   │   ├── phase-1-requirements/
│   │   ├── phase-2-architecture/
│   │   ├── phase-3-development/   ← you are here
│   │   ├── phase-4-operations/
│   │   └── phase-5-governance/
│   └── adr/                   # Architectural Decision Records
├── test/
│   └── integration/           # Integration tests (cross-service)
├── scripts/                   # Developer utility scripts
├── .env.example               # Template for local environment variables
├── .eslintrc.json             # Root ESLint configuration (extends into packages)
├── .prettierrc                # Prettier formatting rules
├── package.json               # Root workspace manifest
├── tsconfig.base.json         # Base TypeScript configuration
└── turbo.json                 # Turborepo build graph configuration
```

### 3.1 Package Details

**`/packages/api`** is the external-facing REST API gateway. It handles OAuth 2.0 token validation, request routing to backend services over gRPC, rate limiting, and OpenAPI response shaping. Every external API call enters through this service. It does not own any data; it is a thin routing and auth layer over the backend services.

**`/packages/config-sync`** is the Config Sync Engine. It owns the canonical instruction store (backed by PostgreSQL), runs the rendering pipeline that transforms canonical instruction documents to per-tool native formats, and dispatches rendered outputs to tool adapter local agents over WebSocket and SSE connections. The scope-hierarchy merge algorithm (org → team → project) lives here.

**`/packages/skill-registry`** manages portable skill definitions — their authoring, versioning, marketplace catalog (with full-text and semantic search), and distribution to tool adapters. It exposes a REST API for skill publish, install, search, and deprecation operations.

**`/packages/memory-store`** is the cross-tool memory and context layer. It provides both semantic search (via pgvector) and exact key-value lookup (via Redis), exposes Mem0-compatible and Zep-compatible API surfaces, and manages session-, project-, and org-scoped memory entries with automatic extraction and time-decay scoring.

**`/packages/policy-engine`** wraps the Cedar policy engine (integrated as a native library, not a network service) and exposes a synchronous policy evaluation API. It manages the policy rule cache, implements fail-closed behavior on cache staleness, and exposes the emergency kill-switch API. Every tool adapter calls this service before executing any governed action.

**`/packages/orchestration-bus`** is the internal event backbone. It manages Agent Handoff Packet (AHP) routing between tool adapters, distributes internal platform events (instruction sync notifications, policy cache invalidations, skill install/uninstall, budget alerts), and exposes an outbound webhook interface for external event consumers. Backed by NATS JetStream in the local development environment (Kafka in production).

**`/packages/mcp-registry`** maintains the single-registration MCP server catalog. It stores server metadata and opaque credential references (never credential values), propagates registration changes to all registered tool adapters via the Orchestration Bus, and runs periodic health checks against registered servers.

**`/packages/cost-aggregator`** ingests LLM usage events from tool adapters, attributes them to organization/team/project/developer dimensions, enforces budget limits, and exposes a cost dashboard REST API consumed by the Admin Web UI and the CLI.

**`/packages/adapters`** contains one subdirectory per supported AI coding tool, plus a `_template` directory for authoring new adapters. Each adapter directory is a self-contained Node.js package that implements the standard `AdapterInterface`. The adapter's mock implementation lives alongside the real implementation in a `mock/` subdirectory.

**`/packages/cli`** is the `laup` command-line tool, written in Go. It provides commands for managing instructions (`laup config set`, `laup config status`), skills (`laup skill publish`, `laup skill install`), adapters (`laup adapter list`, `laup adapter status`), and more. It communicates with the local API server over REST.

**`/packages/sdk-typescript`** is the TypeScript SDK for programmatic interaction with LAUP. It is published to npm under `@laup/sdk`. The SDK is built as an npm workspace package and is automatically linked to the API package during local development.

**`/packages/sdk-python`** is the Python SDK managed with Poetry. It is published to PyPI as `laup-sdk`. Its virtual environment is managed independently from the npm workspace.

**`/infra`** contains all infrastructure-as-code artifacts. `/infra/compose` is what you will use every day during local development. `/infra/k8s` and `/infra/terraform` are used for staging and production deployments and are outside the scope of this guide.

---

## 4. Local Environment Setup

This section walks you through setting up a running local environment from scratch. Follow the steps in order. Each step shows the expected output so you can verify your progress.

### 4.1 Clone the Repository

```sh
git clone git@github.com:laup-platform/laup.git
cd laup
```

Open source contributors should clone their fork instead:

```sh
git clone git@github.com:<your-username>/laup.git
cd laup

# Add the upstream remote so you can pull future changes
git remote add upstream git@github.com:laup-platform/laup.git
```

Expected output after cloning:

```text
Cloning into 'laup'...
remote: Enumerating objects: 14382, done.
remote: Counting objects: 100% (14382/14382), done.
remote: Compressing objects: 100% (4821/4821), done.
Receiving objects: 100% (14382/14382), 28.47 MiB | 22.3 MiB/s, done.
Resolving deltas: 100% (9104/9104), done.
```

### 4.2 Configure Your Local Environment

The repository ships an `.env.example` file that documents every environment variable the platform uses. Copy it to `.env.local` and open it in your editor.

```sh
cp .env.example .env.local
```

The `.env.local` file is in `.gitignore` and will never be committed. Edit it now — the values you need to change for a basic local setup are marked with `# REQUIRED: set for local dev`. The most important ones are:

```sh
# .env.local (excerpt — only required changes shown)

# Database
DATABASE_URL=postgresql://laup:laup@localhost:5432/laup_dev

# Redis
REDIS_URL=redis://localhost:6379

# Vault dev server (the dev server uses a static root token for local dev)
VAULT_ADDR=http://localhost:8200
VAULT_TOKEN=dev-root-token

# Service authentication — generate a random secret for local dev
JWT_SECRET=your-local-dev-jwt-secret-minimum-32-characters

# Node environment
NODE_ENV=development
LOG_LEVEL=debug

# Service ports (defaults match docker-compose.yml — only change if you have conflicts)
API_PORT=3000
SKILL_REGISTRY_PORT=3001
MEMORY_STORE_PORT=3002
POLICY_ENGINE_PORT=3003
ORCHESTRATION_BUS_PORT=3004
MCP_REGISTRY_PORT=3005
COST_AGGREGATOR_PORT=3006
ADMIN_UI_PORT=8080
```

You do not need real API keys for any AI provider to run the local development environment. Mock adapters simulate all tool interactions without making real API calls. Leave any provider API key fields blank for now.

### 4.3 Start Infrastructure Dependencies

The infrastructure compose file starts PostgreSQL, Redis, and the Vault dev server. These are the only external dependencies the LAUP services need to run.

```sh
docker compose -f infra/compose/docker-compose.infra.yml up -d
```

Expected output:

```text
[+] Running 4/4
 ✔ Network laup_default          Created                                    0.1s
 ✔ Container laup-postgres-1     Started                                    0.8s
 ✔ Container laup-redis-1        Started                                    0.7s
 ✔ Container laup-vault-1        Started                                    0.9s
```

Verify the containers are healthy:

```sh
docker compose -f infra/compose/docker-compose.infra.yml ps
```

```text
NAME                SERVICE    STATUS              PORTS
laup-postgres-1     postgres   running (healthy)   0.0.0.0:5432->5432/tcp
laup-redis-1        redis      running (healthy)   0.0.0.0:6379->6379/tcp
laup-vault-1        vault      running (healthy)   0.0.0.0:8200->8200/tcp
```

If any container shows `starting` rather than `healthy` after about 30 seconds, run `docker compose -f infra/compose/docker-compose.infra.yml logs <service>` to inspect the logs. Common causes are port conflicts (see the Troubleshooting section below) or Docker Desktop not fully started.

### 4.4 Install Node.js Dependencies

The monorepo uses npm workspaces. Installing from the root installs all package dependencies across every workspace package in a single command.

```sh
npm install
```

This will take 60–90 seconds on first run as npm downloads and links all workspace dependencies. Expected output ends with something like:

```text
added 2847 packages, and audited 2848 packages in 1m 12s

287 packages are looking for funding
  run `npm fund` for details

found 0 vulnerabilities
```

The `node_modules` directory at the root contains all shared dependencies. Each workspace package's `node_modules` is symlinked to the shared store. You should never need to run `npm install` in a subdirectory.

### 4.5 Install the CLI Tool

Build and install the `laup` CLI binary from the Go source:

```sh
cd packages/cli && go install ./cmd/laup && cd ../..
```

This places the `laup` binary in `$GOPATH/bin`. Verify:

```sh
laup --version
# laup version 0.1.0-dev
```

Point the CLI at your local environment:

```sh
laup config set-endpoint http://localhost:3000
# Endpoint set to http://localhost:3000
```

### 4.6 Run Database Migrations

With the database running and dependencies installed, apply all pending database migrations:

```sh
npm run db:migrate
```

Expected output:

```text
> laup-workspace@0.1.0 db:migrate
> tsx scripts/migrate.ts

Connecting to postgresql://laup:laup@localhost:5432/laup_dev...
Connected.

Applying migration 0001_initial_schema.sql... done
Applying migration 0002_canonical_instructions.sql... done
Applying migration 0003_skill_catalog.sql... done
Applying migration 0004_memory_entries.sql... done
Applying migration 0005_policy_rules.sql... done
Applying migration 0006_mcp_registrations.sql... done
Applying migration 0007_cost_events.sql... done
Applying migration 0008_audit_log.sql... done
Applying migration 0009_adapter_registry.sql... done

All migrations applied. Database is up to date.
```

If the migration script fails with a connection error, confirm that the PostgreSQL container is healthy before retrying.

### 4.7 Start All Services

```sh
npm run dev
```

This command uses Turborepo to start all services in parallel in watch mode. Each service restarts automatically when its source files change.

The console output is multiplexed from all services, with each service prefixed by its name. On first start you should see startup messages from each service over the course of about 10–15 seconds:

```text
api              | [2026-02-25T10:00:01Z] INFO  Applying OpenAPI spec from spec/openapi.yaml
api              | [2026-02-25T10:00:01Z] INFO  Identity & Auth middleware initialized
api              | [2026-02-25T10:00:02Z] INFO  LAUP API listening on port 3000
config-sync      | [2026-02-25T10:00:02Z] INFO  Canonical instruction store initialized (postgres)
config-sync      | [2026-02-25T10:00:02Z] INFO  Rendering pipeline initialized with 9 adapter renderers
config-sync      | [2026-02-25T10:00:02Z] INFO  Config Sync Engine ready
skill-registry   | [2026-02-25T10:00:02Z] INFO  Skill catalog connected (11 skills loaded from catalog)
skill-registry   | [2026-02-25T10:00:03Z] INFO  Skill Registry listening on port 3001
memory-store     | [2026-02-25T10:00:02Z] INFO  pgvector extension detected, semantic search enabled
memory-store     | [2026-02-25T10:00:03Z] INFO  Memory Store listening on port 3002
policy-engine    | [2026-02-25T10:00:02Z] INFO  Cedar policy engine initialized
policy-engine    | [2026-02-25T10:00:02Z] INFO  Policy rule set loaded (3 org-default rules)
policy-engine    | [2026-02-25T10:00:03Z] INFO  Policy Engine listening on port 3003
orch-bus         | [2026-02-25T10:00:03Z] INFO  NATS JetStream connected
orch-bus         | [2026-02-25T10:00:03Z] INFO  Orchestration Bus listening on port 3004
mcp-registry     | [2026-02-25T10:00:03Z] INFO  MCP Registry listening on port 3005
cost-aggregator  | [2026-02-25T10:00:03Z] INFO  Cost Aggregator listening on port 3006
admin-ui         | [2026-02-25T10:00:04Z] INFO  Admin UI (Next.js dev server) listening on port 8080
```

### 4.8 Verify the Setup

Once all services report they are listening, verify the API is healthy:

```sh
curl http://localhost:3000/health
```

Expected response:

```json
{
  "status": "healthy",
  "version": "0.1.0-dev",
  "timestamp": "2026-02-25T10:00:15.342Z",
  "services": {
    "config-sync": "healthy",
    "skill-registry": "healthy",
    "memory-store": "healthy",
    "policy-engine": "healthy",
    "orchestration-bus": "healthy",
    "mcp-registry": "healthy",
    "cost-aggregator": "healthy"
  },
  "infrastructure": {
    "postgres": "healthy",
    "redis": "healthy",
    "vault": "healthy"
  }
}
```

All services and infrastructure entries should show `"healthy"`. If any service shows `"degraded"` or `"unhealthy"`, check its logs with `npm run logs -- --filter=<service-name>`.

### 4.9 Troubleshooting Common Setup Failures

**Port conflict: `EADDRINUSE` or `address already in use`**

One or more of the ports used by LAUP (3000–3006, 8080, 5432, 6379, 8200) is in use by another process on your machine. Find the conflicting process:

```sh
# On macOS / Linux
lsof -i :<port>
# Example:
lsof -i :3000
```

Either stop the conflicting process or override the LAUP service port in `.env.local` (every service port has an environment variable — see `.env.example`).

**Docker not running**

If `docker compose` fails with `Cannot connect to the Docker daemon`:

- On macOS: open Docker Desktop from the Applications menu and wait for the whale icon in the menu bar to stop animating before retrying.
- On Linux: start the Docker daemon with `sudo systemctl start docker`.

**PostgreSQL migration fails with `role "laup" does not exist`**

The PostgreSQL container creates the `laup` user and `laup_dev` database on first start using the environment variables in the compose file. If the migration fails immediately with a role error, the container may still be initializing. Wait 10 seconds and retry. If the error persists, verify the container is healthy: `docker compose -f infra/compose/docker-compose.infra.yml ps`.

**`npm install` fails with peer dependency errors**

Make sure you are on Node.js 22 LTS exactly (`node --version`). If you have multiple Node versions via `nvm`, run `nvm use 22` in your shell before retrying.

**`go install` fails with `command not found: go`**

Go is not on your `PATH`. Add the Go binary directory to your shell profile:

```sh
# For macOS/Linux (add to ~/.zshrc or ~/.bashrc)
export PATH=$PATH:/usr/local/go/bin
export PATH=$PATH:$(go env GOPATH)/bin
```

Reload your shell profile and retry.

**Vault dev server returns `403 permission denied`**

The Vault dev server uses a static root token of `dev-root-token`. Confirm your `.env.local` has `VAULT_TOKEN=dev-root-token` and `VAULT_ADDR=http://localhost:8200`.

---

## 5. Running the Services

`npm run dev` starts all services simultaneously. Here is what each service does and where it listens.

### 5.1 Service Port Map

| Service               | Port | Description                                                    |
|-----------------------|------|----------------------------------------------------------------|
| API Gateway           | 3000 | The single external-facing entry point for all REST API calls  |
| Skill Registry        | 3001 | Skill lifecycle management — publish, install, search          |
| Memory Store          | 3002 | Cross-tool memory and context — semantic + key-value queries   |
| Policy Engine         | 3003 | Cedar policy evaluation, kill-switch management                |
| Orchestration Bus     | 3004 | Event routing, AHP delivery, WebSocket hub for adapters        |
| MCP Registry          | 3005 | MCP server catalog management and propagation                  |
| Cost Aggregator       | 3006 | Usage ingestion, budget enforcement, cost dashboard API        |
| Admin Web UI          | 8080 | Browser-based admin console (Next.js)                          |

The Config Sync Engine does not expose its own HTTP port — it is an internal worker process that communicates with the API Gateway over gRPC (on a local Unix socket in development) and pushes to tool adapters via the Orchestration Bus WebSocket hub.

### 5.2 Interacting with the Running Services

The API at port 3000 is the only port you should call directly from external tools (the CLI, the SDK, `curl`, Postman, etc.). It validates authentication and routes requests to the appropriate backend service.

In local development, the API accepts unauthenticated requests and automatically resolves to a default local developer identity. This is controlled by the `AUTH_BYPASS_LOCAL=true` setting in `.env.example`, which is pre-set for you. Do not enable this setting in any environment other than local development.

You can browse the live OpenAPI documentation for the API at:

```text
http://localhost:3000/docs
```

The Admin Web UI at port 8080 provides a browser-based view of all platform state: canonical instruction documents, installed skills, registered MCP servers, policy rules, memory entries, and cost/usage data. It is useful for inspecting state during development.

### 5.3 Individual Service Commands

You can start a single service instead of all services if you are working on a specific component:

```sh
# Start only the API gateway
npm run dev --workspace=packages/api

# Start only the Config Sync Engine
npm run dev --workspace=packages/config-sync

# Start only the Skill Registry
npm run dev --workspace=packages/skill-registry
```

When running a single service this way, the other services it depends on must already be running. For most day-to-day work, running `npm run dev` at the root is the simplest approach.

### 5.4 Log Output

By default, `npm run dev` shows all service logs in the terminal with service-name prefixes. To follow a single service's logs without the noise from the others:

```sh
npm run dev 2>&1 | grep "^config-sync"
```

Or, if you prefer tmux or multiple terminal windows, you can start services individually as described in Section 5.3 and get clean single-service log output.

Log verbosity is controlled by the `LOG_LEVEL` environment variable in `.env.local`. The default for local development is `debug`, which includes detailed trace-level logging of routing decisions, sync operations, and policy evaluations. Set `LOG_LEVEL=info` to reduce noise once you are past initial setup.

---

## 6. Working with Mock Tool Adapters

### 6.1 What the Mock Adapters Provide

Real tool adapters require the actual AI tools to be installed and configured on your machine. The mock adapters simulate every adapter operation — instruction rendering, file delivery, skill rendering, MCP config generation, policy action interception, and AHP packaging/reception — without requiring any actual tool to be present. They write rendered outputs to a local temporary directory (`/tmp/laup-mock-adapters/`) instead of to the tool's real configuration location.

All nine supported tools have mock adapters:

- `claude-code-mock`
- `cursor-mock`
- `windsurf-mock`
- `gemini-cli-mock`
- `github-copilot-mock`
- `opencode-mock`
- `aider-mock`
- `continue-dev-mock`
- `devin-mock`

Mock adapters are full implementations of `AdapterInterface`. They include deliberate failure injection capabilities for testing error paths: you can configure a mock adapter to simulate network disconnection, render failures, or graceful degradation mode.

### 6.2 Starting the Mock Adapters

With all services running (`npm run dev`), start all mock adapters in a new terminal:

```sh
npm run adapters:mock
```

Expected output:

```text
[mock:claude-code]   Adapter registered. Simulating write to /tmp/laup-mock-adapters/claude-code/
[mock:cursor]        Adapter registered. Simulating write to /tmp/laup-mock-adapters/cursor/
[mock:windsurf]      Adapter registered. Simulating write to /tmp/laup-mock-adapters/windsurf/
[mock:gemini-cli]    Adapter registered. Simulating write to /tmp/laup-mock-adapters/gemini-cli/
[mock:github-copilot] Adapter registered. Simulating write to /tmp/laup-mock-adapters/github-copilot/
[mock:opencode]      Adapter registered. Simulating write to /tmp/laup-mock-adapters/opencode/
[mock:aider]         Adapter registered. Simulating write to /tmp/laup-mock-adapters/aider/
[mock:continue-dev]  Adapter registered. Simulating write to /tmp/laup-mock-adapters/continue-dev/
[mock:devin]         Adapter registered. Simulating write to /tmp/laup-mock-adapters/devin/

All 9 mock adapters connected and listening.
```

### 6.3 Verifying a Config Sync Operation End-to-End

With services and mock adapters running, test the full instruction synchronization flow using the CLI:

```sh
# Set a canonical instruction that should propagate to all tools
laup config set "Use TypeScript strict mode" \
  --scope=project \
  --project=local-dev-project

# Expected:
# Instruction set: "Use TypeScript strict mode"
# Scope: project/local-dev-project
# Propagation: queued to 9 adapters
```

Check the sync status:

```sh
laup config status --project=local-dev-project
```

Expected output after a few seconds:

```text
Canonical instruction status for project: local-dev-project
Version: 1 (set 3s ago by dev@local)

Propagation status:
  claude-code     ✓  Delivered  (version 1, 1.2s ago)
  cursor          ✓  Delivered  (version 1, 1.3s ago)
  windsurf        ✓  Delivered  (version 1, 1.4s ago)
  gemini-cli      ✓  Delivered  (version 1, 1.5s ago)
  github-copilot  ✓  Delivered  (version 1, 1.6s ago)
  opencode        ✓  Delivered  (version 1, 1.2s ago)
  aider           ✓  Delivered  (version 1, 1.3s ago)
  continue-dev    ✓  Delivered  (version 1, 1.4s ago)
  devin           ✓  Delivered  (version 1, 1.5s ago)
```

Inspect the rendered output that the mock adapters "delivered" (written to local temp files):

```sh
# See what the Claude Code adapter rendered
cat /tmp/laup-mock-adapters/claude-code/CLAUDE.md

# See what the Aider adapter rendered (Aider uses .aider.conf.yml)
cat /tmp/laup-mock-adapters/aider/.aider.conf.yml

# See what the Cursor adapter rendered (Cursor uses .cursorrules)
cat /tmp/laup-mock-adapters/cursor/.cursorrules
```

Each adapter renders the same canonical instruction into its tool's native format. This is the primary mechanism you will use when developing or testing a new adapter.

### 6.4 Simulating Adapter Failures

To test the graceful degradation path, you can instruct a mock adapter to disconnect:

```sh
# Disconnect the claude-code mock adapter (simulates developer machine going offline)
npm run adapters:mock -- --disconnect=claude-code

# Set another instruction — claude-code should show "Pending (offline)"
laup config set "Prefer async/await over Promise chains" --project=local-dev-project
laup config status --project=local-dev-project

# Reconnect the adapter — it should catch up automatically
npm run adapters:mock -- --reconnect=claude-code
laup config status --project=local-dev-project
# claude-code should now show "Delivered" for version 2
```

---

## 7. Development Workflow

### 7.1 Branching Strategy

All work happens on feature branches created from `main`. The branch naming convention uses a prefix that describes the type of change:

| Prefix    | When to use                                                         |
|-----------|---------------------------------------------------------------------|
| `feat/`   | A new feature or capability (new adapter, new API endpoint, etc.)  |
| `fix/`    | A bug fix                                                           |
| `docs/`   | Documentation-only changes                                          |
| `chore/`  | Dependency updates, build tooling, CI configuration changes         |
| `refactor/` | Code restructuring with no behavior change                        |
| `test/`   | Adding or improving tests with no production code change            |

Branch names should be lowercase, hyphenated, and descriptive. Include a short issue reference if one exists:

```sh
# Good examples
git checkout -b feat/opencode-adapter
git checkout -b fix/config-sync-race-condition
git checkout -b docs/adapter-contribution-guide
git checkout -b chore/upgrade-cedar-library-2.1

# Avoid
git checkout -b my-branch
git checkout -b new-feature
git checkout -b fix
```

### 7.2 Required Checks Before Submitting a PR

Every pull request must pass the following checks. Run them locally before pushing to avoid waiting for CI to catch issues:

**Linting**

```sh
npm run lint
```

This runs ESLint across all TypeScript packages and `golangci-lint` for the CLI. Fix all errors before proceeding. Warnings are allowed but should be minimized; the CI step fails on errors only.

**Type checking**

```sh
npm run type-check
```

This runs `tsc --noEmit` for all TypeScript packages in strict mode. All types must resolve without errors. Pay particular attention to `unknown` versus `any` — the codebase bans `any` in new code (see Section 10).

**Tests**

```sh
npm run test
```

This runs the full unit test suite for all packages. Individual package tests can be run with:

```sh
npm run test --workspace=packages/config-sync
npm run test --workspace=packages/adapters/claude-code
```

**Coverage**

Coverage is enforced at 80% minimum for new code. The test runner will report coverage after running tests; CI will fail if coverage for changed files drops below 80%. If you find it genuinely impossible to cover a code path (hardware-specific code, OS-level error paths, etc.), you may add a `/* c8 ignore next */` comment, but this requires a comment in the PR description explaining why.

**All checks together**

```sh
npm run ci
```

This is exactly what CI runs: `lint`, `type-check`, `test`, and a coverage summary in one command. Run this before every push.

### 7.3 Commit Messages

LAUP uses Conventional Commits format. Every commit message must follow this structure:

```text
<type>(<scope>): <short summary>

[optional body]

[optional footer(s)]
```

The `type` must be one of: `feat`, `fix`, `docs`, `chore`, `refactor`, `test`, `perf`, `ci`, `style`.

The `scope` is the package or component affected: `api`, `config-sync`, `skill-registry`, `memory-store`, `policy-engine`, `orch-bus`, `mcp-registry`, `cost-aggregator`, `adapters`, `cli`, `sdk-ts`, `sdk-py`, or `infra`.

Examples:

```text
feat(adapters): add OpenCode adapter implementation

Implements all 9 AdapterInterface methods for the OpenCode tool.
Includes render_instructions (writes to opencode.md), render_mcp_config
(writes to opencode.json mcpServers block), and all delivery methods.

Closes #142
```

```text
fix(config-sync): prevent duplicate propagation on reconnect

When an adapter reconnected after an offline period, the catch-up sync
was triggering a full re-propagation to all adapters instead of only
the reconnecting one. Fixed by scoping the catch-up dispatch to the
reconnecting adapter's session ID.

Closes #188
```

```text
chore(deps): upgrade @cedar-policy/cedar-wasm to 2.1.0
```

Commits that do not follow this format will be rejected by the commit-msg hook (`commitlint`). The hook is installed automatically when you run `npm install`.

### 7.4 Pull Request Process

1. Push your branch and open a PR against `main` on GitHub.
2. Fill in the PR template. The template asks for a description, a testing summary, any relevant issue links, and a checklist confirming you have run lint, type-check, and tests.
3. Request reviews from the owners of the components you modified. The `CODEOWNERS` file maps package directories to their primary reviewers. GitHub will auto-suggest reviewers based on the files changed.
4. CI runs automatically on push. All checks must pass before the PR can be merged.
5. At least one approving review from a component owner is required. For changes to the Policy Engine, a second approval from the security-eng team is required.
6. PRs are merged with "Squash and merge" to keep the `main` branch history clean. The squash commit message is the PR title (which must follow Conventional Commits format).

---

## 8. Adding a New Tool Adapter

Adding support for a new AI coding tool is the most common contribution to LAUP. The platform is designed so that a new adapter can be written and registered without touching any core service code (Architecture Principle 6). This section walks through the process.

For the complete reference guide including the full `AdapterInterface` specification, all rendering format details, and a comprehensive testing checklist, see DOC-302 (Tool Adapter Contribution Guide).

### 8.1 Copy the Adapter Template

Every adapter is a self-contained Node.js/TypeScript package. The `_template` directory contains a complete stub with all required files and placeholder implementations:

```sh
cp -r packages/adapters/_template packages/adapters/my-new-tool
cd packages/adapters/my-new-tool
```

Rename the package in `package.json`:

```json
{
  "name": "@laup/adapter-my-new-tool",
  "version": "0.1.0",
  "description": "LAUP adapter for My New Tool"
}
```

### 8.2 Implement the Five Core Interface Methods

Open `src/adapter.ts`. The template provides a class that implements `AdapterInterface` with `throw new NotImplementedError()` stubs for every method. Implement each method for your tool.

The five methods that carry the most implementation work are:

**`renderInstructions(canonicalDoc: CanonicalDocument): Promise<NativeOutput>`**

Transform the canonical instruction document into whatever format your tool expects. For example, the Claude Code adapter renders to a Markdown file with specific section headers (`# Instructions`, `## Behavior`, etc.). The Aider adapter renders to a YAML configuration block. Consult your tool's documentation for its instruction file format.

```typescript
async renderInstructions(canonicalDoc: CanonicalDocument): Promise<NativeOutput> {
  const rendered = this.renderer.toMarkdown(canonicalDoc);
  return {
    format: 'markdown',
    content: rendered,
    targetPath: path.join(this.config.toolConfigDir, 'my-tool-instructions.md'),
  };
}
```

**`deliverInstructions(output: NativeOutput, context: DeliveryContext): Promise<DeliveryResult>`**

Write the rendered output to the tool's expected location. For file-based tools this means writing to disk. For IDE extension-based tools this may mean calling an extension API. The delivery context includes the resolved path to the tool's configuration directory.

```typescript
async deliverInstructions(output: NativeOutput, context: DeliveryContext): Promise<DeliveryResult> {
  await fs.writeFile(output.targetPath, output.content, 'utf-8');
  return { success: true, deliveredAt: new Date(), version: context.version };
}
```

**`renderSkill(skill: PortableSkill): Promise<NativeSkillOutput>`**

Compile a portable skill definition into the format your tool uses for slash commands or skill invocations. Check your tool's developer documentation for how it discovers and parses skill/command definitions.

**`renderMcpConfig(registrations: McpRegistration[]): Promise<NativeMcpConfig>`**

Transform the list of MCP server registrations into whatever format your tool uses to configure MCP connections. For example, Claude Code uses a `mcpServers` JSON block in `~/.claude/claude.json`; the Cursor adapter populates a similar structure in Cursor's settings JSON.

**`packageAhp(session: SessionContext): Promise<AgentHandoffPacket>`**

Produce a tool-neutral Agent Handoff Packet from the current session state. The packet schema is defined in `@laup/core/ahp`. Populate as much context as your tool exposes: conversation summary, referenced files, in-progress changes, active skills.

The remaining four methods (`deliverSkill`, `deliverMcpConfig`, `interceptAction`, `receiveAhp`, `cacheState`) follow the same pattern. The template includes inline JSDoc comments explaining the contract for each.

### 8.3 Register the Adapter

Add your adapter to the adapter registry so the platform knows it exists:

```sh
# Open the adapter registry configuration
packages/api/src/adapters/registry.ts
```

Add an entry for your adapter:

```typescript
import { MyNewToolAdapter } from '@laup/adapter-my-new-tool';

export const ADAPTER_REGISTRY: AdapterRegistryEntry[] = [
  // ... existing adapters ...
  {
    toolId: 'my-new-tool',
    displayName: 'My New Tool',
    adapterClass: MyNewToolAdapter,
    supportedFeatures: ['instructions', 'skills', 'mcp', 'policy', 'handoff'],
    defaultConfigDir: '~/.my-new-tool',
  },
];
```

### 8.4 Add the Mock Implementation

Alongside the real adapter, create a mock adapter in `packages/adapters/my-new-tool/mock/`. The mock must implement the same `AdapterInterface` but write rendered outputs to the mock output directory (`/tmp/laup-mock-adapters/my-new-tool/`) instead of the tool's real configuration location.

The template includes a `mock/adapter.mock.ts` stub. Copy and complete it. The mock adapter must also support the `--disconnect` and `--reconnect` flags used by `npm run adapters:mock`.

Register your mock in `scripts/start-mocks.ts`:

```typescript
import { MyNewToolMockAdapter } from '@laup/adapter-my-new-tool/mock';

const MOCK_ADAPTERS = [
  // ... existing mocks ...
  new MyNewToolMockAdapter({ outputDir: '/tmp/laup-mock-adapters/my-new-tool/' }),
];
```

### 8.5 Write Tests

Every adapter must have:

- **Unit tests** co-located with the source in `packages/adapters/my-new-tool/src/__tests__/`. These should test each rendering method in isolation, covering: valid canonical documents, edge cases (empty instruction set, skill with no parameters, empty MCP registration list), and rendering failure paths.
- **Integration tests** in `test/integration/adapters/my-new-tool.test.ts`. These start the mock adapter, drive a full sync operation through the running services, and verify the rendered output files.

Run only your adapter's tests during development:

```sh
npm run test --workspace=packages/adapters/my-new-tool
```

Aim for at least 80% coverage across the adapter package before opening a PR.

### 8.6 Update Documentation

Before opening a PR for a new adapter:

1. Add an entry for your tool in the "Supported Tools" table in `docs/laup/phase-3-development/DOC-302-adapter-guide.md`.
2. Update `packages/adapters/README.md` with a one-paragraph description of your adapter.
3. If your tool has any non-obvious configuration requirements, add a subsection to the debugging guide (Section 9 of this document or DOC-302).

---

## 9. Debugging

### 9.1 VS Code Launch Configurations

The repository ships a `.vscode/launch.json` that defines debug configurations for every service. Open the VS Code "Run and Debug" panel (Ctrl+Shift+D / Cmd+Shift+D) to see them. You do not need to start services manually when using the VS Code debugger — each launch configuration starts the service in debug mode with `--inspect` and attaches the debugger automatically.

Available launch configurations:

| Configuration Name              | What it starts                                |
|---------------------------------|-----------------------------------------------|
| `Debug: API Gateway`            | API service on port 3000 with Node.js inspector |
| `Debug: Config Sync Engine`     | Config Sync worker with inspector attached    |
| `Debug: Skill Registry`         | Skill Registry on port 3001 with inspector    |
| `Debug: Memory Store`           | Memory Store on port 3002 with inspector      |
| `Debug: Policy Engine`          | Policy Engine on port 3003 with inspector     |
| `Debug: Orchestration Bus`      | Orchestration Bus on port 3004 with inspector |
| `Debug: MCP Registry`           | MCP Registry on port 3005 with inspector      |
| `Debug: Cost Aggregator`        | Cost Aggregator on port 3006 with inspector   |
| `Debug: All Services`           | Compound: starts all of the above together    |
| `Debug: CLI (Go)`               | The `laup` CLI with Delve attached            |

For the Go CLI debugger to work, install Delve:

```sh
go install github.com/go-delve/delve/cmd/dlv@latest
```

### 9.2 Log Levels and Verbose Logging

Set `LOG_LEVEL` in `.env.local` to one of: `error`, `warn`, `info`, `debug`, `trace`. The default for local development is `debug`.

For extremely verbose logging during a specific operation — for example, to trace exactly what the rendering pipeline does when processing an instruction update — set `LOG_LEVEL=trace`. Be aware that trace logging produces a large volume of output and may slow services down slightly.

To enable verbose logging for a single service without restarting the others, send a signal to the running process:

```sh
# Find the PID of the config-sync service
npm run logs -- --filter=config-sync 2>&1 | grep "PID:"
# Or check the process list

# Send SIGUSR1 to toggle verbose logging on that process
kill -SIGUSR1 <pid>
```

All LAUP services handle `SIGUSR1` by switching to `trace` level logging until the next `SIGUSR1`, which reverts to the configured level.

### 9.3 Inspecting the Canonical Instruction Store

To see the current contents of the canonical instruction store without using the API:

```sh
# Connect to the local PostgreSQL instance
docker exec -it laup-postgres-1 psql -U laup -d laup_dev

# List all canonical instruction documents
SELECT
  id,
  org_id,
  team_id,
  project_id,
  version,
  created_at,
  LEFT(content::text, 100) AS content_preview
FROM canonical_instructions
ORDER BY created_at DESC
LIMIT 20;

# See the full version history for a specific project
SELECT version, created_at, created_by, LEFT(content::text, 200)
FROM canonical_instructions
WHERE project_id = 'local-dev-project'
ORDER BY version ASC;
```

Alternatively, the Admin Web UI (http://localhost:8080) provides a visual browser for all canonical instruction documents with diff views between versions.

### 9.4 Tracing a Sync Operation End-to-End

When you need to trace a specific sync operation through every service that touches it, use the distributed trace ID. Every operation in LAUP produces an OpenTelemetry trace. In local development, traces are exported to a Jaeger instance bundled with the infrastructure compose file.

Open the Jaeger UI in your browser:

```text
http://localhost:16686
```

1. Trigger a sync operation: `laup config set "Some instruction" --project=local-dev-project`
2. The CLI will output a `Trace-ID:` line with the operation's trace ID.
3. Paste the trace ID into the Jaeger UI search box to see the full distributed trace, including every service that participated and the time each step took.

Alternatively, get the trace ID from the API response header:

```sh
curl -v http://localhost:3000/v1/orgs/local-org/projects/local-dev-project/instructions \
  -X PUT \
  -H "Content-Type: application/json" \
  -d '{"content": "Use TypeScript strict mode"}'
# Look for: traceparent: 00-<trace-id>-...
```

If you want to see request-by-request logs correlated by trace ID in the console, set `LOG_FORMAT=json` in `.env.local` and pipe the output through `jq`:

```sh
npm run dev 2>&1 | jq 'select(.traceId == "YOUR_TRACE_ID_HERE")'
```

### 9.5 Inspecting Policy Decisions

Policy evaluation decisions are logged with full context (actor, action, resource, decision, rule that fired). To see recent policy decisions:

```sh
# In the Policy Engine service logs, filter for evaluation decisions
npm run dev 2>&1 | grep "policy-engine" | grep '"type":"policy.decision"'

# Or query the audit log table directly
docker exec -it laup-postgres-1 psql -U laup -d laup_dev \
  -c "SELECT timestamp, actor, action, resource, decision, rule_id
      FROM audit_log
      WHERE event_type = 'policy.decision'
      ORDER BY timestamp DESC
      LIMIT 10;"
```

---

## 10. Code Style & Standards

### 10.1 TypeScript

All TypeScript services and packages use strict mode. The root `tsconfig.base.json` enables:

```json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true
  }
}
```

Do not use `any`. Use `unknown` and narrow with type guards. If a third-party type is genuinely wrong and you need to override it, use a module augmentation rather than a local `as any` cast. The ESLint rule `@typescript-eslint/no-explicit-any` is set to `error`.

Prefer explicit return types on public functions and methods. Inference is fine for private or internal functions where the return type is obvious from the implementation.

### 10.2 ESLint and Prettier

ESLint configuration lives in `.eslintrc.json` at the repository root and is inherited by all packages. Do not create package-level overrides unless there is a documented reason.

Prettier is configured in `.prettierrc`. Code is automatically formatted on save if you have the Prettier VS Code extension installed and workspace settings applied. The format is also enforced in CI: `npm run format:check` will fail if any file differs from the Prettier output.

If you find yourself in a situation where Prettier's formatting is genuinely unreadable for a specific code block (complex nested ternaries, SQL strings, etc.), use `// prettier-ignore` on the preceding line. Use this sparingly.

### 10.3 API Design

LAUP follows an OpenAPI spec-first workflow for all REST API changes. This means:

1. Write or update the OpenAPI specification in `packages/api/spec/openapi.yaml` first.
2. Have the spec reviewed by at least one engineer before writing implementation code.
3. Generate TypeScript request/response types from the spec using `npm run api:generate-types`.
4. Implement the endpoint using the generated types — never write types that diverge from the spec.

This process ensures the API contract is always authoritative and that documentation stays in sync with implementation. PRs that add a new API endpoint without a corresponding spec change will be rejected.

All API responses follow standard conventions:

- Paginated collections use cursor-based pagination with `after` and `limit` query parameters and return `{ data: T[], pagination: { cursor: string | null, total: number } }`.
- Errors follow RFC 7807 Problem Details format: `{ type: string, title: string, status: number, detail: string, instance: string }`.
- All timestamps are ISO 8601 strings in UTC.

### 10.4 Test Organization

Unit tests live alongside the code they test, in a `__tests__` subdirectory within the source directory. For a service at `packages/config-sync/src/rendering/pipeline.ts`, the test lives at `packages/config-sync/src/rendering/__tests__/pipeline.test.ts`.

Integration tests, which require running services and a database, live in `test/integration/`. Integration tests are not run as part of `npm run test` (the fast local test suite) — they run separately in CI or on demand with `npm run test:integration`. Integration tests should be co-designed with new features, not added as an afterthought.

Test files use the `*.test.ts` extension for unit tests and `*.integration.test.ts` for integration tests. The test runner is Vitest (configured in `vitest.config.ts` at the root). Use `describe` and `it` (not `test`) for consistency with the existing test style. Mock external dependencies using `vi.mock()`.

### 10.5 Go Code Style

The `laup` CLI follows standard Go conventions enforced by `golangci-lint` (configuration in `.golangci.yml`). Key rules:

- `gofmt` and `goimports` formatting is enforced (the linter will catch violations).
- Error wrapping uses `fmt.Errorf("doing thing: %w", err)` for all error wrapping.
- Exported identifiers must have doc comments.
- Use `context.Context` as the first parameter on all functions that perform I/O.
- Avoid global state — pass dependencies explicitly.

Run the Go linter:

```sh
cd packages/cli && golangci-lint run ./...
```

### 10.6 Python Code Style

The Python SDK follows PEP 8 with Black formatting and isort for import ordering. Ruff is used for linting. All configuration lives in `packages/sdk-python/pyproject.toml`.

```sh
cd packages/sdk-python

# Format
poetry run black .
poetry run isort .

# Lint
poetry run ruff check .

# Type check
poetry run mypy src/
```

All public functions must have type annotations. Docstrings follow the Google style (which is enforced by the `pydocstyle` rule in Ruff).

---

*This document is part of the LAUP Phase 3 Development document set. For the companion tool adapter reference, see DOC-302 (Tool Adapter Contribution Guide). For the platform architecture this development environment implements, see DOC-201 (System Architecture Document).*
