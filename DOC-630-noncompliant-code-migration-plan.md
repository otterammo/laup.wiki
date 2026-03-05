# DOC-630: Noncompliant Code Migration Plan

| Field | Value |
| --- | --- |
| Document ID | DOC-630 |
| Version | 1.0.0 |
| Status | Draft |
| Date | 2026-03-05 |
| Owner | Platform Engineering |
| Audience | Maintainers, Contributors, Release Managers |
| Classification | Internal — Phase 6 Quality Standards |

---

## Table of Contents

1. [Overview](#1-overview)
1. [Migration Objectives](#2-migration-objectives)
1. [Noncompliance Classes](#3-noncompliance-classes)
1. [Phased Rollout](#4-phased-rollout)
1. [Requirements](#5-requirements)
1. [Exception Policy](#6-exception-policy)
1. [Changelog](#7-changelog)

---

## 1. Overview

This document defines how `laup` will migrate from the current mixed-compliance baseline to strict local and CI quality standards without stopping feature delivery.

The plan is incremental: first block new debt, then reduce old debt, then enforce strict gates repository-wide.

---

## 2. Migration Objectives

1. Prevent introduction of new quality debt immediately.
1. Burn down existing debt predictably with explicit ownership.
1. Move to strict merge gates without destabilizing delivery cadence.
1. Keep standards equally enforceable for human and AI-generated changes.

---

## 3. Noncompliance Classes

- **Class A: Gate bypass debt**
  Current checks pass when strict diagnostics still exist.
- **Class B: Test reliability debt**
  Skipped tests, flaky tests, and environment-sensitive assertions.
- **Class C: Documentation drift debt**
  Contributor docs diverge from actual repository behavior.
- **Class D: Missing control debt**
  Absent security scans, ownership gates, and coverage thresholds.

---

## 4. Phased Rollout

### Phase 0: Baseline Freeze (Week 0-1)

- Capture baseline counts (lint diagnostics, skipped tests, flaky tests, coverage).
- Create quality backlog with owner and target date for each item.
- Block progression if baseline is not reproducible.

### Phase 1: No-New-Debt Enforcement (Week 1-3)

- Fail PRs only when changed files introduce new noncompliance.
- Keep legacy debt visible but non-blocking.
- Start weekly debt burn-down reporting.

### Phase 2: Package-by-Package Hardening (Week 3-8)

- Select one package at a time for full strict compliance.
- Enable hard-fail lint/test/coverage gates for hardened packages.
- Expand allowlist only with documented rollback rationale.

### Phase 3: Repository-Wide Hard Gates (Week 8+)

- Apply strict lint/test/coverage/security gates to all packages.
- Remove temporary allowlists and enforce expiry policy.
- Require all reserved status checks from [DOC-620](DOC-620-ci-merge-gate-requirements.md).

### Phase 4: Continuous Calibration (Ongoing)

- Review quality thresholds monthly.
- Tune strict rules only through documented standards change process.
- Keep false-positive rate and CI runtime within approved budgets.

---

## 5. Requirements

### MIG-001: Baseline Lock Before Enforcement

**Classification:** MUST

Hard-gate rollout must not begin until a reproducible baseline snapshot exists.

**Acceptance Criteria:**

- Baseline generated twice on separate runs with matching counts.
- Baseline committed and linked from [DOC-601](DOC-601-code-quality-baseline-and-challenge-register.md).

### MIG-002: No-New-Debt Rule in Phase 1

**Classification:** MUST

Phase 1 must block only newly introduced violations in changed scope.

**Acceptance Criteria:**

- CI diff-aware checks identify new violations.
- Existing baseline violations outside changed scope remain visible but non-blocking.

### MIG-003: Time-Bound Legacy Debt Budget

**Classification:** MUST

Every baseline violation class must have a burn-down target date.

**Acceptance Criteria:**

- Each backlog item has `owner`, `severity`, `target_date`.
- Overdue items trigger escalation in weekly quality review.

### MIG-004: Package Hardening Contract

**Classification:** MUST

A package can enter Phase 2 hardening only when its local and CI pass rates are stable.

**Acceptance Criteria:**

- Package has seven consecutive days of green PR checks.
- Package has no unowned skip/flaky entries.
- Package meets minimum coverage threshold.

### MIG-005: Skip and Flake Elimination Plan

**Classification:** MUST

All skipped and flaky tests must be either fixed or quarantined with expiry before Phase 3.

**Acceptance Criteria:**

- No untracked `skip`/`only` markers exist.
- Flaky test list includes owner and expected fix milestone.
- Expired quarantine entries fail CI.

### MIG-006: Documentation Drift Closure

**Classification:** SHOULD

Critical contributor docs must match repository reality before Phase 3.

**Acceptance Criteria:**

- Repository map in docs reflects actual package structure.
- Setup commands in docs are executable and validated in CI smoke checks.

### MIG-007: Exception Debt Burn-Down

**Classification:** MUST

Temporary exceptions must automatically expire and fail checks if not renewed.

**Acceptance Criteria:**

- Exception registry includes expiry dates and justification.
- CI enforces expiry and fails on stale exceptions.

### MIG-008: Post-Migration Stability Guard

**Classification:** SHOULD

After Phase 3, rollback to soft gates requires explicit approval and incident tracking.

**Acceptance Criteria:**

- Rollback decisions are logged with approver and duration.
- A follow-up corrective action issue is created for each rollback.

---

## 6. Exception Policy

Exceptions are allowed only for temporary unblock scenarios and must include:

1. Issue ID.
1. Owner.
1. Expiry date.
1. Exit criteria.

No permanent exceptions are allowed for MUST requirements without a standards revision.

---

## 7. Changelog

- 2026-03-05: Initial phased migration plan and requirements.
