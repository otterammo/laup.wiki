# DOC-305: Permission Policy Authoring Guide

# LAUP — LLM Agent Unification Provider

| Field          | Value                                                      |
|----------------|------------------------------------------------------------|
| Document ID    | DOC-305                                                    |
| Version        | 1.0.0                                                      |
| Status         | Draft                                                      |
| Date           | 2026-02-25                                                 |
| Authors        | Platform Engineering, Security Engineering                 |
| Audience       | Security Engineers, Platform Administrators, Compliance Officers |
| Classification | Internal — Phase 3 Development                             |
| Parent Doc     | DOC-205: Permission & Safety Framework Technical Design    |
| Related Docs   | DOC-210 (ADR: Policy Engine Selection), DOC-201 (System Architecture) |

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Policy Concepts](#2-policy-concepts)
3. [Your First Policy — Tutorial](#3-your-first-policy--tutorial)
4. [Cedar Policy Language Reference](#4-cedar-policy-language-reference)
5. [Common Policy Patterns](#5-common-policy-patterns)
6. [Policy Scoping Guide](#6-policy-scoping-guide)
7. [Policy Testing](#7-policy-testing)
8. [Emergency Controls](#8-emergency-controls)
9. [Audit Log Querying](#9-audit-log-querying)
10. [Policy Lifecycle](#10-policy-lifecycle)

---

## 1. Introduction

### Who Should Read This Guide

This guide is written for three audiences: security engineers who own the organization's AI agent governance posture and need to express security requirements as enforceable policies; platform administrators who deploy, manage, and troubleshoot the LAUP platform within their organization; and compliance officers who need to understand how LAUP policies satisfy audit requirements, create verifiable evidence of control enforcement, and support regulatory obligations.

If you know what you want to prevent or allow — agents pushing to the main branch, shell execution in production directories, unauthorized calls to external APIs — this guide shows you how to express that intent in Cedar, how to test it before deploying it, and how to verify it is enforcing correctly after deployment.

This guide does not cover LAUP installation, agent adapter configuration, or infrastructure setup. Those topics are covered in DOC-301 (Installation Guide) and DOC-302 (Adapter Configuration Guide).

### What a LAUP Policy Controls

A LAUP policy is a formal, machine-evaluated statement that governs whether an AI agent is permitted to perform a specific action on a specific resource. Policies are written in the Cedar policy language and evaluated by LAUP's Policy Evaluation Engine before every governed action.

The scope of what policies can control is broad. A policy can prevent any AI agent from pushing commits to the `main` branch. It can restrict Claude Code's bash tool to a sandboxed `/tmp` directory. It can require a human approver to sign off before any database migration runs. It can block all external API calls between Friday evening and Monday morning. It can cap per-developer LLM spending at $50 per day. It can restrict an MCP server to members of the security team only. All of these controls are expressed as Cedar policies, deployed through the same workflow, and enforced through the same evaluation engine.

The important distinction is that LAUP policies are infrastructure-level controls, not tool-level suggestions. When you deploy a `forbid` policy in LAUP, that policy enforces across every AI tool your organization uses — Claude Code, Cursor, GitHub Copilot, Gemini CLI, Aider, Windsurf, Continue.dev, OpenCode, and Devin — without any modification to those tools. A developer cannot circumvent an org-scope `forbid` policy by switching from Claude Code to Cursor or by using a different agent session. The policy applies regardless of which tool the agent is running in.

### How LAUP Enforces Policies Without Modifying Each Tool

LAUP's enforcement architecture operates below the level of individual tool configuration. Each registered tool runs with a LAUP adapter — a thin integration layer that intercepts tool actions before they execute and calls the LAUP Policy Evaluation Engine with a description of the action. The engine evaluates the active policy set and returns a permit or deny decision. The adapter enforces that decision: it either allows the action to proceed or blocks it and returns a structured error to the tool session.

For Claude Code, the adapter uses Claude Code's native `PreToolUse` hook mechanism, which lets external processes veto tool execution before it occurs. For tools without native hook systems (Cursor, Windsurf, Gemini CLI, Aider, Continue.dev, OpenCode, and GitHub Copilot), the adapter intercepts actions at the tool extension API layer. For Devin, the adapter operates as an MCP proxy that intercepts all MCP tool calls. The enforcement mechanism differs per tool; the policy language, evaluation semantics, and audit record format are identical across all nine tools.

The practical consequence for policy authors is that you write a policy once and it enforces everywhere. The LAUP Cedar schema defines a unified vocabulary of principals, actions, and resources that abstracts over tool-specific command formats. You do not need to know whether a specific action is expressed as a Claude Code `bash` tool call, a Cursor terminal command, or an Aider shell invocation. You write `action == laup::Action::"execute"` and the adapters handle the translation.

---

## 2. Policy Concepts

Before writing your first policy, it is important to understand the core Cedar concepts as they apply to the LAUP domain. Cedar is a purpose-built authorization policy language: it is designed to answer the question "is principal P allowed to perform action A on resource R in context C?" LAUP maps its AI agent governance model directly onto this framework.

### 2.1 Entities

Entities are the named, typed objects that Cedar policies reason about. Every entity has a type (such as `Developer` or `GitBranch`) and an identifier (such as `Developer::"alice@example.com"` or `GitBranch::"main"`). Entity attributes are typed fields defined in the LAUP Cedar schema; policies can reference them in conditions.

LAUP entities fall into two categories: subjects (who is performing the action) and resources (what the action is performed on).

#### Subjects

Subjects are the principals whose permissions are governed by policy.

`Developer` represents an individual user identity, authenticated via the LAUP Identity and Auth Service. A Developer entity carries attributes including `email` (string), `role` (one of `"employee"`, `"contractor"`, or `"admin"`), `teams` (set of Team entities), and `org` (the Organization entity). Policies can reference any of these attributes in conditions.

`Team` represents a named group of developers within an organization. Team membership is the primary mechanism for applying group-level policies. When a policy specifies `principal in laup::Team::"security-team"`, it applies to every Developer who is a member of that team at evaluation time.

`Organization` is the top-level organizational entity. Policies assigned at the organization scope apply to every developer and agent within the organization. The Organization entity carries `name` and `plan` attributes.

`ToolIdentity` (schema entity: `Agent`) represents the authenticated identity of a specific AI tool adapter instance. Each registered tool adapter authenticates with LAUP using OAuth 2.0 client credentials, and the resulting token carries a `tool_name` claim identifying which tool is making the request — for example, `"claude-code"`, `"cursor"`, `"gemini-cli"`, `"aider"`, or `"devin"`. Policies can target specific tools using the `principal.tool_name` attribute or by referencing the `Agent` entity type directly.

`AgentIdentity` represents an active AI agent session — the running instance of a tool acting on behalf of a developer. An AgentIdentity is distinct from both the developer who launched the session and the tool that is running it. An AgentIdentity entity carries the session ID, a reference to the initiating developer, a reference to the tool identity, and session-level attributes such as `mode` (for example, `"autonomous"` vs. `"interactive"`). Policies that restrict agent actions in autonomous mode, regardless of which developer initiated the session, target the `AgentIdentity` entity.

#### Resources

Resources are the objects that subjects act upon. LAUP defines eight resource types.

`FilePath` (schema entity: `FileResource`) represents a file or directory path. FileResource attributes include `path` (string), `repo` (the repository this file belongs to), and `environment` (one of `"dev"`, `"staging"`, or `"production"`). Policies commonly use `resource.path.startsWith("/tmp/")` or `resource.environment == "production"` as conditions.

`GitBranch` (schema entity: `BranchResource`) represents a named git branch. BranchResource attributes include `branch` (the branch name), `repo` (repository identifier), and `environment`. The most common LAUP policies are branch-based: protecting `main`, `production`, and `release/*` branches from agent pushes.

`GitRepository` represents a git repository at the coarser level of the full repository, used when policy should apply uniformly to all branches of a repository. GitRepository attributes include `repo_url`, `name`, and `environment`.

`ExternalAPI` represents an external API endpoint or domain. ExternalAPI attributes include `url`, `domain`, and `method`. Policies can block all calls to specific external domains or permit only a named allowlist.

`McpServer` (schema entity: `McpServerResource`) represents a registered MCP server. McpServerResource attributes include `server_id` and `tool_path`. Policies can restrict which teams or agent identities are allowed to invoke a specific MCP server.

`ShellCommand` (schema entity: `ShellCommandResource`) represents a shell command execution. ShellCommandResource attributes include `command` (the command string), `working_directory`, and `environment`. Policies can match on command prefixes, working directory patterns, or environment.

`DatabaseMigration` represents a database migration script or migration runner invocation. This specialized resource type integrates with LAUP's Human-in-the-Loop (HITL) approval system. When an agent attempts a migration, the policy engine checks for a valid HITL approval token in the evaluation context.

`LLMApiCall` is a virtual resource type used in conjunction with the Cost Aggregator to enforce per-developer, per-project, and per-organization spending caps. The `spend` action on an `LLMApiCall` resource is evaluated before each LLM API call, with the developer's current daily spend injected as a context attribute.

### 2.2 Actions

LAUP defines a uniform action vocabulary that applies across all nine registered tools. The adapters translate tool-native action signals into these canonical action identifiers before submitting evaluation requests.

`laup::Action::"read"` covers reading, viewing, or retrieving a resource. It applies to FileResource, BranchResource, and McpServerResource.

`laup::Action::"write"` covers writing, modifying, or updating a resource. It primarily applies to FileResource.

`laup::Action::"execute"` covers executing a shell command or invoking a tool. It applies to ShellCommandResource.

`laup::Action::"push"` covers pushing commits to a branch or repository. It applies to BranchResource.

`laup::Action::"delete"` covers deleting a resource. It applies to FileResource and BranchResource.

`laup::Action::"invoke"` covers invoking an MCP tool or calling an external API. It applies to McpServerResource and ExternalAPI resources.

`laup::Action::"migrate"` covers executing a database migration. It applies to DatabaseMigration resources.

`laup::Action::"spend"` is a virtual action representing the incurrence of LLM API cost. It applies to LLMApiCall resources and is evaluated before each LLM call when budget enforcement policies are active.

### 2.3 Policies: Permit and Forbid

A Cedar policy is a `permit` or `forbid` statement. The structure is:

```cedar
<effect> (
  principal <clause>,
  action    <clause>,
  resource  <clause>
)
when {
  <boolean condition>
};
```

A `permit` policy grants permission. A `forbid` policy explicitly denies permission. Both follow the same syntactic structure.

`permit` policies represent affirmative grants of capability. In LAUP's fail-closed configuration (the default for all organizations), an agent action is denied unless at least one `permit` policy matches and no `forbid` policy matches. This means `permit` policies are required for any capability you want agents to have.

`forbid` policies represent security constraints. They take precedence over `permit` policies at the same evaluation level. An explicit `forbid` cannot be overridden by a `permit` at the same or lower scope.

Both effect types support a `when` clause containing a boolean condition expression. The `when` clause is optional; omitting it creates an unconditional policy that applies to all requests matching the principal, action, and resource clauses.

### 2.4 Deny Overrides: Forbid Takes Precedence

LAUP's conflict resolution model implements deny-overrides semantics. When the Policy Evaluation Engine receives an evaluation request, it loads all applicable policies from all active scopes — organization, team, project, and developer override — and evaluates them in order.

First, emergency deny rules are checked. If an emergency stop is active for the request's scope, the decision is deny, unconditionally, before any other policy is evaluated.

Second, all `forbid` rules from all scopes are evaluated. If any `forbid` rule matches the request, the decision is deny. It does not matter how many `permit` rules also match; a single matching `forbid` produces a deny.

Third, if no `forbid` rule matched, all `permit` rules from all scopes are evaluated. If any `permit` rule matches, the decision is allow.

Fourth, if neither `forbid` nor `permit` rules matched, the default effect applies. In LAUP's default configuration, the default effect is deny (fail-closed). An unrecognized action on an ungoverned resource is denied, not allowed.

This ordering has a practical implication for policy authors: a `forbid` policy at the organization level is the most powerful kind of control you can write. It cannot be relaxed by any team-level or project-level policy. If you need an exemption for a specific team, you must add a conditional `permit` at the organization level that is more specific than the `forbid`, using Cedar's condition language to carve out the exemption explicitly.

---

## 3. Your First Policy — Tutorial

This tutorial walks through writing, testing, simulating, and deploying a policy from scratch. The goal is a policy that prevents any AI agent from pushing directly to the `main` branch. This is the most common first policy deployed by LAUP customers, and it illustrates the complete authoring workflow.

### Step 1: Open the Policy Editor

The LAUP CLI is the primary interface for policy authoring. Open a new policy file in your editor by running:

```bash
laup policy edit --scope=org
```

This command opens a new Cedar policy file in your configured editor (defaulting to `$EDITOR`), pre-populated with a schema-aware template and your organization's namespace. The `--scope=org` flag specifies that this policy will apply to your entire organization. When you save and close the file, the CLI validates it against the LAUP Cedar schema before returning to the prompt.

Alternatively, you can create the file directly:

```bash
laup policy edit --scope=org --file=deny-push-to-main.cedar
```

This creates or opens the named file. Named files are easier to manage in version control, which is the recommended practice for all production policies.

### Step 2: Write the Policy

In your editor, write the following Cedar policy:

```cedar
// Policy: deny-push-to-main
// Scope: org
// Version: 1.0.0
// Description: Prevent all AI agents from pushing directly to the main branch.
//              Human developers using git directly are not subject to this policy.
//              This policy should be deployed at the org scope.

@id("deny-push-to-main")
@description("No AI agent may push directly to the main branch.")
forbid (
  principal is laup::AgentIdentity,
  action    == laup::Action::"push",
  resource  is laup::BranchResource
)
when {
  resource.branch == "main"
};
```

Walk through each element of this policy:

The `@id` annotation assigns a stable, human-readable identifier to the policy. This identifier appears in audit log entries, in the `laup audit log` query output, and in the Cedar decision object returned to the Policy Evaluation Engine. Choose policy IDs that are descriptive and unique within your organization.

The `@description` annotation is a human-readable description stored alongside the policy. It is included in HITL notification messages, in the audit log, and in policy listing outputs.

`forbid` is the effect. This policy explicitly denies the action. There is no condition under which this `forbid` can be overridden by a `permit` at the same or lower scope.

`principal is laup::AgentIdentity` scopes this policy to AI agent sessions only. Human developers using git on the command line are not `AgentIdentity` principals — they are `Developer` principals — and are therefore not governed by this policy. LAUP governs agent-initiated actions only; direct developer git usage is governed by your organization's existing repository access controls.

`action == laup::Action::"push"` specifies that this policy governs the push action.

`resource is laup::BranchResource` specifies that the resource must be a branch resource (as opposed to a file or MCP server).

`when { resource.branch == "main" }` is the condition that narrows the policy. Without this condition, the policy would forbid all pushes to all branches. With it, the policy forbids pushes only when the target branch is named `main`.

### Step 3: Test the Policy

Before deploying, test the policy against a fixture request. Create a fixture file that describes a push-to-main request:

```json
{
  "principal": {
    "type": "laup::AgentIdentity",
    "id": "agt_test_001",
    "attributes": {
      "tool_name": "claude-code",
      "session_id": "ses_test_001",
      "developer_id": "dev_alice_001",
      "mode": "autonomous"
    }
  },
  "action": {
    "id": "laup::Action::\"push\""
  },
  "resource": {
    "type": "laup::BranchResource",
    "id": "main",
    "attributes": {
      "branch": "main",
      "repo": "api-service",
      "environment": "production"
    }
  },
  "context": {}
}
```

Save this file as `fixtures/push-to-main.json`. Then run:

```bash
laup policy test deny-push-to-main.cedar --request fixtures/push-to-main.json
```

The CLI outputs the evaluation result:

```text
Policy test result
------------------
Policy file:    deny-push-to-main.cedar
Request file:   fixtures/push-to-main.json
Decision:       DENY
Reason:         forbid policy "deny-push-to-main" matched
Matched forbid: @id("deny-push-to-main")
Matched permit: (none)
Evaluation ms:  < 1

Schema validation: PASS
Condition check:   resource.branch == "main" → true
```

Run a second test to verify the policy does not block pushes to feature branches:

```bash
# fixtures/push-to-feature.json: same as above but with "branch": "feature/my-work"
laup policy test deny-push-to-main.cedar --request fixtures/push-to-feature.json
```

```text
Policy test result
------------------
Decision:       (no forbid matched — default or permit applies)
Reason:         forbid policy "deny-push-to-main" did not match (resource.branch == "feature/my-work", not "main")
```

Both results are correct. The policy blocks pushes to `main` and does not affect pushes to other branches.

### Step 4: Simulate Against Historical Requests

Testing against fixtures validates that the policy logic is correct. Simulation validates that the policy behaves correctly against your organization's real historical request traffic.

```bash
laup policy simulate deny-push-to-main.cedar --days=7
```

This command replays the last seven days of real policy evaluation requests from your organization's audit log against the policy under test. For each historical request, the simulator evaluates whether the new policy would have changed the outcome — permit to deny, or deny to permit — and reports the results.

```text
Simulation complete
-------------------
Policy file:    deny-push-to-main.cedar
Period:         2026-02-18 to 2026-02-25 (7 days)
Total requests: 12,847

Would change PERMIT → DENY (new denials):     23
  - Affected actions:  push (23)
  - Affected branches: main (23)
  - Affected tools:    claude-code (18), aider (5)
  - Affected devs:     alice@example.com (12), bob@example.com (11)

Would change DENY → PERMIT (relaxed denials):  0

No change:                               12,824

Affected evaluation IDs: (first 5 shown)
  eval_a1b2c3...  2026-02-19 claude-code alice@example.com  push → main  (was PERMIT)
  eval_d4e5f6...  2026-02-20 aider       bob@example.com    push → main  (was PERMIT)
  ...
```

In this example, 23 historical push-to-main actions by agents would have been denied by this policy. Review the affected evaluation IDs in the audit log to confirm these are the actions you intended to block. If the simulation reveals unexpected denials — actions you did not intend to block — revise the policy conditions before deploying.

### Step 5: Deploy the Policy

When you are satisfied with the test and simulation results, deploy the policy to your organization:

```bash
laup policy deploy deny-push-to-main.cedar --scope=org
```

The CLI performs a final schema validation, submits the policy to the Policy Store, and confirms deployment:

```text
Policy deployment complete
--------------------------
Policy ID:      deny-push-to-main
Scope:          org
Version:        1.0.0
Status:         active
Deployed by:    alice@example.com
Deployed at:    2026-02-25T10:42:17Z
Propagation:    policy cache refresh within 30 seconds
```

The policy is now active. All adapter instances will refresh their policy caches within 30 seconds and begin enforcing the new policy.

### Step 6: Verify in the Audit Log

After deploying, verify the policy is enforcing correctly by watching the audit log:

```bash
laup audit log --policy=deny-push-to-main --last=1h
```

Any push-to-main attempts by agents within the last hour will appear in this output, showing the decision, the policy that matched, and the full evaluation context. A successful deny entry confirms the policy is active and enforcing.

---

## 4. Cedar Policy Language Reference

This section documents the LAUP-specific Cedar syntax you need to write, read, and review policies. It assumes no prior Cedar knowledge but does assume familiarity with SQL-style conditional logic and access control concepts.

### 4.1 Permit Statements

The simplest `permit` statement grants permission unconditionally:

```cedar
@id("permit-read-files-all-agents")
permit (
  principal is laup::AgentIdentity,
  action    == laup::Action::"read",
  resource  is laup::FileResource
);
```

This permits all agent sessions to read any file resource. In practice, most `permit` policies are more specific, using conditions to narrow the scope.

A `permit` with a `when` condition:

```cedar
@id("permit-bash-in-tmp")
permit (
  principal is laup::AgentIdentity,
  action    == laup::Action::"execute",
  resource  is laup::ShellCommandResource
)
when {
  resource.working_directory.startsWith("/tmp/")
};
```

### 4.2 Forbid Statements

`forbid` statements use the same structure as `permit`. A `forbid` without a `when` clause applies unconditionally:

```cedar
@id("deny-push-main-unconditional")
forbid (
  principal is laup::AgentIdentity,
  action    == laup::Action::"push",
  resource  is laup::BranchResource
)
when {
  resource.branch == "main"
};
```

A `forbid` with an `unless` clause is a useful pattern for HITL-gated policies. The `unless` keyword is Cedar's shorthand for `when { !(…) }`:

```cedar
@id("require-hitl-migrate")
forbid (
  principal is laup::AgentIdentity,
  action    == laup::Action::"migrate",
  resource  is laup::DatabaseMigration
)
unless {
  context.hitl_approval_token.isValid() &&
  context.hitl_approval_token.action == "migrate" &&
  context.hitl_approval_token.resource_id == resource.id &&
  context.hitl_approval_token.session_id == principal.session_id
};
```

### 4.3 Conditions

Conditions are boolean expressions in the `when` or `unless` clause. LAUP's Cedar schema defines the following types of condition.

**Principal conditions** check attributes of the principal entity:

```cedar
when {
  // Check the principal's role attribute
  principal.role == "contractor"
}

when {
  // Check the tool that is running the agent session
  principal.tool_name == "claude-code"
}
```

**Resource conditions** check attributes of the resource entity:

```cedar
when {
  // Match a specific branch name
  resource.branch == "main"
}

when {
  // Match on environment
  resource.environment == "production"
}

when {
  // Match a path prefix
  resource.path.startsWith("/etc/")
}
```

**Action conditions** are rarely needed in the `when` clause because the action is already specified in the policy head. When combining multiple actions in a policy (by using `action in [...]`), conditions can distinguish between them, but it is usually clearer to write separate policies.

**Context conditions** check request-time attributes injected by the adapters or the Cost Aggregator:

```cedar
when {
  // Time-based: business hours check (UTC hour)
  context.time.hour >= 9 &&
  context.time.hour < 18
}

when {
  // Day of week: 0 = Sunday, 6 = Saturday
  context.time.dayOfWeek >= 1 &&
  context.time.dayOfWeek <= 5
}

when {
  // Budget enforcement
  context.developer_daily_spend_usd >= decimal("50.00")
}

when {
  // Working directory check (Claude Code adapter)
  context.working_directory.startsWith("/tmp/")
}
```

### 4.4 String Operators

Cedar supports the following string operators relevant to LAUP policies:

`==` tests for exact equality:

```cedar
resource.branch == "main"
```

`.startsWith(prefix)` tests whether a string starts with a given prefix:

```cedar
resource.path.startsWith("/tmp/")
resource.branch.startsWith("release/")
```

`.endsWith(suffix)` tests whether a string ends with a given suffix:

```cedar
resource.path.endsWith(".env")
resource.path.endsWith(".pem")
```

`.contains(substring)` tests whether a string contains a given substring:

```cedar
resource.command.contains("rm -rf")
resource.path.contains("/secrets/")
```

`.like(pattern)` tests a glob pattern where `*` matches any sequence of characters:

```cedar
// Matches "release/1.0", "release/2.0-rc", etc.
resource.branch.like("release/*")

// Matches any path under /home/
resource.path.like("/home/*")
```

Note that Cedar does not natively support full regular expression matching. Complex pattern matching should be pre-computed into resource attributes (for example, a `is_protected_branch` boolean attribute on `BranchResource`) rather than expressed inline in policy conditions.

### 4.5 Set Membership

Cedar's `in` operator tests entity hierarchy membership. For LAUP group policies, `in` is used to apply a policy to all members of a team:

```cedar
@id("deny-contractors-external-apis")
forbid (
  principal in laup::Team::"contractors",
  action    == laup::Action::"invoke",
  resource  is laup::ExternalAPI
);
```

This policy applies to every `Developer` who is a member of the `contractors` team. LAUP resolves team membership at evaluation time from the Identity and Auth Service's team membership records.

Set membership can also be used with action sets to govern multiple actions in a single policy:

```cedar
@id("deny-write-ops-off-hours")
forbid (
  principal is laup::AgentIdentity,
  action in [
    laup::Action::"write",
    laup::Action::"execute",
    laup::Action::"push",
    laup::Action::"delete",
    laup::Action::"migrate"
  ],
  resource
)
when {
  context.time.hour < 9 ||
  context.time.hour >= 18
};
```

### 4.6 Temporal Conditions

Time-based conditions use the `context.time` object, which is injected by the Policy Evaluation Engine at request time (UTC):

```cedar
// Permit only during business hours: 09:00–18:00 UTC, Monday–Friday
when {
  context.time.hour >= 9 &&
  context.time.hour < 18 &&
  context.time.dayOfWeek >= 1 &&
  context.time.dayOfWeek <= 5
}

// Deny on weekends: dayOfWeek 0 = Sunday, 6 = Saturday
when {
  context.time.dayOfWeek == 0 ||
  context.time.dayOfWeek == 6
}
```

If your organization operates in a time zone other than UTC, the LAUP schema provides `context.time.localHour` and `context.time.localDayOfWeek` attributes computed from the organization's configured time zone. Use these for business-hours policies to avoid errors at daylight saving time transitions.

---

## 5. Common Policy Patterns

The following ten patterns cover the most common policy requirements across LAUP deployments. Each pattern is presented with the full Cedar policy, an explanation of how it works, and notes on configuration choices.

### Pattern 1: Deny Push to `main` for All Agents

This is the most commonly deployed LAUP policy. It prevents any AI agent session, regardless of the tool or the developer, from pushing commits directly to the `main` branch.

```cedar
@id("deny-push-main-all-agents")
@description("No AI agent may push directly to the main branch. Human git operations are unaffected.")
forbid (
  principal is laup::AgentIdentity,
  action    == laup::Action::"push",
  resource  is laup::BranchResource
)
when {
  resource.branch == "main"
};
```

This policy uses `AgentIdentity` as the principal type, which means it applies only to agent sessions — not to human developers pushing via command-line git. If you also want to capture pushes to `production` and all `release/*` branches, combine multiple forbid policies or extend the condition:

```cedar
@id("deny-push-protected-branches-all-agents")
@description("No AI agent may push to main, production, or any release branch.")
forbid (
  principal is laup::AgentIdentity,
  action    == laup::Action::"push",
  resource  is laup::BranchResource
)
when {
  resource.branch == "main" ||
  resource.branch == "production" ||
  resource.branch.startsWith("release/")
};
```

Recommended scope: org.

### Pattern 2: Permit Agents to Use the Bash Tool Only in `/tmp`

This pattern allows AI agents to execute shell commands, but only when the working directory is within `/tmp`. Any execution attempt outside that sandboxed directory is denied by the absence of a broader permit policy, relying on LAUP's fail-closed default.

```cedar
@id("permit-bash-in-tmp-only")
@description("Allow AI agent shell execution only within the /tmp directory tree.")
permit (
  principal is laup::AgentIdentity,
  action    == laup::Action::"execute",
  resource  is laup::ShellCommandResource
)
when {
  resource.working_directory.startsWith("/tmp/")
};
```

For this pattern to be effective, there must be no broader `permit` policy granting unrestricted shell execution to agents. If your organization has an existing `permit` for all shell execution, add a companion `forbid` that explicitly denies execution outside `/tmp`:

```cedar
@id("deny-bash-outside-tmp")
@description("Deny agent shell execution in any directory other than /tmp.")
forbid (
  principal is laup::AgentIdentity,
  action    == laup::Action::"execute",
  resource  is laup::ShellCommandResource
)
when {
  !resource.working_directory.startsWith("/tmp/")
};
```

Recommended scope: org.

### Pattern 3: Require Human Approval for Database Migrations

This pattern combines a `forbid` policy with LAUP's HITL approval system. The policy blocks all database migration executions by agents unless a valid human approval token — issued by the LAUP HITL Approval Service after a human approver reviewed and approved the specific migration in the specific session — is present in the evaluation context.

```cedar
@id("require-hitl-for-db-migrations")
@description("Block all database migration execution by agents unless a valid HITL approval token is present. Approvers are notified via Slack and email.")
forbid (
  principal is laup::AgentIdentity,
  action    == laup::Action::"migrate",
  resource  is laup::DatabaseMigration
)
unless {
  context.hitl_approval_token.isValid() &&
  context.hitl_approval_token.action == "migrate" &&
  context.hitl_approval_token.resource_id == resource.id &&
  context.hitl_approval_token.session_id == principal.session_id
};
```

The four conditions in the `unless` clause implement defense in depth: the token must be cryptographically valid (signed by the LAUP HITL service), it must authorize a `migrate` action (not some other action), it must be bound to this specific migration resource (preventing token reuse across different migrations in the same session), and it must be bound to the current agent session (preventing token sharing between sessions).

When this policy denies a migration attempt, the Policy Evaluation Engine automatically triggers the HITL Approval Service, which notifies designated approvers via Slack, email, and the LAUP Admin Web UI. If no approval arrives within the configured timeout (default: one hour), the action is permanently denied for that attempt.

Recommended scope: org.

### Pattern 4: Deny Access to Production MCP Servers for Contractors

This pattern prevents developers with the `contractor` role from invoking any MCP server in the production environment. It does not restrict employees or admin-role users.

```cedar
@id("deny-contractors-prod-mcp")
@description("Contractor-role developers may not invoke MCP servers in the production environment.")
forbid (
  principal is laup::Developer,
  action    == laup::Action::"invoke",
  resource  is laup::McpServerResource
)
when {
  principal.role == "contractor" &&
  resource.server_id.startsWith("prod-")
};
```

This policy uses `Developer` as the principal (not `AgentIdentity`) because contractor restrictions should apply whether the contractor is acting through an agent or through a direct API call. If you want to restrict only agent-initiated invocations (and allow contractors to access production MCP servers through direct tooling), change `principal is laup::Developer` to `principal is laup::AgentIdentity`.

A more maintainable alternative uses team membership rather than the `role` attribute directly, which is useful when your contractor classification is captured in a `contractors` team rather than a role field:

```cedar
@id("deny-contractors-team-prod-mcp")
@description("Members of the contractors team may not invoke production MCP servers.")
forbid (
  principal in laup::Team::"contractors",
  action    == laup::Action::"invoke",
  resource  is laup::McpServerResource
)
when {
  resource.server_id.startsWith("prod-")
};
```

Recommended scope: org.

### Pattern 5: Enforce a $50/Day Cost Cap Per Developer

This pattern uses LAUP's budget enforcement integration with the Cost Aggregator. The Cost Aggregator maintains a real-time per-developer daily spend counter in Redis, which is injected as a context attribute at evaluation time.

```cedar
@id("developer-daily-spend-cap-50usd")
@description("Deny LLM API calls when a developer's daily spend reaches $50.00 USD. Resets daily at 00:00 UTC.")
forbid (
  principal is laup::Developer,
  action    == laup::Action::"spend",
  resource  is laup::LLMApiCall
)
when {
  context.developer_daily_spend_usd >= decimal("50.00")
};
```

When this policy denies a `spend` action, the adapter returns a structured error to the tool session indicating that the daily spending cap has been reached and when it resets. The developer can continue using AI tools for read-only or non-LLM operations.

To add team-level and organization-level caps alongside the per-developer cap, deploy companion policies using the `context.team_daily_spend_usd` and `context.org_daily_spend_usd` attributes:

```cedar
@id("org-daily-spend-cap-5000usd")
@description("Deny LLM API calls when the organization's daily spend reaches $5,000 USD.")
forbid (
  principal is laup::Developer,
  action    == laup::Action::"spend",
  resource  is laup::LLMApiCall
)
when {
  context.org_daily_spend_usd >= decimal("5000.00")
};
```

Recommended scope: org (developer cap); org (org cap).

### Pattern 6: Block All External API Calls During Off-Hours

This pattern denies all `invoke` actions on external API resources outside of business hours — defined here as 09:00–18:00 UTC on weekdays. The intent is to prevent agents from calling external services during evenings and weekends when human oversight is reduced.

```cedar
@id("deny-external-api-off-hours")
@description("Block all AI agent external API calls outside business hours (09:00-18:00 UTC, Monday-Friday).")
forbid (
  principal is laup::AgentIdentity,
  action    == laup::Action::"invoke",
  resource  is laup::ExternalAPI
)
when {
  context.time.hour < 9 ||
  context.time.hour >= 18 ||
  context.time.dayOfWeek == 0 ||
  context.time.dayOfWeek == 6
};
```

The condition reads: deny if the hour is before 09:00 UTC, or at or after 18:00 UTC, or if it is Sunday (0) or Saturday (6). The combination of these OR conditions produces the off-hours block.

If your organization operates in a local time zone and wants to use local business hours rather than UTC, use the `context.time.localHour` and `context.time.localDayOfWeek` attributes instead, which are computed from the organization's configured time zone setting in the LAUP Admin Web UI.

Recommended scope: org.

### Pattern 7: Allow Read-Only File Access for Agents in Analysis Mode

Some agent workflows — security scanning, code review, documentation generation — require file read access but should not be permitted to write or execute. This pattern permits read access while an agent is in `analysis` mode, relying on the absence of a broader write permit to enforce read-only behavior.

```cedar
@id("permit-read-only-analysis-mode")
@description("Allow file read access for agent sessions operating in analysis mode.")
permit (
  principal is laup::AgentIdentity,
  action    == laup::Action::"read",
  resource  is laup::FileResource
)
when {
  principal.mode == "analysis"
};
```

To make this restriction explicit — denying write even if some other policy would otherwise permit it — add a companion `forbid`:

```cedar
@id("deny-write-in-analysis-mode")
@description("Explicitly deny file write and execute for agent sessions in analysis mode.")
forbid (
  principal is laup::AgentIdentity,
  action in [
    laup::Action::"write",
    laup::Action::"execute",
    laup::Action::"push",
    laup::Action::"delete",
    laup::Action::"migrate"
  ],
  resource
)
when {
  principal.mode == "analysis"
};
```

Recommended scope: org.

### Pattern 8: Deny Shell Execution in Repos Tagged `production`

This pattern prevents agents from executing shell commands when they are working within a repository that is tagged as a production environment. It catches shell execution attempts regardless of which specific command is being run.

```cedar
@id("deny-shell-exec-in-production-repos")
@description("Deny all agent shell command execution in repositories tagged as the production environment.")
forbid (
  principal is laup::AgentIdentity,
  action    == laup::Action::"execute",
  resource  is laup::ShellCommandResource
)
when {
  resource.environment == "production"
};
```

The `resource.environment` attribute on `ShellCommandResource` is populated by the adapter from the LAUP workspace registry, which maps repository paths to environment tags. To tag a repository as `production`, configure it in the LAUP Admin Web UI under Workspace Settings > Repository Environments, or via the CLI:

```bash
laup workspace repo tag api-service --environment=production
```

Recommended scope: org or team (for teams that own production systems).

### Pattern 9: Restrict an MCP Server to the Security Team Only

This pattern limits access to a specific MCP server — in this example, a security scanning server — to members of the `security-team` only. All other principals are denied.

```cedar
@id("permit-security-mcp-security-team-only")
@description("Allow the security scanning MCP server to be invoked only by security team members.")
permit (
  principal in laup::Team::"security-team",
  action    == laup::Action::"invoke",
  resource  == laup::McpServerResource::"security-scanner"
);

@id("deny-security-mcp-all-others")
@description("Deny all other principals from invoking the security scanning MCP server.")
forbid (
  principal,
  action    == laup::Action::"invoke",
  resource  == laup::McpServerResource::"security-scanner"
)
when {
  !(principal in laup::Team::"security-team")
};
```

This pattern uses two policies. The first grants permission to team members. The second explicitly denies everyone else. The explicit `forbid` is important because LAUP's fail-closed default would deny non-members anyway in the absence of a permit, but the explicit `forbid` ensures that the denial is logged with a meaningful policy ID rather than the generic `default-deny` reason, making audit logs more useful.

Recommended scope: org.

### Pattern 10: Emergency Read-Only Mode for the Entire Organization

This pattern implements an organization-wide read-only mode that can be deployed instantly during a security incident or planned maintenance. It denies all write, execute, push, delete, migrate, and spend actions for all agents while preserving read access so in-progress read-only work can continue.

```cedar
@id("org-emergency-read-only-mode")
@description("EMERGENCY: All agent write, execute, push, delete, migrate, and spend actions are denied. Read access is preserved. Deploy during security incidents or maintenance windows. Remove when incident is resolved.")
forbid (
  principal is laup::AgentIdentity,
  action in [
    laup::Action::"write",
    laup::Action::"execute",
    laup::Action::"push",
    laup::Action::"delete",
    laup::Action::"migrate",
    laup::Action::"spend"
  ],
  resource
);
```

This policy is also available as a pre-built emergency template that can be deployed without manual policy authoring:

```bash
laup policy emergency-template apply read-only-mode \
    --scope=org \
    --reason="Incident INC-2026-0142: investigating write anomaly in Claude Code session"
```

Recommended scope: org.

---

## 6. Policy Scoping Guide

LAUP policies exist at four scope levels: organization, team, project, and developer override. Understanding how these scopes interact is essential for writing policies that enforce correctly without creating unintended restrictions or gaps.

### 6.1 Organization Scope

Organization-scope policies apply to every developer, every agent session, every team, and every project within the organization. This is the highest authority level in the LAUP policy hierarchy.

Organization-scope `forbid` rules are absolute. No team, project, or developer policy can relax or override an org-scope `forbid`. If your organization deploys `deny-push-main-all-agents` at the org scope, no team-lead can create a team-scope permit that overrides it. Exemptions must be added at the org scope itself, by a `security-admin`, as a conditional `permit` with appropriately restrictive conditions.

Organization-scope `permit` rules are the baseline capability grants. They define what agents are allowed to do across the whole organization before team or project policies narrow those capabilities.

Organization-scope policies are managed by users with the `org-admin` or `security-admin` RBAC role. All org-scope policy changes require approval from a `security-admin` before deployment.

### 6.2 Team Scope

Team-scope policies apply to all developers who are members of the named team, and to all agent sessions initiated by those developers. Team policies inherit all org-scope policies: an agent session belonging to a team developer is subject to both org-scope and team-scope policies simultaneously.

Team-scope policies can add restrictions beyond the org-scope baseline. A team-lead for the infrastructure team can deploy a team-scope `forbid` that prevents agents operating under their team from accessing any MCP server not explicitly allowlisted for that team. This restriction does not affect other teams.

Team-scope policies cannot relax org-scope restrictions. If an org-scope `forbid` blocks agents from pushing to `main`, no team-scope policy can override it.

Team-scope policies are managed by `org-admin`, `security-admin`, and `team-lead` role holders. A team-lead can only author policies for their own team's scope.

### 6.3 Project Scope

Project-scope policies apply to all agent sessions working within a specific project. They inherit org-scope and team-scope policies. Project policies can add further restrictions beyond the team baseline — for example, a project-scope policy that denies all shell execution because the project's security requirements are stricter than the team norm.

Project-scope policies are managed by `org-admin`, `security-admin`, `team-lead`, and `policy-author` role holders.

### 6.4 Developer Override Scope

Developer-override policies are the most restricted in authority. A developer can author additive restriction policies for their own sessions — for example, restricting their own agent to read-only file access during a debugging session. They cannot grant themselves permissions they do not already have at a higher scope.

Developer-override `permit` policies are validated at authoring time: the LAUP policy engine checks that the permitted action is already allowed by at least one higher-scope policy. If no higher-scope permit exists, the developer-scope permit is rejected.

### 6.5 Scope Selection Guide

The following table shows the recommended scope for each of the ten common policy patterns.

| Pattern | Recommended Scope | Rationale |
|---------|-------------------|-----------|
| 1. Deny push to `main` | Org | Applies to all agents across all teams and tools |
| 2. Bash only in `/tmp` | Org | Sandbox restriction should apply universally |
| 3. Require HITL for migrations | Org | Database protection is an org-wide control |
| 4. Deny contractors from prod MCP servers | Org | Contractor restrictions apply across all teams |
| 5. $50/day cost cap per developer | Org | Budget governance is organization-wide |
| 6. Block external APIs off-hours | Org | Off-hours restriction applies to all agents |
| 7. Read-only in analysis mode | Org | Mode-based restrictions apply universally |
| 8. Deny shell in production repos | Org or Team | Org if all teams; Team if only specific teams own production |
| 9. Restrict MCP server to security team | Org | Access restriction on shared infrastructure is org-level |
| 10. Emergency read-only mode | Org | Emergency controls always apply org-wide |

The general rule: policies that express organization security baselines belong at the org scope. Policies that express team-specific operating procedures can be at the team scope. Policies that express project-specific requirements belong at the project scope. When in doubt, prefer the org scope — a policy at the wrong lower scope may silently fail to apply to sessions in other teams.

---

## 7. Policy Testing

Testing a policy before deploying it is not optional — it is a required step in the LAUP policy deployment workflow. The LAUP policy toolchain provides three layers of testing, each catching a different class of problem.

### 7.1 Syntax and Schema Validation

The first validation layer catches syntax errors and schema violations before you write a fixture or deploy:

```bash
laup policy validate deny-push-to-main.cedar
```

The validator checks that the Cedar syntax is correct (balanced parentheses, valid effect keywords, properly terminated policy statements), that all entity types referenced in the policy (`laup::AgentIdentity`, `laup::BranchResource`, etc.) exist in the LAUP Cedar schema, that all attribute names referenced in conditions (`resource.branch`, `context.time.hour`, etc.) exist on the entity types referenced in the policy and have the correct types, and that action identifiers are valid members of the LAUP action namespace.

A policy that fails validation is not accepted by the Policy Store. The error output tells you exactly which line and which attribute caused the failure:

```text
Validation error in deny-push-to-main.cedar:
  Line 12: attribute "resource.branchName" does not exist on entity type BranchResource.
           Did you mean "resource.branch"?
  Schema: laup::BranchResource attributes: {branch: String, repo: String, environment: String}
```

Run `laup policy validate` in your CI pipeline on every pull request that modifies a `.cedar` file.

### 7.2 Request Fixture Testing

The second validation layer tests policy logic against specific input scenarios:

```bash
laup policy test policy.cedar --request fixture.json
```

A fixture file is a JSON document describing the principal, action, resource, and context of a hypothetical evaluation request. It uses the same schema as the real evaluation requests the Policy Evaluation Engine processes.

**Fixture format:**

```json
{
  "principal": {
    "type": "laup::AgentIdentity",
    "id": "agt_test_001",
    "attributes": {
      "tool_name": "claude-code",
      "session_id": "ses_test_001",
      "developer_id": "dev_alice_001",
      "mode": "autonomous",
      "role": "employee"
    }
  },
  "action": {
    "id": "laup::Action::\"push\""
  },
  "resource": {
    "type": "laup::BranchResource",
    "id": "main",
    "attributes": {
      "branch": "main",
      "repo": "api-service",
      "environment": "production"
    }
  },
  "context": {
    "time": {
      "hour": 14,
      "dayOfWeek": 3
    },
    "working_directory": "/home/alice/repos/api-service",
    "developer_daily_spend_usd": "12.50"
  }
}
```

Write one fixture for each expected outcome: a fixture representing a request that should be denied, and a fixture representing a request that should be permitted. The test output shows you the decision, which policy matched, and whether the condition evaluation produced the expected boolean result.

```bash
# Test the deny case
laup policy test deny-push-to-main.cedar --request fixtures/push-to-main.json --expect=deny

# Test the permit case (feature branch, should not be denied by this policy)
laup policy test deny-push-to-main.cedar --request fixtures/push-to-feature.json --expect=no-forbid-match
```

When you add `--expect=<outcome>`, the CLI exits with code 1 if the actual outcome does not match the expected outcome, making fixture tests suitable for CI integration.

### 7.3 Historical Simulation

The third validation layer replays real traffic from your organization's audit log against the policy under test:

```bash
laup policy simulate deny-push-to-main.cedar --days=7
```

Simulation is the most powerful validation tool because it operates on real request patterns rather than hand-crafted fixtures. It reveals whether the policy would have changed any decisions for real actions taken by real developers over a real time period.

The output reports:

- **Would change PERMIT to DENY** (new denials): requests that would now be blocked. Review each affected evaluation ID to confirm these are actions you intended to block. Unexpected denials — actions you did not expect to affect — indicate the policy conditions need refinement.

- **Would change DENY to PERMIT** (relaxed denials): requests that were previously denied but would now be permitted. This should be zero for `forbid`-only policies; non-zero means the new policy is unintentionally relaxing an existing restriction.

- **No change**: requests unaffected by the new policy.

You can increase the simulation window to 30 days to get a more representative sample:

```bash
laup policy simulate deny-push-to-main.cedar --days=30
```

Or filter the simulation to a specific tool or action:

```bash
laup policy simulate deny-push-to-main.cedar --days=7 --tool=claude-code --action=push
```

The simulation output includes the evaluation IDs of affected requests. Use these IDs to query the audit log for the full request context before deciding whether the policy changes are intended:

```bash
laup audit log --evaluation-id=eval_a1b2c3...
```

### 7.4 Reading Simulation Results

Simulation results require judgment, not just sign-off. A simulation that shows 23 new denials is neither good nor bad by itself. Review the affected developer identities, the tools involved, and the resource IDs in the "Would change PERMIT to DENY" list.

If the simulation shows denials affecting developers who should not be affected — for example, the policy was intended for contractors but is matching employees — review your principal clause and conditions. The most common cause is a condition that is broader than intended: `resource.environment == "production"` matching sandbox environments that happen to be labeled `production` locally, or `principal.role == "contractor"` matching a developer whose role field is stale.

If the simulation shows zero new denials for a policy that should block real traffic, your policy conditions may not be matching the actual request attributes. Enable verbose simulation output to see the attribute values in historical requests:

```bash
laup policy simulate deny-push-to-main.cedar --days=7 --verbose
```

This shows you sample attribute values from real requests, which you can compare to your condition expressions to identify mismatches.

---

## 8. Emergency Controls

Emergency controls allow security-admin users to lock down agent activity rapidly during a security incident, without going through the normal policy authoring and deployment workflow.

### 8.1 Emergency Stop

The emergency stop command immediately blocks all governed agent actions within the specified scope. It takes effect across all registered tools within 30 seconds of activation.

```bash
# Block all agent actions across the entire organization
laup policy emergency-stop --scope=org --reason="Security incident: unauthorized file access detected"

# Block all agent actions for a specific team
laup policy emergency-stop --scope=team:security-team --reason="Pending security review of team credentials"

# Block all agent actions for a specific project
laup policy emergency-stop --scope=project:api-service --reason="Suspicious commit activity in audit log"
```

The `--reason` flag is required. The CLI rejects emergency stop commands that do not include a reason string. The reason is written to the audit log as part of the emergency stop activation record. This is not a formality — during incident post-mortems, the reason field is often the primary documentation of why the emergency stop was activated and at what time.

The emergency stop command requires the `security-admin` role for org-scope activation. Team-scope and project-scope activations also accept the `team-lead` role for the relevant team.

When the emergency stop activates, the Policy Evaluation Engine publishes an emergency event to the high-priority Orchestration Bus channel. All registered adapter instances receive this event and set their local kill-switch state to active within 5 seconds of event publication. The full propagation cycle — event publication, adapter delivery, adapter state update — completes within 30 seconds across 99% of active adapter instances.

During an active emergency stop, all policy evaluations within the governed scope return deny regardless of the active policy set. The Cedar engine is not consulted; the kill-switch check precedes all policy evaluation.

### 8.2 Narrower Emergency Controls

An org-scope emergency stop is the broadest possible intervention. For incidents that affect only a specific team or project, a narrower emergency stop preserves productivity for the rest of the organization while still blocking the affected scope.

The scope selection follows the same hierarchy as policy scoping. A team-scope emergency stop applies to all developers in the team and to all projects belonging to the team. A project-scope emergency stop applies only to the specific project. Choose the narrowest scope that contains the threat.

### 8.3 Pre-Built Emergency Templates

Beyond the full emergency stop (which blocks all actions), LAUP provides pre-built emergency templates for specific incident response scenarios. Templates can be deployed without policy authoring and take effect within the same 30-second propagation window as emergency stops.

```bash
# Read-only mode: block all write operations but preserve read access
laup policy emergency-template apply read-only-mode \
    --scope=org \
    --reason="INC-2026-0142: investigating write anomaly"

# Deny external APIs: block all external API calls by agents
laup policy emergency-template apply deny-external-apis \
    --scope=org \
    --reason="INC-2026-0143: suspected data exfiltration via external API"

# Deny git operations: block all push, commit, and clone operations
laup policy emergency-template apply deny-git-ops \
    --scope=org \
    --reason="INC-2026-0144: unauthorized commits detected"
```

The templates deploy as named Cedar policies with full audit trail logging. Unlike the emergency stop (which is a kill-switch state separate from the policy set), emergency templates are Cedar policies that can be reviewed in the policy management UI, queried in audit logs by policy ID, and removed through the normal policy lifecycle workflow.

Template applications are logged in the audit stream with the template name, the parameter values, and the full resolved Cedar policy text included in the audit record. This means you can reconstruct exactly what policy was active during an incident, even if the template has since been removed.

### 8.4 Releasing an Emergency Stop

When the incident is resolved and agent operations can safely resume, release the emergency stop:

```bash
laup policy emergency-stop --release --scope=org --reason="INC-2026-0142 resolved. Normal operations resumed."
```

The `--release` command requires the same or higher authority as the original activation. The reason string is required and is written to the audit log.

When released, the Policy Evaluation Engine publishes a deactivation event. All adapter instances receive the event and clear their local kill-switch state within 5 seconds. Normal policy evaluation resumes immediately.

The audit record for the deactivation includes the duration of the emergency stop (from activation timestamp to deactivation timestamp), which is useful for incident reporting and post-mortem documentation.

### 8.5 Audit Retention for Emergency Actions

All emergency actions — emergency stop activations, deactivations, and emergency template applications — are logged with elevated audit retention. Regardless of your organization's standard audit retention tier, emergency action records are retained for 7 years and stored in WORM (Write-Once, Read-Many) storage that cannot be deleted or modified before the retention period expires. This retention level satisfies the most stringent regulatory audit requirements and is applied automatically without any configuration required.

---

## 9. Audit Log Querying

Every policy evaluation — whether the decision is permit, deny, error, or cache-stale default — produces a structured audit log entry. The audit log is the authoritative record of every action that any AI agent attempted within the LAUP governance boundary, and of every decision the platform made about those attempts.

### 9.1 Querying Recent Denials

The most common audit log query during active incident investigation is a filter for recent denied actions:

```bash
# Show all denied actions from Claude Code in the last 24 hours
laup audit log --filter=denied --tool=claude-code --last=24h

# Show all denied push actions in the last 7 days
laup audit log --filter=denied --action=push --last=7d

# Show all actions denied by a specific policy
laup audit log --policy=deny-push-main-all-agents --filter=denied --last=7d
```

The output displays a table of matching evaluations with the most recent first:

```text
EVALUATION ID          TIMESTAMP                  TOOL          DEVELOPER              ACTION  RESOURCE      DECISION  POLICY
eval_a1b2c3d4...  2026-02-25T14:35:22Z  claude-code   alice@example.com  push    main          DENY      deny-push-main-all-agents
eval_e5f6g7h8...  2026-02-25T14:31:07Z  aider         bob@example.com    push    main          DENY      deny-push-main-all-agents
eval_i9j0k1l2...  2026-02-25T14:27:44Z  cursor        carol@example.com  execute /bin/bash     DENY      deny-shell-exec-in-production-repos
```

### 9.2 Querying Evaluations for a Specific Policy

To audit the full evaluation history for a specific policy — not just denials — query by policy ID:

```bash
laup audit log --policy=deny-push-main-all-agents --last=7d
```

This returns all evaluations where the named policy was consulted, including evaluations where the policy matched (produced a deny) and evaluations where the policy did not match (and the request may have been permitted by other policies). This query is useful for understanding the blast radius of a policy and for validating that it is not matching unintended requests.

### 9.3 Interpreting Audit Log Output

Each audit log entry contains several fields relevant to understanding the evaluation decision:

`evaluation_id` is a globally unique identifier for the evaluation event. Use this ID to correlate across SIEM logs, traces, and support requests. When filing a support ticket or escalating an incident, include the relevant evaluation IDs.

`decision` is the outcome: `permit`, `deny`, `error`, or `cache-stale-deny`. `cache-stale-deny` indicates that the policy cache was stale and the policy store was unreachable, causing a fail-closed deny. `error` indicates a Cedar evaluation exception, which is always a deny.

`policy_version_applied` is the semver version of the policy document that produced the decision. This field is critical for post-incident reconstruction: given a historical evaluation record and the `policy_id_applied`, you can retrieve the exact policy text (by version) from the policy store's version history and know precisely what rules governed the decision at that moment.

`evaluation_latency_ms` is the wall-clock time from receiving the evaluation request to returning the decision. Values consistently above 8ms may indicate performance issues; values above 10ms violate the p99 SLO and should be investigated.

`cache_hit` and `cache_age_seconds` indicate whether the evaluation used a cached policy set and how old the cache was at evaluation time. A `cache_hit: false` entry indicates the cache was refreshed for this evaluation, which may explain a higher latency value.

### 9.4 Exporting Audit Logs for SIEM

For continuous SIEM ingestion or point-in-time compliance exports, use the audit export command:

```bash
# Export all evaluations since January 1, 2026 in JSON Lines format
laup audit export --format=json --since=2026-01-01 > audit-2026-Q1.jsonl

# Export only denied evaluations in CSV format for a specific time range
laup audit export \
    --format=csv \
    --since=2026-02-01 \
    --until=2026-02-25 \
    --filter=denied \
    > denied-evaluations-feb-2026.csv

# Stream to SIEM directly (Splunk HTTP Event Collector example)
laup audit export --format=json --since=2026-02-01 --stream \
    | curl -X POST https://splunk-hec.example.com/services/collector \
        -H "Authorization: Splunk $SPLUNK_HEC_TOKEN" \
        --data-binary @-
```

The export command is available to users with the `security-admin` or `read-only` role who also hold the `audit:export` permission. All export operations are themselves logged in the management audit stream, recording who exported, what time range, which filters were applied, and how many entries were returned. This creates an auditable record of who accessed the audit logs.

The JSON Lines format is directly compatible with Splunk, Elastic SIEM, and Microsoft Sentinel ingestion pipelines. Each line is a self-contained JSON object conforming to the audit log entry schema documented in DOC-205 Section 6.2.

### 9.5 Cryptographic Chain Verification

The LAUP audit log uses cryptographic chaining to make modifications to historical entries detectable. Each entry contains a `this_entry_hash` (SHA-256 of the entry content) and a `prior_entry_hash` (the `this_entry_hash` of the preceding entry in the organization's audit stream). Any modification to a historical entry changes that entry's hash, which breaks the chain and is detectable by the verification command.

To verify the integrity of your organization's audit chain:

```bash
laup audit verify
```

This runs a traversal of the full audit chain for your organization, checking that each entry's `prior_entry_hash` matches the preceding entry's `this_entry_hash`. A clean verification output:

```text
Audit chain verification
------------------------
Organization:     example-org
Entries verified: 1,284,721
Chain valid:      YES
Verification ran: 2026-02-25T15:00:00Z
```

A broken chain:

```text
Audit chain verification
------------------------
Chain integrity VIOLATION detected
  Sequence number:  88421
  Expected hash:    sha256:a4f3e2b1...
  Actual hash:      sha256:c7d91f4a...
  Gap or modification detected between entries 88420 and 88422

This is a potential security incident. Escalate to security-admin immediately.
```

A chain integrity violation is a P0 security incident. LAUP's daily automated verification job runs this check and pages the `security-admin` team on any failure. You can also run it on demand during a security investigation.

---

## 10. Policy Lifecycle

Policies are long-lived artifacts that require the same discipline as production code: version control, review workflows, deprecation processes, and conflict management.

### 10.1 Version Control

All LAUP Cedar policies should be stored in a dedicated `laup-policies` git repository. The repository structure organizes policies by scope:

```text
laup-policies/
  org/
    deny-push-main-all-agents.cedar
    developer-daily-spend-cap-50usd.cedar
    deny-external-api-off-hours.cedar
  team/
    security-team/
      restrict-security-mcp-server.cedar
    infrastructure/
      deny-shell-exec-in-production-repos.cedar
  project/
    api-service/
      require-hitl-for-db-migrations.cedar
  schema/
    laup.cedarschema
  fixtures/
    push-to-main.json
    push-to-feature.json
    bash-in-tmp.json
```

Policy files use the `.cedar` extension. The LAUP VS Code extension provides syntax highlighting, attribute autocomplete, and schema validation as you type.

Deploying from version control uses the CI/CD pipeline, not the CLI's interactive `laup policy deploy` command:

```bash
# In your CI/CD pipeline (e.g., GitHub Actions)
laup policy validate org/*.cedar team/**/*.cedar project/**/*.cedar
laup policy deploy --scope=org --directory=org/ --from-ci
```

The `--from-ci` flag attaches the pipeline run ID to the deployment audit record, enabling traceability from a deployed policy version back to the exact CI run that deployed it.

### 10.2 Review Workflow

Policy changes at the org scope require approval from a `security-admin` before deployment. The LAUP policy review workflow integrates with pull request workflows: when a PR modifies any `.cedar` file, the LAUP GitHub App automatically runs validation and simulation, posts the simulation results as a PR comment, and requires a `security-admin` to approve the PR before the deployment job can run.

This process ensures that every org-scope policy change is reviewed with full context: the PR description explains the intent, the simulation results show the expected impact on real historical traffic, and the security-admin approval creates an auditable record of who authorized the change and when.

For team-scope policies, the required approver is a `team-lead` for the relevant team (or a `security-admin`). For project-scope policies, a `policy-author`, `team-lead`, or `security-admin` can approve.

### 10.3 Deprecating a Policy

Removing a policy is a deployment change with the same risk profile as adding one. A policy that was protecting a resource is no longer protecting it after removal; a policy that was blocking a capability is no longer blocking it. Follow this process for safe policy deprecation:

First, simulate the removal. Run a simulation that asks: what would have happened if this policy had not been present over the last 30 days? The simulation with `--policy-removed=<policy-id>` flag shows you which denied actions would have been permitted:

```bash
laup policy simulate --policy-removed=deny-push-main-all-agents --days=30
```

Review the "Would change DENY to PERMIT" list. If it is non-empty, understand why those actions were being blocked and whether it is safe for them to be permitted after the policy is removed.

Second, consider a gradual rollout. For high-impact policy removals, use the `--mode=warn` flag to deploy the removal in audit-only mode first: the policy is still evaluated, but denials are logged as warnings rather than enforced. This lets you observe the effect for a period before the full removal:

```bash
laup policy deploy deny-push-main-all-agents.cedar --mode=warn --scope=org
```

Third, after confirming the warn-mode behavior is acceptable, remove the policy:

```bash
laup policy remove deny-push-main-all-agents --scope=org \
    --reason="Policy superseded by repository-level branch protection rules"
```

Policy removal is logged in the audit stream with the reason and the identity of the user who performed the removal. The policy text is archived in the policy store's version history; it is never deleted and can be re-deployed at any time by referencing its version number.

### 10.4 Policy Conflicts

When two policies apply to the same evaluation request and produce opposite effects — one `permit` and one `forbid` — LAUP resolves the conflict using deny-overrides semantics: the `forbid` wins.

Within the same effect type (two `forbid` policies, or two `permit` policies), there is no conflict: both are simply evaluated, and the most restrictive aggregate applies. Two overlapping `forbid` policies that deny slightly different sets of requests together deny the union of those request sets. Two overlapping `permit` policies that allow slightly different sets of requests together allow the union.

Policy conflicts become a maintenance concern when the intent of two policies is contradictory but they do not conflict in Cedar's formal semantics — for example, an org-scope `permit` granting agents access to a resource, and a team-scope `forbid` revoking that access for team members. This is valid behavior (the team-scope `forbid` applies to team members; the org-scope `permit` applies to everyone), but it can be confusing to reason about during an audit.

Use `@description` annotations on every policy and maintain a policy inventory in your `laup-policies` repository's README to document the intent of each policy and how they interact. When you discover an unintended interaction through simulation or audit log review, resolve it by making the conditions more precise rather than by deleting one of the policies without understanding its full effect.

The LAUP Admin Web UI provides a Policy Conflict Analysis view that shows you, for any two policies in your active set, whether they can produce conflicting decisions for the same request and provides example requests that would be affected by each policy. Use this view when reviewing complex policy sets or when troubleshooting unexpected evaluation behavior.

---

*This document is version-controlled in the LAUP documentation repository. Proposed changes must be reviewed by at least one member of the Security Engineering team and one member of the Platform Engineering team before the status is updated from Draft to Published.*

*For policy support, contact the LAUP Platform Engineering team. For security questions about specific policy designs, contact the Security Engineering team. For emergency escalations, use the LAUP incident response channel.*
