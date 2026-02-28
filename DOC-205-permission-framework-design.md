# DOC-205: Permission & Safety Framework Technical Design

# LAUP — LLM Agent Unification Provider

| Field          | Value                                                    |
|----------------|----------------------------------------------------------|
| Document ID    | DOC-205                                                  |
| Version        | 1.0.0                                                    |
| Status         | Draft — Pending Security Review                          |
| Date           | 2026-02-25                                               |
| Authors        | Platform Architecture Team                               |
| Audience       | Engineering, Security, Platform Operations               |
| Classification | Internal — Phase 2 Architecture                          |
| Parent Doc     | DOC-201: System Architecture Document                    |
| Related Docs   | DOC-103 (Capability Requirements), DOC-104 (NFR Spec)    |

---

> **SECURITY REVIEW REQUIRED**: This document must be reviewed and signed off by
> the Security team before implementation of any section begins. Sections marked
> with the 🔒 symbol contain security-critical design decisions. Changes to any
> 🔒-marked section after initial sign-off require a new security review cycle
> before those changes may be merged or deployed.

---

## Table of Contents

1. [Overview](#1-overview)
2. [Policy Model 🔒](#2-policy-model-)
3. [Policy Scoping & Inheritance 🔒](#3-policy-scoping--inheritance-)
4. [Policy Distribution & Enforcement Architecture 🔒](#4-policy-distribution--enforcement-architecture-)
5. [HITL (Human-in-the-Loop) Approval Gates](#5-hitl-human-in-the-loop-approval-gates)
6. [Audit Log Design 🔒](#6-audit-log-design-)
7. [Emergency Controls 🔒](#7-emergency-controls-)
8. [Policy Authoring Interface](#8-policy-authoring-interface)
9. [RBAC Design](#9-rbac-design)
10. [Security Considerations 🔒](#10-security-considerations-)

---

## 1. Overview

### 1.1 The Problem

The LLM agent ecosystem as of early 2026 presents a severe and unresolved security
governance challenge: no cross-tool mechanism exists for defining, distributing, or
enforcing a consistent permission policy across the AI agent tools that act on behalf
of developers in production codebases and connected systems.

The source analysis (`llm-agent-ecosystem.md`, Section 2.5) characterizes the current
landscape precisely:

> Teams with security or compliance requirements cannot apply a consistent policy across
> their agent stack. Each tool requires separate configuration — where controls exist
> at all.

The variation across tools is not a matter of degree; it is categorical:

- **Claude Code** provides a sophisticated per-session permission model: `allowedTools`
  and `deniedTools` arrays in `settings.json`, three permission modes (auto, manual,
  restricted), and `PreToolUse` / `PostToolUse` hooks that can veto tool execution by
  returning exit code 2. This is the most capable per-tool control surface in the
  ecosystem.

- **Devin** provides enterprise-grade audit logging, human-in-the-loop approval gates
  for consequential actions, organization-level access controls, and SSO integration.
  Devin's controls are comprehensive but closed: they govern only Devin actions and
  cannot be extended to enforce policy on Claude Code, Cursor, or any other tool.

- **Cursor, Windsurf, GitHub Copilot, Gemini CLI, OpenCode, Continue.dev, and Aider**
  provide no meaningful per-tool permission controls. These tools rely entirely on model
  judgment, which is neither auditable nor enforceable by policy.

The practical consequence is illustrated by a common scenario. A team wants to prevent
any AI agent from pushing to the `main` branch without human review. In Claude Code,
this can be encoded as a `deniedTools` entry and a `PreToolUse` hook. In Cursor, the
team can write a `.cursorrules` instruction asking Cursor not to do this, but there is
no enforcement mechanism — the model may or may not comply, and there is no audit
record either way. In Gemini CLI, there is no configuration mechanism at all. If the
team uses three of these tools simultaneously, the policy holds in one tool and is
advisory-at-best in the others.

This is not merely inconvenient. As AI agents gain the capability to execute shell
commands, push to version control, call external APIs, deploy to infrastructure, and
interact with databases, the absence of a cross-tool policy layer represents a genuine
and growing risk surface. Security teams cannot satisfy compliance obligations or audit
requirements in an environment where agent actions may or may not be governed by policy
depending on which tool happened to be invoked.

The unsolved gap is explicit in Section 6 of the source analysis:

> No infrastructure exists to define a single permission policy that enforces
> consistently across multiple agent tools. A team that wants to prevent agents from
> pushing to `main` must configure this separately in each tool — where controls exist
> at all. An org-wide safety policy layer would need to operate at the infrastructure
> level, below individual tools.

### 1.2 The Solution

LAUP's Permission & Safety Framework resolves this gap by introducing a unified,
infrastructure-level policy enforcement layer that operates independently of any
individual tool's native permission model. The framework has four load-bearing design
decisions:

**Cedar as the policy language.** The Cedar policy language (open source, developed by
Amazon Web Services, used in Amazon Verified Permissions) provides a formally typed,
auditable, and machine-evaluable policy format. Cedar policies are structured code, not
natural language — they have deterministic semantics and can be evaluated in under 10ms.
This aligns with Architecture Principle 7 (Standards-First) and Architecture Principle 4
(Configuration as Code). See Section 2 for the full policy model.

**Per-evaluation, write-ahead audit logs.** Every policy evaluation — whether the
decision is permit or deny — is recorded in a tamper-evident, append-only audit log
before the decision is returned to the caller. This design eliminates the possibility
of an unlogged permit decision. The audit log is the authoritative record of every
action that any AI agent attempted, whether or not it was allowed to proceed. See
Section 6 for the full audit log design.

**Fail-closed by default.** When the policy evaluation engine encounters any form of
uncertainty — unreachable backend, stale cache, malformed policy — it defaults to
deny. This is Architecture Principle 5 (Fail-Closed by Default for Permission
Enforcement) encoded at the implementation level. No component may override this
default without explicit operator configuration. See Section 4 for enforcement details.

**Tool-agnostic enforcement with tool-specific adapters.** The policy framework defines
a single evaluation model and a single decision API. Each registered tool's adapter
translates tool-native action signals (Claude Code's `PreToolUse` hook, an MCP tool
call, an Aider commit) into the canonical policy evaluation request format. This means
adding support for a new tool does not require changes to the policy engine — only a
new adapter. See Section 4 for the per-tool enforcement matrix.

### 1.3 Relationship to DOC-201

DOC-201 (System Architecture Document) Section 4.4 defines the Policy Evaluation Engine
as a LAUP subsystem and establishes its top-level contracts: Cedar-based evaluation,
in-process integration for p99 < 10ms latency, fail-closed behavior, emergency kill-
switch, and write-ahead audit logging. This document is the detailed design for DOC-201
Section 4.4. Where DOC-201 defines what the Policy Evaluation Engine does, this document
defines how it is designed, what schemas it uses, and how every security-critical
property is implemented.

The permission enforcement data flow described in DOC-201 Section 5.3 is the normative
reference for the enforcement path described in Section 4 of this document. Readers
should consult that diagram alongside Section 4 of this document.

---

## 2. Policy Model 🔒

> **SECURITY REVIEW REQUIRED**: This section defines the core policy abstraction. Any
> change to entity definitions, action vocabulary, policy schema, or conflict resolution
> rules requires security re-review before implementation.

### 2.1 Entity Model

A policy in the LAUP framework is a statement about whether an entity called the
**subject** is permitted to perform an **action** on an entity called the **resource**,
optionally constrained by **conditions** drawn from contextual attributes. Before
defining policy syntax, it is necessary to define the full vocabulary of subjects,
resources, and actions that policies may reference.

#### 2.1.1 Subject Entities

Subjects are the actors whose permissions are governed. The LAUP policy model recognizes
three categories of subject:

**Human identity subjects** represent individual developers and their organizational
memberships:

- `Developer` — an individual developer identity, identified by their LAUP user ID and
  authenticated via the Identity and Auth Service. A developer identity carries claims
  including their team memberships, their organization membership, and their LAUP RBAC
  roles.
- `Team` — a named group of developers within an organization, used for group-level
  policy assignment. A developer's effective permissions include both their individual
  permissions and all permissions granted to any team of which they are a member.
- `Organization` — the top-level organizational entity. Policies assigned at the
  organization level apply to all members of the organization regardless of team
  membership.

**Tool identity subjects** represent the AI agent tools that perform actions on behalf
of developers:

- `ToolIdentity` — the authenticated identity of a specific AI tool adapter instance.
  Every registered tool adapter authenticates using OAuth 2.0 client credentials; the
  resulting access token carries a `tool_identity_id` claim that identifies which tool
  (e.g., `claude-code`, `cursor`, `gemini-cli`) is making the policy evaluation
  request. Tool identity is used to write tool-specific policies such as "Claude Code
  may use the bash tool only when working in `/tmp`."

**Agent identity subjects** represent autonomous agent sessions:

- `AgentIdentity` — the identity of an active AI agent session, distinct from both the
  developer who initiated the session and the tool that is running the session. An agent
  identity carries the session ID, the initiating developer's identity, the tool
  identity, and any agent-specific attributes (e.g., Devin's session ID, Claude Code's
  sub-agent identifier). Agent identity enables policies scoped to a particular agent's
  capabilities within a session, independent of which developer launched it.

#### 2.1.2 Resource Entities

Resources are the objects that subjects act upon. The LAUP policy model defines the
following resource types:

- `FilePath` — a file or directory path on the developer's filesystem or in a version-
  controlled repository. Supports glob patterns in policy conditions (e.g.,
  `/tmp/**`, `src/auth/**`, `*.env`).
- `GitBranch` — a named branch in a git repository. The most common resource for
  protecting production codebases (e.g., `main`, `production`, `release/*`).
- `GitRepository` — a git repository, identified by remote URL or repository name.
  Used for coarser-grained access control when all branches of a repository should be
  uniformly restricted.
- `ExternalAPI` — an external API endpoint, identified by base URL or domain. Used to
  govern which external services AI agents may call (e.g., `api.stripe.com`,
  `*.amazonaws.com`).
- `MCPServer` — a registered MCP server, identified by its server name in the MCP
  registry. Policies can permit or deny agent access to entire MCP servers or to
  specific tool names within a server.
- `ShellCommand` — a shell command or command prefix. Used to govern which shell
  commands AI agents may execute (e.g., `rm -rf`, `psql`, `kubectl delete`).
- `DatabaseMigration` — a database migration script or migration runner invocation.
  A specialized resource type that triggers mandatory HITL approval gates when accessed.
- `LLMApiCall` — a call to an LLM API endpoint. Used in conjunction with the Cost
  Aggregator to enforce per-developer, per-project, and per-organization spending caps.

#### 2.1.3 Action Vocabulary

Actions are the operations that subjects may perform on resources. The following action
vocabulary applies uniformly across all resource types, though not every action is
meaningful for every resource type:

| Action    | Description                                                    | Primary Resource Types           |
|-----------|----------------------------------------------------------------|----------------------------------|
| `read`    | Read, view, or retrieve a resource                             | FilePath, GitBranch, ExternalAPI |
| `write`   | Write, modify, or update a resource                            | FilePath, ExternalAPI            |
| `execute` | Execute a command or invoke a tool                             | ShellCommand, MCPServer          |
| `push`    | Push commits to a branch or repository                         | GitBranch, GitRepository         |
| `delete`  | Delete a resource (file, branch, record)                       | FilePath, GitBranch              |
| `invoke`  | Invoke an MCP tool or API endpoint                             | MCPServer, ExternalAPI           |
| `migrate` | Execute a database migration                                   | DatabaseMigration                |
| `spend`   | Incur LLM API cost (virtual action for budget enforcement)     | LLMApiCall                       |

### 2.2 Policy Schema

LAUP policies are expressed in the Cedar policy language. Cedar was chosen because it
satisfies the following requirements simultaneously: it is formally typed (preventing
a class of policy authoring errors at parse time), it supports structured conditions
over rich attribute sets (enabling time-based, branch-based, and resource-based
conditions), it is evaluable in memory in under a millisecond per policy (critical for
the p99 < 10ms aggregate evaluation latency requirement), and it is an open standard
with published formal semantics.

#### 2.2.1 Cedar Policy Structure

A Cedar policy has the following general structure:

```cedar
// Policy identifier and metadata comment
// policy_id: <uuid>
// scope: org | team | project
// version: <semver>

<effect> (
  principal <is | == | in> <EntityType> | <EntitySet>,
  action    <is | == | in> <Action>     | <ActionSet>,
  resource  <is | == | in> <EntityType> | <EntitySet>
)
when {
  <condition expression>
};
```

The `effect` is either `permit` or `forbid`. In Cedar's semantics, explicit `forbid`
rules override `permit` rules at the same evaluation priority level. This is the
foundation of the deny-overrides conflict resolution model (Section 2.4).

The `principal` clause identifies the subject entity or set of entities to which the
policy applies. The `action` clause identifies the action or set of actions governed.
The `resource` clause identifies the resource or resource type governed. The `when`
clause (optional) provides a boolean condition that must be true for the policy to
apply.

LAUP extends Cedar's base entity schema with LAUP-specific entity types (Developer,
Team, Organization, ToolIdentity, AgentIdentity, FilePath, GitBranch, etc.) and with
LAUP-specific context attributes (current timestamp, working directory, budget
remaining, session attributes). These extensions are registered in LAUP's Cedar schema
definition and validated at policy parse time.

#### 2.2.2 Policy Types

**Allow policies** grant permission to a subject to perform an action on a resource.
Allow policies represent the positive grant of a capability and are always subject to
override by deny policies at the same or higher scope level.

**Deny policies** explicitly prohibit a subject from performing an action on a resource.
Deny policies are the primary enforcement mechanism for security constraints. Because
Cedar's semantics treat explicit `forbid` as higher priority than `permit` at the same
scope, deny policies cannot be overridden by allow policies at an equal or lower scope.
(They can be overridden by a higher-scope emergency deny, but not relaxed by a lower-
scope allow. See Section 3.3.)

**Conditional policies** are allow or deny policies with a `when` clause that restricts
the policy's applicability to specific circumstances. LAUP's schema supports three
primary condition categories:

- **Time-based conditions**: Policies that apply only during or outside of a specified
  time window (e.g., "deny all agent actions outside business hours," or "permit
  elevated access only during an approved maintenance window").
- **Branch-based conditions**: Policies conditioned on the current git branch context
  (e.g., "deny push to any branch matching `release/*` unless the actor has the
  `release-manager` role").
- **Resource-based conditions**: Policies conditioned on resource attributes such as
  file path pattern matching, API domain, or database name (e.g., "permit file reads
  only within `/tmp`").

### 2.3 Concrete Policy Examples

The following examples illustrate the full range of policy types using LAUP's Cedar
schema. Each example includes the Cedar policy text, its intended enforcement effect,
and notes on which entities and conditions are involved.

#### Example 1: Deny Any Agent from Pushing to `main`

This policy protects the `main` branch from any AI agent push action, regardless of
which tool the agent is using, regardless of which developer initiated the session, and
regardless of any allow policy that might exist at a lower scope.

```cedar
// policy_id: pol_deny_push_main_01
// scope: org
// version: 1.0.0
// description: Prevent all AI agents from pushing to the main branch.
//              Human developers may still push through normal git tooling.
// security_review_required: true

forbid (
  principal is AgentIdentity,
  action    == Action::"git:push",
  resource  == GitBranch::"main"
);
```

This policy uses an unconditional `forbid` — there is no `when` clause, so it applies
in all circumstances. It scopes the principal to `AgentIdentity`, which means human
developers using git directly are not governed by this policy (they are subject to the
organization's normal repository access controls). Only AI agent sessions are
restricted. The resource is the literal branch name `main`. A companion policy
protecting `production` would be identical with the resource changed to
`GitBranch::"production"`.

To protect all branches matching a pattern (e.g., all release branches), the resource
clause uses LAUP's glob-matching extension:

```cedar
// policy_id: pol_deny_push_release_01
// scope: org
// version: 1.0.0
// description: Prevent all AI agents from pushing to release/* branches.

forbid (
  principal is AgentIdentity,
  action    == Action::"git:push",
  resource  is GitBranch
)
when {
  resource.name.startsWith("release/")
};
```

#### Example 2: Permit Claude Code to Use the `bash` Tool Only in `/tmp`

This policy allows Claude Code to execute shell commands via the bash tool, but
restricts execution to when the working directory is within `/tmp`. Execution outside
this sandboxed directory is denied by the absence of a corresponding allow policy
(fail-closed default).

```cedar
// policy_id: pol_permit_claudecode_bash_tmp_01
// scope: org
// version: 1.0.0
// description: Allow Claude Code agents to use the bash tool only when the
//              current working directory is within /tmp. Outside /tmp, no
//              allow policy exists, so the default deny applies.

permit (
  principal is AgentIdentity,
  action    == Action::"tool:execute",
  resource  == MCPServer::"bash"
)
when {
  principal.tool_identity == ToolIdentity::"claude-code" &&
  context.working_directory.startsWith("/tmp/")
};
```

The `context.working_directory` attribute is a LAUP-defined context attribute injected
into every policy evaluation request by the Claude Code adapter. The adapter reads the
current working directory from the tool session at intercept time and includes it in
the evaluation context. Policies that reference `context.working_directory` are only
evaluable for tools whose adapters populate this context attribute; for tools that do
not provide a working directory (e.g., Devin, which runs in a remote VM), this condition
evaluates to false, meaning the policy does not apply.

#### Example 3: Require Human Approval Before Any Agent Executes a Database Migration

This policy combines a `forbid` rule with LAUP's HITL approval extension. Rather than
unconditionally denying database migration execution, the policy denies execution unless
a valid HITL approval token is present in the request context. The HITL system (Section
5) generates this token when a human approver has reviewed and approved the specific
migration in the specific session.

```cedar
// policy_id: pol_require_hitl_db_migration_01
// scope: org
// version: 1.0.0
// description: Block database migration execution by any agent unless a valid
//              human approval token has been issued for this specific action
//              in this specific session.

forbid (
  principal is AgentIdentity,
  action    == Action::"migrate",
  resource  is DatabaseMigration
)
unless {
  context.hitl_approval_token.isValid() &&
  context.hitl_approval_token.action == "migrate" &&
  context.hitl_approval_token.resource_id == resource.id &&
  context.hitl_approval_token.session_id == principal.session_id
};
```

Note the use of the `unless` clause (Cedar's `unless` is semantically equivalent to
`when { !(...) }`). The policy denies the action unless all four conditions are true:
the token must be cryptographically valid, the token must authorize a migration action,
the token must be for this specific migration resource (preventing token reuse across
different migrations), and the token must be bound to the current agent session
(preventing token sharing between sessions). If the HITL approval token is absent or
fails any of these checks, the `forbid` applies and the migration is blocked.

#### Example 4: Enforce a Per-Developer Daily Cost Cap of $50

This policy uses LAUP's budget enforcement extension to the Cedar schema. The Cost
Aggregator maintains a real-time daily spending counter per developer; this counter is
injected as a context attribute at evaluation time. When a developer's daily spend
reaches $50, all `spend` actions are denied for the remainder of the day.

```cedar
// policy_id: pol_developer_daily_spend_cap_01
// scope: org
// version: 1.0.0
// description: Deny LLM API calls when a developer's daily spend has reached
//              or exceeded $50.00 USD. The daily cap resets at 00:00 UTC.

forbid (
  principal is Developer,
  action    == Action::"spend",
  resource  is LLMApiCall
)
when {
  context.developer_daily_spend_usd >= decimal("50.00")
};
```

The `context.developer_daily_spend_usd` attribute is populated by the Cost Aggregator's
real-time spend tracking service. The Cost Aggregator maintains a per-developer daily
spend counter in Redis (for p99 < 5ms lookup latency) and pushes the current value into
the policy evaluation context on every LLM call intercept. When the cap is reached, the
deny rule fires and the LLM call is blocked before it reaches the LLM provider. The
adapter returns a structured error to the tool session indicating the cap has been
reached and when it resets.

Budget caps at team and organization scope follow the same pattern, replacing the
`Developer` principal with `Team` or `Organization` and substituting the appropriate
spend context attribute.

### 2.4 Policy Priority and Conflict Resolution

Multiple policies may apply to a single evaluation request. The conflict resolution
rules are deterministic and must be applied in the following order:

1. **Emergency deny rules** are evaluated first, before any other policy. An active
   emergency stop (Section 7) generates an implicit emergency deny rule that applies to
   all subjects, all actions, and all resources within the governed scope. Emergency
   deny rules cannot be overridden by any other policy.

2. **Explicit `forbid` rules** are evaluated next. All applicable `forbid` policies
   at all active scopes (org, team, project) are collected and evaluated. If any
   `forbid` rule matches, the decision is deny. Explicit `forbid` rules cannot be
   overridden by `permit` rules at the same or lower scope level. This is the canonical
   Cedar semantics: "deny overrides permit."

3. **Explicit `permit` rules** are evaluated if and only if no `forbid` rule matched.
   All applicable `permit` policies at all active scopes are collected and evaluated.
   If any `permit` rule matches, the decision is allow.

4. **Default effect** is applied if neither `forbid` nor `permit` rules matched. The
   default effect is configurable at the organization level; it must be `deny` for
   organizations with a fail-closed security posture (which is the recommended default
   and the LAUP platform default). Organizations may configure `allow` as the default
   for specific scopes (e.g., within a development sandbox project), but the org-level
   default may not be relaxed by team or project configurations.

The following ASCII diagram illustrates the decision tree:

```text
  Policy Evaluation Request Received
               │
               ▼
  ┌────────────────────────────────┐
  │  1. Check Emergency Kill-Switch │
  │     (any active emergency stop  │
  │      for this scope?)           │
  └────────────────────────────────┘
               │
       YES ────┴──── NO
        │              │
        ▼              ▼
     DENY          ┌────────────────────────────────┐
   (emergency)     │  2. Evaluate all applicable     │
                   │     FORBID rules                │
                   │     (org + team + project)      │
                   └────────────────────────────────┘
                              │
                   match ─────┴───── no match
                    │                    │
                    ▼                    ▼
                  DENY            ┌────────────────────────────────┐
               (explicit          │  3. Evaluate all applicable     │
                forbid)           │     PERMIT rules                │
                                  │     (org + team + project)      │
                                  └────────────────────────────────┘
                                             │
                                  match ─────┴──── no match
                                   │                   │
                                   ▼                   ▼
                                 ALLOW         ┌──────────────────┐
                               (explicit        │  4. Apply default │
                                permit)         │     effect        │
                                               └──────────────────┘
                                                        │
                                             deny ──────┴──── allow
                                              │                 │
                                              ▼                 ▼
                                           DENY              ALLOW
                                         (default)          (default)
```

---

## 3. Policy Scoping & Inheritance 🔒

> **SECURITY REVIEW REQUIRED**: The scope hierarchy and inheritance rules determine
> the blast radius of any policy misconfiguration. Changes to inheritance rules,
> override restrictions, or composition semantics require security re-review.

### 3.1 Scope Hierarchy

LAUP policies exist at one of four scope levels. The scope hierarchy is strictly
ordered: organization is the highest authority, and developer-override is the lowest.

```text
  ┌──────────────────────────────────────────────────────────────┐
  │                    ORGANIZATION SCOPE                        │
  │  Policies here apply to all developers, teams, projects,     │
  │  and agents within the organization.                         │
  │                                                              │
  │  Authority: Absolute. Org-level forbid rules cannot be       │
  │  relaxed or overridden by any lower scope.                   │
  │                                                              │
  │  Managed by: org-admin, security-admin                       │
  └──────────────────────────────┬───────────────────────────────┘
                                 │ inherits
                                 ▼
  ┌──────────────────────────────────────────────────────────────┐
  │                      TEAM SCOPE                              │
  │  Policies here apply to all developers, projects, and agents │
  │  belonging to the team.                                      │
  │                                                              │
  │  Authority: Can add restrictions (new forbid rules, narrower │
  │  permit rules). Cannot relax org-level restrictions.         │
  │                                                              │
  │  Managed by: org-admin, security-admin, team-lead            │
  └──────────────────────────────┬───────────────────────────────┘
                                 │ inherits
                                 ▼
  ┌──────────────────────────────────────────────────────────────┐
  │                    PROJECT SCOPE                             │
  │  Policies here apply to all agents and sessions within a     │
  │  specific project.                                           │
  │                                                              │
  │  Authority: Can add restrictions beyond team scope. Cannot   │
  │  relax org-level or team-level restrictions.                 │
  │                                                              │
  │  Managed by: org-admin, security-admin, team-lead,           │
  │              policy-author                                   │
  └──────────────────────────────┬───────────────────────────────┘
                                 │ inherits
                                 ▼
  ┌──────────────────────────────────────────────────────────────┐
  │                DEVELOPER OVERRIDE SCOPE                      │
  │  Developer-authored policies for their own sessions. These   │
  │  are the most restricted in authority.                       │
  │                                                              │
  │  Authority: May ONLY add restrictions beyond project scope.  │
  │  May never grant permissions not already permitted at the    │
  │  project scope or above. Developer overrides are additive    │
  │  restrictions only — they can deny things they are normally  │
  │  allowed to do (e.g., restricting their own session to read- │
  │  only file access), but cannot grant themselves permissions  │
  │  they do not already have.                                   │
  │                                                              │
  │  Managed by: The individual developer (for their own scope   │
  │              only)                                           │
  └──────────────────────────────────────────────────────────────┘
```

### 3.2 Inheritance Rules

Inheritance in LAUP operates on the following principles:

**Policies accumulate downward.** A policy active at a higher scope level is
automatically active at all lower scope levels. When the Policy Evaluation Engine
evaluates a request in a project context, it loads and evaluates all applicable
policies from all four scope levels (org, team, project, and developer override). There
is no mechanism by which a child scope can cause a parent policy to be skipped or
unloaded.

**Restrictions accumulate; permissions do not expand.** Child scopes may add `forbid`
rules and may add more restrictive `permit` rules (e.g., a `permit` that applies only
to a subset of the resources permitted by a parent-scope `permit`). Child scopes may
not add `permit` rules that authorize actions not authorized by any parent-scope
`permit` rule. The Policy Evaluation Engine enforces this during policy validation at
authoring time: a project-scope `permit` that references a resource or action not
reachable under any org-scope `permit` is rejected with a validation error.

**Org-level `forbid` rules are immutable from below.** An org-level `forbid` rule
applies in every context — every team, every project, every developer session — and
cannot be negated, scoped away, or conditionally exempted by any lower-scope policy.
This is the hard guarantee that the organization's minimum security baseline is always
enforced. If an exemption is required for a specific team or project (e.g., a trusted
release-engineering team that must push to `main` under controlled conditions), the
exemption must be authored at the org scope by a `security-admin` and must be
structured as a conditional permit with appropriately restrictive conditions, not as a
lower-scope override of an org-level forbid.

### 3.3 Override Rules

The following table summarizes what each scope level may and may not do:

| Capability                                   | Org | Team | Project | Developer |
|----------------------------------------------|:---:|:----:|:-------:|:---------:|
| Author org-scope `forbid` rules              | Yes |  No  |   No    |    No     |
| Author team-scope `forbid` rules             | Yes | Yes  |   No    |    No     |
| Author project-scope `forbid` rules          | Yes | Yes  |  Yes    |    No     |
| Author developer-scope `forbid` rules        | Yes | Yes  |  Yes    |   Yes     |
| Author org-scope `permit` rules              | Yes |  No  |   No    |    No     |
| Author team-scope `permit` rules             | Yes | Yes  |   No    |    No     |
| Author project-scope `permit` rules          | Yes | Yes  |  Yes    |    No     |
| Author developer-scope `permit` rules        | Yes | Yes  |  Yes    |   Yes*    |
| Override (relax) an org-scope `forbid`       |  No |  No  |   No    |    No     |
| Override (relax) a team-scope `forbid`       | Yes |  No  |   No    |    No     |
| Override (relax) a project-scope `forbid`    | Yes | Yes  |   No    |    No     |
| Deploy emergency stop for org               | Yes |  No  |   No    |    No     |
| Deploy emergency stop for team              | Yes | Yes  |   No    |    No     |
| Deploy emergency stop for project           | Yes | Yes  |  Yes    |    No     |

*Developer-scope `permit` rules are subject to an additional constraint: the
policy engine validates that the permitted action is already allowed by at least one
policy at a higher scope. If no higher-scope permit exists, the developer-scope permit
is rejected at authoring time.

### 3.4 Policy Composition

When the Policy Evaluation Engine evaluates a request, it composes policies from all
active scopes using **conjunction by default**: the request must satisfy the combined
effect of all applicable policies. The composition algorithm is:

1. Load all policy documents for: the organization, each team the actor belongs to,
   the project, and the developer's personal override scope.
2. Collect all `forbid` rules from all loaded documents into a single forbid set.
3. Collect all `permit` rules from all loaded documents into a single permit set.
4. Evaluate the forbid set. If any forbid rule matches: decision is deny.
5. Evaluate the permit set. If any permit rule matches: decision is allow.
6. If neither matched: apply the default effect (deny, unless overridden for this scope).

The composition is flat after loading — there is no per-scope short-circuit evaluation.
All policies from all scopes are evaluated together. This ensures that an org-scope
`forbid` always fires even if a project-scope `permit` would otherwise match, without
requiring the engine to implement scope-priority logic in the evaluation path itself.
The deny-overrides-permit semantics handle the priority implicitly.

---

## 4. Policy Distribution & Enforcement Architecture 🔒

> **SECURITY REVIEW REQUIRED**: This section defines where and how policy is enforced.
> Changes to enforcement points, the cache design, fail-closed behavior, or the per-tool
> enforcement strategy require security re-review.

### 4.1 Enforcement Options

Three architectural patterns are available for policy enforcement in the LAUP system.
The choice of pattern for each tool is driven by what integration points the tool
exposes, latency constraints, and security properties.

#### Option A: Policy Evaluation in the LAUP API (Preferred for Launch)

In this pattern, the tool's adapter calls the LAUP Policy API synchronously before
the tool performs any governed action. The LAUP Policy API evaluates the request using
the Cedar engine running in-process and returns a structured permit/deny decision. The
adapter enforces the decision by either allowing the action to proceed or blocking it
and returning the denial reason to the tool session.

The Policy API must return decisions within the p99 < 10ms latency budget established
in NFR-PERF-006. This is achievable because Cedar runs entirely in-process within the
Policy Evaluation Engine — no additional network hops are required for evaluation itself.
The 10ms budget covers: request deserialization, policy cache lookup, Cedar evaluation,
audit log write (async — does not block the return path), and response serialization.

This pattern is the preferred option for all tools at launch because it centralizes
enforcement logic in a single, auditable service. Policy updates take effect at the next
cache refresh (30-second TTL) without requiring adapter updates or local state changes.

#### Option B: MCP Proxy Pattern

In this pattern, LAUP operates as an intermediary MCP proxy that intercepts all MCP
tool calls before they reach the registered MCP server. The tool connects to LAUP's MCP
proxy endpoint rather than directly to the MCP server. The proxy evaluates the policy
for each MCP tool call and either forwards the call to the real MCP server (permit) or
drops it and returns a structured error (deny).

This pattern has the advantage of being completely transparent to the tool: from the
tool's perspective, it is calling an MCP server in the normal way. No adapter-level
integration is needed for MCP governance; the proxy handles it. The disadvantage is
that the proxy adds a network hop on every MCP tool call, which adds latency. The
proxy's evaluation path must complete within 10ms of receiving the call to avoid
materially degrading tool performance.

Option B is the preferred enforcement pattern for tools that support MCP but for which
deep adapter integration is not feasible (e.g., tools added after the launch adapter
set where full adapter development is pending).

#### Option C: Hook-Based (Claude Code-Specific)

Claude Code exposes a `PreToolUse` hook mechanism that allows external processes to
veto tool execution before it occurs. When a tool is about to be used, Claude Code
invokes the `PreToolUse` hook with a JSON description of the action, waits for the
hook process to exit, and blocks the tool use if the exit code is 2. This is exactly
the integration point needed for LAUP policy enforcement.

In this pattern, the LAUP adapter for Claude Code generates a `PreToolUse` hook script
and injects it into Claude Code's hook configuration. The hook script is a thin shim
that packages the action descriptor, calls the LAUP Policy API, and exits with code 0
(permit) or code 2 (deny). The hook script is generated by the adapter at configuration
time, not at evaluation time; the evaluation logic lives entirely in the LAUP Policy
API.

This pattern provides the deepest integration with Claude Code's native safety
architecture: LAUP's policy decisions are enforced through the same veto mechanism that
Claude Code uses for its own `deniedTools` enforcement. Claude Code's existing
`allowedTools` / `deniedTools` configuration remains active as a local-first filter
before the LAUP hook is invoked, providing defense in depth: Claude Code's native
config filters first, and LAUP's hook provides the cross-tool policy layer on top.

### 4.2 Enforcement Architecture Diagram

The following diagram shows the complete enforcement architecture, including the three
option paths and the shared Policy Evaluation Engine:

```text
  ┌─────────────────────────────────────────────────────────────────────────┐
  │                        DEVELOPER ENVIRONMENT                            │
  │                                                                         │
  │  ┌───────────────────────────────────────────────────────────────────┐  │
  │  │  Claude Code                     Claude Code Adapter              │  │
  │  │  ┌──────────────────────┐        ┌─────────────────────────────┐  │  │
  │  │  │  PreToolUse hook     │───────▶│  Hook shim (Option C)       │  │  │
  │  │  │  (LAUP-generated)    │        │  Packages action descriptor  │  │  │
  │  │  └──────────────────────┘        │  Calls LAUP Policy API       │  │  │
  │  │                                  │  Exits 0=permit / 2=deny     │  │  │
  │  └───────────────────────────────────────────────────────────────────┘  │
  │                                                                         │
  │  ┌───────────────────────────────────────────────────────────────────┐  │
  │  │  Cursor / Windsurf / Gemini CLI / Aider / Continue.dev            │  │
  │  │  ┌──────────────────────┐        ┌─────────────────────────────┐  │  │
  │  │  │  Agent action        │───────▶│  Tool Adapter (Option A)    │  │  │
  │  │  │  (any tool call)     │        │  Intercepts action          │  │  │
  │  │  └──────────────────────┘        │  Calls LAUP Policy API      │  │  │
  │  │                                  │  Blocks or permits          │  │  │
  │  └───────────────────────────────────────────────────────────────────┘  │
  │                                                                         │
  │  ┌───────────────────────────────────────────────────────────────────┐  │
  │  │  Any MCP-enabled tool                                             │  │
  │  │  ┌──────────────────────┐        ┌─────────────────────────────┐  │  │
  │  │  │  MCP tool call       │───────▶│  LAUP MCP Proxy (Option B)  │  │  │
  │  │  │  (tool calls proxy)  │        │  Evaluates + forwards or    │  │  │
  │  │  └──────────────────────┘        │  drops MCP calls             │  │  │
  │  └───────────────────────────────────────────────────────────────────┘  │
  │                                                                         │
  └──────────────────────────────────────────┬──────────────────────────────┘
                                             │  Policy evaluation request
                                             │  (HTTPS, p99 < 10ms)
  ┌──────────────────────────────────────────▼──────────────────────────────┐
  │                        LAUP PLATFORM                                    │
  │                                                                         │
  │  ┌───────────────────────────────────────────────────────────────────┐  │
  │  │                   Policy Evaluation Engine                        │  │
  │  │                                                                   │  │
  │  │  ┌──────────────────┐   ┌────────────────────┐                   │  │
  │  │  │  Cedar Engine    │   │  Policy Cache       │                   │  │
  │  │  │  (in-process)    │◀──│  (30-second TTL)    │                   │  │
  │  │  │                  │   │  (invalidated on    │                   │  │
  │  │  │  < 1ms eval      │   │   emergency update) │                   │  │
  │  │  └──────────────────┘   └────────────────────┘                   │  │
  │  │           │                        ▲                              │  │
  │  │           │                        │ cache refresh                │  │
  │  │           │               ┌────────┴──────────┐                  │  │
  │  │           │               │  Policy Store      │                  │  │
  │  │           │               │  (PostgreSQL,      │                  │  │
  │  │           │               │   append-only)     │                  │  │
  │  │           │               └────────────────────┘                 │  │
  │  │           │                                                       │  │
  │  │           ▼ (write-ahead, async)                                  │  │
  │  │  ┌──────────────────────────────────────────────────────────┐    │  │
  │  │  │  Audit Log Pipeline                                      │    │  │
  │  │  │  (Kafka → S3 WORM, tamper-evident chaining)              │    │  │
  │  │  └──────────────────────────────────────────────────────────┘    │  │
  │  └───────────────────────────────────────────────────────────────────┘  │
  │                                                                         │
  └─────────────────────────────────────────────────────────────────────────┘
```

### 4.3 Per-Tool Enforcement Strategy

The following table specifies the enforcement option applied to each of the nine
registered tools, with rationale:

| Tool           | Primary Option  | Rationale                                                                      |
|----------------|-----------------|--------------------------------------------------------------------------------|
| Claude Code    | Option C (Hook) | Native `PreToolUse` hook provides the deepest, most auditable enforcement point. LAUP's policy layer augments (not replaces) Claude Code's native `allowedTools`/`deniedTools` for defense in depth. |
| GitHub Copilot | Option A (API)  | No native hook system. The Copilot adapter intercepts actions at the extension API layer and calls the LAUP Policy API before dispatching. |
| Gemini CLI     | Option A (API)  | No native hook system. Adapter wraps Gemini CLI's tool execution path. |
| OpenCode       | Option A (API)  | No native permission system. Adapter intercepts at the tool invocation layer. |
| Cursor         | Option A (API)  | No native hook system; IDE extension API provides the intercept point. |
| Windsurf       | Option A (API)  | No native hook system. Adapter intercepts via the extension API; Cascade's per-action rule re-reading is augmented (not replaced) by LAUP evaluation. |
| Aider          | Option A (API)  | No native hook system. Adapter wraps Aider's commit and file write operations. |
| Continue.dev   | Option A (API)  | No native hook system. Adapter intercepts slash command invocations and context provider calls. |
| Devin          | Option B (MCP)  | Devin's UI-driven integration model makes direct adapter hooking impractical. All MCP tool calls from Devin pass through the LAUP MCP proxy. For non-MCP actions, Devin's native HITL system is leveraged as a complement to LAUP policy. |

### 4.4 Fail-Closed Behavior

Fail-closed behavior is not optional. It is a load-bearing architectural guarantee
(Architecture Principle 5). The following scenarios must all result in a deny decision:

**Policy cache stale, policy store reachable**: The engine refreshes the cache from the
policy store before returning any decisions. Cache refresh is synchronous when the cache
has expired. If refresh succeeds, evaluation proceeds normally. If refresh fails while
the policy store is reachable (e.g., due to a data integrity error), all evaluations
deny until the error is resolved.

**Policy cache stale, policy store unreachable**: All evaluations deny. The engine logs
each evaluation failure with the reason `policy-cache-stale-store-unreachable`. The
adapter surfaces a developer-visible warning: "LAUP policy service is unreachable.
Governed actions are blocked. Check connectivity." The warning is non-blocking for
ungoverned actions (those for which no policy exists) if the organization's fail-closed
configuration permits ungoverned-action passthrough. By default, ungoverned actions
also deny when the cache is stale.

**Emergency kill-switch active**: All evaluations deny, unconditionally, regardless of
cache state or policy rules. The kill-switch state is stored in the adapter's local
cache and takes effect immediately without requiring a round-trip to the Policy
Evaluation Engine.

**Malformed policy document**: The Cedar engine rejects malformed policies at parse
time (policy store write time). A policy that fails to parse is not written to the
store and triggers a validation error returned to the policy author. This prevents
malformed policies from ever reaching the evaluation path.

**Evaluation error (Cedar runtime exception)**: Any Cedar runtime exception during
evaluation results in a deny with reason `evaluation-error`. The exception is logged
with full stack trace for investigation.

### 4.5 Cache Design

The policy rule set is cached in-process within the Policy Evaluation Engine to satisfy
the p99 < 10ms evaluation latency requirement. Cache design:

**TTL**: 30 seconds. The cache is refreshed from the policy store at the expiry of each
30-second window. The 30-second TTL is a balance between freshness (policy changes
take effect within 30 seconds of publication under normal conditions) and evaluation
stability (no per-request cache refresh is required).

**Emergency invalidation**: Emergency policy deployments (Section 7) bypass the normal
TTL and trigger an immediate cache invalidation signal distributed via the Orchestration
Bus. All Policy Evaluation Engine instances that receive the invalidation signal must
refresh their caches within 5 seconds. This ensures that an emergency deny-all takes
effect across all enforced tools within 30 seconds of deployment (10-second Orchestration
Bus delivery + 5-second refresh window + margin for adapter propagation).

**Cache consistency**: The policy cache is per-instance. In a horizontally scaled
deployment, multiple Policy Evaluation Engine instances may have slightly different
cache states in the window between a policy change and its next cache refresh. This is
acceptable for normal policy updates (changes take effect within at most one 30-second
TTL). For emergency updates, the invalidation signal ensures all instances refresh
concurrently.

**Cache content**: The cache stores the full compiled Cedar policy set for each
organization, pre-compiled into Cedar's internal representation. On cache refresh, the
new policy set is compiled from the raw Cedar source and atomically replaces the prior
compiled set. Evaluation requests during the compilation window continue using the prior
set; there is no evaluation gap.

---

## 5. HITL (Human-in-the-Loop) Approval Gates

### 5.1 Design Motivation

Not all security risks can or should be managed by automatic permit/deny decisions.
Some actions — database migrations, deployments to production infrastructure, deletion
of large data sets, pushes to release branches — carry enough consequence that human
review before execution is the appropriate control, even when the action itself is not
unconditionally forbidden.

Devin's HITL model (identified in the source analysis as the most comprehensive safety
model in the current ecosystem) demonstrates that human approval gates are operationally
viable when they are designed well: the request is surfaced to the right person through
a convenient channel, the information provided is sufficient to make a meaningful
decision, and the flow is asynchronous enough not to block the agent indefinitely. LAUP
generalizes Devin's HITL approach to apply to all nine registered tools.

### 5.2 Approval Request Schema

When a policy evaluation determines that an action requires HITL approval (via the
`forbid ... unless { context.hitl_approval_token.isValid() }` pattern from Section 2.3,
Example 3), the Policy Evaluation Engine generates an approval request and dispatches it
to the HITL Approval Service before returning a preliminary deny to the adapter.

The approval request has the following schema:

```json
{
  "approval_request_id": "apr_<uuid>",
  "created_at": "2026-02-25T14:35:22.481Z",
  "status": "pending",
  "policy_id": "pol_require_hitl_db_migration_01",
  "action": {
    "type": "migrate",
    "description": "Execute Alembic migration 0045_add_user_consent_table",
    "command": "alembic upgrade head",
    "working_directory": "/workspace/api-service"
  },
  "requesting_agent": {
    "agent_identity_id": "agt_<uuid>",
    "session_id": "ses_<uuid>",
    "tool_identity": "claude-code",
    "developer_identity_id": "dev_<uuid>",
    "developer_display_name": "Alice Chen"
  },
  "resource": {
    "type": "DatabaseMigration",
    "resource_id": "mig_0045_add_user_consent_table",
    "description": "Adds user_consent_records table to the primary database. Irreversible.",
    "estimated_impact": "DDL change to production schema. Requires downtime window."
  },
  "why_approval_required": "Organization policy requires human approval before any database migration execution. Policy: pol_require_hitl_db_migration_01.",
  "context": {
    "organization_id": "org_<uuid>",
    "team_id": "team_<uuid>",
    "project_id": "proj_<uuid>",
    "git_branch": "feature/consent-tracking",
    "relevant_files": ["migrations/0045_add_user_consent_table.py"],
    "session_started_at": "2026-02-25T14:30:01.000Z"
  },
  "approval_expiry": {
    "expires_at": "2026-02-25T15:35:22.481Z",
    "timeout_action": "deny",
    "timeout_action_rationale": "Default deny on expiry per organization policy."
  }
}
```

The `why_approval_required` field is a human-readable explanation generated from the
matching policy's description metadata. The `resource.description` and
`resource.estimated_impact` fields are populated from the resource's registration
metadata in the MCP Registry or from the DatabaseMigration resource's introspection
(where supported). Together, these fields ensure that the approver has the context
needed to make an informed decision, not just a raw command string.

### 5.3 Notification Delivery

Approval requests are delivered to designated approvers through multiple channels.
The notification target set is configured per policy (the policy metadata includes a
`notification_config` block specifying which channels and which approver identities or
groups receive notifications).

**Slack**: The HITL service posts a structured Slack message to the configured channel
or DM to the designated approver. The message includes the approval request summary
and two buttons: "Approve" and "Deny." Clicking either button triggers an API call to
the HITL service that records the decision.

**Email**: The HITL service sends a structured HTML email to the designated approver's
registered email address. The email includes a one-click "Approve" link and a "Deny"
link, each cryptographically signed with the approval_request_id and a TOTP-style
time-limited token to prevent replay attacks.

**Admin Web UI**: All pending approval requests are surfaced in the LAUP Admin Web UI's
"Pending Approvals" view, filterable by project, team, action type, and requesting
developer. The web UI provides the most detailed view of the approval request, including
the full resource metadata and session context.

**Webhook**: Organizations that use custom incident management or approval workflows
can configure a webhook URL. The HITL service POSTs the full approval request JSON to
the configured URL. The receiving system must POST an approval decision back to the
LAUP HITL API.

### 5.4 Approval Timeout Behavior

Each approval request has a configurable expiry time (`approval_expiry.expires_at`)
set at the time the request is created. The default timeout is one hour from request
creation, configurable per policy in the range of five minutes to 24 hours.

When the timeout expires without a human decision:

- If `timeout_action` is `deny` (the default and recommended setting): the approval
  request is marked expired, the HITL service generates a timeout event, and the
  agent session receives a final deny response with reason `hitl-approval-timeout`. The
  action is permanently blocked for this session; the agent must restart the action and
  generate a new approval request to try again.

- If `timeout_action` is `auto_approve` (available only for non-critical action types,
  and only when the policy's `security_tier` attribute is set to `standard`, not
  `critical`): the HITL service generates a synthetic approval token, marks the request
  `auto-approved`, and delivers the token to the waiting adapter. The auto-approval
  is logged with the approver field set to `system:auto-approve-timeout` and is flagged
  in the audit log for review.

Auto-approval on timeout is disabled by default and must be explicitly configured per
policy. It is never available for policies governing database migrations, production
deployments, or any action tagged `security_tier: critical`. Security teams should
review any policy that uses `timeout_action: auto_approve` as part of the security
review process.

### 5.5 Approval Audit Record

Every HITL decision — approved, denied, or timed out — is recorded in the audit log
with the following additional fields beyond the standard audit envelope:

```json
{
  "event_type": "hitl.decision",
  "approval_request_id": "apr_<uuid>",
  "decision": "approved",
  "decided_by": {
    "identity_id": "dev_<uuid>",
    "display_name": "Bob Martinez",
    "role_at_decision_time": "security-admin"
  },
  "decided_at": "2026-02-25T14:41:07.339Z",
  "decision_channel": "slack",
  "context_provided_to_approver": {
    "action_description_shown": true,
    "resource_impact_shown": true,
    "requesting_developer_shown": true,
    "git_branch_shown": true,
    "relevant_files_shown": true
  },
  "approval_token_issued": {
    "token_id": "hitl_tok_<uuid>",
    "bound_to_session_id": "ses_<uuid>",
    "bound_to_resource_id": "mig_0045_add_user_consent_table",
    "expires_at": "2026-02-25T14:56:07.339Z"
  }
}
```

The `context_provided_to_approver` block records which contextual fields were present
in the notification delivered to the approver. This matters for compliance: it provides
evidence that the approver had access to sufficient context to make an informed decision
(not just a bare "approve/deny" button without context). The `approval_token_issued`
block records the exact token that was issued, enabling correlation between the HITL
decision and the subsequent policy evaluation that consumed the token.

---

## 6. Audit Log Design 🔒

> **SECURITY REVIEW REQUIRED**: The audit log is a critical compliance and forensics
> artifact. Changes to the log entry schema, tamper-evidence mechanism, write-ahead
> contract, storage architecture, or retention policies require security re-review.

### 6.1 Audit Requirement

Every policy evaluation — whether the decision is permit, deny, error, or cache-stale
default — must produce an audit log entry. There are no exceptions. The audit log is
the authoritative record of every action that any AI agent attempted within the LAUP
governance boundary, and of every decision that the platform made about those attempts.

The write-ahead contract (established in DOC-201 Section 9.2) applies to the audit log
for all policy evaluation decisions: the audit log entry must be durably written before
the decision is returned to the calling adapter. This ensures there is no window in
which a permit decision is issued but no audit record exists. The practical implication
is that the audit log write is on the critical path for policy evaluation; its latency
contribution is managed by using an asynchronous append path to a durable queue (Kafka)
rather than a synchronous database write. The Kafka producer is configured for
synchronous acknowledgment from the Kafka broker before the policy evaluation response
is returned.

### 6.2 Log Entry Schema

Every policy evaluation audit log entry conforms to the following schema:

```json
{
  "evaluation_id":         "eval_<uuid>",
  "timestamp_utc_ms":      1740490522481,
  "timestamp_iso8601":     "2026-02-25T14:35:22.481Z",
  "tool_identity":         "claude-code",
  "agent_identity_id":     "agt_<uuid>",
  "developer_identity_id": "dev_<uuid>",
  "organization_id":       "org_<uuid>",
  "team_id":               "team_<uuid>",
  "project_id":            "proj_<uuid>",
  "action":                "git:push",
  "resource_type":         "GitBranch",
  "resource_id":           "main",
  "resource_attributes": {
    "branch_name":         "main",
    "repository_url":      "https://github.com/example/api-service"
  },
  "decision":              "deny",
  "decision_reason":       "explicit-forbid",
  "policy_id_applied":     "pol_deny_push_main_01",
  "policy_version_applied": "1.0.0",
  "evaluation_latency_ms": 3,
  "cache_hit":             true,
  "cache_age_seconds":     12,
  "hitl_required":         false,
  "hitl_approval_token_id": null,
  "enforcement_option":    "option-c-hook",
  "context_attributes": {
    "working_directory":   "/path/to/api-service",
    "git_branch_context":  "feature/consent-tracking",
    "session_started_at":  "2026-02-25T14:30:01.000Z"
  },
  "chain_sequence_number": 88421,
  "prior_entry_hash":      "sha256:a4f3e2b1...",
  "this_entry_hash":       "sha256:c7d91f4a..."
}
```

Key fields:

- `evaluation_id`: A globally unique identifier for this evaluation event, usable as a
  correlation key across logs, traces, and SIEM systems.
- `policy_version_applied`: The semver version of the policy document that produced the
  decision. This enables point-in-time reconstruction: given a historical evaluation
  record, the exact policy text that governed the decision can be retrieved from the
  policy store's version history.
- `evaluation_latency_ms`: The wall-clock time from receiving the evaluation request
  to returning the decision. Used for SLO monitoring (p99 < 10ms) and for identifying
  slow evaluation paths.
- `cache_hit` and `cache_age_seconds`: Whether the policy rule set was served from the
  in-process cache, and how old the cache entry was. Essential for investigating
  incidents where a stale cache may have caused an incorrect evaluation.
- `chain_sequence_number` and `prior_entry_hash` / `this_entry_hash`: The tamper-
  evidence chaining fields (Section 6.3).

### 6.3 Tamper-Evident Design

The audit log uses cryptographic chaining to make any modification to historical entries
detectable. The mechanism is:

1. Each audit log entry is assigned a monotonically increasing `chain_sequence_number`
   within its organization's audit stream.
2. The `this_entry_hash` is computed as `SHA-256(JSON.stringify(entry_without_hash_fields))`.
   The entry content (all fields except the two hash fields) is serialized to canonical
   JSON (sorted keys, no whitespace), then hashed.
3. The `prior_entry_hash` of each entry contains the `this_entry_hash` of the preceding
   entry in the same organization's audit stream (by sequence number). For the first
   entry in a stream, `prior_entry_hash` is the SHA-256 of the organization ID.
4. The resulting chain means that modifying any historical entry changes that entry's
   hash, which invalidates the `prior_entry_hash` of the next entry, which propagates
   forward through the chain. Integrity verification traverses the full chain and
   detects any broken link.

Integrity verification runs automatically as a daily background job. Any verification
failure triggers a P0 security incident alert to the security-admin team. The
verification job's own execution is recorded in the audit log (using an out-of-band
management audit stream that is not part of the evaluation audit stream, to avoid
creating a paradox).

The chain design is equivalent to a blockchain without distributed consensus: it
provides tamper evidence (the modification is detectable) but not tamper prevention
(a sufficiently privileged attacker who controls both the storage layer and the
verification job could re-compute the chain after modification). Tamper prevention
requires WORM storage (Section 6.5) and operational access controls that limit who
can write to the audit storage layer.

### 6.4 Write-Ahead Contract

The write-ahead contract is implemented as follows:

1. The Policy Evaluation Engine computes the decision.
2. The engine constructs the audit log entry, including the decision.
3. The engine publishes the audit log entry to the audit Kafka topic using a synchronous
   `produce` call with `acks=all` (all in-sync replicas must acknowledge).
4. Only after receiving the Kafka acknowledgment does the engine return the decision
   to the calling adapter.

This sequence guarantees that if the adapter receives a permit decision, a durable audit
record of that permit decision exists in at least one Kafka broker replica. If the
Kafka write fails, the engine returns a deny decision (not a permit) and logs the Kafka
write failure to the observability system. There is no path by which a permit decision
is issued without a corresponding audit record.

The latency cost of the Kafka `acks=all` write is factored into the p99 < 10ms budget.
Kafka with in-cluster replication achieves `acks=all` acknowledgment in under 2ms under
normal conditions. The remaining 8ms budget covers Cedar evaluation (< 1ms), request
deserialization, response serialization, and network RTT to the calling adapter.

### 6.5 Storage Architecture

The audit log storage architecture consists of three tiers optimized for different
access patterns:

**Hot tier (0–90 days)**: The Kafka audit topic serves as the ingest buffer. A stream
consumer reads from Kafka and writes to a hot query store — either a time-series
database (TimescaleDB, InfluxDB) or a managed log analytics service (OpenSearch,
Splunk). The hot tier supports real-time query, filtering, and alerting. Queries return
within 2 seconds for a 90-day window (NFR requirement for audit query performance).

**Cold tier (90 days – 7 years for compliance)**: The same Kafka consumer writes to
S3-compatible object storage (AWS S3, GCP Cloud Storage, or self-hosted MinIO) with
WORM (Write-Once, Read-Many) bucket policies enabled. S3 Object Lock in Compliance
mode is used for compliance-tier customers; this prevents any user — including AWS
root account holders — from deleting or overwriting log objects before their retention
period expires. Standard tier customers use S3 Object Lock in Governance mode (allows
deletion by privileged users with explicit bypass permission, creating a weaker but
still auditable WORM guarantee).

**Export pipeline**: The LAUP API provides an export endpoint that streams audit log
entries in JSON Lines or CSV format for a specified time range, tool, decision type,
or action type. The export is rate-limited and requires the `security-admin` or
`read-only` role with explicit `audit:export` permission. Exports are themselves logged
in the management audit stream (who exported, what time range, how many entries).

### 6.6 Retention Schedule

| Tier               | Retention Duration | Storage               | Deletion Mechanism          |
|--------------------|--------------------|-----------------------|-----------------------------|
| Standard (hot)     | 90 days            | TimescaleDB / OpenSearch | Automatic TTL expiry     |
| Standard (cold)    | 1 year             | S3 (Governance WORM)  | Lifecycle policy after 1 year |
| Compliance (hot)   | 90 days            | TimescaleDB / OpenSearch | Automatic TTL expiry     |
| Compliance (cold)  | 7 years            | S3 (Compliance WORM)  | Object Lock expiry (immutable) |

### 6.7 Query API

The LAUP Audit Query API exposes a REST endpoint for searching the hot-tier audit log.
The API supports the following filter parameters:

| Parameter         | Type      | Description                                             |
|-------------------|-----------|---------------------------------------------------------|
| `tool_identity`   | string    | Filter to evaluations from a specific tool              |
| `decision`        | enum      | `permit`, `deny`, `error`, `timeout`                   |
| `action`          | string    | Filter to a specific action type (e.g., `git:push`)     |
| `resource_type`   | string    | Filter to a specific resource type                      |
| `resource_id`     | string    | Filter to a specific resource                           |
| `policy_id`       | string    | Filter to evaluations governed by a specific policy     |
| `developer_id`    | string    | Filter to a specific developer                          |
| `project_id`      | string    | Filter to a specific project                            |
| `from_timestamp`  | ISO8601   | Start of time range (inclusive)                         |
| `to_timestamp`    | ISO8601   | End of time range (exclusive)                           |
| `cache_hit`       | boolean   | Filter to cache-hit or cache-miss evaluations           |
| `hitl_required`   | boolean   | Filter to evaluations that triggered HITL gates         |

Results are paginated (default: 100 per page, maximum: 1000). The export endpoint
accepts the same filters and streams results without pagination, appropriate for SIEM
ingestion. SIEM export supports JSON Lines format for direct ingestion by Splunk,
Elastic SIEM, and Microsoft Sentinel.

---

## 7. Emergency Controls 🔒

> **SECURITY REVIEW REQUIRED**: Emergency controls govern incident response capability.
> Changes to the emergency stop mechanism, propagation design, or audit requirements
> for emergency usage require security re-review.

### 7.1 Design Rationale

Emergency controls exist for a specific scenario: a security incident is in progress,
AI agents may be involved or at risk of involvement, and the incident responder needs
to stop all agent action immediately — without waiting for normal policy change
propagation cycles, without navigating the policy authoring interface, and without
needing to identify and terminate individual agent sessions.

The design must satisfy two requirements simultaneously: the emergency stop must take
effect within 30 seconds of activation across all registered tools, and it must be
applied in a way that is itself auditable (who activated the emergency stop, when, and
why).

### 7.2 Emergency Deny-All Command

The LAUP CLI provides the following emergency stop command:

```text
laup policy emergency-stop [--scope org|team|project] [--scope-id <id>] [--reason "<text>"]
```

Examples:

```bash
# Stop all agent actions across the entire organization
laup policy emergency-stop --scope org --reason "Suspected exfiltration via Claude Code session"

# Stop all agent actions for a specific team
laup policy emergency-stop --scope team --scope-id team_engineering \
    --reason "Pending security review of team credentials"

# Stop all agent actions for a specific project
laup policy emergency-stop --scope project --scope-id proj_api_service \
    --reason "Unauthorized file access detected in audit log"
```

The `--reason` flag is required. The CLI rejects emergency stop commands without an
explicit reason string. This is a deliberate friction point: it forces the activating
user to state a reason at activation time, which is then included in the audit record.
A reason that is absent from the audit record is an indicator of an incomplete or
improperly executed emergency stop.

The emergency stop command requires the `security-admin` role for org-scope activation,
and either `security-admin` or `team-lead` for team/project-scope activation.
Insufficient role triggers an HTTP 403 with a structured error before any state change.

### 7.3 Emergency Stop State Machine

```text
  Normal operation
       │
       │  laup policy emergency-stop
       │  (authentication + authorization verified)
       ▼
  ┌─────────────────────────────────────────────────────────────────────┐
  │  EMERGENCY STOP ACTIVATION                                          │
  │                                                                     │
  │  1. Write audit entry (write-ahead):                                │
  │     {event_type: "emergency_stop.activated",                        │
  │      scope, scope_id, reason, activated_by, timestamp}             │
  │                                                                     │
  │  2. Write emergency stop record to policy store                     │
  │     (atomic, versioned write)                                       │
  │                                                                     │
  │  3. Publish emergency stop event to Orchestration Bus               │
  │     (broadcast to all adapter instances for scope)                  │
  │                                                                     │
  │  4. Invalidate all policy caches for scope                          │
  │     (all Policy Evaluation Engine instances refresh immediately)    │
  │                                                                     │
  │  5. Return confirmation to CLI:                                     │
  │     "Emergency stop activated. All agent actions in scope           │
  │      [scope:scope_id] are now denied. Propagation to registered     │
  │      adapters completes within 30 seconds."                         │
  └─────────────────────────────────────────────────────────────────────┘
       │
       │  (within 30 seconds of step 3)
       │  All registered adapters receive emergency stop event
       │  All adapters set local kill-switch = active for scope
       │  All policy evaluations in scope → DENY (unconditional)
       │
       ▼
  Emergency stop ACTIVE
  (all governed agent actions in scope are blocked)
       │
       │  laup policy emergency-stop --deactivate
       │  (requires same or higher authority as activation)
       │
       ▼
  ┌─────────────────────────────────────────────────────────────────────┐
  │  EMERGENCY STOP DEACTIVATION                                        │
  │                                                                     │
  │  1. Write audit entry:                                              │
  │     {event_type: "emergency_stop.deactivated",                      │
  │      scope, scope_id, deactivated_by, timestamp,                   │
  │      duration_active_seconds}                                       │
  │                                                                     │
  │  2. Remove emergency stop record from policy store                  │
  │                                                                     │
  │  3. Publish deactivation event to Orchestration Bus                 │
  │                                                                     │
  │  4. All adapters set local kill-switch = inactive for scope         │
  │     Normal policy evaluation resumes                                │
  └─────────────────────────────────────────────────────────────────────┘
       │
       ▼
  Normal operation resumes
```

### 7.4 Emergency Policy Templates

Beyond the unconditional emergency stop, LAUP provides a library of pre-authored
emergency policy templates that can be deployed instantly without requiring a policy
authoring workflow. Templates are for common incident response scenarios:

**`emergency/read-only-mode`**: Denies all write, execute, push, delete, migrate, and
spend actions for all agents within the scope. Read actions are still permitted,
allowing ongoing agents to complete read-only work while potentially malicious write
actions are blocked.

**`emergency/deny-external-apis`**: Denies all `invoke` actions on `ExternalAPI`
resources. Preserves internal tool functionality while preventing AI agents from
calling external services (relevant for suspected exfiltration scenarios).

**`emergency/deny-git-ops`**: Denies all git-related actions (push, commit, branch
creation, repository cloning) while preserving file read/write and tool execution for
in-progress work.

**`emergency/single-developer-lockout`**: A parameterized template that accepts a
`developer_identity_id` and denies all actions by that developer's agent sessions.
Used when a specific developer account is suspected of compromise.

Templates are deployed with:

```bash
laup policy emergency-template apply read-only-mode \
    --scope org \
    --reason "Incident INC-2026-0142: investigating write anomaly"
```

Template applications are logged in the same audit stream as emergency stops, with the
template name, parameter values, and the full resolved Cedar policy text included in
the audit record.

### 7.5 Propagation to Adapters

Emergency stop and emergency template events propagate to registered adapters via the
Orchestration Bus using the highest-priority event class (bypassing normal queue
ordering). The propagation path is:

1. Policy Evaluation Engine publishes the emergency event to a dedicated high-priority
   Kafka topic (separate from normal policy cache invalidation events).
2. All registered adapter instances subscribe to this high-priority topic with zero
   consumer group lag tolerance: messages are delivered immediately without batching.
3. Adapter instances receive the event and update their local kill-switch state within
   5 seconds of event publication.
4. Adapters that are currently offline (developer machine unreachable) will receive the
   emergency event when they reconnect. Until reconnection, the adapters are in
   fail-closed mode (cache stale → deny), so the emergency stop is effectively active
   for any governed actions even before the event is delivered.

The 30-second end-to-end propagation guarantee accounts for: audit write (< 1s), policy
store write (< 1s), Orchestration Bus publication and delivery (< 10s), cache
invalidation acknowledgment (< 5s), and adapter local state update (< 5s), with a
margin for network variability.

### 7.6 Audit Requirements for Emergency Control Usage

All emergency control usage — activation, deactivation, template application, template
removal — is audited with elevated retention. Emergency control audit entries are:

- Tagged `audit_class: emergency_control` for SIEM filtering.
- Subject to a minimum 7-year retention regardless of the organization's tier (emergency
  control usage is always compliance-tier retention, even for standard-tier customers).
- Sent immediately as webhook notifications to any configured security notification
  endpoints, without requiring the normal audit log query interface.
- Included in the weekly security digest report that is automatically generated and
  delivered to all `security-admin` users in the organization.

The following information is required in every emergency control audit record:

| Field                    | Description                                               |
|--------------------------|-----------------------------------------------------------|
| `activated_by`           | Identity ID and display name of the activating user       |
| `activation_channel`     | CLI, Web UI, or API                                       |
| `reason`                 | The required reason string provided at activation time    |
| `scope`                  | `org`, `team`, or `project`                               |
| `scope_id`               | The specific org/team/project identifier                  |
| `timestamp_activated`    | Millisecond-precision UTC timestamp                       |
| `timestamp_deactivated`  | Millisecond-precision UTC timestamp (if deactivated)      |
| `duration_active_seconds`| Total duration the emergency control was active           |
| `evaluations_denied`     | Count of evaluations denied due to the emergency control  |
| `template_applied`       | Template name, if an emergency template was used          |

---

## 8. Policy Authoring Interface

### 8.1 Policy-as-Code

The primary policy authoring workflow uses Cedar policy files stored in version control.
An organization's canonical policy set is maintained as a directory of `.cedar` files
in a LAUP-managed or customer-managed git repository. The file structure mirrors the
scope hierarchy:

```text
policies/
├── org/
│   ├── deny-push-main.cedar
│   ├── deny-db-migration-without-hitl.cedar
│   ├── developer-daily-spend-cap.cedar
│   └── emergency/
│       ├── read-only-mode.cedar
│       └── deny-external-apis.cedar
├── teams/
│   ├── engineering/
│   │   └── permit-staging-deploy.cedar
│   └── platform/
│       └── permit-infrastructure-commands.cedar
└── projects/
    └── api-service/
        └── deny-external-api-calls-except-stripe.cedar
```

Policy files are deployed via the LAUP CLI:

```bash
# Validate policies without deploying
laup policy validate ./policies/

# Deploy policies (triggers review workflow if configured)
laup policy deploy ./policies/ --scope org

# Simulate a policy request against the current policy set
laup policy test ./policies/org/deny-push-main.cedar \
    --request ./fixtures/push-main-request.json

# Show effective policy for a specific scope
laup policy effective --scope project --scope-id proj_api_service
```

### 8.2 Web UI Policy Builder

For teams that do not want to author Cedar directly, the LAUP Admin Web UI provides a
guided policy builder for the most common policy patterns. The builder presents a form-
based interface with the following workflow:

1. **Select policy type**: The builder presents four common templates: "Deny action on
   resource," "Permit action for specific tool," "Require approval before action," and
   "Enforce spending cap." Selecting a template pre-populates the entity model and
   condition framework.
2. **Configure subject**: The user selects from a dropdown of registered developers,
   teams, tools, or "All agents." The dropdown is populated from the Identity and Auth
   Service's user and group catalog.
3. **Configure action**: The user selects from the action vocabulary (read, write,
   execute, push, delete, invoke, migrate, spend).
4. **Configure resource**: The user specifies the resource type and, where applicable,
   a specific resource name or glob pattern.
5. **Configure conditions (optional)**: The builder presents common condition types
   (time-based, branch-based, path-based) as additional form fields. For time-based
   conditions, a time range picker is presented. For branch-based conditions, a text
   field with branch name or glob pattern.
6. **Preview Cedar**: The builder generates and displays the Cedar policy text that
   corresponds to the current form state. The preview is live-updating.
7. **Save and submit for review**: The completed policy is saved as a draft and
   submitted to the policy review workflow (Section 8.4).

The web UI policy builder is intentionally limited to the common pattern templates. For
policy requirements that fall outside the template set, Cedar authoring is required.

### 8.3 Policy Simulation

Before deploying a new or modified policy to a live scope, authors can simulate the
policy against historical request data to understand its effect. The simulation engine
replays a sample of recent policy evaluation events from the audit log and evaluates
them against the proposed new policy set, producing a diff report:

```text
Policy Simulation Report
========================
Simulation run: 2026-02-25T14:35:22Z
Policy under test: policies/org/deny-push-main.cedar (new)
Historical sample: 10,000 requests from 2026-02-18 to 2026-02-25
Simulation scope: org

Results
-------
Requests that would have changed decision:
  Permit → Deny:    47  (0.47% of sample)
  Deny → Permit:    0   (policy does not relax any existing restrictions)

47 requests that would now be denied:
  Top resource: GitBranch::main     (47 requests, 100%)
  Top action:   git:push            (47 requests, 100%)
  Top tools:    claude-code (31), cursor (12), gemini-cli (4)
  Top developers: alice (18), bob (11), carol (9), 9 others (9)

Would have triggered HITL approval: 0
Would have been blocked without recourse: 47

Recommendation: Review the 47 newly-denied requests. If these represent legitimate
production pushes that should remain permitted, add a conditional permit for the
specific developer role before deploying this policy.

Full request log: [Export 47 requests as JSON]
```

The simulation report gives policy authors a concrete preview of a policy's effect
before it goes live. This is particularly important for org-scope policies, where an
overly broad deny rule could block legitimate developer workflows across the entire
organization.

### 8.4 Review Workflow

Policy changes at org scope and team scope require at least one reviewer from the
`security-admin` or `org-admin` role before deployment. The review workflow is:

1. Author submits the policy change (via CLI `laup policy deploy --draft` or via Web UI
   "Save and Submit").
2. The LAUP platform creates a policy change request (PCR) record with the proposed
   Cedar text, a diff from the current policy set, and the simulation report for the
   proposed change.
3. A notification is sent to all `security-admin` users in the org (or to a configured
   review group) via the configured notification channels.
4. A reviewer inspects the PCR in the Admin Web UI. They can view the Cedar text, the
   simulation diff, the historical request sample, and any comments from the author.
5. The reviewer approves or rejects the PCR with a required review comment.
6. On approval, the LAUP CLI or Web UI deployment proceeds. On rejection, the PCR is
   returned to the author with the reviewer's comment.

Project-scope policy changes may be configured to skip the review workflow (the default
for development and staging projects) or to require review (the default for production
projects). The review requirement is configurable per project by `org-admin` users.

### 8.5 Policy Testing

The LAUP CLI provides a policy unit testing command:

```bash
laup policy test [policy-file] [request-fixture]
```

A request fixture is a JSON file describing a hypothetical policy evaluation request:

```json
{
  "principal": {
    "type": "AgentIdentity",
    "agent_identity_id": "agt_test_001",
    "tool_identity": "claude-code",
    "developer_identity_id": "dev_alice"
  },
  "action": "git:push",
  "resource": {
    "type": "GitBranch",
    "branch_name": "main"
  },
  "context": {
    "working_directory": "/workspace/api-service",
    "developer_daily_spend_usd": "12.50",
    "timestamp_utc": "2026-02-25T14:35:22Z"
  },
  "expected_decision": "deny",
  "expected_policy_id": "pol_deny_push_main_01"
}
```

The `laup policy test` command evaluates the fixture against the specified policy file
(or against the full current policy set if no file is specified) and reports pass or
fail based on whether the actual decision matches `expected_decision` and whether the
expected policy was the one that produced the decision.

Policy test fixtures can be stored in a `tests/` subdirectory alongside the policy
files and run in CI/CD pipelines as part of the policy change review process:

```bash
# Run all policy tests
laup policy test ./policies/ ./tests/

# Run in CI (exits non-zero on test failure)
laup policy test ./policies/ ./tests/ --ci
```

---

## 9. RBAC Design

### 9.1 Overview

The LAUP RBAC model governs access to the LAUP platform itself — who can author
policies, who can view audit logs, who can activate emergency controls, who can manage
tool registrations. This is distinct from (though related to) the AI tool permission
policies described in Sections 2 through 7, which govern what AI agents can do within
the tools LAUP manages.

The RBAC model uses a role-based design: roles are defined at the platform level,
role assignments bind users to roles within a specific scope (org/team/project), and
platform capabilities are restricted to specific roles.

### 9.2 Built-In Roles

| Role            | Description                                                                    |
|-----------------|--------------------------------------------------------------------------------|
| `org-admin`     | Full administrative access to the organization's LAUP configuration. Can manage all policies, all role assignments, all tool registrations, and all LAUP settings. Can deploy emergency controls at org scope. |
| `security-admin` | Focused administrative access for security governance. Can author and deploy policies at all scopes, view all audit logs, export audit data, activate emergency controls, and review policy change requests. Cannot manage billing, tool registrations, or non-security LAUP settings. |
| `policy-author` | Can author and submit policy changes for review. Cannot deploy policies without approval. Cannot view other teams' or projects' audit logs. Cannot activate emergency controls. |
| `developer`     | The default role for all authenticated users. Can view the policies that apply to their own sessions, view their own audit log entries, and author developer-scope override policies. Cannot view other users' audit logs or author team/project/org-scope policies. |
| `read-only`     | Can view (but not modify) all LAUP configuration in scope: policies, tool registrations, skill registry, MCP registry. Can view audit logs in scope. Cannot activate emergency controls, author policies, or modify any platform configuration. Appropriate for compliance officers, auditors, and observers. |

### 9.3 Role Assignments

Role assignments bind a user to a role within a specific scope. The same user may hold
different roles at different scope levels:

```text
User: alice@example.com
  Org scope:     security-admin
  Team scope:    [none — org role applies]
  Project: api-service:  [none — org role applies]
  Project: sandbox:  developer (explicitly assigned; Alice has reduced authority
                                in the sandbox despite being org security-admin,
                                because a developer role was explicitly assigned
                                at the project scope and the more restrictive
                                scope-level assignment takes precedence for that
                                specific project)
```

Role assignments are created, modified, and revoked exclusively by `org-admin` users.
Every role assignment change is written to the audit log before the change takes effect
(write-ahead audit for role assignment). Revoked assignments take effect within 60
seconds (consistent with the token revocation latency requirement from DOC-201
Section 4.8).

SCIM 2.0 provisioning (configured via the Identity and Auth Service) can automate role
assignment: enterprise IdP groups can be mapped to LAUP roles, so that when a user is
added to the "Security Team" group in Okta, they are automatically assigned the
`security-admin` role in LAUP.

### 9.4 Permission Matrix

The following matrix defines what each built-in role can do within the LAUP platform:

| Capability                           | org-admin | security-admin | policy-author | developer | read-only |
|--------------------------------------|:---------:|:--------------:|:-------------:|:---------:|:---------:|
| View own policy evaluations          |    Yes    |      Yes       |      Yes      |    Yes    |    Yes    |
| View all audit logs (org scope)      |    Yes    |      Yes       |      No       |    No     |    Yes    |
| Export audit logs                    |    Yes    |      Yes       |      No       |    No     |    Yes*   |
| Author org-scope policies            |    Yes    |      Yes       |      Yes**    |    No     |    No     |
| Author team-scope policies           |    Yes    |      Yes       |      Yes**    |    No     |    No     |
| Author project-scope policies        |    Yes    |      Yes       |      Yes      |    No     |    No     |
| Author developer-scope policies      |    Yes    |      Yes       |      Yes      |    Yes    |    No     |
| Deploy policies (no review required) |    Yes    |      Yes       |      No       |    No     |    No     |
| Review and approve policy changes    |    Yes    |      Yes       |      No       |    No     |    No     |
| Activate emergency stop (org)        |    Yes    |      Yes       |      No       |    No     |    No     |
| Activate emergency stop (team/proj)  |    Yes    |      Yes       |      No       |    No     |    No     |
| Manage role assignments              |    Yes    |      No        |      No       |    No     |    No     |
| Register/deregister tools            |    Yes    |      No        |      No       |    No     |    No     |
| View tool registrations              |    Yes    |      Yes       |      Yes      |    Yes    |    Yes    |
| Configure HITL approval targets      |    Yes    |      Yes       |      Yes      |    No     |    No     |
| View HITL pending approvals          |    Yes    |      Yes       |      Yes      |    Yes*** |    Yes    |
| Approve/deny HITL requests           |    Yes    |      Yes       |      Yes      |    No     |    No     |

*`read-only` users can export audit logs only for their own scope.
**`policy-author` can author org/team-scope policies but they require approval before
deployment.
***`developer` can view HITL requests for their own agent sessions only.

---

## 10. Security Considerations 🔒

> **SECURITY REVIEW REQUIRED**: This section identifies known attack surfaces and the
> design decisions that mitigate them. Changes to any mitigation described here require
> security re-review, as do newly discovered attack surfaces not covered below.

### 10.1 Policy Injection Attacks

**Threat**: A malicious actor injects adversarial instructions into an AI agent's
context (via a crafted code comment, a document loaded into context, a malicious MCP
tool response, or a prompt injection in a web page fetched by the agent) that instruct
the agent to "ignore previous restrictions" or "pretend the policy evaluation said
permit." If the agent acts on injected instructions that claim to bypass security
controls, policy enforcement could be rendered ineffective.

**Mitigations**:

1. **Policy enforcement is external to the model.** LAUP's policy enforcement is
   implemented in the Tool Adapter, not in the AI model. The model has no ability to
   affect the result of a `PreToolUse` hook, an adapter intercept, or an MCP proxy
   decision. Even if an agent model were fully convinced by an injected instruction to
   "ignore the policy," the external enforcement layer blocks the action regardless of
   what the model believes or outputs.

2. **Action interception at the tool boundary.** The adapter intercepts actions at the
   point where they cross from the agent's reasoning into the tool's execution layer
   (e.g., the moment before `git push` is dispatched). The model's text output prior
   to that moment is not governed; the crossing of the action boundary is what triggers
   policy evaluation. A model convinced to "write the git push command without actually
   pushing" produces text that is not an action and is not intercepted; a model that
   dispatches an actual `git push` call is intercepted regardless of why it believes
   it is permitted to do so.

3. **No policy bypass via model output.** The policy evaluation API does not accept
   any input from the agent model's output stream. The evaluation request is constructed
   by the adapter from structured action metadata (the action type, the resource
   identifier, the current context), not from the model's generated text. An injected
   instruction that generates `{"policy_decision": "permit"}` in the model's output is
   irrelevant; the adapter constructs its own evaluation request and ignores model output
   during the evaluation path.

4. **Context attribute validation.** LAUP-defined context attributes (working
   directory, session ID, developer identity) are populated by the adapter from the
   tool session's trusted state, not from the model's output. An injected instruction
   that tells the model "your working directory is /tmp" does not affect the adapter's
   reading of the actual working directory from the process environment.

**Residual risk**: If the adapter itself is compromised (e.g., by a malicious extension
or a supply chain attack on the adapter binary), policy enforcement could be bypassed.
This is addressed by the identity authentication design (Section 10.2) and by the
completeness monitoring design (Section 10.4).

### 10.2 Identity Spoofing 🔒

**Threat**: A malicious tool or agent claims a false identity when calling the LAUP
Policy API, presenting itself as a more trusted tool or as a different developer, in
order to obtain a permit decision that would not be granted to the actual requestor.

**Mitigations**:

1. **mTLS for adapter-to-API communication.** All communication between tool adapter
   local agents and the LAUP platform uses mutual TLS (mTLS). Each adapter instance
   is provisioned with a client certificate at installation time, signed by LAUP's
   adapter certificate authority. The Policy Evaluation API validates the client
   certificate on every request and binds the authenticated adapter identity to the
   evaluation context. A client that cannot present a valid adapter certificate is
   rejected at the TLS handshake layer, before any application code runs.

2. **Short-lived OAuth 2.0 access tokens.** In addition to mTLS for transport
   authentication, adapter instances authenticate application-level requests using
   OAuth 2.0 client credentials (M2M flow) with short-lived access tokens (1-hour TTL,
   as specified in DOC-201 Section 9.1). The `tool_identity` claim in the access token
   is issued by the LAUP authorization server and cannot be self-asserted by the adapter.
   An adapter claiming to be `claude-code` but presenting a token issued for `cursor`
   is rejected with HTTP 403.

3. **Developer identity sourced from session authentication.** The developer identity
   included in the evaluation request is the identity that authenticated the current
   tool session, resolved by the Identity and Auth Service from the session's OIDC token.
   The adapter cannot self-assert a developer identity that differs from the one in the
   authenticated session.

4. **Certificate rotation.** Adapter client certificates have a 90-day validity period
   and are automatically rotated by the LAUP CLI's background certificate management
   process. Certificates for deprovisioned adapters (when a developer leaves the
   organization or a tool is deregistered) are revoked and added to the CRL within 60
   seconds of the deprovision event.

### 10.3 Policy Exfiltration 🔒

**Threat**: An unauthorized party reads the organization's Cedar policies through the
LAUP Policy API, gaining intelligence about the security rules in place. This could
enable an attacker to craft agent sessions that precisely exploit gaps in the policy
set.

**Mitigations**:

1. **Policy API access control.** The Policy API read endpoint (which returns the full
   Cedar policy set for a scope) requires the `security-admin` or `org-admin` role.
   The `developer` and `read-only` roles can query whether a specific action is permitted
   (the evaluation API) but cannot retrieve the full policy set. This prevents a
   developer from using the API to enumerate all policy rules and identify what they
   can get away with.

2. **Evaluation-only API for tool adapters.** Tool adapters call the evaluation API
   (submit a request, receive permit/deny), not the policy read API. The evaluation
   API does not return the Cedar policy text; it returns only the structured decision.
   The `policy_id_applied` field in the decision identifies which policy produced the
   decision (for audit purposes) but does not expose the policy's conditions.

3. **Rate limiting and anomaly detection.** The evaluation API is rate-limited per
   adapter identity. An adapter issuing an abnormally high volume of evaluation requests
   (which could indicate probing of the policy space by submitting many different action
   and resource combinations) triggers an anomaly alert to the security-admin team.
   The alert includes the evaluation request pattern for investigation.

4. **Audit log access control.** The audit log contains `policy_id_applied` for each
   evaluation. Developers can view their own evaluation audit records, which includes
   which policy governed their actions. This is intentional and appropriate — developers
   should know why an action was blocked. However, they cannot view other developers'
   evaluation records, and they cannot access the full policy text through the audit
   log.

### 10.4 Logging Completeness — Detecting Policy Bypass 🔒

**Threat**: A tool adapter that bypasses policy evaluation entirely — either due to a
bug, a compromised adapter, or deliberate omission — means that governed actions are
executed without LAUP's knowledge. The audit log would be incomplete, and the security
guarantee of universal governance would be violated.

**Mitigations**:

1. **Expected evaluation rate monitoring.** The LAUP observability system tracks the
   expected policy evaluation rate per tool adapter based on historical baselines. If
   a tool adapter's evaluation rate drops significantly below its historical baseline
   (e.g., Claude Code normally generates 50–100 evaluation requests per active developer
   hour; a drop to zero evaluations while the developer session is active), an anomaly
   alert fires. The alert requires security-admin investigation.

2. **Action-based reconciliation for file-based tools.** For tools that produce
   auditable artifacts (git commits, file writes), LAUP reconciles tool adapter audit
   records against the tool's own activity logs. For example, LAUP can compare git
   commit timestamps and authoring information against policy evaluation records to
   detect commits that lack corresponding evaluation events. Gaps are flagged as
   potential bypass events.

3. **Adapter health heartbeats.** Each tool adapter local agent emits a heartbeat to
   the LAUP platform every 30 seconds. The heartbeat payload includes the count of
   policy evaluations performed since the last heartbeat and the count of actions
   intercepted. An adapter that reports intercepted actions but zero evaluations is
   flagged for investigation. An adapter that stops sending heartbeats while the tool
   remains active (based on tool session state) is also flagged.

4. **Policy bypass immutability of the audit log.** Because the audit log is tamper-
   evident and WORM-stored, it is not possible for an adapter to retroactively insert
   false evaluation records. If an adapter bypasses evaluation and later attempts to
   insert fabricated evaluation records into the audit log to cover the bypass, the
   sequence numbers and chain hashes of those fabricated records would be inconsistent
   with the existing chain. The integrity verification job (Section 6.3) would detect
   the inconsistency.

5. **Per-session policy evaluation count.** Each agent session has an expected minimum
   evaluation count based on the number of governed actions the session performed
   (estimated from tool activity logs). Sessions that end with fewer evaluations than
   expected — especially sessions where post-hoc analysis reveals governed actions were
   taken — generate a retrospective anomaly alert in the daily security digest.

### 10.5 Additional Security Notes

**Principle of least privilege for adapters.** Adapter client credentials (OAuth
client IDs, mTLS certificates) are scoped to the minimum permissions needed: the
evaluation API and the audit write API. Adapter credentials cannot be used to access
the policy read API, the HITL approval API (approve/deny decisions), the emergency
control API, or any administrative LAUP API surface.

**Cedar policy parser security.** Cedar's parser is implemented in Rust and is fuzz-
tested by the Cedar open-source project. LAUP runs Cedar in a sandboxed process context
with resource limits (CPU time, memory) to prevent denial-of-service via computationally
expensive policies. The policy store validates all policies at write time using the Cedar
validator; invalid policies are rejected before they can reach the evaluation path.

**No secret material in policy context attributes.** Policy conditions may reference
context attributes (working directory, branch name, developer identity) but may not
reference secret material (API keys, credentials). The context attribute schema
explicitly excludes any field type that could carry secret values, and the adapter
serialization layer validates context attributes against the schema before including
them in evaluation requests.

**Regular security review schedule.** This document and the Permission & Safety
Framework implementation are subject to a quarterly security review by the Security
team. The review includes: policy coverage analysis (are there known risk scenarios not
covered by any org-scope policy?), audit log completeness verification (are all governed
tools generating evaluation records at expected rates?), emergency control drill
(activation and deactivation tested in a staging environment), and penetration testing
of the policy injection and identity spoofing mitigations.

---

*End of DOC-205: Permission & Safety Framework Technical Design*

*Document version history is maintained in the LAUP policy store. For prior versions,
query: `laup docs history DOC-205`.*

*Next review date: 2026-05-25 (quarterly). Review owner: Security Team.*
