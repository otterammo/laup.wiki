# DOC-610: Local Developer Guardrail Requirements

| Field | Value |
| --- | --- |
| Document ID | DOC-610 |
| Version | 1.0.0 |
| Status | Draft |
| Date | 2026-03-05 |
| Owner | Platform Engineering |
| Audience | Contributors, Maintainers, AI Agents |
| Classification | Internal — Phase 6 Quality Standards |

---

## Table of Contents

1. [Overview](#1-overview)
1. [Design Principles](#2-design-principles)
1. [Requirements](#3-requirements)
1. [Non-Goals](#4-non-goals)
1. [Changelog](#5-changelog)

---

## 1. Overview

This document defines local workstation guardrails that prevent low-quality changes from reaching pull requests. These controls must work for both human developers and AI agents.

Local guardrails are the first quality boundary. CI should confirm them, not replace them.

---

## 2. Design Principles

1. Fast feedback on changed scope first, full validation before push.
1. Same standards for human and AI-authored changes.
1. Deterministic commands that can run in any developer environment.
1. No silent bypass paths.

---

## 3. Requirements

### LGR-001: Unified Local Verification Command

**Classification:** MUST

The repository must provide a single command (`pnpm run verify:local`) that runs all required local quality checks in a deterministic order.

**Acceptance Criteria:**

- Command exists at workspace root.
- Command runs lint, typecheck, and tests for changed scope.
- Command exits non-zero on any failed check.

### LGR-002: Pre-Push Quality Gate

**Classification:** MUST

A `pre-push` hook must run `pnpm run verify:local` (or equivalent changed-scope verification) before allowing pushes.

**Acceptance Criteria:**

- `.husky/pre-push` exists and is versioned.
- Push is blocked when verification fails.
- Hook includes fallback to full-repo checks when changed-scope detection fails.

### LGR-003: Staged-File Lint Must Treat Warnings as Blocking

**Classification:** MUST

Staged-file linting must fail on warning-level diagnostics for rules designated as strict.

**Acceptance Criteria:**

- Biome staged checks run with warning escalation for strict rule groups.
- New warning-level diagnostics in staged files block commit.
- Existing backlog warnings outside staged files do not block commit during migration phases.

### LGR-004: Skip/Only Test Guard

**Classification:** MUST

Local checks must block new `it.skip`, `describe.skip`, and `.only` markers in changed test files unless explicitly allowlisted with expiration.

**Acceptance Criteria:**

- A validation script detects skip/only markers in staged diffs.
- Allowlist entries require issue ID and expiry date.
- Expired allowlist entries fail verification.

### LGR-005: Conventional Commit Scope Allowlist

**Classification:** SHOULD

`commit-msg` validation should enforce a scope allowlist aligned to the package map in `AGENTS.md`.

**Acceptance Criteria:**

- Scopes outside approved values fail commit validation.
- Scope list is centralized in one config source.
- Documentation describes how to add a new scope.

### LGR-006: Local Documentation Drift Check

**Classification:** SHOULD

Local verification should include a drift check for critical contributor docs (`README.md`, `CONTRIBUTING.md`, `AGENTS.md`, selected wiki pages).

**Acceptance Criteria:**

- Drift check command exists (`pnpm run docs:drift`).
- Command validates package map and core commands against current repo state.
- Drift findings are machine-readable and actionable.

### LGR-007: Reproducible Toolchain Contract

**Classification:** MUST

Local guardrails must run against declared toolchain versions and fail fast on unsupported versions.

**Acceptance Criteria:**

- Verification checks Node and pnpm versions before other steps.
- Error output includes required versions and detected values.
- Version contract is defined in one authoritative file.

### LGR-008: Guardrail Bypass Auditability

**Classification:** MAY

If local hooks are bypassed, the bypass action should be explicitly logged in commit metadata or PR metadata.

**Acceptance Criteria:**

- Bypass mechanism records actor, timestamp, and reason.
- CI exposes bypass records in job output for reviewer visibility.

---

## 4. Non-Goals

- Replacing CI merge gates with local checks.
- Mandating long-running full-repo checks on every save or commit.
- Requiring internet access for baseline local verification.

---

## 5. Changelog

- 2026-03-05: Initial local guardrail requirements.
