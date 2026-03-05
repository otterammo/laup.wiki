# DOC-601: Code Quality Baseline and Challenge Register

| Field | Value |
| --- | --- |
| Document ID | DOC-601 |
| Version | 1.0.0 |
| Status | Draft |
| Date | 2026-03-05 |
| Owner | Platform Engineering |
| Audience | Maintainers, Contributors, AI Agents |
| Classification | Internal — Phase 6 Quality Standards |

---

## Table of Contents

1. [Overview](#1-overview)
1. [Audit Scope and Method](#2-audit-scope-and-method)
1. [Current State Snapshot](#3-current-state-snapshot)
1. [Challenge Questions](#4-challenge-questions)
1. [Baseline Requirements](#5-baseline-requirements)
1. [Related 6xx Documents](#6-related-6xx-documents)
1. [Changelog](#7-changelog)

---

## 1. Overview

This document records the observed quality baseline for the `laup` repository and the `laup-wiki` repository as of 2026-03-05. It also defines challenge questions that must be answered before stricter merge gates are enforced.

Goal: make quality debt explicit, measurable, and owned before the repository moves to stricter standards.

---

## 2. Audit Scope and Method

### 2.1 Repositories Reviewed

- `~/dev/laup`
- `~/dev/laup-wiki/wiki`

### 2.2 Baseline Commands Executed

- `pnpm run lint`
- `pnpm run typecheck`
- `pnpm run test:run`
- `sed -n '1,260p' .github/workflows/ci.yml`
- `sed -n '1,200p' .husky/pre-commit`
- `sed -n '1,200p' .husky/commit-msg`
- `sed -n '1,220p' vitest.config.ts`
- `ls -1 packages`

---

## 3. Current State Snapshot

| Area | Current State | Evidence | Risk |
| --- | --- | --- | --- |
| Lint gate strictness | `pnpm run lint` passes while Biome reports warnings and info diagnostics | `biome check .` reports warnings but exits successfully in lint pipeline | Noncompliant style and safety patterns can merge |
| Coverage gate | Coverage is configured in `vitest.config.ts` but not enforced in CI | CI runs `pnpm run test:run` without `--coverage` or thresholds | Test quantity can grow while confidence declines |
| CI topology | Single `quality` job for lint/build/typecheck/test | `.github/workflows/ci.yml` | Limited signal partitioning and weak failure triage |
| Security and workflow scanning | No dedicated CI steps for secrets, dependency vulnerabilities, workflow linting, or shell script linting | Workflow inventory in `.github/workflows` and `package.json` scripts | Security and automation defects can bypass merge checks |
| Local guardrails | Pre-commit runs only `lint-staged`; no pre-push gate | `.husky/pre-commit` | Developers can push code that fails full checks |
| Commit quality controls | Conventional commit regex exists, but scope allowlist is not enforced | `.husky/commit-msg` | Low metadata quality in commit history and release notes |
| Test reliability | One skipped test and environment-sensitive failures observed | `it.skip` in `db-migrations.test.ts`; local `pnpm run test:run` failures in `api-server.test.ts` and `hierarchy.test.ts` | CI/local mismatch and brittle quality signals |
| Review ownership boundaries | No `CODEOWNERS` file | `.github` contents | Critical areas may merge without required reviewer expertise |
| Documentation fidelity | Wiki dev setup (`DOC-301`) references packages and toolchain not present in current repo layout | `DOC-301` vs `ls -1 packages` | AI and human contributors can follow incorrect instructions |

---

## 4. Challenge Questions

These questions are intentionally strict. Each must have an explicit answer, owner, and due date.

1. Why does `pnpm run lint` allow warning-level diagnostics to pass when the project states strict standards?
1. Which exact checks are required status checks in branch protection, and are they aligned with the quality policy?
1. What minimum coverage standard is acceptable by package and by changed lines?
1. Which tests are allowed to be skipped, and what is the expiration policy for each skip?
1. Which tests are allowed to bind network ports, and how is sandbox compatibility guaranteed?
1. What is the source of truth for contributor workflow: `CONTRIBUTING.md`, `AGENTS.md`, or wiki docs, and how is drift prevented?
1. What is the expected time-to-fix for lint violations introduced by autofix-resistant rules?
1. Which security scanners are mandatory for merge, and which are advisory only?
1. Which files require mandatory owner review before merge?
1. How are temporary lint/coverage exemptions requested, approved, and automatically expired?
1. Which CI checks must run on every PR versus nightly schedules?
1. How will AI-generated changes be held to the same merge standards as human-authored code?

---

## 5. Baseline Requirements

### QBASE-001: Maintain a Versioned Quality Baseline

**Classification:** MUST

A machine-readable baseline snapshot (`quality-baseline.json`) must be generated at least once per sprint and committed to the main branch.

**Acceptance Criteria:**

- Includes counts for lint diagnostics by severity, skipped tests, flaky tests, and coverage by package.
- Includes the commit SHA and generation timestamp.
- Is produced by a deterministic script (`pnpm run quality:baseline`).

### QBASE-002: Track Ownership for Every Open Quality Gap

**Classification:** MUST

Each open gap from Section 3 must be tracked with an owner and target date in a quality backlog.

**Acceptance Criteria:**

- No gap entry exists without `owner`, `target_date`, and `status`.
- Backlog is linked from this document and updated weekly.
- Closed gaps reference the PR that implemented the fix.

### QBASE-003: Resolve Challenge Questions Before Hard-Gate Rollout

**Classification:** MUST

All Section 4 challenge questions must be answered before enabling org-wide hard-fail quality gates.

**Acceptance Criteria:**

- Answers are documented in the quality backlog with approver sign-off.
- Unanswered questions block progression to Phase 3 in [DOC-630](DOC-630-noncompliant-code-migration-plan.md).

---

## 6. Related 6xx Documents

- [DOC-610: Local Developer Guardrail Requirements](DOC-610-local-developer-guardrail-requirements.md)
- [DOC-620: CI Merge Gate Requirements](DOC-620-ci-merge-gate-requirements.md)
- [DOC-630: Noncompliant Code Migration Plan](DOC-630-noncompliant-code-migration-plan.md)

---

## 7. Changelog

- 2026-03-05: Initial baseline, challenge register, and requirement set.
