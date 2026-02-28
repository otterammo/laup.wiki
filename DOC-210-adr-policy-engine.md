# DOC-210 — ADR: Policy Engine Selection

**Status:** Proposed
**Date:** 2026-02-25
**Authors:** LAUP Platform Architecture Team
**References:** DOC-205, DOC-305, DOC-501

---

## Table of Contents

1. [Context](#1-context)
2. [Decision Drivers](#2-decision-drivers)
3. [Options Considered](#3-options-considered)
   - [Option A: OPA / Rego](#option-a-opa--rego-open-policy-agent)
   - [Option B: Cedar](#option-b-cedar-amazon)
   - [Option C: Custom DSL](#option-c-custom-dsl)
4. [Side-by-Side Policy Comparison](#4-side-by-side-policy-comparison)
5. [Decision](#5-decision)
6. [Consequences](#6-consequences)
7. [Implementation Notes](#7-implementation-notes)
8. [Open Questions](#8-open-questions)

---

## 1. Context

### 1.1 Why This Decision Is Necessary

LAUP (LLM Agent Unification Provider) must intercept and evaluate every tool action executed by any managed agent before that action is allowed to proceed. This is a blocking, synchronous call on the critical path: an agent requests permission to run a shell command, push to a Git branch, call an external API, or write to a file; the platform evaluates the request against the active policy set; the action either proceeds or is denied and logged.

As documented in the ecosystem analysis (see `llm-agent-ecosystem.md` §5 and §6), the nine major coding agent tools analyzed for LAUP exhibit a wide range of safety postures — from essentially no controls (Cursor, Windsurf, Gemini CLI) to hook-based veto systems (Claude Code) to full human-in-the-loop gates (Devin). LAUP's core value proposition for security-conscious organizations is that it provides a **unified, consistent permission enforcement layer below all tools**. The policy engine is the beating heart of that layer.

### 1.2 The LAUP Entity Model

LAUP's permission model centers on five entity classes:

| Entity Class | Examples |
|---|---|
| **Principal** | `Developer`, `Team`, `Org` |
| **Tool Identity** | `Agent` (e.g., claude-code, cursor, aider), `McpServer` |
| **Resource** | `FileResource`, `BranchResource`, `McpServerResource` |
| **Action** | `shell_execute`, `git_push`, `file_write`, `api_call`, `mcp_invoke` |
| **Context** | Time of day, environment (dev/staging/prod), session metadata |

A policy expression in LAUP must reason across all five dimensions simultaneously. For example: "A developer who is a member of the `contractors` team may not execute shell commands that match the pattern `rm -rf *` on any resource in the `production` environment, regardless of which agent tool they are using."

### 1.3 Hard Requirements

The following requirements are non-negotiable. Any option that cannot satisfy them is eliminated:

| Requirement | Threshold |
|---|---|
| **Evaluation latency** | p99 < 10 ms (inline, blocking path) |
| **Auditability** | Every evaluation must produce a structured log record naming the policy rules that were applied |
| **Policy-as-code** | Policies must be storable in version control and deployable via CI/CD |
| **Emergency propagation** | New or updated policies must reach all active tool processes within 30 seconds |
| **Expressiveness** | The policy language must be writable by security engineers, not only software engineers |
| **Open source license** | Must be compatible with LAUP's Apache 2.0 / MIT stack |

---

## 2. Decision Drivers

The following factors were weighted when evaluating the three options. They are listed roughly in priority order.

1. **Evaluation performance** — The 10 ms p99 ceiling is a hard constraint. It is the dominant selection criterion. Any option that requires a network round-trip (sidecar, remote server) must demonstrate that the round-trip can be reliably completed in budget.

2. **Fit with the LAUP entity/action/resource model** — The policy language must have first-class constructs for principals, actions, resources, and context. A language that requires these to be modeled as workarounds incurs ongoing cognitive overhead for policy authors.

3. **Learning curve for security team authors** — Policy authors at LAUP's target enterprise customers are security engineers with backgrounds in IAM, firewall rules, and access control lists. They are not expected to have a background in logic programming or formal methods. A language that resembles SQL-style conditional logic or declarative access control rules is strongly preferred over a Datalog-style or general-purpose scripting language.

4. **Ecosystem maturity and third-party tooling** — A mature ecosystem implies available IDE plugins, linters, test frameworks, and community examples. This lowers the cost of building and validating policies.

5. **In-process vs. out-of-process trade-offs** — An in-process evaluator (linked library or WASM module) eliminates network latency and simplifies deployment topology. An out-of-process evaluator (sidecar or remote server) is more operationally flexible but adds latency and a failure mode.

6. **Open source license compatibility** — LAUP ships as Apache 2.0. The policy engine must be compatible (Apache 2.0, MIT, BSD, or similar permissive license).

7. **Integration with LAUP's existing tech stack** — LAUP's policy engine service is written in Rust (core evaluation path) with a Go-based control plane and a TypeScript-based UI. The engine must have usable bindings for at least Rust and one of Go or TypeScript.

---

## 3. Options Considered

### Option A: OPA / Rego (Open Policy Agent)

#### Overview

Open Policy Agent (OPA) is a CNCF graduated project that provides a general-purpose policy engine and its associated language, Rego. OPA is the dominant policy engine in the cloud-native ecosystem, with wide adoption in Kubernetes admission control, service mesh authorization, and API gateways.

#### Language Characteristics

Rego is a declarative, logic-programming language derived from Datalog. Policies are written as rule sets that derive boolean decisions or structured data from input documents. Evaluation is purely functional and side-effect free.

**Strengths:**

- Highly expressive; can model arbitrarily complex authorization logic
- Rich standard library for string manipulation, JSON parsing, time, and cryptography
- Strong separation of policy from data (policy documents vs. data documents)
- First-class support for partial evaluation — pre-compiling queries against known inputs for performance

**Weaknesses:**

- The logic-programming paradigm (bottom-up inference, unification, negation-as-failure) is deeply unfamiliar to security engineers with IAM or firewall backgrounds
- Writing correct Rego for nuanced deny semantics requires understanding how Rego's open-world assumption interacts with `allow`/`deny` rule sets
- Tooling (OPA Playground, `opa check`, VS Code extension) is good but not excellent; the error messages for invalid Rego can be cryptic

#### Performance

| Deployment Mode | Typical Latency |
|---|---|
| OPA as a network sidecar (HTTP/gRPC) | 1–5 ms network + evaluation |
| OPA as a sidecar on loopback | 0.5–2 ms |
| OPA compiled to WebAssembly, evaluated in-process | 0.5–2 ms (no network hop) |
| OPA's Go library, in-process | < 1 ms for simple policies |

OPA's Wasm compilation path (`opa build -t wasm`) allows the Rego policy bundle to be compiled offline and evaluated in-process in any Wasm runtime. This is the deployment model that can reliably meet the 10 ms p99 requirement. However, the Wasm path has limitations: not all OPA built-in functions are available in Wasm, and bundle reloading requires re-initialization of the Wasm module.

#### Integration

- **Go SDK:** Excellent. OPA is written in Go; embedding the `rego` package is idiomatic and well-documented.
- **Rust:** Via the Wasm path using `wasmtime` or `wasmer`. Functional but adds build complexity.
- **TypeScript / Node:** Via `@open-policy-agent/opa-wasm`. Mature, used in production.

#### Audit

OPA's decision logging system captures the full evaluation trace including the query input, the policy bundle version, the matched rules, and the decision outcome. Decision logs can be streamed to a remote endpoint or written to a file. This satisfies LAUP's auditability requirement natively.

#### License

Apache 2.0. Compatible with LAUP's stack.

#### Example Rego Policy: Deny Push to Main Branch

```rego
package laup.git

import rego.v1

# Default: deny unless explicitly allowed
default allow := false

# Allow push if none of the deny conditions are met
allow if {
    not deny_push_to_protected_branch
    not deny_contractor_write
}

# Deny push to the main branch for all principals
deny_push_to_protected_branch if {
    input.action == "git::push"
    input.resource.branch == "main"
}

# Deny push to any protected branch for contractors
deny_contractor_write if {
    input.action == "git::push"
    input.resource.branch in protected_branches
    "contractors" in input.principal.teams
}

protected_branches := {"main", "release", "hotfix"}

# Audit annotation: emit which rule fired
deny_reason := reason if {
    deny_push_to_protected_branch
    reason := sprintf(
        "push to protected branch '%s' is denied for all principals",
        [input.resource.branch]
    )
} else := reason if {
    deny_contractor_write
    reason := sprintf(
        "push to protected branch '%s' is denied for contractor team members",
        [input.resource.branch]
    )
}
```

**Observations on this policy:**

- The `not deny_*` pattern for combining allow/deny is a common Rego idiom, but it is non-obvious to authors unfamiliar with Rego's open-world semantics.
- The `else` chaining on `deny_reason` is valid Rego but requires familiarity with partial rule definitions.
- A security engineer reviewing this policy for the first time would likely need guidance on why `default allow := false` is necessary and what happens if no `allow` rule fires.

---

### Option B: Cedar (Amazon)

#### Overview

Cedar is an authorization policy language and evaluation engine open-sourced by Amazon in 2023. It was originally developed for Amazon Verified Permissions and the AWS IAM Identity Center. Cedar is designed specifically for application-level, action-gating authorization — the exact use case LAUP requires. Cedar is not a general-purpose policy language; it deliberately constrains the language to authorization decisions in order to guarantee certain formal properties (decidability, tractability).

#### Language Characteristics

Cedar policies follow a subject-action-resource triple model with attribute-based conditions. A Cedar policy reads as: "permit (or forbid) `<principal>` to perform `<action>` on `<resource>` when `<conditions>`." This maps directly and unambiguously to LAUP's entity model.

**Strengths:**

- The entity/action/resource triple is a first-class language construct, not a convention imposed on a general-purpose language
- Policy syntax resembles SQL WHERE clauses and IAM policy JSON — familiar to security engineers
- Cedar's type system enforces that entity attributes, action namespaces, and resource types are consistent with a declared schema at policy analysis time, catching errors before deployment
- The Cedar formal model provides correctness guarantees: policies are decidable, evaluation always terminates, and the language has no side effects
- The Rust implementation is the reference evaluator; sub-millisecond evaluation is typical for realistic policy sets

**Weaknesses:**

- Cedar's ecosystem is significantly smaller than OPA's; community examples, blog posts, and third-party tooling are fewer
- Cedar was designed with AWS's entity model in mind; adapting it to LAUP's entity types requires defining a custom Cedar schema, which is straightforward but is work that must be done and maintained
- The project is primarily Amazon-backed; the risk of strategic direction shifts is real (mitigated by Apache 2.0 license)
- Cedar's deliberate language constraints (no user-defined functions, no recursion, no Turing-completeness) are a strength for correctness but can feel limiting for authors who want to express complex logic; workarounds require splitting logic across multiple policies or entity attributes

#### Performance

Cedar's Rust evaluator is the reference implementation. Benchmarks from Amazon's published evaluations and independent testing show:

| Scenario | Typical Latency |
|---|---|
| Single policy, simple conditions | < 0.1 ms |
| 50-policy set, attribute-based conditions | 0.2–0.5 ms |
| 200-policy set, group membership lookups | 0.5–1.5 ms |
| In-process via Rust FFI | < 1 ms across all realistic scenarios |
| In-process via WASM | 0.5–2 ms |

Cedar's Rust library can be called directly from LAUP's Rust-based policy engine service via `cedar-policy` (crates.io). No network hop is required. The 10 ms p99 requirement is met with approximately one order of magnitude of headroom even for large policy sets.

#### Integration

- **Rust:** Native; the `cedar-policy` crate is the reference implementation.
- **Go:** Via the `cedar-go` library (community-maintained, active as of Q1 2026).
- **TypeScript / Node:** Via `@cedar-policy/cedar-wasm` (official AWS package; Wasm build of the Rust evaluator).
- **Python:** `cedar-python` (community; less mature).

#### Audit

Cedar's evaluation API returns a structured `Decision` object that includes the list of policy IDs that contributed to the decision (satisfying permits) and, on deny, the list of forbid policies that fired. LAUP can log this `Decision` object directly to the audit log with the full entity context, satisfying the auditability requirement. Because Cedar policy IDs are stable identifiers (set by the policy author), audit records can be correlated to specific policy versions in version control.

#### License

Apache 2.0. Compatible with LAUP's stack.

#### Example Cedar Policy: Deny Push to Main Branch

```cedar
// Entity schema (defined separately in schema.cedarschema):
//   entity Developer in [Team, Org];
//   entity BranchResource { branch: String, repo: String, environment: String };
//   action push appliesTo {
//     principal: [Developer],
//     resource: [BranchResource]
//   };

// Policy 1: Forbid all principals from pushing to the main branch
@id("deny-push-to-main")
@description("No principal may push directly to the main branch.")
forbid (
    principal,
    action == laup::Action::"push",
    resource
)
when {
    resource.branch == "main"
};

// Policy 2: Forbid contractor team members from pushing to any protected branch
@id("deny-contractors-push-protected")
@description("Contractors may not push to any protected branch.")
forbid (
    principal in laup::Team::"contractors",
    action == laup::Action::"push",
    resource
)
when {
    resource.branch in
        ["main", "release", "hotfix"]
};
```

**Observations on this policy:**

- The `forbid ... when { ... }` structure reads as a natural English sentence to security engineers.
- The `@id` and `@description` annotations are first-class Cedar metadata, queryable at runtime and loggable directly in the audit record.
- The schema definition (shown as a comment above) is evaluated at policy analysis time — attempting to reference `resource.nonExistentAttribute` would be caught as a type error before the policy is deployed.
- There is no ambiguity about what `principal in laup::Team::"contractors"` means; Cedar's entity hierarchy makes group membership a first-class concept.

---

### Option C: Custom DSL

#### Overview

LAUP designs and implements a proprietary policy language tailored specifically to its entity model, action namespace, and UI requirements.

#### Rationale for Considering It

A custom DSL offers a theoretically perfect fit: the language can use LAUP's own entity type names as keywords, the syntax can be optimized for a point-and-click policy builder UI, and there is no mismatch between the language's conceptual model and LAUP's internal data structures.

#### Strengths

- Perfect semantic alignment with LAUP's entity model; no impedance mismatch
- A custom AST is easier to integrate with a visual policy builder (drag-and-drop policy UI)
- Full control over syntax, error messages, and IDE tooling
- No dependency on an external project's roadmap or governance

#### Weaknesses

- **Development cost is substantial:** Designing a correct, secure, and expressive policy language requires expertise in formal language design, parsing theory, and authorization semantics. The implementation includes: lexer, parser, AST, type checker, evaluator, serializer, test framework, and documentation. Conservatively, this is 6–12 months of senior engineering work before reaching a production-quality baseline.
- **No existing ecosystem:** Security teams cannot search for examples, attend community conferences, or hire engineers with pre-existing knowledge of the language. Every author must learn a proprietary language from LAUP's own documentation alone.
- **No external security audit coverage:** Vulnerabilities in well-known policy engines (OPA, Cedar) are found and disclosed by large communities. A custom DSL has no such coverage; security bugs in the evaluator are discovered only by LAUP's team or by adversaries.
- **Maintenance burden is permanent:** Every language feature, every bug fix, every performance optimization is LAUP's sole responsibility in perpetuity.
- **Risk of subtle correctness bugs:** Authorization logic is security-critical; an evaluation bug in a custom engine could silently allow denied actions or deny allowed ones. Cedar's formally verified core and OPA's extensive test suite represent years of hardening that cannot be replicated quickly.

#### Example Custom DSL Policy: Deny Push to Main Branch

```text
# LAUP Policy Language (hypothetical)
# Version: 1.0

policy "deny-push-to-main" {
  description: "No developer may push directly to the main branch."

  match {
    action   is laup:git:push
    resource is BranchResource where branch == "main"
  }

  effect: deny
  audit_tag: "protected-branch-enforcement"
}

policy "deny-contractors-push-protected" {
  description: "Contractor team members may not push to protected branches."

  match {
    principal is Developer where teams contains "contractors"
    action    is laup:git:push
    resource  is BranchResource where branch in ["main", "release", "hotfix"]
  }

  effect: deny
  audit_tag: "contractor-branch-restriction"
}
```

**Observations on this policy:**

- The syntax is intuitive and readable, but this is a design sketch, not an implemented language.
- Every construct shown here — `is`, `where`, `contains`, `in`, `effect`, `audit_tag` — requires a designed and implemented semantics.
- The primary concern is not the syntax design; it is the engineering cost of building a correct, secure, and maintainable evaluator for this syntax.

---

## 4. Side-by-Side Policy Comparison

The same authorization scenario is expressed in all three options below for direct comparison. The scenario: deny any developer in the `contractors` team from pushing to the `main` branch, in any repository, regardless of which agent tool they are using.

### Rego (OPA)

```rego
package laup.git

import rego.v1

default allow := false

allow if {
    not deny_contractor_push_to_main
}

deny_contractor_push_to_main if {
    input.action == "laup::git::push"
    input.resource.branch == "main"
    "contractors" in input.principal.teams
}

deny_reason := msg if {
    deny_contractor_push_to_main
    msg := sprintf(
        "principal '%s' is a member of the contractors team and may not push to main",
        [input.principal.id]
    )
}
```

### Cedar

```cedar
@id("deny-contractor-push-to-main")
@description("Contractor team members may not push to the main branch.")
forbid (
    principal in laup::Team::"contractors",
    action == laup::Action::"git::push",
    resource
)
when {
    resource.branch == "main"
};
```

### Custom DSL (Hypothetical)

```text
policy "deny-contractor-push-to-main" {
  description: "Contractor team members may not push to the main branch."

  match {
    principal is Developer where teams contains "contractors"
    action    is laup:git:push
    resource  is BranchResource where branch == "main"
  }

  effect: deny
}
```

### Comparison Summary

| Dimension | OPA / Rego | Cedar | Custom DSL |
|---|---|---|---|
| **Lines for this policy** | 17 | 9 | 10 |
| **Conceptual model fit** | Moderate (general-purpose; principal/resource modeled via convention) | Excellent (entity/action/resource is a first-class language primitive) | Excellent (by design) |
| **Readability for security engineers** | Low–Moderate (logic programming paradigm) | High (declarative, SQL-like conditions) | High (by design) |
| **Static type checking** | No (Rego is dynamically typed; OPA Rego v1 adds some checks) | Yes (Cedar schema enforces entity/attribute types at analysis time) | Depends on implementation |
| **Evaluation latency** | 0.5–2 ms (Wasm/in-process) | < 1 ms (Rust, in-process) | Depends on implementation |
| **Ecosystem maturity** | Excellent (CNCF graduated, 2016) | Early (open-sourced 2023) | None |
| **Audit support** | Native decision log | Native policy ID list in decision | Must implement |
| **Build cost** | Low (existing tool) | Low (existing tool) | Very High |
| **Ongoing maintenance** | None (LAUP) | Minimal (LAUP ships schema and starter policies) | Very High (LAUP owns entire language) |

---

## 5. Decision

**LAUP will adopt Cedar as its policy evaluation engine, augmented by a LAUP-authored policy schema layer.**

### Rationale

**Performance headroom is decisive.** Cedar's Rust evaluator, called in-process via the `cedar-policy` crate from LAUP's Rust policy engine service, delivers sub-millisecond evaluation for realistic LAUP policy sets. The 10 ms p99 requirement is met with roughly one order of magnitude of headroom. OPA's Wasm path can also meet the requirement, but with less headroom and additional build-time complexity.

**The entity/action/resource model eliminates impedance mismatch.** Cedar was designed to express exactly the kind of policies LAUP requires: "principal X may (or may not) perform action Y on resource Z under conditions W." LAUP's entity model — developers, teams, orgs, tool identities, resources, actions — maps directly onto Cedar's type system with no forced abstraction or convention layering. With OPA, this model must be expressed as a convention in the input document structure; Cedar makes it a language-level guarantee validated by the schema.

**Cedar's policy syntax is more accessible to security teams.** The `permit / forbid ( principal, action, resource ) when { conditions }` structure reads as an English sentence to engineers familiar with IAM policies, firewall rules, or SQL. The Rego policy for the same scenario requires understanding default rules, negation-as-failure, and the open-world assumption — concepts that require dedicated training.

**Static type checking via Cedar schema reduces deployment risk.** Cedar's schema validator checks that every policy references valid entity types, attribute names, and action namespaces before the policy is deployed. This catches a class of bugs (typos in attribute names, mismatched action identifiers) at policy analysis time rather than at runtime. This is operationally valuable for LAUP's CI/CD deployment pipeline.

**The AWS backing concern is mitigated.** Cedar is licensed Apache 2.0. The `cedar-policy` Rust crate is the reference implementation and is maintained on GitHub under the `cedar-policy` organization. If Amazon were to deprioritize Cedar, LAUP could fork the crate at its last stable version and maintain it independently. This is a realistic option given Cedar's relative simplicity (the core evaluator is approximately 15,000 lines of Rust) and LAUP's existing Rust expertise.

**The custom DSL option is rejected** due to the substantial development and maintenance cost, the absence of any ecosystem benefit, and the security risk inherent in owning a custom authorization evaluator without community audit coverage.

**OPA is not selected** primarily due to the Rego language's steep learning curve for security team policy authors, and secondarily because Cedar's performance and entity model fit are strictly superior for this use case. OPA remains a strong option for LAUP's Kubernetes-layer controls (admission webhooks, network policy validation), where OPA's ecosystem maturity and existing integrations are directly valuable; this ADR addresses only the inline tool-action policy evaluation path.

---

## 6. Consequences

### 6.1 Positive Consequences

- **Performance:** In-process Cedar evaluation via the `cedar-policy` Rust crate satisfies the 10 ms p99 requirement with substantial headroom, supporting future policy complexity growth without requiring a re-architecture.
- **Correctness:** Cedar's schema validation and formally verified evaluation model provide a strong correctness baseline. The deliberate language constraints (no recursion, no user-defined functions, decidable termination) eliminate entire classes of policy bugs.
- **Security team autonomy:** The Cedar policy syntax is learnable by security engineers without deep software engineering background. LAUP's starter policy library (see §7.5) will further reduce time-to-first-policy.
- **Audit completeness:** Cedar's decision object natively reports which `forbid` policies fired for a deny decision and which `permit` policies were satisfied. This is logged directly as structured audit data with no additional instrumentation.
- **Policy-as-code readiness:** Cedar policies are plain text files (`.cedar`) and schema files (`.cedarschema`). They can be committed to version control, reviewed in pull requests, linted in CI, and deployed via the same GitOps pipeline as LAUP's other configuration.
- **Emergency propagation:** LAUP's policy distribution system (Cedar policy bundles pushed to a distributed cache layer) can satisfy the 30-second propagation requirement because Cedar policies are compact text files; a 200-policy set compiles to well under 100 KB.

### 6.2 Negative Consequences and Mitigations

| Consequence | Mitigation |
|---|---|
| Cedar ecosystem is smaller than OPA's; fewer community examples and third-party integrations | LAUP must build and publish its own Cedar policy library, starter examples, and integration guides. Plan for 2 engineer-weeks of initial tooling investment. |
| No Cedar VS Code extension with LAUP schema awareness out of the box | LAUP develops a VS Code extension for Cedar with LAUP schema integration (syntax highlighting, attribute autocomplete, schema validation). The Cedar Language Server Protocol server (available from the Cedar project) provides the foundation. |
| Policy authors need Cedar training | LAUP produces a Cedar policy authoring guide tailored to the LAUP entity model and delivers Cedar workshops as part of enterprise customer onboarding. |
| `cedar-go` (Go control plane integration) is community-maintained, not official | LAUP monitors `cedar-go` activity; if maintenance lapses, evaluate contributing to it directly or replacing with Go → Rust FFI calls to the canonical evaluator. |
| Cedar's language constraints (no user-defined functions) may feel limiting for complex policy logic | Complex logic that cannot be expressed in a single Cedar condition should be split across multiple policies or pre-computed into entity attributes at entity-loading time. This is Cedar's intended pattern and is documented in the starter library. |

---

## 7. Implementation Notes

### 7.1 Deployment Architecture

Cedar is integrated into LAUP's Policy Engine Service (PES) as a linked Rust library. The evaluation call path is:

```text
Agent Tool Process
    |
    | gRPC (laup.PolicyEvaluationRequest)
    v
Policy Engine Service (Rust)
    |
    | in-process function call
    v
cedar-policy crate (Rust)
    |
    | returns cedar::Decision { effect, reasons, errors }
    v
Policy Engine Service
    |
    | structured audit log entry (JSON)
    | evaluation response (allow / deny + reason IDs)
    v
Agent Tool Process
```

The gRPC hop between the agent tool process and the PES is expected to contribute 0.5–2 ms on loopback (localhost) or within a Kubernetes pod group. Combined with Cedar's < 1 ms evaluation time, the end-to-end p99 target of < 10 ms is achievable with substantial margin.

### 7.2 Entity Schema

The LAUP Cedar entity schema defines the following entity types:

```cedarschema
namespace laup {

  // Principals
  entity Developer = {
    email: String,
    teams: Set<Team>,
    org: Org,
    role: String,                    // "employee" | "contractor" | "admin"
  };

  entity Team = {
    name: String,
    org: Org,
  };

  entity Org = {
    name: String,
    plan: String,                    // "starter" | "business" | "enterprise"
  };

  // Tool Identities
  entity Agent = {
    tool_name: String,               // "claude-code" | "cursor" | "aider" | ...
    version: String,
    operator: Developer,
  };

  entity McpServer = {
    server_id: String,
    display_name: String,
    operator: Org,
  };

  // Resources
  entity FileResource = {
    path: String,
    repo: String,
    environment: String,             // "dev" | "staging" | "production"
  };

  entity BranchResource = {
    branch: String,
    repo: String,
    environment: String,
  };

  entity McpServerResource = {
    server_id: String,
    tool_path: String,
  };

  entity ShellCommandResource = {
    command: String,
    working_directory: String,
    environment: String,
  };

  // Actions
  action read
    appliesTo {
      principal: [Developer, Agent],
      resource:  [FileResource, BranchResource, McpServerResource],
    };

  action write
    appliesTo {
      principal: [Developer, Agent],
      resource:  [FileResource],
    };

  action execute
    appliesTo {
      principal: [Developer, Agent],
      resource:  [ShellCommandResource],
    };

  action push
    appliesTo {
      principal: [Developer, Agent],
      resource:  [BranchResource],
    };

  action delete
    appliesTo {
      principal: [Developer, Agent],
      resource:  [FileResource, BranchResource],
    };

  action call_api
    appliesTo {
      principal: [Developer, Agent],
      resource:  [McpServerResource],
    };

}
```

### 7.3 Action Namespace

LAUP's Cedar action namespace follows the pattern `laup::Action::"<action>"`. The canonical action identifiers are:

| Action Identifier | Description |
|---|---|
| `laup::Action::"read"` | Read a file, branch ref, or MCP resource |
| `laup::Action::"write"` | Write or modify a file |
| `laup::Action::"execute"` | Execute a shell command |
| `laup::Action::"push"` | Push commits to a Git branch |
| `laup::Action::"delete"` | Delete a file or branch |
| `laup::Action::"call_api"` | Invoke a tool on an MCP server |

### 7.4 Policy Distribution and Hot Reload

Cedar policy bundles are distributed to PES instances via LAUP's Policy Distribution Service (PDS):

1. Policy authors commit `.cedar` files to the `laup-policies` repository.
2. CI validates policies against the LAUP Cedar schema using `cedar validate`.
3. On merge to `main`, the PDS compiles the policy set into a signed bundle.
4. PES instances subscribe to the PDS via a streaming gRPC endpoint and receive bundle updates within seconds of publication.
5. PES performs a hot swap of the in-memory policy set using Cedar's `PolicySet` API; no process restart is required.
6. The PDS measures time-from-commit-merge to time-of-last-PES-acknowledgement; the SLO is 30 seconds for propagation to 99% of active PES instances.

### 7.5 Starter Policy Library

LAUP ships 10 starter Cedar policies covering the most common use cases at launch:

| Policy ID | Description |
|---|---|
| `laup-starter-001` | Deny push to `main` for all principals |
| `laup-starter-002` | Deny push to any protected branch for contractors |
| `laup-starter-003` | Deny `rm -rf` and other destructive shell commands in production environments |
| `laup-starter-004` | Deny file writes to `/etc`, `/usr`, `/bin`, and other system directories |
| `laup-starter-005` | Deny API calls to MCP servers not explicitly allowlisted for the agent |
| `laup-starter-006` | Restrict all actions to business hours (09:00–18:00 local org time) for contractor principals |
| `laup-starter-007` | Deny deletion of any file or branch in the production environment |
| `laup-starter-008` | Require explicit `allow` for any action taken by an agent tool operating in autonomous (non-interactive) mode |
| `laup-starter-009` | Deny git operations to repositories not registered in the LAUP workspace |
| `laup-starter-010` | Deny shell command execution that contains credential patterns (tokens, API keys, passwords) in command arguments |

### 7.6 Tooling Investments Required

| Tooling Item | Effort Estimate | Owner |
|---|---|---|
| VS Code extension for Cedar with LAUP schema | 2–3 engineer-weeks | Platform Engineering |
| Cedar policy linter CI action | 1 engineer-week | Platform Engineering |
| Cedar policy test framework (unit tests for policies) | 1–2 engineer-weeks | Platform Engineering |
| `laup-policies` repository structure and GitOps pipeline | 1 engineer-week | DevOps |
| Cedar policy authoring guide (LAUP entity model) | 1 engineer-week | Technical Writing |
| Customer onboarding Cedar workshop | 3–5 days prep | Solutions Engineering |

---

## 8. Open Questions

| # | Question | Owner | Target Resolution |
|---|---|---|---|
| 1 | Should LAUP contribute to `cedar-go` to reduce community-maintenance risk, or build a Go → Rust FFI bridge for the control plane? | Platform Architecture | Phase 2, Sprint 3 |
| 2 | Can Cedar's entity hierarchy (Developer in Team in Org) support deep nesting required for enterprise customers with complex org structures (business units, cost centers)? Requires Cedar prototype. | Policy Engine Team | Phase 2, Sprint 2 |
| 3 | Does the Cedar policy schema need to be versioned independently from the LAUP application schema, or can they share a single version? | Platform Architecture | Phase 2, Sprint 1 |
| 4 | What is the maximum realistic policy set size for an enterprise LAUP customer, and what are Cedar's evaluation latency characteristics at that scale? Requires benchmark. | Performance Engineering | Phase 2, Sprint 4 |
| 5 | Should OPA be retained for Kubernetes admission webhook use cases within LAUP's own infrastructure, operating alongside Cedar for tool-action evaluation? | Platform Architecture | Phase 2, Sprint 1 |

---

*This document is version-controlled in the LAUP architecture repository. Proposed changes must be reviewed by at least two members of the Platform Architecture team and one representative of the Security Engineering team before the status is updated from Proposed to Accepted.*
