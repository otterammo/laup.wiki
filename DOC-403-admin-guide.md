# DOC-403: LAUP Platform Administration Guide

**Document ID:** DOC-403
**Phase:** 4 — Operations
**Audience:** Platform Administrators
**Last Updated:** 2026-02-25
**Status:** Active

---

## Table of Contents

1. [Overview](#1-overview)
2. [Organization and Team Management](#2-organization-and-team-management)
3. [Tool Registration and Management](#3-tool-registration-and-management)
4. [Canonical Instruction Management](#4-canonical-instruction-management)
5. [Skill Library Administration](#5-skill-library-administration)
6. [Policy Management](#6-policy-management)
7. [MCP Server Management](#7-mcp-server-management)
8. [User Management and SSO](#8-user-management-and-sso)
9. [Cost Management](#9-cost-management)
10. [Administration Checklist](#10-administration-checklist)

---

## 1. Overview

LAUP — the LLM Agent Unification Provider — is the coordination layer that ties together every AI-powered agent tool in your engineering organization. Once deployed, it needs ongoing stewardship: users join and leave, new tools get registered, instructions evolve, costs need watching, and security policies require review. This guide is for the people doing that stewardship — the platform administrators.

As a platform administrator, your day-to-day responsibilities fall into several categories. You manage the organizational structure: the teams, the members, the roles, and the SSO configuration that controls who can access LAUP and in what capacity. You manage the tool ecosystem: registering new AI agent tools like Claude Code, monitoring adapter health, and deregistering tools that are no longer in use. You govern the canonical instructions and policies that shape how every agent in your organization behaves. You curate the skill library that developers draw on. You watch costs and flag anomalies before budgets are exceeded. And you maintain the administrative hygiene — key rotation reviews, audit log verification, access list pruning — that keeps the platform secure and compliant.

### The Two Administration Interfaces

LAUP exposes two first-class administration interfaces, and you will use both regularly.

The **Web UI**, available at `https://app.laup.dev`, provides the most complete view of your organization's LAUP deployment. It is best suited for tasks that benefit from visualization: reviewing the skill approval queue, exploring the policy coverage dashboard, browsing cost analytics charts, and approving pending policy changes. The Web UI requires authentication through your organization's configured identity provider, or through LAUP's built-in authentication if SSO has not yet been configured.

The **CLI** (`laup`) is the preferred interface for automation, scripting, and operational tasks. All commands shown in this guide use the CLI. The CLI reads your authentication token from `~/.laup/credentials` after you run `laup auth login`. For CI/CD pipelines or non-interactive environments, use a service account token passed via the `LAUP_TOKEN` environment variable. The CLI is documented fully in DOC-405 (CLI Reference), but this guide includes representative command examples with output throughout.

Install or update the CLI with:

```bash
brew install laup-cli          # macOS
curl -fsSL https://cli.laup.dev/install.sh | sh   # Linux
```

Verify your installation:

```bash
laup version
```

```text
laup CLI v2.4.1
Connected to: app.laup.dev
Organization: Acme Engineering (acme-eng)
Authenticated as: admin@example.com (admin)
```

### How This Guide Relates to Other LAUP Documentation

This guide assumes that LAUP has already been deployed and is operational. It does not cover infrastructure provisioning, Kubernetes configuration, database initialization, or the initial cluster setup. Those topics are addressed in **DOC-401: LAUP Deployment Guide**. Similarly, this guide does not cover the security architecture, threat model, encryption key management, or compliance framework — those are in **DOC-402: LAUP Security Guide**. If you are standing up LAUP for the first time, read DOC-401 first, then DOC-402, and return to this guide once the platform is running and you are ready to configure your organization.

This guide also does not cover day-to-day developer workflows: how to create a project, how to write instructions, or how to invoke skills. Those are covered in **DOC-404: Developer Guide**.

---

## 2. Organization and Team Management

### 2.1 Creating an Organization

When LAUP is first deployed, the initial admin user (set during deployment in `values.yaml` as `admin.bootstrapEmail`) receives an email invitation to complete the organization setup wizard. This wizard runs in the Web UI and walks through five steps.

**Step 1: Organization Identity.** Enter your organization's display name and a short slug (used in URLs and CLI commands). The slug must be lowercase, alphanumeric, and may contain hyphens. It cannot be changed after setup, so choose carefully.

**Step 2: Data Residency Region.** Select the region where LAUP will store canonical instructions, memory summaries, audit logs, and skill artifacts. Available regions depend on your deployment tier. For organizations with data sovereignty requirements, this selection is binding — LAUP will not replicate instruction content or audit data outside the selected region. If you need multi-region redundancy, consult DOC-401 for the high-availability deployment topology.

**Step 3: Billing Configuration.** Enter billing contact details and select your subscription plan. For self-hosted enterprise deployments, this step captures the license key provided at purchase.

**Step 4: SSO Configuration (Optional at Setup).** You may configure SSO now or skip it and add it later. Skipping SSO means early users will authenticate with username and password, which is acceptable for initial testing but should be replaced with SSO before production onboarding. SSO setup is described in detail in Section 8.3.

**Step 5: Invite Initial Admins.** Add email addresses for additional administrators. These users will receive invitation emails. You should have at least two active admins to avoid lockout scenarios.

Once the wizard completes, your organization is active and you can begin managing it via either the Web UI or the CLI.

### 2.2 Organization Settings

After initial setup, organization-level settings are managed at `https://app.laup.dev/settings/organization` or via CLI subcommands. The most frequently adjusted settings are described here.

**Display name.** Your organization's display name appears in the Web UI header, in email notifications, and in exported reports. It can be changed at any time without affecting functionality.

**Billing.** The billing section in the Web UI shows your current plan, subscription renewal date, and invoice history. For enterprise customers, the billing contact receives PDF invoices by email on the first of each month. To update the billing contact:

```bash
laup admin org update --billing-email=finance@acme.com
```

**Data Residency Region.** The data residency region is set during the setup wizard and is displayed in organization settings for reference, but it cannot be changed post-setup. If you need to move to a different region, you must migrate your deployment following the procedure in DOC-401 Appendix B (Region Migration).

**API Rate Limits.** Org-level API rate limits cap the total request throughput from all tools and users in your organization to the LAUP API. The default limit is 1,000 requests per minute. To view or adjust:

```bash
laup admin org rate-limit --show
```

```text
Current org rate limit: 1000 req/min
Current usage (last 5 min avg): 312 req/min
Remaining headroom: 688 req/min
```

```bash
laup admin org rate-limit --set=2000
```

Rate limit changes take effect within 60 seconds. If your organization is consistently exceeding the default, contact Anthropic support to discuss your usage tier.

### 2.3 SSO Configuration

SSO configuration is covered fully in Section 8.3. Organization-level SSO settings live at `https://app.laup.dev/settings/sso` and are also accessible via `laup admin sso` subcommands.

### 2.4 Creating Teams

Teams are the primary organizational unit below the organization level. Every LAUP resource — instructions, tool registrations, skill access grants, and cost budgets — can be scoped to a team. You should create teams that map to your actual engineering team structure.

LAUP v1 uses a **flat team model**. Teams cannot be nested. There is no concept of a parent team containing child teams. If your organization has a hierarchical structure (e.g., a "Platform" division containing "Platform Engineering" and "Platform Security" sub-teams), you will represent each as a separate top-level team and manage shared configuration through org-level instructions and policies. Nested team hierarchies are planned for a future release.

To create a team:

```bash
laup admin teams create \
  --name="Platform Engineering" \
  --slug="platform-eng" \
  --description="Responsible for internal developer tooling, CI/CD, and infrastructure automation"
```

```text
Team created successfully.
  Name:        Platform Engineering
  Slug:        platform-eng
  ID:          team_01HX4Z9KQMVP8RJNB2TWED5CY
  Description: Responsible for internal developer tooling, CI/CD, and infrastructure automation
  Created:     2026-02-25T14:33:01Z
  Created by:  admin@example.com
```

The slug is used in CLI commands throughout the platform when referencing this team. Like the org slug, it cannot be changed after creation without creating a new team and migrating members.

To list all teams in your organization:

```bash
laup admin teams list
```

```text
SLUG                  NAME                        MEMBERS  CREATED
platform-eng          Platform Engineering        14       2025-11-12
backend               Backend Services            31       2025-11-12
frontend              Frontend Product            22       2025-11-15
data-eng              Data Engineering            9        2025-12-03
security              Security Engineering        6        2026-01-08
```

### 2.5 Adding Members to Teams

Users must already exist in your organization before they can be added to a team. If a user has not yet been invited, invite them first using the procedure in Section 8.1.

To add a user to a team:

```bash
laup admin teams add-member \
  --team=platform-eng \
  --email=priya.sharma@acme.com
```

```text
Member added.
  User:  priya.sharma@acme.com (user_01HX5A2LNMVP3RJNC4TWED9FZ)
  Team:  Platform Engineering (platform-eng)
  Role:  member
  Added: 2026-02-25T14:41:17Z
```

By default, users are added as `member`. To add a user as a team admin — someone who can manage team-scoped instructions and settings but not org-level configuration — use the `--role` flag:

```bash
laup admin teams add-member \
  --team=platform-eng \
  --email=carlos.mendez@acme.com \
  --role=team-admin
```

Team admins can manage their team's configuration but cannot modify org-level policies, register tools at the org scope, or manage other teams. The distinction between org admin and team admin is described fully in DOC-402, Section 4 (Role-Based Access Control).

Users can be members of multiple teams simultaneously. LAUP will resolve instruction and policy scopes using the union of all applicable team memberships when a user works in a project.

### 2.6 Removing Members from Teams

When an employee changes teams or leaves the organization, their team membership should be updated promptly.

To remove a user from a specific team:

```bash
laup admin teams remove-member \
  --team=platform-eng \
  --email=priya.sharma@acme.com
```

```text
Member removed.
  User:       priya.sharma@acme.com
  Team:       Platform Engineering (platform-eng)
  Removed by: admin@example.com
  Removed at: 2026-02-25T14:55:03Z

Note: User's audit log entries and memory summaries within this team's scope are preserved.
      To deactivate the user entirely, use: laup admin users deactivate [user_id]
```

Removing a user from a team does not delete their data. All audit log entries associated with the user and this team are retained (they are append-only and cannot be deleted). Memory summaries scoped to this team's projects remain in storage until their retention period expires or until an administrator explicitly purges them using the data management commands in DOC-402, Section 7 (Data Retention).

If the user is leaving the organization entirely, see Section 8.7 for the full offboarding procedure, which includes deactivating the account, revoking tokens, and managing data retention according to your organization's policy.

### 2.7 Viewing Team Membership

To view all members of a team:

```bash
laup admin teams list-members --team=platform-eng
```

```text
Team: Platform Engineering (platform-eng)
Members: 14

EMAIL                          ROLE         ADDED
carlos.mendez@acme.com         team-admin   2025-11-12
alice.chen@acme.com            member       2025-11-12
bob.okafor@acme.com            member       2025-11-14
diana.kowalski@acme.com        member       2025-11-14
ethan.brooks@acme.com          member       2025-11-18
fatima.al-rashid@acme.com      member       2025-12-01
george.nakamura@acme.com       member       2025-12-01
helen.vasquez@acme.com         member       2026-01-08
ivan.petrov@acme.com           member       2026-01-08
julia.morgan@acme.com          member       2026-01-15
kevin.oduya@acme.com           member       2026-01-22
lena.fischer@acme.com          member       2026-01-22
marcus.kim@acme.com            member       2026-02-10
priya.sharma@acme.com          member       2026-02-10
```

To see the team membership for a specific user across all teams:

```bash
laup admin users teams --email=priya.sharma@acme.com
```

```text
User: priya.sharma@acme.com
Teams: 2

TEAM             SLUG          ROLE    JOINED
Platform Eng     platform-eng  member  2026-02-10
Backend Svcs     backend       member  2026-02-10
```

---

## 3. Tool Registration and Management

### 3.1 Overview of Tool Registration

LAUP's value derives from being the single source of truth for agent configuration across your tool ecosystem. Before LAUP can manage any tool, that tool must be registered with the platform and equipped with a LAUP adapter. The adapter is a lightweight integration component installed alongside the tool that handles bidirectional synchronization: pulling canonical instructions from LAUP and reporting usage events back to it.

Tools are registered at either the `org` scope (available to all teams) or the `team` scope (available only to a specific team). Most tools should be registered at the org scope. Team-scoped tool registration is reserved for tools that a single team uses exclusively and that other teams should not see in their configuration.

### 3.2 Registering a New Tool

Before registering a tool, ensure the adapter is installed on the relevant machines. Each adapter has its own installation procedure documented in its adapter guide (e.g., DOC-406 for the Claude Code adapter). Once the adapter is installed, register the tool with LAUP:

```bash
laup adapter register \
  --tool=claude-code \
  --scope=org \
  --display-name="Claude Code" \
  --description="Anthropic's AI coding assistant, used across all engineering teams"
```

```text
Registering adapter: claude-code
Generating adapter credentials...
  Client ID:     adp_01HX7K3MNPVR5YJND8TWEF2GH
  Client Secret: [displayed once — copy this now]

Adapter registration complete.
  Tool:        claude-code
  Scope:       org
  Display name: Claude Code
  Status:      pending_first_sync
  Config path: ~/.laup/adapters/claude-code.yaml

Next steps:
  1. Copy the Client Secret above into your adapter configuration.
  2. Run: laup adapter configure claude-code
  3. Verify connectivity: laup adapter ping claude-code
```

The client secret is displayed exactly once. Copy it immediately and store it in your secrets manager. If you lose it, you must regenerate credentials using `laup adapter rotate-credentials claude-code`, which will require a brief reauthentication on all machines running that adapter.

### 3.3 Adapter Configuration

After registration, configure adapter-level options. These settings control how the adapter behaves on the machines where the tool runs. For the Claude Code adapter, the most important configuration options control which directories the adapter manages (i.e., which project roots should receive LAUP-managed `CLAUDE.md` files).

Run the interactive configuration wizard:

```bash
laup adapter configure claude-code
```

Alternatively, edit the generated configuration file directly. The configuration file is a YAML document at the path printed during registration. A typical Claude Code adapter configuration looks like:

```yaml
# ~/.laup/adapters/claude-code.yaml
adapter: claude-code
client_id: adp_01HX7K3MNPVR5YJND8TWEF2GH
laup_endpoint: https://api.laup.dev

sync:
  interval_seconds: 300
  on_startup: true

managed_paths:
  - /home/*/projects/**
  - /opt/workspaces/**

excluded_paths:
  - /home/*/projects/vendor/**
  - /home/*/projects/node_modules/**

instruction_filename: CLAUDE.md

conflict_resolution: laup_wins   # Options: laup_wins, local_wins, manual
```

The `managed_paths` list controls which directories the adapter will write `CLAUDE.md` files into. Use glob patterns. The adapter will create instruction files in any directory matching these patterns that also has a project registered in LAUP. Directories not matching these patterns are never touched by the adapter, even if a LAUP project is configured for them.

The `conflict_resolution` setting controls behavior when a `CLAUDE.md` file exists locally with content that differs from what LAUP would generate. `laup_wins` silently overwrites local content with the LAUP-canonical version. `local_wins` preserves local content and logs a warning. `manual` flags the conflict and pauses sync until an administrator resolves it via `laup adapter resolve-conflict`.

For production deployments, `laup_wins` is strongly recommended. The purpose of LAUP is to be the authoritative source of truth; allowing local overrides undermines that guarantee.

### 3.4 Viewing Registered Tools

To view all registered tools and their current status:

```bash
laup adapter list
```

```text
TOOL            SCOPE  DISPLAY NAME          STATUS     LAST SYNC             ERRORS (24H)
claude-code     org    Claude Code           healthy    2026-02-25T14:30:00Z  0
cursor          org    Cursor                healthy    2026-02-25T14:28:41Z  0
github-copilot  org    GitHub Copilot        degraded   2026-02-25T11:02:17Z  14
aider           team   Aider (platform-eng)  healthy    2026-02-25T14:29:55Z  0
continue        org    Continue.dev          pending    —                     0
```

Status values have the following meanings:

- `healthy` — The adapter is syncing successfully and all recent sync operations completed without errors.
- `degraded` — The adapter is reachable but experiencing errors on some sync operations. The error count in the last 24 hours is shown in the rightmost column. Investigate with `laup adapter logs [tool]`.
- `pending` — The adapter has been registered but has not yet completed its first sync. This is normal immediately after registration.
- `unreachable` — LAUP cannot contact the adapter. This may indicate a network issue, a misconfigured adapter endpoint, or that the machine running the adapter is offline.
- `deregistering` — The adapter is in the grace period following a deregistration request (see Section 3.6).

To view detailed status for a specific adapter:

```bash
laup adapter status github-copilot
```

```text
Adapter: GitHub Copilot (github-copilot)
Status:  degraded

Sync statistics (last 24h):
  Attempted:   288
  Successful:  274
  Failed:      14
  Success rate: 95.1%

Last successful sync: 2026-02-25T11:02:17Z
Last error:           2026-02-25T14:27:44Z

Recent errors:
  2026-02-25T14:27:44Z  [ERR-4031] Upstream API timeout (>5s)
  2026-02-25T14:22:33Z  [ERR-4031] Upstream API timeout (>5s)
  2026-02-25T13:58:11Z  [ERR-4031] Upstream API timeout (>5s)

Recommendation: Check GitHub Copilot API status at https://githubstatus.com
                and verify adapter timeout configuration (current: 5000ms).
```

### 3.5 Adapter Health Dashboard

The adapter health dashboard in the Web UI at `https://app.laup.dev/adapters` provides a real-time view of all registered adapters with sync timelines, error rate graphs, and per-adapter configuration panels. It is the fastest way to identify which adapters need attention during an incident.

The dashboard auto-refreshes every 30 seconds. It surfaces:

- Adapters in `degraded` or `unreachable` state as highlighted alert cards at the top of the page.
- Per-adapter sync success rate graphs over the last 24 hours, 7 days, and 30 days.
- The timestamp and error message of the most recent sync failure for each adapter.
- The number of LAUP-managed projects currently associated with each adapter.

You can also set health alert thresholds per adapter. For example, to be notified if the Claude Code adapter's 24-hour success rate drops below 99%:

```bash
laup adapter alert claude-code \
  --metric=sync_success_rate \
  --threshold=99 \
  --window=24h \
  --notify=admin@example.com
```

### 3.6 Managing Adapter Versions

Adapter software is versioned independently from the LAUP core platform. New adapter versions may add support for new configuration options, fix bugs, or improve performance. To check which adapter versions are installed and whether updates are available:

```bash
laup adapter versions
```

```text
TOOL            INSTALLED  LATEST   STATUS
claude-code     2.1.4      2.1.4    up-to-date
cursor          1.8.2      1.9.0    update available
github-copilot  3.2.1      3.2.1    up-to-date
aider           0.9.5      0.9.5    up-to-date
continue        1.1.0      1.3.2    update available (2 versions behind)
```

To update an adapter:

```bash
laup adapter update cursor
```

```text
Updating adapter: cursor
  Current version: 1.8.2
  Target version:  1.9.0

Changelog (1.9.0):
  - Added support for multi-root workspaces
  - Fixed conflict detection in monorepos
  - Improved sync performance by 40%

Proceeding with update... done.
  Adapter updated to 1.9.0.
  Restarting adapter service...
  Adapter service restarted.
  First sync with new version: OK
```

Adapter updates are non-disruptive in most cases. The adapter service restarts briefly (typically under 5 seconds) and resumes syncing with the new version. If an update introduces a breaking configuration change, the CLI will warn you before proceeding and prompt you to review the migration guide.

### 3.7 Deregistering a Tool

When a tool is being retired from your organization, deregister it from LAUP to remove it from the adapter list and stop syncing its configuration.

```bash
laup adapter deregister github-copilot
```

```text
Deregistering adapter: github-copilot (GitHub Copilot)

WARNING: This will:
  - Stop all LAUP-managed configuration syncs for this tool
  - Revoke the adapter's API credentials
  - Remove the tool from all team and project configurations

  LAUP-generated instruction files on managed machines will NOT be
  automatically deleted. They will remain in place as static files.

  This action begins a 24-hour grace period. To cancel within this
  period, run: laup adapter deregister github-copilot --cancel

Confirm deregistration? [y/N]: y

Deregistration initiated.
  Status:       deregistering
  Grace period: 24 hours
  Credentials revoked at: 2026-02-25T15:01:22Z
  Final cleanup scheduled: 2026-02-26T15:01:22Z
```

During the 24-hour grace period, the adapter's credentials are revoked immediately (preventing new syncs), but the tool remains visible in `laup adapter list` with status `deregistering`. After the grace period expires, all adapter records are removed from LAUP's database and the tool disappears from listings.

LAUP-generated instruction files (e.g., `CLAUDE.md` files for the Claude Code adapter) are intentionally left in place on managed machines after deregistration. They become static files that no longer receive updates from LAUP. Remove them manually if desired.

---

## 4. Canonical Instruction Management

### 4.1 The Instruction Scope Hierarchy

LAUP's instruction system is built around a scope hierarchy: organization-level instructions provide a baseline for all agents in your organization, team-level instructions extend or refine the baseline for a specific team, and project-level instructions further customize behavior for a specific codebase or workstream. Instructions at each scope are merged at sync time, with more-specific scopes taking precedence over less-specific ones by default, except where a higher scope has locked a section (see Section 4.4).

As an administrator, you primarily work with org-level instructions and team-level instructions. Project-level instructions are typically managed by developers following the workflow in DOC-404.

### 4.2 Creating and Editing Org-Level Instructions

Org-level instructions define the defaults that apply to every agent session in your organization, regardless of team or project. Common contents include: mandatory coding standards, security constraints (e.g., "never commit secrets to version control"), the organization's preferred languages and frameworks, links to internal documentation, and behavior guidelines that apply universally.

To create or update org-level instructions:

```bash
laup config set --scope=org
```

Running this command without additional flags opens an interactive editor (defaulting to the editor in your `$EDITOR` environment variable). You can also pipe content directly:

```bash
laup config set --scope=org --file=./org-instructions.md
```

Or set a specific named section:

```bash
laup config set --scope=org --section=security --file=./security-policy.md
```

Instructions are stored as structured Markdown with named sections. A typical org-level instruction document looks like:

```markdown
# Acme Engineering — Organization-Level Agent Instructions

## standards
All code must follow Acme's style guide at https://standards.internal.acme.com.
Use 2-space indentation for TypeScript/JavaScript and 4-space for Python.
Always write tests for new functionality. Target 80% coverage minimum.

## security
Never include credentials, API keys, or secrets in code or comments.
Never commit .env files. Use the Vault references documented at
https://secrets.internal.acme.com/vault-usage.
All external HTTP calls must use HTTPS. Flag plaintext HTTP calls as a warning.

## repositories
Default branch is `main`. Never push directly to `main`.
All changes require a pull request with at least one approval.
Branch naming: feat/, fix/, chore/, docs/ prefixes required.

## communication
Commit messages must follow Conventional Commits specification.
PR descriptions must include a "Testing" section.
```

After setting org-level instructions, they are staged for sync. To publish them to all registered adapters immediately:

```bash
laup config publish --scope=org
```

```text
Publishing org-level instructions...
  Adapters notified: 4
  Estimated propagation time: ~30s

  claude-code:     queued
  cursor:          queued
  aider:           queued
  continue:        queued
```

Within 30–60 seconds, all healthy adapters will pull the updated instructions and write them to all managed instruction files.

### 4.3 Creating and Editing Team-Level Instructions

Team-level instructions supplement the org-level baseline with team-specific context. A backend services team might add their microservice conventions and database access patterns. The security team might add penetration testing guidelines. Platform Engineering might add their infrastructure-as-code standards.

```bash
laup config set --scope=team:platform-eng --file=./platform-eng-instructions.md
```

Team-level instructions use the same structured Markdown format as org-level instructions. When a section name matches a section in the org-level instructions, the team-level content is appended to the org-level content (unless the org section is locked — see Section 4.4). When a section name is unique to the team level, it is appended after all org-level sections.

A team admin can manage their own team's instructions without org admin privileges. However, only org admins can manage org-level instructions and lock sections.

### 4.4 Viewing the Merged Instruction Result

To preview what a developer on a specific team will receive — the full merged result of org + team + project instructions — use the `config resolve` command:

```bash
laup config resolve \
  --scope=team:platform-eng \
  --project=infra-automation
```

```text
Resolved instructions for:
  Org:     Acme Engineering
  Team:    Platform Engineering
  Project: infra-automation

--- BEGIN RESOLVED INSTRUCTIONS ---

# Acme Engineering — Agent Instructions

## standards
[FROM: org]
All code must follow Acme's style guide at https://standards.internal.acme.com.
Use 2-space indentation for TypeScript/JavaScript and 4-space for Python.
Always write tests for new functionality. Target 80% coverage minimum.

[FROM: team:platform-eng — appended]
Infrastructure code uses Terraform. Follow the module structure at
https://terraform.internal.acme.com/modules. All Terraform changes require
`terraform plan` output in the PR.

[FROM: project:infra-automation — appended]
This project manages GCP resources. Use the `acme-gcp` provider defined in
providers.tf. Never create resources in the `prod` workspace without a change
ticket.

## security
[FROM: org — LOCKED]
Never include credentials, API keys, or secrets in code or comments.
Never commit .env files. Use the Vault references documented at
https://secrets.internal.acme.com/vault-usage.
All external HTTP calls must use HTTPS. Flag plaintext HTTP calls as a warning.

--- END RESOLVED INSTRUCTIONS ---

Sections: 5 total (2 from org, 2 from team, 1 from project)
Locked sections: 1 (security — locked at org scope)
```

The `[FROM: ...]` annotations are included in the CLI output for your review but are stripped before the instructions are written to `CLAUDE.md` and other instruction files. Developers see a clean, unified instruction document without scope annotations.

### 4.5 Section Locking

Section locking prevents lower-scope instruction sets from appending to or overriding a section defined at a higher scope. This is an important governance control for security and compliance requirements that must apply uniformly across all teams and projects, regardless of what developers might add to their project-level instructions.

To lock the `security` section at the org level:

```bash
laup config lock-section security --scope=org
```

```text
Section locked.
  Section: security
  Scope:   org
  Effect:  No team or project instructions can modify or extend this section.
  Locked by: admin@example.com
  Locked at: 2026-02-25T15:22:44Z
```

Once locked, any `security` section in a team-level or project-level instruction document will be silently ignored during merge. The org-level `security` section will be used verbatim. Developers writing project-level instructions will see a warning if they include a locked section name:

```text
Warning: Section 'security' is locked at org scope. Your project-level
content for this section will not be included in the resolved instructions.
```

To view all currently locked sections:

```bash
laup config list-locks --scope=org
```

```text
Locked sections at org scope:
  SECTION      LOCKED BY                 LOCKED AT
  security     admin@example.com       2026-02-25T15:22:44Z
  repositories admin@example.com       2025-11-12T09:00:00Z
```

To unlock a section:

```bash
laup config unlock-section repositories --scope=org
```

Unlocking a section immediately allows lower scopes to supplement it again. Existing instructions at lower scopes are not automatically re-activated; they take effect at the next sync after the lock is removed.

### 4.6 Viewing Sync Status

To check whether all teams and projects have received the latest org-level instructions:

```bash
laup config status --scope=org
```

```text
Org-level instruction status:
  Current version: 8a3f2c1 (published 2026-02-25T15:22:44Z)

  TEAM             SYNCED VERSION  STATUS    LAST SYNC
  platform-eng     8a3f2c1         in-sync   2026-02-25T15:23:12Z
  backend          8a3f2c1         in-sync   2026-02-25T15:23:09Z
  frontend         7b1e4d0         stale     2026-02-25T14:30:01Z
  data-eng         8a3f2c1         in-sync   2026-02-25T15:23:18Z
  security         8a3f2c1         in-sync   2026-02-25T15:23:21Z

  Stale teams: 1 (frontend)
  Note: 'frontend' adapter has been in degraded state since 14:27 UTC.
        Run: laup adapter status frontend
```

A `stale` status means the team's adapter has not yet received and acknowledged the latest instruction version. This is normal briefly after publishing; if a team remains stale for more than 10 minutes, investigate the adapter health.

### 4.7 Instruction Version History

LAUP maintains a complete version history of every instruction change at every scope. Each change is recorded with the author, timestamp, change summary, and full diff.

```bash
laup config history --scope=org --limit=20
```

```text
Instruction history: org scope
Showing 20 of 47 versions

VERSION   AUTHOR                    TIMESTAMP              SUMMARY
8a3f2c1   admin@example.com       2026-02-25T15:22:44Z   Lock security section
7b1e4d0   carlos.mendez@acme.com    2026-02-24T11:15:33Z   Add Conventional Commits requirement
6c4a9e2   admin@example.com       2026-02-20T09:44:01Z   Expand security section with Vault docs
5d7f3b8   alice.chen@acme.com       2026-02-14T16:30:22Z   Add Python 4-space indent standard
4e2b1a7   admin@example.com       2026-02-10T10:00:00Z   Initial org instructions
...
```

To view the full diff for a specific version:

```bash
laup config diff --scope=org --version=8a3f2c1
```

### 4.8 Rolling Back Instructions

If a published instruction change causes problems — for example, if a new security restriction is breaking existing developer workflows and needs to be reverted immediately — you can roll back to any previous version:

```bash
laup config rollback --scope=org --version=7b1e4d0
```

```text
Rolling back org-level instructions to version 7b1e4d0...

  Current version: 8a3f2c1 (2026-02-25T15:22:44Z — admin@example.com)
  Rollback target: 7b1e4d0 (2026-02-24T11:15:33Z — carlos.mendez@acme.com)

  This will create a new version (not erase history) that matches the
  content of 7b1e4d0. The rollback itself will be recorded in history.

Confirm rollback? [y/N]: y

Rollback complete.
  New version: 9f5d2e3 (rollback to 7b1e4d0)
  Published at: 2026-02-25T15:44:11Z
  Propagating to adapters...
```

Rollbacks create a new version entry in the history — they do not erase the version that is being rolled back. This means the full audit trail is preserved, and you can always roll forward again by rolling back to the most recent pre-rollback version.

---

## 5. Skill Library Administration

### 5.1 The Skill Library Model

LAUP's skill library is a catalog of reusable, composable agent capabilities. Skills are invoked by developers in their instruction documents using `@scope/skill-name` references. The platform downloads and executes the skill's definition at sync time, expanding the skill reference into concrete instructions.

Skills exist at three scopes: the public LAUP registry (community and Anthropic-published skills accessible to all LAUP organizations), the org namespace (skills your organization has published, available to all members), and team-scoped private skills (available only to a specific team's members).

As an administrator, your responsibilities for the skill library are: approving new publications to the org namespace, curating which public registry skills are recommended to your organization, creating org-private skills, deprecating outdated skills, and managing access controls.

### 5.2 Approving Skill Publications

When a developer publishes a skill to the org namespace, it enters a review queue before becoming available to other users. This approval workflow prevents untested or insecure skills from reaching the org-wide catalog without administrative review.

The review queue is accessible in the Web UI at `https://app.laup.dev/skills/review`. Each pending submission shows:

- The skill name, version, and submitting developer.
- A full view of the skill's YAML definition, including any tool calls or external service references.
- Automated scan results: the platform scans skill definitions for potentially dangerous patterns (hardcoded credentials, arbitrary code execution, calls to unlisted external domains) and flags them for your attention.
- Any reviewer notes from previous review cycles.

To view pending approvals via CLI:

```bash
laup skill review-queue
```

```text
Pending skill approvals: 3

ID          NAME                           SUBMITTED BY             SUBMITTED AT
req_9a3f1   @acme/terraform-plan-review    diana.kowalski@acme.com  2026-02-24T16:22:00Z
req_9b4e2   @acme/pr-checklist             bob.okafor@acme.com      2026-02-24T18:45:00Z
req_9c5d3   @acme/secret-scanner           fatima.al-rashid@acme.com 2026-02-25T09:30:00Z
```

To approve or reject a submission:

```bash
laup skill approve req_9a3f1
laup skill reject req_9b4e2 --reason="Skill duplicates existing @acme/pr-review. Please extend that skill instead."
```

When a skill is approved, it becomes immediately available in the org catalog. The submitting developer receives an email notification. When a skill is rejected, the developer receives the rejection reason and can revise and resubmit.

### 5.3 Managing the Org Skill Catalog

Beyond your org's own published skills, the public LAUP registry contains hundreds of community-contributed and Anthropic-published skills. You can curate which of these public skills appear as recommended to your organization's developers.

Recommended skills appear with a star icon in the Web UI skill browser and are surfaced first in autocomplete suggestions within instruction documents. To add a public skill to your org's recommended list:

```bash
laup skill recommend @laup/conventional-commits --org
laup skill recommend @laup/security-owasp-review --org
```

To remove a public skill from your org's recommended list:

```bash
laup skill unrecommend @laup/conventional-commits --org
```

Removing a skill from the recommended list does not prevent developers from using it — it simply removes the visual recommendation. To actively prevent a skill from being used in your organization, you must block it:

```bash
laup skill block @public/untrusted-skill --org --reason="Not approved for use in Acme projects"
```

Blocked skills will cause a validation error if referenced in any instruction document within your organization.

### 5.4 Creating Org-Private Skills

Org-private skills are available exclusively to members of your organization. They are not visible in the public registry and cannot be used by other LAUP organizations. Use org-private skills for internal tooling integrations, company-specific workflows, or anything that references internal URLs or standards.

To create an org-private skill:

```bash
laup skill create @acme/new-service-scaffold \
  --description="Scaffold a new microservice following Acme's standard template" \
  --private
```

This opens an interactive editor for the skill definition. Skill definitions are YAML documents specifying the skill's name, description, version, parameters, and the instruction content that will be expanded when the skill is invoked. Refer to DOC-407 (Skill Authoring Guide) for the full skill definition schema.

### 5.5 Deprecating Skills

When a skill has been superseded by a better alternative or is no longer maintained, deprecate it rather than deleting it. Deprecation allows existing uses of the skill to continue working while signaling to developers that they should migrate to the new skill. Deletion would immediately break any instruction documents that reference the deprecated skill.

```bash
laup skill deprecate @acme/old-pr-checklist \
  --reason="Replaced by @acme/pr-review which includes security checks" \
  --replacement=@acme/pr-review \
  --sunset-date=2026-05-01
```

```text
Skill deprecated.
  Skill:        @acme/old-pr-checklist
  Status:       deprecated
  Reason:       Replaced by @acme/pr-review which includes security checks
  Replacement:  @acme/pr-review
  Sunset date:  2026-05-01

  Current users: 8 projects reference this skill.
  Notification:  Users referencing this skill will see a deprecation warning
                 in their next sync. An email has been sent to the 6 developers
                 with active references.
```

After the sunset date, if you choose to remove the skill entirely:

```bash
laup skill delete @acme/old-pr-checklist --confirm
```

This will fail if any projects still reference the skill. Use `laup skill usages @acme/old-pr-checklist` to identify and contact the relevant developers first.

### 5.6 Skill Usage Analytics

Understanding which skills are in active use is essential for prioritizing maintenance and identifying coverage gaps. To view org-wide skill usage:

```bash
laup skill analytics --top=10 --period=30d
```

```text
Skill usage analytics: last 30 days
Organization: Acme Engineering

RANK  SKILL                         INVOCATIONS  TEAMS  PROJECTS
1     @acme/pr-review               4,221         5      18
2     @laup/conventional-commits    3,887         5      22
3     @acme/terraform-plan-review   2,104         2      6
4     @laup/security-owasp-review   1,833         4      11
5     @acme/secret-scanner          1,654         4      13
6     @laup/python-type-hints       1,201         3      8
7     @acme/api-versioning          988           3      9
8     @laup/test-coverage-check     876           4      14
9     @acme/db-migration-safety     512           2      4
10    @acme/changelog-generator     449           3      7
```

To see which teams and projects use a specific skill:

```bash
laup skill usages @acme/terraform-plan-review
```

```text
Skill: @acme/terraform-plan-review
Usage breakdown:

  TEAM          PROJECT                    LAST USED
  platform-eng  infra-automation           2026-02-25T13:40:00Z
  platform-eng  k8s-cluster-config         2026-02-25T12:11:00Z
  platform-eng  network-baselines          2026-02-24T16:33:00Z
  data-eng      data-pipeline-infra        2026-02-24T11:20:00Z
  data-eng      ml-feature-store-infra     2026-02-23T14:55:00Z
  data-eng      warehouse-terraform        2026-02-22T09:07:00Z
```

Skills with zero invocations in the last 90 days appear in the unused skills report:

```bash
laup skill analytics --unused --period=90d
```

Unused skills are candidates for deprecation during your monthly review cycle.

### 5.7 Restricting a Skill to a Specific Team

By default, org-private skills are available to all members of your organization. To restrict a skill so that only members of a specific team can use it:

```bash
laup skill restrict @acme/prod-deployment-approval \
  --team=platform-eng \
  --reason="Production deployment approvals are only appropriate for the platform team"
```

```text
Skill restricted.
  Skill:         @acme/prod-deployment-approval
  Accessible to: platform-eng only
  Set by:        admin@example.com

  Note: Members of other teams who currently reference this skill will
        receive a permission error on their next sync.
```

To remove a restriction and make a skill available to all org members again:

```bash
laup skill unrestrict @acme/prod-deployment-approval
```

---

## 6. Policy Management

### 6.1 Overview of Admin-Level Policy Operations

LAUP's policy engine provides guardrails that govern what agent actions are permissible within your organization. Policies are authored and managed in a dedicated workflow covered in DOC-408 (Policy Authoring Guide). As a platform administrator, your role in policy management is operational rather than authorial: you review and approve policy change requests, monitor policy coverage, assess impact before deployment, and manage emergency stops.

### 6.2 Reviewing Pending Policy Changes

Policy changes go through an approval workflow before taking effect. This ensures that no single developer — or even a team admin — can unilaterally change the behavioral guardrails that apply across the organization. Pending policy approvals appear in the Web UI at `https://app.laup.dev/policies/approvals` and via CLI:

```bash
laup policy approvals
```

```text
Pending policy approvals: 2

ID           POLICY NAME                    SUBMITTED BY              TYPE
pol_req_41   file-system-write-restrictions carlos.mendez@acme.com   new policy
pol_req_42   external-api-allow-list update  alice.chen@acme.com      update
```

To review the details of a pending policy and see exactly what it will do:

```bash
laup policy approvals show pol_req_41
```

```text
Policy: file-system-write-restrictions
Type:   new policy
Scope:  team:platform-eng
Submitted by: carlos.mendez@acme.com
Submitted at: 2026-02-24T14:22:00Z

Description:
  Restricts agent file-system write operations to project-owned directories.
  Prevents accidental writes outside the repository root.

Policy definition:
  type: file_system
  action: write
  effect: deny
  condition:
    path_outside: "{{project.root}}"
  message: "File writes outside the project root directory are not permitted."

Automated impact analysis:
  Policy evaluated against last 7 days of requests in team:platform-eng:
    Total requests evaluated:  3,204
    Would have been denied:    12 (0.37%)
    Affected projects:         3

  Review the 12 affected requests at:
    https://app.laup.dev/policies/impact/pol_req_41
```

After reviewing, approve or reject:

```bash
laup policy approve pol_req_41
laup policy reject pol_req_42 --reason="Allow-list needs security team review first. Please re-submit with @security-eng cc'd."
```

### 6.3 Viewing All Active Policies

To view all policies currently in effect at the org level:

```bash
laup policy list --scope=org
```

```text
Active policies: org scope

ID          NAME                            TYPE           EFFECT  LAST UPDATED
pol_001     secret-detection                content        deny    2025-12-01
pol_002     https-only-external-calls       network        deny    2025-12-01
pol_003     production-write-approval       action         require 2026-01-15
pol_004     no-direct-main-push             vcs            deny    2026-01-15
pol_005     pii-data-handling               content        warn    2026-02-10
```

To include team-level policies:

```bash
laup policy list --scope=team:platform-eng
```

This lists both org-level policies (which always apply to this team) and policies scoped specifically to the platform-eng team.

### 6.4 Auditing Policy Coverage

Policy coverage refers to the proportion of possible agent actions that are explicitly governed by LAUP policies, as opposed to being left to model judgment. Higher coverage means more predictable, auditable agent behavior.

```bash
laup policy coverage --scope=org
```

```text
Policy coverage analysis: org scope

CATEGORY              ACTIONS  COVERED  UNCOVERED  COVERAGE
File system           12       9        3          75%
Network / HTTP        8        8        0          100%
Version control       6        5        1          83%
Code execution        4        2        2          50%
Data handling         10       7        3          70%
External services     15       12       3          80%

Overall coverage: 78%

Uncovered actions (high-risk, recommended for policy):
  - file_system.delete (no policy — relies on model judgment)
  - code_execution.shell_command (no policy — relies on model judgment)
  - code_execution.package_install (no policy — relies on model judgment)
  ...

View full coverage report: https://app.laup.dev/policies/coverage
```

Organizations with compliance requirements (SOC 2, ISO 27001, etc.) should aim for 90%+ coverage on high-risk action categories. The coverage report highlights which uncovered actions carry the most risk based on their frequency in your organization's request history.

### 6.5 Policy Impact Analysis

Before deploying a new policy (or promoting a team-scoped policy to org scope), you can run an impact analysis to understand how many past requests it would have affected. This prevents deploying policies that are too broad and would block legitimate developer workflows.

```bash
laup policy impact pol_req_41 --window=7d --scope=org
```

```text
Impact analysis: pol_req_41 (file-system-write-restrictions)
Window: last 7 days
Scope: org (expanded from proposed team:platform-eng)

  Total requests evaluated:  41,220
  Would have been affected:  847 (2.1%)
  Would have been denied:    847

  Breakdown by team:
    platform-eng:  12 denials (0.37% of team requests)
    backend:       623 denials (3.1% of team requests)
    frontend:      212 denials (2.0% of team requests)

  WARNING: Expanding this policy to org scope would deny 835 additional
           requests per week across backend and frontend teams.
           Backend team lead should review before org-wide deployment.

  Top affected request patterns:
    1. Writing lock files outside project root (node_modules, etc.)  — 501 requests
    2. Writing to ~/.config/ (tool configuration)                    — 198 requests
    3. Writing to /tmp/ (temp files)                                 — 148 requests
```

Impact analysis uses the last N days of anonymized request logs to simulate how the policy would have behaved. Use this data to tune policy conditions before deployment. In this example, the analysis reveals that the policy as written would also block legitimate writes to `~/.config` and `/tmp`, suggesting the policy condition needs refinement before org-wide deployment.

### 6.6 Emergency Stop Status

LAUP's emergency stop feature allows any org admin to immediately halt all agent activity across the entire organization. This is a break-glass capability intended for security incidents, data breach responses, or situations where you need to stop all agent operations instantly while you assess a situation.

To check whether any emergency stop is currently active:

```bash
laup policy emergency-status
```

```text
Emergency stop status: INACTIVE
No emergency stop is currently in effect.
Organization: Acme Engineering
Checked at: 2026-02-25T15:55:00Z

Last emergency stop: 2026-01-09T03:22:00Z — 2026-01-09T04:18:00Z (56 minutes)
  Activated by: admin@example.com
  Reason: Suspected credential exposure via agent — under investigation
  Resolved by: admin@example.com
  Resolution note: False positive confirmed. Credential was a test fixture.
```

To activate an emergency stop:

```bash
laup policy emergency-stop activate \
  --reason="Active security incident: investigating unusual agent behavior in prod environment" \
  --notify-all-admins
```

This immediately halts all agent syncs and blocks all new agent requests from LAUP-managed tools across the organization. In-flight agent sessions receive an immediate termination signal. Activate this only when necessary, as it affects all developers and all teams simultaneously.

To deactivate:

```bash
laup policy emergency-stop deactivate --resolution-note="Incident resolved. Root cause: misconfigured test harness. No data exfiltration."
```

---

## 7. MCP Server Management

### 7.1 Overview

The Model Context Protocol (MCP) enables LAUP-managed agents to interact with external services and data sources in a structured, auditable way. LAUP acts as the registry and credential broker for MCP servers in your organization: developers reference MCP servers by their registered ID in instruction documents, and LAUP handles the credential injection, access control, and propagation to the relevant agent tools.

As an administrator, you monitor which MCP servers are registered, ensure credentials stay healthy and are rotated on schedule, track usage patterns, and decommission servers that are no longer needed.

### 7.2 Viewing Registered MCP Servers

To view all MCP servers registered in your organization:

```bash
laup mcp list --scope=org
```

```text
Registered MCP servers: org scope

ID              NAME                  ENDPOINT                          STATUS    CRED AGE  TEAMS
mcp_01ab2c3d    github-enterprise     https://github.acme.com/mcp       healthy   42d       all
mcp_02bc3d4e    jira-cloud            https://acme.atlassian.net/mcp    healthy   67d       all
mcp_03cd4e5f    internal-docs         https://docs.internal.acme.com    healthy   12d       all
mcp_04de5f6g    sentry-org            https://sentry.io/api/0/mcp       healthy   89d  (!)  all
mcp_05ef6g7h    datadog-metrics       https://api.datadoghq.com/mcp     degraded  31d       data-eng
mcp_06fg7h8i    vault-secrets         https://vault.acme.com/mcp        healthy   8d        platform-eng
```

The `(!)` indicator on `sentry-org` signals that the credential is 89 days old and approaching the 90-day rotation threshold. See Section 7.4 for credential rotation.

To filter by team:

```bash
laup mcp list --scope=team:platform-eng
```

To view detailed information about a specific MCP server:

```bash
laup mcp show mcp_03cd4e5f
```

```text
MCP Server: internal-docs
ID:         mcp_03cd4e5f
Endpoint:   https://docs.internal.acme.com
Status:     healthy
Scope:      org

Access:
  Teams:    all org members
  Tools:    claude-code, cursor

Credentials:
  Type:         bearer_token
  Age:          12 days
  Rotation due: in 78 days (2026-05-14)
  Last rotated: 2026-02-12 by admin@example.com

Usage (last 7 days):
  Total requests: 1,204
  Unique users:   38
  Top tools:      claude-code (87%), cursor (13%)

Registered by: admin@example.com on 2025-12-01
```

### 7.3 Monitoring Propagation Status

When you register a new MCP server or update its configuration, LAUP propagates the updated configuration to all registered adapters that need it. To check propagation status:

```bash
laup mcp propagation-status mcp_03cd4e5f
```

```text
Propagation status: internal-docs (mcp_03cd4e5f)
Configuration version: 7 (updated 2026-02-12T10:00:00Z)

ADAPTER       TEAMS AFFECTED  PROPAGATED  LAST SYNC
claude-code   all             YES         2026-02-25T14:30:00Z
cursor        all             YES         2026-02-25T14:28:41Z
aider         platform-eng    YES         2026-02-25T14:29:55Z
continue      all             PENDING     —

Note: 'continue' adapter has not yet completed first sync. Once it does,
      the MCP server configuration will be propagated automatically.
```

### 7.4 Credential Health and Rotation

LAUP tracks the age of every MCP server credential and alerts you when credentials approach the 90-day rotation threshold. To view all credentials approaching rotation:

```bash
laup mcp credential-health
```

```text
MCP credential health report
Generated: 2026-02-25T16:00:00Z

OVERDUE (>90 days):
  None

APPROACHING (>60 days):
  mcp_04de5f6g  sentry-org         89 days  (!!) Rotate immediately
  mcp_02bc3d4e  jira-cloud         67 days  (!)  Rotation due in 23 days

HEALTHY (<60 days):
  mcp_01ab2c3d  github-enterprise  42 days
  mcp_05ef6g7h  datadog-metrics    31 days
  mcp_03cd4e5f  internal-docs      12 days
  mcp_06fg7h8i  vault-secrets      8 days
```

To rotate a credential:

```bash
laup mcp rotate-credential mcp_04de5f6g
```

This opens a prompt asking you to paste the new credential value. LAUP encrypts it at rest using the platform's key management service (see DOC-402, Section 3), stores the new credential, and propagates the update to all relevant adapters within the next sync cycle. Developer sessions are not interrupted during credential rotation; adapters use the old credential until they receive the new one and switch over atomically.

If you need to rotate credentials for all servers at once (for example, as part of a security incident response):

```bash
laup mcp rotate-all-credentials --dry-run
```

The `--dry-run` flag shows which servers would be affected without making any changes. Remove the flag to proceed.

### 7.5 Usage Analytics

Understanding which MCP servers are most frequently accessed, and by which tools and teams, helps you prioritize monitoring and plan capacity.

```bash
laup mcp analytics --top=5 --period=7d
```

```text
MCP usage analytics: last 7 days

RANK  SERVER            REQUESTS  TOOLS USING  TEAMS USING
1     github-enterprise 18,440    2            5
2     jira-cloud        9,221     2            4
3     internal-docs     1,204     2            5
4     sentry-org        891       1            3
5     datadog-metrics   334       1            1
```

To see per-tool breakdown for a specific server:

```bash
laup mcp analytics mcp_01ab2c3d --period=7d --by=tool
```

```text
github-enterprise usage by tool (last 7 days):
  claude-code:  15,102 requests (81.9%)
  cursor:       3,338 requests (18.1%)
```

### 7.6 Decommissioning an MCP Server

When an MCP server is being retired or replaced, deregister it from LAUP.

```bash
laup mcp deregister mcp_04de5f6g
```

```text
Deregistering MCP server: sentry-org (mcp_04de5f6g)

Current usage:
  Active sessions using this server: 3
  Teams with access: all
  Projects referencing this server: 7

WARNING: Deregistering this server will:
  1. Immediately begin notifying the 3 active sessions that this server
     is being decommissioned. Sessions will receive a graceful termination
     signal; in-progress requests will be allowed to complete.
  2. Remove this server from the configuration of all adapters at next sync.
  3. Revoke stored credentials.
  4. Reference errors will appear in any instruction document still
     using @mcp/sentry-org until developers remove the reference.

  This action cannot be undone. The 7 projects referencing this server
  will need to update their instruction documents.

  Project owners will be notified by email.

Confirm deregistration? [y/N]: y

Deregistration initiated.
  Status:          deregistering
  Sessions notified: 3
  Adapter propagation: queued (next sync cycle)
  Project owner notifications: sent
```

Active sessions receive a graceful termination signal within seconds of deregistration. They are allowed to complete their current in-progress request before the session is terminated. New sessions cannot be established once deregistration begins.

After deregistration, developers who still have `@mcp/sentry-org` references in their instruction documents will see errors during the next sync. Encourage them to update their instructions before deregistering the server, or use the `--notify-project-owners` flag (enabled by default) to send them an automated email with the list of files that need updating.

---

## 8. User Management and SSO

### 8.1 Inviting Users

Individual user invitations are the standard way to onboard developers to LAUP when you do not have SCIM provisioning configured.

```bash
laup admin users invite \
  --email=new.developer@acme.com \
  --role=developer \
  --team=backend
```

```text
Invitation sent.
  Email:      new.developer@acme.com
  Role:       developer
  Team:       backend (added upon account activation)
  Invited by: admin@example.com
  Expires:    2026-03-11T16:00:00Z (14 days)

The user will receive an email with instructions to set up their account.
If SSO is configured, they will be directed to authenticate through your
identity provider.
```

Available roles for new invitations are:

- `developer` — Can create and manage their own projects, write project-level instructions, invoke skills, and register project-scoped tools. Cannot modify team or org settings.
- `team-admin` — All developer capabilities, plus the ability to manage team-level instructions, team memberships (within their team), and team-scoped resources.
- `admin` — Full platform administration capabilities. Use sparingly.
- `read-only` — Can view project configurations and audit logs but cannot make changes. Suitable for auditors or observers.

To invite a user without assigning them to a team immediately (they can be added to a team later):

```bash
laup admin users invite --email=new.user@acme.com --role=developer
```

To resend an expired invitation:

```bash
laup admin users reinvite --email=new.developer@acme.com
```

### 8.2 Bulk User Import

For large-scale onboarding, you can import multiple users from a CSV file.

The CSV format requires at minimum an `email` column. Optional columns are `role`, `team`, and `name`:

```csv
email,role,team,name
alice.chen@acme.com,developer,platform-eng,Alice Chen
bob.okafor@acme.com,developer,backend,Bob Okafor
carol.smith@acme.com,team-admin,frontend,Carol Smith
dave.jones@acme.com,developer,,Dave Jones
```

Users without a specified role default to `developer`. Users without a specified team are added to the organization but not assigned to a team.

```bash
laup admin users import users.csv
```

```text
Bulk import: users.csv
Parsing file... 4 users found.

Validating...
  ✓ alice.chen@acme.com         (developer, platform-eng)
  ✓ bob.okafor@acme.com         (developer, backend)
  ✓ carol.smith@acme.com        (team-admin, frontend)
  ✓ dave.jones@acme.com         (developer, unassigned)

All 4 users valid. Proceed with import? [y/N]: y

Importing...
  Invitation sent: alice.chen@acme.com
  Invitation sent: bob.okafor@acme.com
  Invitation sent: carol.smith@acme.com
  Invitation sent: dave.jones@acme.com

Import complete. 4 invitations sent.
Results saved to: import-report-2026-02-25.csv
```

The import report CSV includes the result for each row, which is useful for auditing in bulk onboarding scenarios.

### 8.3 SSO Configuration (SAML 2.0)

SSO is strongly recommended for any organization with more than a handful of users. It centralizes authentication through your existing identity provider, enables automatic MFA enforcement, and simplifies offboarding (deactivating a user in your IdP immediately revokes their LAUP access).

LAUP supports SAML 2.0 with any compliant identity provider. The following example configures Okta, which is the most common identity provider for engineering organizations.

**Step 1: Create a SAML application in Okta.**

In your Okta admin console, create a new SAML 2.0 application. Set the Single Sign-On URL to `https://app.laup.dev/auth/saml/callback` and the Audience URI (SP Entity ID) to `https://app.laup.dev`. Map the following attributes: `email` → `user.email`, `firstName` → `user.firstName`, `lastName` → `user.lastName`. Copy the metadata URL from Okta's SAML setup page.

**Step 2: Configure LAUP with the Okta metadata.**

```bash
laup admin sso configure \
  --provider=okta \
  --metadata-url=https://acme.okta.com/app/exkABC123/sso/saml/metadata
```

```text
SSO configuration: Okta
Fetching metadata from: https://acme.okta.com/app/exkABC123/sso/saml/metadata

Metadata retrieved successfully.
  EntityID:    http://www.okta.com/exkABC123
  Certificate: SHA-256 fingerprint: 9A:3F:2C:...
  SSO URL:     https://acme.okta.com/app/acme_laup/exkABC123/sso/saml

Configuration saved. SSO is not yet active.

To test SSO before activating:
  laup admin sso test --email=admin@example.com

To activate SSO:
  laup admin sso activate
```

**Step 3: Test before activating.**

```bash
laup admin sso test --email=admin@example.com
```

This sends a test authentication request to your IdP using your account. The CLI will open a browser tab for you to complete the SAML flow and report success or failure.

**Step 4: Activate SSO.**

```bash
laup admin sso activate
```

```text
SSO activated for organization: Acme Engineering
  Provider:      Okta
  Effect:        All new login attempts will be redirected to Okta.
                 Existing sessions remain valid until they expire.
  Grace period:  Password-based login remains available for 24 hours.
                 After the grace period, SSO is mandatory.

IMPORTANT: Ensure you have at least one admin account federated through
           Okta before the grace period ends. If all admins are locked out,
           contact support@laup.dev with your organization ID.
```

For other identity providers, the configuration flow is similar. Replace `--provider=okta` with `--provider=azure-ad`, `--provider=google`, `--provider=ping`, etc. Provider-specific attribute mapping guidance is available at `https://docs.laup.dev/sso`.

### 8.4 SCIM 2.0 Automatic Provisioning

SCIM 2.0 enables your identity provider to automatically create, update, and deactivate LAUP user accounts as you make changes in Okta, Azure AD, or another SCIM-capable IdP. This eliminates the need for manual invitations and ensures that offboarding via your IdP immediately propagates to LAUP.

**Enable SCIM in LAUP:**

```bash
laup admin scim enable
```

```text
SCIM provisioning enabled.
  SCIM endpoint: https://api.laup.dev/scim/v2/
  Bearer token:  [displayed once — copy this now]

Configure your identity provider to push user changes to the SCIM endpoint
using the bearer token above. Refer to your IdP's SCIM setup documentation.
```

**Configure SCIM in Okta:**

In your Okta LAUP application, navigate to the Provisioning tab and enable SCIM provisioning. Set the SCIM connector base URL to `https://api.laup.dev/scim/v2/` and enter the bearer token. Enable the "Create Users", "Update User Attributes", and "Deactivate Users" provisioning features. Map the Okta `groups` attribute to LAUP teams to automatically populate team memberships from Okta group assignments.

**Verify SCIM connectivity:**

```bash
laup admin scim status
```

```text
SCIM status: active
  Last provisioning event: 2026-02-25T14:00:00Z (user created: ivan.petrov@acme.com)
  Users managed via SCIM: 47
  Users managed manually: 7
  Last error: none
```

With SCIM active, avoid manually inviting users or managing team memberships through the LAUP CLI for SCIM-managed users — changes made in LAUP may be overwritten on the next SCIM sync. Use your IdP as the single source of truth for user provisioning.

### 8.5 Role Management

To view a user's current role:

```bash
laup admin users show --email=carlos.mendez@acme.com
```

```text
User: Carlos Mendez
Email: carlos.mendez@acme.com
ID:   user_01HX5B3MNPVQ4YJNE9TWEF3HI
Role: admin
Status: active
Teams: platform-eng (team-admin), backend (member)
Last login: 2026-02-25T08:22:01Z (Okta SSO)
```

To change a user's role:

```bash
laup admin users set-role \
  --email=carlos.mendez@acme.com \
  --role=team-admin
```

```text
Role updated.
  User:      carlos.mendez@acme.com
  Old role:  admin
  New role:  team-admin
  Changed by: admin@example.com
  Changed at: 2026-02-25T16:15:00Z

Note: Carlos has lost org admin privileges. He retains team-admin access
      for the teams where he has been granted team-admin role.
```

Role changes take effect immediately on the next authenticated request. Existing sessions inherit the new role within 60 seconds via token revalidation.

### 8.6 Viewing a User's Audit Trail

To view all auditable actions performed by a specific user:

```bash
laup audit log --user=user_01HX5B3MNPVQ4YJNE9TWEF3HI --limit=20
```

```text
Audit log: carlos.mendez@acme.com
Showing 20 most recent entries

TIMESTAMP              ACTION                             RESOURCE
2026-02-25T10:14:02Z   config.set                        team:platform-eng instructions v12
2026-02-25T10:11:33Z   config.publish                    team:platform-eng
2026-02-24T16:22:00Z   skill.submit-for-review           @acme/terraform-plan-review
2026-02-24T15:05:12Z   adapter.configure                 claude-code
2026-02-23T09:30:44Z   project.create                    infra-automation (platform-eng)
2026-02-22T14:18:22Z   config.set                        project:infra-automation
...
```

The audit log is append-only and tamper-evident. Each log entry is chained using a cryptographic hash to the previous entry, allowing verification that the log has not been altered. To verify audit log integrity for a specific user:

```bash
laup audit verify --user=user_01HX5B3MNPVQ4YJNE9TWEF3HI
```

```text
Audit log integrity: VERIFIED
  Entries verified: 284
  Chain integrity: intact
  No tampering detected.
```

To export audit logs for a user (e.g., for an HR or compliance process):

```bash
laup audit export \
  --user=user_01HX5B3MNPVQ4YJNE9TWEF3HI \
  --format=json \
  --output=carlos-audit-export.json
```

### 8.7 Offboarding a User

When an employee leaves the organization, deactivate their LAUP account promptly. If you have SCIM provisioning configured, deactivating the user in your IdP is sufficient — LAUP will deactivate the account automatically within the next SCIM sync cycle (typically within minutes). If you manage users manually, deactivate directly:

```bash
laup admin users deactivate user_01HX5B3MNPVQ4YJNE9TWEF3HI
```

```text
Deactivating user: Carlos Mendez (carlos.mendez@acme.com)

This action will:
  1. Immediately invalidate all active sessions and API tokens.
  2. Remove the user from all teams.
  3. Revoke any service account tokens associated with this user.
  4. Preserve all audit log entries (these cannot be deleted).
  5. Preserve project memberships and contribution history in read-only form.

  The user's personal memory summaries and project-scoped memories will
  be retained for 90 days per your organization's data retention policy,
  then automatically purged. To override, see: laup admin users data-policy.

Confirm deactivation? [y/N]: y

User deactivated.
  Sessions revoked:  2 (including 1 active session terminated)
  Tokens revoked:    3
  Teams removed from: platform-eng, backend
  Deactivated by:    admin@example.com
  Deactivated at:    2026-02-25T16:30:00Z
```

Deactivation is immediate and irreversible without admin reactivation. The deactivated user cannot log in and cannot authenticate via any API token. All their sessions are terminated within seconds.

To reactivate a user who was deactivated by mistake:

```bash
laup admin users reactivate user_01HX5B3MNPVQ4YJNE9TWEF3HI
```

---

## 9. Cost Management

### 9.1 Overview

LAUP aggregates LLM usage costs from all registered tools across your organization and surfaces them in a unified cost management view. Costs are attributed at the project and team level, enabling you to set budgets, identify outliers, generate chargeback reports, and make data-driven decisions about AI usage.

Cost data is collected via the adapter sync mechanism: adapters report token usage and estimated costs back to LAUP at the end of each session. Cost estimates are based on the pricing model configured for each tool in the adapter settings. For accurate figures, ensure that the model and pricing configuration in each adapter reflects your actual contracted pricing with the model provider.

### 9.2 Setting an Org-Wide Budget

An org-wide budget sets the maximum total spend across all tools and teams in a given period. When the budget threshold is approached, LAUP sends alert notifications to all org admins. When it is reached, new agent sessions can be configured to either warn users, require approval, or be blocked entirely.

```bash
laup cost budget set \
  --amount=10000 \
  --period=monthly \
  --org \
  --alert-at=80 \
  --alert-at=95 \
  --on-limit=warn
```

```text
Org budget configured.
  Amount:     $10,000 / month
  Alert at:   $8,000 (80%) and $9,500 (95%)
  On limit:   warn (users see a warning but are not blocked)
  Effective:  March 2026 billing cycle
  Set by:     admin@example.com
```

The `--on-limit` options are:

- `warn` — Users receive a warning that the org budget has been reached but can continue working.
- `approve` — New sessions require explicit admin approval once the limit is reached.
- `block` — New sessions are blocked until an admin resets the budget counter or increases the limit.

For most organizations, `warn` is appropriate for the org-wide budget, with `block` reserved for team-level budgets in cases where hard enforcement is required.

### 9.3 Viewing Cost Breakdown by Team

```bash
laup cost breakdown --period=2026-02 --by=team
```

```text
Cost breakdown: February 2026 (month to date: Feb 1 – Feb 25)

TEAM             SPEND    BUDGET   % OF BUDGET  TREND
platform-eng     $1,204   $2,000   60.2%        +8% vs. Jan
backend          $3,441   $4,000   86.0%  (!)   +22% vs. Jan
frontend         $1,876   $2,500   75.0%        +5% vs. Jan
data-eng         $2,109   $2,500   84.4%  (!)   +31% vs. Jan
security         $388     $500     77.6%        -3% vs. Jan

Org total:       $9,018   $10,000  90.2% (!!)
Alert status:    95% threshold reached. Admins notified.

Note: 5 days remain in the billing cycle. At current run rate, org
      total will reach ~$10,818, exceeding budget by ~$818.
```

The Web UI cost dashboard at `https://app.laup.dev/cost` provides interactive charts for this data, including time-series graphs, per-project drill-downs, and tool-level breakdowns within each team.

### 9.4 Setting Team Budgets and Alert Thresholds

Team-level budgets allow you to distribute the org budget across teams and enforce per-team spending limits.

```bash
laup cost budget set \
  --amount=4000 \
  --period=monthly \
  --team=backend \
  --alert-at=75 \
  --alert-at=90 \
  --on-limit=warn \
  --notify=carlos.mendez@acme.com
```

The `--notify` flag sends budget alerts to a specific person (typically the team lead) in addition to org admins. Team budgets and alerts are visible to team admins via `laup cost breakdown --team=backend --period=2026-02`.

### 9.5 Monthly Chargeback Report Generation

For organizations that need to allocate AI costs back to business units or internal cost centers, LAUP can generate monthly chargeback reports.

```bash
laup cost report \
  --period=2026-01 \
  --format=csv \
  --output=chargeback-jan-2026.csv \
  --breakdown=team,project,tool
```

```text
Generating chargeback report: January 2026
  Teams:    5
  Projects: 41
  Tools:    4
  Rows:     164

Report saved to: chargeback-jan-2026.csv

Summary:
  Total spend: $8,441.22
  Largest team: backend ($3,201.44, 38.0%)
  Highest cost project: backend/api-gateway ($1,108.33)
  Most expensive tool: claude-code ($6,882.51, 81.5%)
```

The CSV includes columns for team, project, tool, model, input tokens, output tokens, and total cost, along with unit prices for audit purposes.

### 9.6 Identifying Cost Outliers

Cost anomaly detection identifies teams or projects whose spending has deviated significantly from their historical baseline. This catches runaway AI usage early before it significantly impacts the budget.

```bash
laup cost anomalies --last=30d
```

```text
Cost anomalies: last 30 days
Threshold: >2 standard deviations from 90-day baseline

SEVERITY  ENTITY                          SPEND    BASELINE  DEVIATION
HIGH      team:data-eng                   $2,109   $1,102    +91%
HIGH      project:backend/api-gateway     $1,108   $601      +84%
MEDIUM    project:data-eng/ml-pipeline    $788     $431      +83%
LOW       project:frontend/design-system  $312     $195      +60%

Recommendations:
  data-eng: Large spike detected Feb 12–15. Correlates with release of
            new ML training pipeline. Consider setting a project-level
            budget for data-eng/ml-feature-store-infra.

  backend/api-gateway: Gradual increase over 30 days. No single spike.
                       May indicate increased developer usage rather than
                       an anomaly. Review with team lead.
```

Drill into a specific anomaly for more context:

```bash
laup cost anomalies --entity=team:data-eng --detail
```

This provides a day-by-day cost graph and lists the specific projects and users driving the anomalous spending, giving you the information needed to have an informed conversation with the team lead.

---

## 10. Administration Checklist

Consistent, regular administrative hygiene keeps LAUP secure, well-governed, and cost-efficient. The following monthly checklist captures the minimum set of tasks that every LAUP platform administrator should perform at the start of each month.

### Monthly Administration Tasks

**1. Review admin access list and remove departed employees.**

Pull the list of all users with admin or team-admin roles and cross-reference against your HR system's active employee list. Any former employee whose LAUP account was not deactivated at offboarding should be deactivated immediately.

```bash
laup admin users list --role=admin
laup admin users list --role=team-admin
```

For each user who should no longer have elevated access, either downgrade their role or deactivate their account as appropriate.

**2. Review 90-day-old API keys flagged for rotation.**

Run the credential health report and rotate any credentials at or beyond 90 days.

```bash
laup mcp credential-health
```

Also check for personal API tokens that have not been used or rotated recently:

```bash
laup admin tokens list --age=90d
```

Tokens that are older than 90 days and have not been used in 30 or more days should be revoked. Tokens that are older than 90 days and are still in active use should have their owners notified to rotate them.

**3. Review pending policy approvals.**

Do not let policy approval requests sit in the queue. Stale approvals create uncertainty for developers who submitted them and may indicate that a needed policy change is being blocked by process friction.

```bash
laup policy approvals
```

Review each pending approval, run impact analysis where appropriate, and either approve or reject with a clear reason.

**4. Download and verify audit log chain integrity.**

LAUP's audit logs are tamper-evident but only provide value if you verify them. Run the integrity check for the previous month's logs:

```bash
laup audit verify --period=2026-01
```

```text
Audit log integrity check: January 2026
  Entries verified: 142,304
  Chain integrity: intact
  No tampering detected.
  Export saved to: audit-verify-2026-01.json
```

If integrity verification fails, treat it as a security incident and contact Anthropic support immediately while preserving all log files. The verification export should be stored in your compliance records.

**5. Check tool adapter health — any adapters in degraded state?**

```bash
laup adapter list
```

Any adapter in `degraded` or `unreachable` state should be investigated and resolved. A degraded adapter means developers on that tool are receiving stale instructions, which undermines the consistency guarantees that LAUP provides.

**6. Review the skill library for outdated or unused skills.**

```bash
laup skill analytics --unused --period=90d
```

Skills that have had zero invocations in 90 days are candidates for deprecation. Review the list with relevant team leads before deprecating, as some skills may be infrequently used but still important (e.g., a skill for handling security incidents that is invoked only when an incident occurs).

Also review the review queue for any skill submissions that have been waiting longer than two weeks:

```bash
laup skill review-queue
```

**7. Pull monthly cost report and distribute to team leads.**

Generate the monthly chargeback report for the prior month and send it to each team lead so they have visibility into their team's AI usage costs.

```bash
laup cost report \
  --period=$(date -v-1m +%Y-%m) \
  --format=csv \
  --output=chargeback-$(date -v-1m +%Y-%m).csv \
  --breakdown=team,project,tool
```

Review the cost anomalies report alongside the chargeback report to identify any teams whose spending trends warrant a conversation.

```bash
laup cost anomalies --last=30d
```

Send each team lead their team's portion of the report along with a summary of any cost anomalies detected in their team.

---

### Quick Reference: Common Admin Commands

The following table summarizes the CLI commands most frequently used in day-to-day administration.

| Task | Command |
|------|---------|
| List all teams | `laup admin teams list` |
| Create a team | `laup admin teams create --name="..." --slug="..."` |
| Add user to team | `laup admin teams add-member --team=SLUG --email=EMAIL` |
| List team members | `laup admin teams list-members --team=SLUG` |
| List registered tools | `laup adapter list` |
| Check adapter health | `laup adapter status TOOL` |
| Update an adapter | `laup adapter update TOOL` |
| Set org instructions | `laup config set --scope=org` |
| Set team instructions | `laup config set --scope=team:SLUG` |
| View resolved instructions | `laup config resolve --scope=team:SLUG` |
| Lock an instruction section | `laup config lock-section SECTION --scope=org` |
| Check instruction sync status | `laup config status --scope=org` |
| Roll back instructions | `laup config rollback --scope=org --version=VERSION` |
| List active policies | `laup policy list --scope=org` |
| Check emergency stop status | `laup policy emergency-status` |
| List MCP servers | `laup mcp list --scope=org` |
| Check credential health | `laup mcp credential-health` |
| Rotate MCP credential | `laup mcp rotate-credential SERVER_ID` |
| Invite a user | `laup admin users invite --email=EMAIL --role=ROLE` |
| Bulk import users | `laup admin users import FILE.csv` |
| Configure SSO | `laup admin sso configure --provider=okta --metadata-url=URL` |
| Deactivate a user | `laup admin users deactivate USER_ID` |
| View user audit log | `laup audit log --user=USER_ID` |
| Set org budget | `laup cost budget set --amount=AMOUNT --period=monthly --org` |
| View cost breakdown | `laup cost breakdown --period=YYYY-MM --by=team` |
| Find cost anomalies | `laup cost anomalies --last=30d` |
| Generate chargeback report | `laup cost report --period=YYYY-MM --format=csv` |

---

*For support, file a ticket at `https://support.laup.dev` or contact your Anthropic account team. For security incidents, use the dedicated security contact at `security@laup.dev`.*

*Related documents: DOC-401 (Deployment Guide), DOC-402 (Security Guide), DOC-404 (Developer Guide), DOC-405 (CLI Reference), DOC-406 (Claude Code Adapter Guide), DOC-407 (Skill Authoring Guide), DOC-408 (Policy Authoring Guide)*
