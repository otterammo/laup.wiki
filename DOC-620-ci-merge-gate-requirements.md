# DOC-620: CI Merge Gate Requirements

| Field | Value |
| --- | --- |
| Document ID | DOC-620 |
| Version | 1.0.0 |
| Status | Draft |
| Date | 2026-03-05 |
| Owner | Platform Engineering |
| Audience | Maintainers, Release Engineers, Security Engineers |
| Classification | Internal — Phase 6 Quality Standards |

---

## Table of Contents

1. [Overview](#1-overview)
1. [Gate Model](#2-gate-model)
1. [Requirements](#3-requirements)
1. [Required Status Checks](#4-required-status-checks)
1. [Changelog](#5-changelog)

---

## 1. Overview

This document defines merge-blocking CI quality gates for `laup`. The objective is to prevent regressions from merging by enforcing deterministic, auditable checks on every pull request.

These gates are intentionally strict because AI-authored changes increase throughput and therefore increase defect injection risk unless guardrails scale with that throughput.

---

## 2. Gate Model

- **Tier 1 (PR blocking):** Fast checks that run on every pull request.
- **Tier 2 (PR blocking):** Deeper checks with longer runtime, still required before merge.
- **Tier 3 (scheduled):** Nightly/full scans that open issues automatically but do not block individual PRs.

---

## 3. Requirements

### CIG-001: Explicit PR Blocking Gate Set

**Classification:** MUST

The repository must define and document an explicit list of required PR-blocking checks.

**Acceptance Criteria:**

- Branch protection references named required checks.
- Check names in branch protection match workflow job names exactly.
- Required checks are documented in `README.md` or `CONTRIBUTING.md`.

### CIG-002: Lint Must Hard-Fail on Strict Diagnostics

**Classification:** MUST

CI lint jobs must fail on all strict diagnostics, including warning-level diagnostics for strict rule groups.

**Acceptance Criteria:**

- Biome step uses strict warning escalation for governed rules.
- Lint exit code is non-zero when strict warnings exist.
- Migration exceptions are centrally tracked with expiry dates.

### CIG-003: Coverage Threshold and Diff Coverage Gate

**Classification:** MUST

CI must enforce both repository-level minimum coverage and changed-lines coverage.

**Acceptance Criteria:**

- `pnpm run test:run --coverage` (or equivalent) runs in CI.
- Minimum line and branch coverage thresholds are versioned in config.
- Changed-lines coverage threshold is enforced on PRs.

### CIG-004: Test Hermeticity and Portability

**Classification:** MUST

PR checks must run tests in a hermetic environment that avoids host-specific assumptions.

**Acceptance Criteria:**

- Tests do not require privileged port binding or external network access unless explicitly marked as integration tests.
- Path assertions normalize platform-specific differences (for example, `/private` symlink behavior on macOS).
- CI includes at least one environment that matches contributor workflows.

### CIG-005: Security Scans in CI

**Classification:** MUST

CI must include security scanning for dependencies, secrets, and CI/workflow configuration.

**Acceptance Criteria:**

- Dependency vulnerability scan runs on PR and main.
- Secret scan runs on PR diffs.
- Workflow/script linting (for example action/workflow and shell script validation) runs on PR.

### CIG-006: Ownership-Based Review Gates

**Classification:** SHOULD

Critical paths should require owner review before merge.

**Acceptance Criteria:**

- `.github/CODEOWNERS` exists.
- Security, core runtime, and CI workflow paths have explicit owners.
- PRs touching owned paths require owner approval.

### CIG-007: Machine-Readable Quality Artifacts

**Classification:** SHOULD

CI should publish lint, test, and coverage artifacts in machine-readable formats.

**Acceptance Criteria:**

- JUnit test report artifact is uploaded for each PR.
- Coverage report artifact (LCOV or Cobertura) is uploaded for each PR.
- Lint diagnostics artifact is uploaded for each PR.

### CIG-008: Skip/Flake Governance

**Classification:** MUST

Skipped tests and flaky tests must be tracked and time-bounded.

**Acceptance Criteria:**

- New skipped tests fail CI unless linked to an issue and expiry.
- Flaky tests are quarantined with owner and target fix date.
- CI dashboard exposes skip and flaky counts over time.

### CIG-009: AI Contribution Verification Block

**Classification:** SHOULD

PRs with AI-assisted code should include a machine-generated verification summary in CI output.

**Acceptance Criteria:**

- CI comment or artifact includes commands executed and pass/fail status.
- Missing verification summary flags the PR for manual reviewer attention.

---

## 4. Required Status Checks

The following check names are reserved for branch protection once implemented:

1. `quality/lint`
1. `quality/typecheck`
1. `quality/test`
1. `quality/coverage`
1. `quality/security`
1. `quality/workflow-lint`

If any check is temporarily disabled, the disable window, reason, owner, and re-enable date must be documented in [DOC-601](DOC-601-code-quality-baseline-and-challenge-register.md).

---

## 5. Changelog

- 2026-03-05: Initial CI merge gate requirements.
