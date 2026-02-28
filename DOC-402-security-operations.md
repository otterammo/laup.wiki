# DOC-402: Security Operations Guide

# LAUP — LLM Agent Unification Provider

| Field          | Value                                                         |
|----------------|---------------------------------------------------------------|
| Document ID    | DOC-402                                                       |
| Version        | 1.0.0                                                         |
| Status         | Active                                                        |
| Date           | 2026-02-25                                                    |
| Authors        | Security Operations Team                                      |
| Audience       | Security Operations Team, Compliance Officers, Platform Administrators |
| Classification | Internal — Phase 4 Operations                                 |
| Parent Doc     | DOC-205: Permission & Safety Framework Technical Design       |
| Related Docs   | DOC-201 (System Architecture), DOC-103 (Capability Requirements), DOC-104 (NFR Spec) |

---

## Table of Contents

1. [Overview](#1-overview)
2. [Platform Access Control](#2-platform-access-control)
3. [Secret Management Operations](#3-secret-management-operations)
4. [Security Monitoring](#4-security-monitoring)
5. [Incident Response Playbooks](#5-incident-response-playbooks)
6. [Penetration Testing](#6-penetration-testing)
7. [Vulnerability Management](#7-vulnerability-management)
8. [Compliance Reporting](#8-compliance-reporting)
9. [Security Configuration Hardening](#9-security-configuration-hardening)
10. [Security Review Checklist](#10-security-review-checklist)

---

## 1. Overview

### 1.1 Purpose

This document is the operational security guide for the LAUP (LLM Agent Unification Provider) platform itself. Its purpose is to define the ongoing security practices, procedures, and controls that the security operations team must apply to keep LAUP secure as a running system — covering how administrators access and manage the platform, how credentials are rotated and revoked, what events to monitor and alert on, how to respond to security incidents, and how to demonstrate compliance to auditors.

This document is distinct from DOC-205 (Permission & Safety Framework Technical Design), which defines how LAUP enforces AI tool policies on behalf of developers and organizations. DOC-205 is a design specification for a security feature of LAUP; this document is an operational guide for the humans who run LAUP. The subject here is not "how do we prevent Claude Code from pushing to `main`" but rather "how do we ensure that the people and credentials operating LAUP are themselves governed securely."

That distinction matters in practice. A compromised LAUP administrator account could modify org-scope policies to remove protections, export audit logs to an unauthorized destination, or activate emergency templates to disrupt developer workflows. The security of the platform's own administrative surface is therefore a prerequisite for the security guarantees LAUP provides to the organizations that rely on it.

### 1.2 Audience

This guide is written for three audiences:

**Security operations personnel** are the primary audience. This includes LAUP platform administrators, security engineers responsible for the LAUP deployment, and on-call responders who may be paged during a security incident. These readers need actionable procedures, specific CLI commands, and clear decision criteria for each operational scenario.

**Compliance officers** will use this document as evidence of the operational controls in place for LAUP. Sections 8 and 10 are written with this audience explicitly in mind: Section 8 covers how to generate compliance reports and export audit data for SOC 2, GDPR, and PCI-DSS requirements, and Section 10 provides the pre-production launch checklist that compliance reviewers typically require before approving a production deployment.

**Platform operators at self-hosted deployments** have additional considerations that cloud-managed LAUP customers do not. Where guidance differs for self-hosted environments, this document calls that out explicitly — particularly in sections covering vulnerability management (Section 7) and security configuration hardening (Section 9).

### 1.3 Scope

This document covers the security of the LAUP platform boundary: the administrative interfaces, API endpoints, credential stores, audit infrastructure, and data stores that constitute LAUP as a deployed system.

This document does not cover:

- The design of AI tool permission policies (covered in DOC-205). Operators administering LAUP do not need to understand Cedar policy syntax to follow this guide; they need to understand who has the authority to deploy policies and what monitoring is appropriate when policies change.
- The security practices of the AI tools that LAUP governs (Claude Code, Cursor, Devin, and the other registered tools). Those tools have their own security documentation. LAUP's role is to enforce policy on their actions; this guide covers the security of that enforcement infrastructure, not the tools themselves.
- Individual AI tool vendor security programs. When an MCP server vendor patches a vulnerability in their server software, that is the vendor's security concern; LAUP's concern is that credentials used by that MCP server are rotated and that the server's registration is managed correctly (covered in Section 3).

---

## 2. Platform Access Control

### 2.1 Built-In Roles

LAUP defines five built-in roles that govern administrative access to the platform. Every person or automated system that interacts with LAUP's administrative interfaces must be assigned one of these roles.

**`org-admin`** is the highest authority level available to customers. An org-admin can do everything: manage all policies at all scope levels, manage all role assignments, register and deregister AI tool adapters, configure billing, and activate emergency controls at org scope. Because this role has no restrictions within the organization's LAUP instance, org-admin assignments must be kept to the minimum necessary — typically two to three individuals who share on-call responsibility and cover planned absences, not an entire team.

**`security-admin`** is the operational role for the security team. A security-admin can author and deploy policies at any scope, view and export all audit logs for the organization, activate emergency controls, and review and approve policy change requests submitted by policy authors. A security-admin cannot manage billing, tool registrations, or non-security platform settings. This boundary is intentional: it allows the security team to operate with full authority over the security posture without accumulating administrative access to systems where that access is unnecessary.

**`policy-author`** is for engineers or security team members who need to write and propose policy changes but should not be able to deploy those changes unilaterally. A policy-author can author Cedar policies at project, team, and org scope and submit them for review. They cannot deploy policies without an approved review, cannot view audit logs outside their own scope, and cannot activate emergency controls. This role is appropriate for developers on a platform team who contribute to the organization's policy set under security-admin oversight.

**`developer`** is the default role for all authenticated users. Developers can view the policies that govern their own sessions and view their own audit log entries. They can author developer-scope override policies (additive restrictions only, per DOC-205 Section 3.1). They cannot view other users' audit logs, cannot author team or org-scope policies, and cannot activate emergency controls. This role requires no explicit provisioning; it is assigned automatically at account creation.

**`read-only`** is for compliance officers, auditors, and observers who need visibility into LAUP's configuration and audit data without any ability to modify anything. A read-only user can view all policies, tool registrations, the skill registry, and the MCP registry in scope. They can view audit logs in scope and export them (within their scope). They cannot activate emergency controls, author policies, or modify any configuration. This role is the correct assignment for internal audit teams running periodic reviews and for external auditors conducting SOC 2 assessments.

### 2.2 Principle of Least Privilege

Every role assignment should be the minimum role that allows the person to perform their job function. The following guidance is intended to help administrators apply least privilege correctly in common scenarios.

A security engineer who is responsible for reviewing policy change requests and deploying approved policies needs `security-admin`. They do not need `org-admin` unless they are also responsible for managing role assignments or tool registrations.

A developer who has been delegated responsibility for authoring the security policies for their team's project should be given `policy-author`. They do not need `security-admin` because they should not be able to deploy policies unilaterally — their proposals should go through review.

An SRE on call who may need to activate an emergency stop during an incident needs at minimum `security-admin`. If they are also responsible for managing tool registrations (e.g., deregistering a compromised MCP server), they may need `org-admin`. Evaluate this case by case; do not assign `org-admin` to the entire on-call rotation when `security-admin` covers the required emergency actions.

A compliance analyst who runs quarterly audit log reviews for SOC 2 evidence needs `read-only`. They do not need `security-admin` and must not be given it.

An automated system (such as a CI/CD pipeline that deploys policy changes from a git repository) should be provisioned with a dedicated service account at the minimum required role. A pipeline that only deploys pre-reviewed policies from a protected branch needs `security-admin` to call the deploy API. A pipeline that only validates policies without deploying them can use a token with no elevated role — the `laup policy validate` command is available to all authenticated users.

### 2.3 Provisioning Administrative Access

All new LAUP administrator accounts must be provisioned through the CLI by an existing `org-admin`. Interactive account creation through the Admin Web UI is supported but the CLI is the canonical method because it produces a machine-readable audit trail that is easier to incorporate into access provisioning workflows.

To add a new user with the `security-admin` role:

```bash
laup admin users add \
  --email=alice@example.com \
  --role=security-admin \
  --reason="Onboarding to security operations team (ticket SEC-2026-042)"
```

The `--reason` flag is required. The reason is recorded in the audit log alongside the provisioning event. Provisioning events are subject to write-ahead audit (the audit record is written before the role takes effect), which means the audit log contains a complete record of every role assignment regardless of whether the provisioning was later reversed.

To add an org-admin:

```bash
laup admin users add \
  --email=bob@example.com \
  --role=org-admin \
  --reason="Designated backup org-admin per access control policy"
```

Org-admin provisioning requires that the command be executed by an existing `org-admin`. A `security-admin` cannot promote a user to `org-admin`; this restriction is enforced by the API and is reflected in the permission matrix in DOC-205 Section 9.4.

To modify an existing role assignment:

```bash
laup admin users update \
  --email=carol@example.com \
  --role=policy-author \
  --reason="Role reduction per quarterly access review recommendation"
```

To remove access entirely:

```bash
laup admin users remove \
  --email=dave@example.com \
  --reason="Offboarding — departed 2026-02-20"
```

Role changes and removals take effect within 60 seconds, consistent with the token revocation latency requirement established in DOC-201 Section 4.8. Cached session tokens that were issued before a revocation event remain valid until they expire; the maximum session token TTL (configured in Section 9 of this document) bounds the window during which a revoked user can still act.

### 2.4 SSO and SAML Integration

Production LAUP deployments must configure SSO via SAML 2.0 or OIDC. Direct username/password authentication to LAUP administrative interfaces must be disabled once SSO is configured. SSO integration centralizes authentication policy enforcement (MFA requirements, session length, login anomaly detection) in the identity provider rather than in LAUP.

To configure SSO:

```bash
laup admin sso configure \
  --provider=okta \
  --metadata-url=https://example.okta.com/app/metadata \
  --default-role=developer
```

The `--default-role` flag sets the role assigned to new users who authenticate via SSO but have no explicit role assignment. Setting this to `developer` is correct for most organizations: new users can access LAUP with the default developer role and must be explicitly promoted by an `org-admin` to acquire elevated permissions.

Once SSO is configured, verify that direct authentication is disabled:

```bash
laup admin sso status
```

The output should show `direct_auth_enabled: false`. If direct authentication is still enabled, disable it explicitly:

```bash
laup admin auth disable-direct-login \
  --confirm \
  --reason="SSO configured and verified; disabling fallback"
```

### 2.5 SCIM Provisioning

For organizations with an IdP that supports SCIM 2.0 (Okta, Azure AD, and similar), LAUP's SCIM endpoint enables automated user provisioning and group-based role assignment. SCIM provisioning eliminates the need for manual provisioning commands: when a user is added to the "LAUP Security Admins" group in Okta, they are automatically assigned `security-admin` in LAUP; when they are removed from the group, access is revoked automatically.

SCIM integration is configured by mapping IdP groups to LAUP roles in the admin configuration:

```bash
laup admin scim configure \
  --endpoint=https://laup.example.com/scim/v2 \
  --token-secret-name=laup-scim-token

laup admin scim group-mapping add \
  --idp-group="LAUP Security Admins" \
  --laup-role=security-admin

laup admin scim group-mapping add \
  --idp-group="LAUP Policy Authors" \
  --laup-role=policy-author

laup admin scim group-mapping add \
  --idp-group="LAUP Read Only" \
  --laup-role=read-only
```

When SCIM is active, avoid making manual role assignments via `laup admin users add` except in break-glass scenarios (Section 2.7). Manual assignments will be overwritten on the next SCIM sync cycle if they conflict with group membership in the IdP.

### 2.6 Periodic Access Reviews

Access reviews verify that every `org-admin` and `security-admin` assignment is still appropriate. Reviews must be conducted quarterly. The review process for each role class follows a list-review-action workflow.

To list all current org-admin assignments:

```bash
laup admin users list --role=org-admin
```

Expected output format:

```text
EMAIL                    ROLE        ASSIGNED_AT           LAST_LOGIN            SOURCE
alice@example.com        org-admin   2026-01-10T09:14Z     2026-02-24T16:31Z     manual
bob@example.com          org-admin   2025-11-05T11:02Z     2026-02-23T08:45Z     manual
svc-cicd@example.com     org-admin   2025-10-01T00:00Z     2026-02-25T03:12Z     scim
```

For each entry, the reviewer must confirm: Does this person or service account still need this level of access? Has their job function changed in a way that would warrant a role reduction? If the person is no longer with the organization and the account has not been deprovisioned, that is a critical finding requiring immediate remediation.

To list security-admin assignments:

```bash
laup admin users list --role=security-admin
```

To identify accounts that have not logged in recently (a proxy for stale access):

```bash
laup admin users list --role=security-admin --inactive-days=90
```

Any account that has not been used in 90 days should be reviewed for deprovision. Accounts belonging to former employees that have not been deprovisions must be treated as a security finding and remediated immediately.

Document the review outcome in the access review record, noting: the date of the review, the reviewer, the list of accounts reviewed, and any changes made. This record is required evidence for SOC 2 access control criteria.

### 2.7 Emergency Access: Break-Glass Procedure

The break-glass procedure covers the scenario where the organization's identity provider is unavailable and SSO-based authentication to LAUP is not functioning. In this scenario, administrators cannot log in through normal means, and if a security incident is simultaneously in progress, the inability to access LAUP is itself an operational risk.

LAUP supports a break-glass account: a single emergency local account whose credentials bypass SSO. The break-glass account has `org-admin` privileges and is used only when no other access path is available.

Break-glass account management requirements:

1. The break-glass credentials must be stored in the organization's enterprise password manager or physical safe, not in any system that depends on the same IdP that is unavailable during a break-glass scenario.
2. The credentials must be rotated at least quarterly and immediately after any use.
3. The break-glass account must have MFA configured via a TOTP authenticator whose secret is stored in the same secure location as the password — not in an authenticator app on the same device that depends on SSO to access.
4. Any use of the break-glass account triggers an automatic alert to all `security-admin` users via any configured out-of-band notification channels (SMS, PagerDuty) that do not depend on the IdP.

To rotate break-glass credentials:

```bash
laup admin break-glass rotate \
  --reason="Quarterly rotation per access control policy"
```

The command outputs new credentials exactly once. Store them immediately in the designated secure location. The rotation event is audit-logged with the reason string.

If the break-glass account has been used:

```bash
laup admin break-glass audit \
  --last=30d
```

Review every use. Break-glass usage during a period when the IdP was not documented as unavailable is a security finding requiring investigation.

---

## 3. Secret Management Operations

### 3.1 API Key and Credential Inventory

The first step in managing LAUP's secret surface is knowing what credentials exist. LAUP maintains an inventory of all API keys and credentials registered with the platform, and the `laup security keys audit` command surfaces the full inventory with age and usage metadata:

```bash
laup security keys audit
```

Expected output format:

```text
KEY_ID              TYPE              OWNER             CREATED              LAST_USED            AGE_DAYS  STATUS
key_abc123          mcp-credential    mcp_github_srv    2025-11-10T00:00Z    2026-02-25T14:30Z    107       ROTATION_DUE
key_def456          adapter-cert      claude-code-adp   2026-01-15T00:00Z    2026-02-25T15:10Z    41        OK
key_ghi789          llm-api-key       org_openai        2025-08-01T00:00Z    2026-02-20T09:11Z    208       EXPIRED
key_jkl012          mcp-credential    mcp_db_srv        2026-01-20T00:00Z    2026-02-25T12:45Z    36        OK
```

The `STATUS` field has three values: `OK` (within rotation policy), `ROTATION_DUE` (older than 90 days), and `EXPIRED` (past the maximum allowed age; these require immediate action). The `LAST_USED` field helps identify credentials that are still active versus those that may be stale artifacts of decommissioned integrations.

Run `laup security keys audit` at minimum monthly. Any key with `ROTATION_DUE` or `EXPIRED` status must be escalated and remediated. Keys with an `EXPIRED` status that have not been used in over 30 days should be considered for revocation rather than rotation.

### 3.2 Vault and KMS Rotation Procedures

LAUP stores secrets in a configurable secrets backend — either HashiCorp Vault, AWS KMS/Secrets Manager, GCP Secret Manager, or Azure Key Vault depending on the deployment environment. The secrets backend stores the credentials that LAUP holds on behalf of registered MCP servers, LLM API integrations, and adapter authentication material.

The rotation procedure for Vault-backed deployments:

```bash
# Check the current status of the Vault seal and LAUP's token
laup security vault status

# Trigger a rotation of LAUP's Vault access token
laup security vault rotate-token \
  --reason="Scheduled quarterly rotation"

# Verify the new token is functioning
laup security vault verify
```

For AWS KMS/Secrets Manager deployments:

```bash
# List all secrets managed by LAUP in Secrets Manager
laup security secrets list --backend=aws

# Rotate all secrets older than 90 days
laup security secrets rotate-due --backend=aws \
  --reason="Quarterly rotation cycle"
```

The rotation commands handle the operational details of generating new secrets, updating the registered integrations that depend on them, and verifying that the new secrets are functional before invalidating the old ones. They do not require manual intervention at each step unless a rotation fails, in which case the command outputs a structured error with the failing step identified.

After any bulk rotation, confirm that downstream integrations are functioning:

```bash
laup security secrets verify-all
```

This command performs a synthetic health check against each integration using its newly rotated credential and reports pass/fail for each.

### 3.3 MCP Server Credential Rotation

MCP servers registered with LAUP authenticate using credentials that LAUP manages. These credentials must be rotated on a regular schedule and in response to suspected compromise. LAUP supports zero-downtime rotation: the new credential is issued and verified before the old credential is revoked, ensuring no gap in MCP server availability.

To rotate the credential for a specific MCP server:

```bash
laup mcp rotate-credential [server_id] \
  --reason="Scheduled 90-day rotation"
```

The rotation proceeds in three phases:

1. LAUP generates a new credential and delivers it to the MCP server's credential endpoint.
2. LAUP verifies that the MCP server accepts the new credential by performing a synthetic health check authenticated with the new credential.
3. Only after the health check passes does LAUP revoke the old credential.

If the health check fails in phase 2, the rotation is aborted, the old credential remains active, and the operator receives a structured error indicating which step failed. The failed rotation is audit-logged. The operator must investigate the failure before retrying.

To rotate credentials for all MCP servers that are overdue:

```bash
laup mcp rotate-credential --all-due \
  --reason="Monthly rotation sweep"
```

After rotation, confirm the expected behavior by checking that the server appears healthy:

```bash
laup mcp health [server_id]
```

### 3.4 Emergency Credential Revocation

When a credential is suspected of compromise, it must be revoked immediately rather than rotated. Revocation is permanent and does not issue a replacement credential; the MCP server becomes inaccessible until a new credential is explicitly provisioned.

To revoke a credential immediately:

```bash
laup mcp revoke-credential [server_id] \
  --reason="Suspected compromise — credential observed in public repository"
```

Revocation propagates to all Policy Evaluation Engine instances within 30 seconds. The audit log records the revocation event with the mandatory reason string. The MCP server will return HTTP 401 for all authenticated requests after propagation completes.

After revocation, the MCP server will be unavailable. If the server is still needed, provision new credentials explicitly:

```bash
laup mcp provision-credential [server_id] \
  --reason="Re-credential after emergency revocation INC-2026-0099"
```

Do not restore access to a compromised MCP server without first investigating the incident (Scenario C in Section 5), re-deploying the server from a clean source, and verifying there is no residual attacker access.

### 3.5 Rotation Policy Enforcement

LAUP automatically enforces the 90-day credential rotation policy by generating alerts when any managed credential exceeds 90 days without rotation. These alerts are delivered to the configured security notification channels (Section 4.8) and also appear in the weekly security digest sent to all `security-admin` users.

Do not suppress these alerts by rotating credentials on paper without verifying the rotation succeeded. A credential that appears rotated in LAUP's inventory but whose downstream integration is still using the old value represents an invisible security risk. Always run `laup security secrets verify-all` after any rotation sweep.

Organizations that require shorter rotation cycles (such as those operating under PCI-DSS in a cardholder data environment) can configure a custom rotation policy:

```bash
laup security rotation-policy set \
  --type=mcp-credential \
  --max-age-days=30 \
  --reason="PCI-DSS 12.3.3 requirement for environment in scope"
```

### 3.6 Detecting Leaked Credentials

Credentials used from unexpected IP ranges are a leading indicator of credential compromise. LAUP's anomaly detection monitors the source IP addresses of authenticated requests for each managed credential and alerts when a credential is used from an IP range outside its historical baseline.

To review the IP access pattern for a specific credential:

```bash
laup security keys access-pattern [key_id] \
  --last=30d
```

If the output shows IP addresses in unexpected geographic regions, treat this as a potential compromise event and initiate the emergency revocation procedure (Section 3.4) immediately, then open an incident investigation.

LAUP also integrates with GitHub's secret scanning and similar services through the secrets notification API. If a managed credential appears in a public repository, GitHub's secret scanning notifies LAUP automatically, which triggers an automatic revocation and alert. No manual monitoring of GitHub is required for this path, but operators should verify that the integration is configured:

```bash
laup security secrets scanning status
```

---

## 4. Security Monitoring

Effective security monitoring of LAUP requires alerting on both platform-level events (authentication failures, administrative actions) and policy-level events (unusual policy evaluations, emergency control usage). The following subsections describe each alert category, what it means, and what initial response action is appropriate. Alert delivery configuration is covered in Section 4.8.

### 4.1 Policy Evaluation Anomalies

A sudden spike in `deny` decisions for a specific developer or tool adapter is a meaningful signal. Under normal operating conditions, policy deny rates are low: well-authored policies that reflect actual developer workflows produce denies primarily at the margins (e.g., an AI agent attempting to push directly to `main` is denied, which is expected and healthy). A spike in denies for a developer who was not generating denies yesterday may indicate one of three things: the developer's AI agent session was compromised and is attempting unusual actions, a new policy was deployed that is incorrectly blocking legitimate work, or the developer's role assignment has changed unexpectedly.

Configure alerts for any developer whose deny rate exceeds 10 times their 7-day rolling baseline in a single hour. The initial response should be to examine the audit log for that developer to understand what actions are being denied:

```bash
laup audit log \
  --user=[user_id] \
  --filter=decision:deny \
  --last=1h
```

If the denied actions are unexpected (the agent is attempting actions inconsistent with the developer's known work), escalate to a security investigation. If the denied actions appear to be from a misconfigured policy, engage the policy owner to review.

### 4.2 Emergency Control Usage

Any invocation of `emergency-stop` or any emergency policy template must trigger an immediate alert to the security team, regardless of the time of day. There is no false-positive scenario for an emergency stop that warrants suppressing this alert: even a test invocation in a development environment must be logged, reviewed, and documented. An emergency stop that the security team did not know about is a security finding.

Alert criteria: any audit event of type `emergency_stop.activated` or `emergency_template.applied` at any scope.

The alert must include: who activated the emergency control, when, at what scope, and the reason string they provided. The on-call security engineer must acknowledge the alert within 15 minutes. If the emergency stop was activated by a member of the security team as part of a known incident, acknowledge and document. If the activation is unexpected — especially if it was performed by an account that should not have had the authority to do so — treat it as a potential account compromise incident.

### 4.3 Failed Authentication

Repeated authentication failures from the same IP address are an indicator of credential stuffing, brute-force attempts, or a misconfigured automation that is using stale credentials. LAUP's authentication service records all authentication failures in the management audit stream.

Alert criteria: five or more authentication failures from the same source IP within a 10-minute window. The alert should include the source IP, the number of failures, the target accounts if applicable, and a geolocation lookup for context.

Initial response: if the source IP is a known internal IP (corporate network, known developer workstation, CI/CD runner), investigate the misconfiguration. If the source IP is external and unfamiliar, consider blocking it at the network perimeter while the investigation proceeds. If the failures targeted specific admin accounts, review whether those accounts show any successful authentications from the same IP — a success following failures may indicate a successful brute-force.

### 4.4 Policy Changes Outside Review Windows

A policy deployed without an approved review record is a security finding. Even if the deployed policy is benign, the absence of a review means the change did not go through the intended control gate. In a security context, this matters because an attacker with a compromised `security-admin` account could deploy a policy that weakens protections, and the absence of a review makes that change indistinguishable from legitimate administrative activity except by the alert.

Alert criteria: any audit event of type `policy.deployed` where the `review_id` field is null or the associated review record does not have status `approved`. Policies deployed via emergency procedures are exempt from this alert if they carry a valid `emergency_stop_id` correlation.

Initial response: identify who deployed the policy, when, what the policy contains, and whether the deployment had any effect on the running policy evaluation results (using the simulation endpoint against the historical evaluation log). If the policy change appears malicious (e.g., it removes an org-scope `forbid` that protected critical resources), initiate the unauthorized policy change playbook (Scenario A in Section 5).

### 4.5 Audit Log Integrity Gaps

The LAUP audit log uses cryptographic chaining: each entry includes the hash of the preceding entry in the chain, forming a verifiable sequence. If an entry has been deleted or modified after the fact, the chain is broken at the point of tampering — the `prior_entry_hash` of the entry following the deletion will not match the `this_entry_hash` of the preceding entry.

LAUP runs automated daily chain integrity verification. Any verification failure generates a P0 alert to the security team. This is not a recoverable error to be acknowledged and closed: a broken audit chain means a log entry may have been deleted, which is a potential sign of active attacker cover-up. Treat it as an active incident.

Alert criteria: any output from the daily integrity verification job that indicates a chain break at any sequence number.

To run a manual integrity verification at any time:

```bash
laup audit verify --full
```

The output includes the total number of entries verified, the number of chain breaks detected, and the sequence numbers at which breaks occurred. If breaks are found, export the surrounding log entries for forensic analysis before any remediation attempts, since remediation may alter the state.

### 4.6 Unusual Agent Handoff Patterns

LAUP tracks agent-to-agent handoff events — instances where one AI agent delegates a task to another agent, passing context and permissions. Unusual handoff patterns may indicate that an agent is attempting to escalate privileges by routing through an agent with different permissions, or that an agent is generating an abnormally large number of sub-agent sessions (which may indicate a runaway loop or a compromised session).

Alert criteria: any handoff originating from or terminating at a tool identity not seen in the historical baseline for this developer or project; any developer whose handoff count in a single hour exceeds five times their 7-day rolling average; any handoff that results in an action being permitted in the sub-agent session that was denied in the parent session.

The last condition — a permit in a sub-agent where the parent was denied — requires careful investigation. It may indicate a legitimate policy at the sub-agent's scope that permits the action, or it may indicate a handoff-based privilege escalation attempt. Query the audit log to compare the effective policies in both sessions:

```bash
laup audit log \
  --session=[session_id] \
  --filter=handoff \
  --include-policy-detail
```

### 4.7 Cost Anomalies

Because LAUP's cost aggregator tracks per-developer LLM API spending in real time, it can generate alerts when a developer's spending is anomalously high relative to their historical baseline. Cost anomalies are not purely a financial concern: a developer whose AI agent sessions are spending 10 times their usual daily amount may have a runaway agent loop, a compromised session generating large amounts of model traffic, or an agent that has been manipulated into performing an unusually expensive task.

Alert criteria: any developer whose single-day LLM API spend exceeds 10 times their 30-day rolling daily average. Also alert if any developer's spend reaches 80% of their configured daily cap during business hours — this provides an early warning before the cap is hit and the developer's session is blocked.

Initial response: review the audit log for the developer's recent sessions to understand what the agent is doing. If the pattern is explainable (a large code review, a complex refactoring task), acknowledge the alert and consider adjusting the baseline or cap. If the pattern is not explainable, suspend the developer's active sessions pending investigation:

```bash
laup security suspend-user [user_id] \
  --reason="Cost anomaly investigation — spending 10x baseline"
```

### 4.8 Alert Delivery Configuration

All security alerts generated by LAUP must be delivered to the security operations team through at minimum two channels: an immediate channel for high-severity alerts that requires acknowledgment (PagerDuty or equivalent), and a persistent channel for all alerts where the team can review the full alert history (Slack or equivalent).

To configure alert delivery:

```bash
laup security alerts configure \
  --slack=https://hooks.slack.com/services/YOUR/SLACK/WEBHOOK \
  --pagerduty=YOUR_PAGERDUTY_ROUTING_KEY \
  --email=security-alerts@example.com
```

To configure alert severity routing (high-severity alerts to PagerDuty; all alerts to Slack):

```bash
laup security alerts routing set \
  --severity=critical --channel=pagerduty
  --severity=high --channel=pagerduty,slack \
  --severity=medium --channel=slack \
  --severity=low --channel=slack
```

Map the alert categories from Sections 4.1 through 4.7 to severity levels as follows:

| Alert Category                       | Default Severity |
|--------------------------------------|-----------------|
| Emergency control usage              | critical        |
| Audit log integrity gap              | critical        |
| Unauthorized policy change           | high            |
| Unexpected handoff privilege gain    | high            |
| Failed authentication spike          | high            |
| Policy evaluation anomaly (5x+ spike)| medium          |
| Cost anomaly (10x+ spend)            | medium          |
| Credential rotation overdue          | low             |

Verify alert delivery is functioning after any configuration change:

```bash
laup security alerts test --severity=critical
```

This sends a synthetic test alert through the configured channels. Confirm receipt before closing the configuration task.

---

## 5. Incident Response Playbooks

The following playbooks define the detection, containment, investigation, and remediation steps for the security incident scenarios most likely to affect a LAUP deployment. Each playbook follows a consistent structure: Detection describes how the incident is identified, Containment describes the immediate steps to limit ongoing harm, Investigation describes how to understand what happened and what was affected, and Remediation describes how to restore secure operation and prevent recurrence.

All incident response activities that involve LAUP commands must be performed by a `security-admin` or `org-admin` role. The user performing the response should document each step taken, the command used, and the time at which it was executed, to maintain a clear record of responder actions alongside the platform's own audit log.

---

### Scenario A: Unauthorized Policy Change

**Detection.** The security monitoring system generates an alert matching the criteria in Section 4.4: a policy was deployed without an approved review record. Alternatively, a member of the security team notices a policy change they did not author and did not review while performing a routine audit log review.

**Containment.** Before investigating, prevent the potentially malicious policy from causing ongoing harm while also protecting the investigation window. The safest containment action is an org-wide emergency stop:

```bash
laup policy emergency-stop \
  --scope=org \
  --reason="Unauthorized policy change investigation — INC-2026-XXXX"
```

This stops all AI agent actions across the organization. It is a disruptive action and will impact developer productivity. The decision to apply an org-wide stop versus a more targeted stop depends on the scope of the unauthorized policy change. If the unauthorized policy applied only to a specific project, a project-scoped stop is less disruptive:

```bash
laup policy emergency-stop \
  --scope=project \
  --scope-id=[project_id] \
  --reason="Unauthorized policy change investigation — INC-2026-XXXX"
```

**Investigation.** Query the audit log for all policy change events in the preceding 48 hours:

```bash
laup audit log \
  --filter=policy_change \
  --last=48h
```

Identify: who made the change (the `activated_by` field), when it was made, what the change was (the `policy_diff` field), and from which channel (CLI, Web UI, or API). If the change was made from the CLI, check the source IP address in the audit record against known administrator IP ranges.

If the deploying account belongs to a known administrator: interview that person. If they did not make the change, their credentials are likely compromised. Immediately revoke their active sessions and reset their credentials:

```bash
laup admin users revoke-sessions --email=[compromised_user]
laup admin users reset-credentials --email=[compromised_user] \
  --reason="Suspected credential compromise per INC-2026-XXXX"
```

Check whether the same account made any other changes during the investigation window:

```bash
laup audit log \
  --user=[compromised_user_id] \
  --last=72h \
  --filter=admin_action
```

**Remediation.** Restore the previous policy from version control. LAUP's policy store maintains a full version history; use the git-backed policy deployment workflow to revert to the last known-good policy state:

```bash
git checkout [last-good-commit] -- policies/
laup policy deploy ./policies/ \
  --scope=org \
  --reason="Restoring known-good policy set per INC-2026-XXXX"
```

Verify the restored policy set is correct:

```bash
laup policy effective --scope=org
```

Run a chain integrity verification to confirm the audit log has not been tampered with beyond the unauthorized policy deployment:

```bash
laup audit verify --full
```

**Recovery.** Once the policy set is restored and the compromised credentials have been revoked, release the emergency stop:

```bash
laup policy emergency-stop --deactivate \
  --scope=org \
  --reason="INC-2026-XXXX remediated; policy restored; attacker credentials revoked"
```

Conduct a post-incident review to determine how the attacker obtained valid credentials and what additional controls would prevent recurrence (stronger MFA requirements, IP allowlisting for admin API access, enhanced monitoring for the affected account class).

---

### Scenario B: Potential Data Exfiltration via Memory Layer

**Detection.** Security monitoring identifies large-volume memory export API calls from an account that does not normally use the memory export API. This may surface as a cost anomaly alert (the export itself may be inexpensive, but it may correlate with unusual model usage) or as an anomaly in API access patterns surfaced by the SIEM.

**Containment.** Suspend the user account immediately to halt any ongoing export activity:

```bash
laup security suspend-user [user_id] \
  --reason="Suspected data exfiltration via memory API — INC-2026-XXXX"
```

User suspension prevents the account from authenticating to any LAUP API endpoint. Any active sessions for the suspended user are terminated within 60 seconds.

**Investigation.** Query the audit log for all memory export events for this user across the longest available window:

```bash
laup audit log \
  --user=[user_id] \
  --filter=memory_export \
  --last=30d
```

Determine: what data was exported (memory namespaces, project scopes, data volumes), when the exports occurred, and from which IP addresses. Compare the IP addresses to the user's historical access pattern. Identify whether the export pattern aligns with legitimate use (e.g., a developer migrating between workstations) or appears anomalous (exports at unusual hours, from unfamiliar IPs, in large batches).

If the exports are confirmed anomalous, treat the account as compromised. Review all activity for this account during the investigation window, not just memory exports:

```bash
laup audit log \
  --user=[user_id] \
  --last=30d
```

Determine the scope of accessed data. This is required for the GDPR breach assessment in the next step.

**Remediation.** If personal data may have been exfiltrated, LAUP's GDPR compliance tools support the breach assessment and notification process. Identify all data subjects whose memory data may have been accessed:

```bash
laup compliance gdpr-data-subjects \
  --user=[user_id] \
  --memory-exports-since=[first_anomalous_export_date]
```

If the breach meets GDPR notification thresholds, initiate the notification workflow within 72 hours of discovering the breach (per GDPR Article 33). LAUP supports pseudonymization of audit log entries for affected data subjects upon request from data protection authorities:

```bash
laup compliance gdpr-erasure \
  --user=[user_id] \
  --confirm \
  --reason="GDPR Art. 17 request following INC-2026-XXXX"
```

This command removes all memories associated with the user and pseudonymizes their identifier in the audit log (replacing it with a non-reversible token), while preserving the audit record structure for compliance chain integrity.

Revoke and replace the compromised account's credentials. If the account is a human user, coordinate with HR for the appropriate offboarding and re-credentialing process. If the account is a service account, identify the integration that was using it and re-provision with new credentials.

---

### Scenario C: Compromised MCP Server

**Detection.** A compromised MCP server may be difficult to detect by health checks alone: a sophisticated compromise may preserve the server's normal health check responses while altering the results returned to AI agents. Detection signals include: an AI agent producing unexpectedly incorrect results despite claiming to use the MCP server successfully (which may be reported by a developer as a bug before the security team identifies the root cause); the audit log showing the MCP server returning results inconsistent with the requested tool invocations; or external intelligence (a vendor notification, a CVE report, or a security researcher report) indicating the server has been compromised.

**Containment.** Deregister the MCP server from LAUP immediately. The `--now` flag bypasses the normal deregistration grace period that allows in-flight requests to complete:

```bash
laup mcp deregister [server_id] \
  --now \
  --reason="Suspected compromise — INC-2026-XXXX"
```

Revoke the MCP server's credential so that even if the deregistration event does not propagate immediately, the server cannot authenticate to LAUP:

```bash
laup mcp revoke-credential [server_id] \
  --reason="Emergency revocation per INC-2026-XXXX"
```

**Investigation.** Identify all agent sessions that used this MCP server, and for each session, what tools were invoked and what results were returned:

```bash
laup audit log \
  --filter=mcp_server:[server_id] \
  --last=30d \
  --include-response-summary
```

The goal is to understand the impact window: from when did the MCP server begin returning compromised results? All sessions that used the server after the compromise start time must be reviewed for potential impact on the work products generated in those sessions.

Check whether the MCP server was registered with any permissions that would allow it to access sensitive resources, and whether the audit log shows any invocations of those resources:

```bash
laup mcp permissions [server_id]
laup audit log \
  --filter=mcp_server:[server_id] \
  --filter=resource_type:sensitive \
  --last=30d
```

**Remediation.** Re-deploy the MCP server from a clean source (the canonical repository, with the build process isolated from any environment that may have been touched by the attacker). Verify the deployment matches the expected configuration and passes integrity checks before re-registering.

Re-register the MCP server with new credentials:

```bash
laup mcp register [server_id] \
  --endpoint=https://mcp.example.com/[server_id] \
  --reason="Clean re-registration after compromise per INC-2026-XXXX"
```

Notify affected developers about which of their AI agent sessions may have received tampered results during the compromise window, so they can review the work products from those sessions.

---

### Scenario D: Compromised Tool Adapter

**Detection.** A compromised tool adapter is more difficult to detect than a compromised MCP server because the adapter is interposed between the AI tool and the LAUP policy API — a sufficiently crafted compromise could suppress policy evaluation calls entirely or fabricate policy evaluation requests with forged results. Detection signals include: the policy evaluation monitoring alert (Section 4.1) firing for a specific adapter (evaluation rate drops to zero while the developer session is active); the adapter health heartbeat stopping while the tool session continues; or developer-reported behavior where the tool is performing actions that policy should have blocked.

**Containment.** Disable the adapter to prevent it from making further calls to the LAUP policy API:

```bash
laup adapter disable [adapter_id] \
  --reason="Suspected compromise — INC-2026-XXXX"
```

This prevents the adapter from obtaining new policy evaluation results. Note that it does not terminate the underlying AI tool session on the developer's machine — that must be done through the developer's own machine or through the tool's session management interface. Coordinate with the affected developer to ensure their tool session is also terminated.

**Investigation.** Review the adapter audit log for the period preceding the detection event:

```bash
laup audit log \
  --filter=adapter:[adapter_id] \
  --last=48h \
  --include-request-hashes
```

The `--include-request-hashes` flag includes cryptographic hashes of each evaluation request. Compare these hashes to what would be expected for the tool's known behavior to identify any request forgery.

Verify the adapter binary's integrity against the expected checksum from the distribution server:

```bash
laup adapter verify-integrity [adapter_id] \
  --expected-checksum-source=https://distribution.laup.dev/adapters
```

If the binary does not match, the adapter installation has been tampered with. The scope of the compromise must be assessed: was only this adapter binary modified, or is the developer's entire development environment compromised? This assessment may require involvement from the endpoint security team.

Review all policy evaluation events from this adapter during the suspected compromise window to identify any actions that may have been executed without proper policy governance.

---

## 6. Penetration Testing

### 6.1 Program Overview

LAUP deployments must be subjected to a professional penetration test on an annual basis. The test verifies that the platform's security architecture as designed (in DOC-205 and DOC-201) is correctly implemented and that no exploitable vulnerabilities exist in the deployed configuration. The annual cadence is the minimum; organizations operating in regulated industries or handling sensitive data may require biannual testing.

Two options are available for satisfying the penetration testing requirement:

**Self-managed testing** using an approved third-party penetration testing firm. The organization engages the firm directly, provides them with the scope and methodology specified below, and manages the engagement. Findings are tracked and remediated internally.

**LAUP coordinated test program** (for organizations using LAUP's managed service offering). LAUP's security team conducts annual platform-level penetration tests of the shared infrastructure and provides customer-specific testing as a paid service for self-hosted components. Check LAUP's service catalog for availability.

### 6.2 In-Scope Components

The following components are in scope for every annual LAUP penetration test:

- All LAUP API endpoints, including the Policy Evaluation API, the Audit Query API, the HITL Approval API, the Emergency Control API, and all administrative APIs. The test must cover both authenticated and unauthenticated paths.
- Authentication and authorization mechanisms: SSO integration, OAuth 2.0 token issuance, mTLS validation for adapter connections, and the RBAC enforcement at each API endpoint.
- Audit log integrity: attempts to modify, delete, or insert historical audit log entries, and verification that the tamper-evidence mechanism correctly detects these attempts.
- Adapter registration: testing whether an unauthenticated or low-privilege actor can register a malicious adapter or modify an existing adapter registration.
- Policy injection: attempts to bypass policy evaluation by forging evaluation requests, modifying cached policy state, or exploiting race conditions in the evaluation path.
- Secret management: testing whether secrets stored in LAUP's secrets backend can be extracted by a user with less than `security-admin` privilege.
- Emergency control authorization: testing whether a user without `security-admin` privilege can activate or deactivate emergency controls.

### 6.3 Out-of-Scope Components

The following are explicitly out of scope for the LAUP penetration test:

- The AI tool vendors' own platforms (Claude, Cursor, GitHub Copilot, etc.). Testing those platforms requires separate agreements with each vendor and is governed by their own bug bounty and security testing programs.
- The developers' local workstation environments, except where the penetration test specifically requires verifying the security of the LAUP adapter installation on those workstations.
- External MCP servers that are registered with LAUP but whose security is the responsibility of the server operator.

### 6.4 Pre-Engagement Configuration

Before the penetration test begins, configure a test window in LAUP so that security monitoring alerts generated by penetration test activity do not create false-positive incidents that compete with real incidents for on-call attention:

```bash
laup security pentest-window \
  --start=2026-06-01T08:00:00Z \
  --end=2026-06-05T18:00:00Z \
  --tester-ip-ranges=203.0.113.0/24,198.51.100.0/24 \
  --reason="Annual penetration test — engagement REF-PENTEST-2026"
```

The pentest window configuration suppresses false-positive alerts for the specified IP ranges during the specified time window. It does not suppress all alerts: genuine incidents that coincide with the testing window must still be investigated. The window configuration is itself audit-logged.

Provide the penetration testing firm with:

- A test account with `org-admin` privilege for credentialed testing
- A test account with `developer` privilege for testing privilege escalation paths
- API documentation and the DOC-205 architecture document (mark the documentation as confidential)
- The test window reference number for their engagement records

Do not provide the break-glass credentials to the penetration testing firm. Testing of the break-glass procedure is conducted separately using internal resources.

### 6.5 Post-Engagement Remediation SLAs

All findings from the penetration test must be tracked in the organization's vulnerability management system and remediated within the following SLAs, measured from the date of the final penetration test report:

| CVSS Severity | Score Range | Remediation SLA |
|---------------|-------------|-----------------|
| Critical      | 9.0 – 10.0  | 72 hours        |
| High          | 7.0 – 8.9   | 7 days          |
| Medium        | 4.0 – 6.9   | 30 days         |
| Low           | 0.1 – 3.9   | 90 days         |
| Informational | N/A         | Next release    |

Critical findings must be escalated immediately to the CISO or equivalent executive and may require deploying an emergency stop or taking other interim containment measures while a permanent fix is developed.

All SLA compliance must be tracked and reported. Any finding that cannot be remediated within its SLA requires formal risk acceptance documentation signed by the appropriate organizational authority (CISO for critical and high; security manager for medium and low).

---

## 7. Vulnerability Management

### 7.1 Dependency Scanning

LAUP's build pipeline runs automated dependency vulnerability scanning on every build. For the Node.js components:

```bash
npm audit --audit-level=moderate
```

For the Python components:

```bash
pip-audit --requirement requirements.txt
```

Both scans run in CI on every pull request merge and every scheduled nightly build. Builds that introduce new high or critical vulnerabilities are blocked from merging until the vulnerability is resolved or formally accepted with a documented exception. This policy is enforced by the CI pipeline configuration; do not modify the pipeline to bypass the audit step without documented security team approval.

For self-hosted LAUP deployments, operators are responsible for running equivalent scans against their deployment. At minimum, run the dependency scanner weekly and after any dependency update:

```bash
laup security check-updates
```

This command checks the currently running LAUP version against the security advisory feed at `https://security.laup.dev/advisories` and reports any known vulnerabilities in the running version.

### 7.2 CVE Response SLAs

When a CVE affecting LAUP or its dependencies is identified — through the CI dependency scan, the LAUP security advisory subscription, external notification, or internal research — it must be remediated within the following SLAs, measured from the CVE disclosure date:

| CVSS Score    | Severity | Remediation SLA |
|---------------|----------|-----------------|
| 9.0 – 10.0    | Critical | 30 days         |
| 7.0 – 8.9     | High     | 60 days         |
| 4.0 – 6.9     | Medium   | 90 days         |
| 0.1 – 3.9     | Low      | Next scheduled release |

These SLAs apply from disclosure date, not from the date the organization discovers the CVE. Organizations are responsible for monitoring the advisory feed continuously to minimize the gap between disclosure and discovery.

For self-hosted deployments, the remediation action is typically a LAUP version upgrade that includes the patched dependency. Test the upgrade in a staging environment before applying it to production. LAUP's release notes flag which CVEs each release addresses.

### 7.3 Security Advisory Subscription

Subscribe to the LAUP security advisory feed to receive timely notification of vulnerabilities:

**Web feed**: `https://security.laup.dev/advisories`

**RSS feed**: `https://security.laup.dev/advisories/feed.rss`

**Email notifications**: Subscribe at `https://security.laup.dev/advisories/subscribe`

Advisories are classified using CVSS scores and include: a description of the vulnerability, the affected LAUP versions, the fixed version, and workarounds where available. Subscribe the security operations team's email alias, not an individual's email, to ensure continuity when team members are on leave.

For critical and high-severity advisories, LAUP also sends proactive notifications to the primary contact email on file for each registered organization. Ensure the contact email on file is monitored by the security team:

```bash
laup admin org contact-email set --email=security@example.com
```

### 7.4 Security Patch Deployment

When a security patch is available, deploy it through the standard change management process with an expedited timeline aligned to the CVE's severity SLA. For critical vulnerabilities, the 30-day SLA may require bypassing normal change approval processes; ensure your change management policy has a documented expedited path for security-critical patches.

For self-hosted deployments, verify that a new security patch is available:

```bash
laup security check-updates --include-security-patches
```

Apply the patch after staging validation:

```bash
laup upgrade --version=[patched_version] \
  --reason="Security patch for CVE-YYYY-XXXXX"
```

The upgrade command performs a rolling update with health checks at each step. If a health check fails during the upgrade, the upgrade pauses and the operator must make a decision to roll back or investigate. Roll back if there is any doubt:

```bash
laup upgrade --rollback \
  --reason="Health check failure during upgrade — rolling back pending investigation"
```

---

## 8. Compliance Reporting

### 8.1 SOC 2 Evidence Generation

LAUP generates structured SOC 2 evidence reports that consolidate the audit data needed for a Type II assessment. The report covers the period specified and includes: access control events, policy change events, emergency control usage, authentication events, and aggregate policy evaluation statistics.

To generate a SOC 2 evidence report for Q1 2026:

```bash
laup compliance report soc2 \
  --period=2026-Q1 \
  --output-format=pdf \
  --output-path=./soc2-evidence-2026-Q1.pdf
```

The report is structured around the SOC 2 Trust Services Criteria and maps each evidence type to the applicable criteria. Section mapping:

| SOC 2 Criteria Area                         | LAUP Evidence Type                                      |
|---------------------------------------------|---------------------------------------------------------|
| CC6.1 — Logical and Physical Access Controls| Role assignment history, SSO configuration, MFA status  |
| CC6.2 — New Account Provisioning            | User provisioning audit events, SCIM sync logs          |
| CC6.3 — Access Modification/Removal         | Role change and removal audit events                    |
| CC7.2 — System Monitoring                   | Alert configuration records, alert delivery logs        |
| CC8.1 — Change Management                   | Policy change request history, review approvals         |
| A1.2 — System Availability                  | Uptime metrics, emergency control activation events     |
| PI1.5 — Complete and Accurate Processing    | Audit log chain integrity verification results          |

The generated PDF includes a cover page identifying the period, the organization, and the LAUP version, followed by the evidence sections. For a Type II audit, generate reports at the end of each quarter and retain them per your document retention policy.

### 8.2 Audit Log Export for SIEM

LAUP's audit log export endpoint streams audit records in JSON Lines format for direct ingestion by SIEM platforms. This is the recommended approach for organizations that want continuous SIEM visibility rather than periodic batch exports.

To export audit log data for a specific time range:

```bash
laup audit export \
  --format=json \
  --since=2026-02-01T00:00:00Z \
  --to=2026-02-25T23:59:59Z \
  --output=./audit-export-2026-02.jsonl
```

For continuous SIEM ingestion, configure the export as a streaming pipeline. LAUP supports Splunk HEC, Elastic SIEM, and Microsoft Sentinel as native SIEM integration targets:

```bash
laup audit siem configure \
  --target=splunk \
  --hec-url=https://splunk.example.com:8088/services/collector \
  --hec-token-secret-name=splunk-hec-token \
  --filter=all
```

Once configured, the SIEM integration streams new audit events within 60 seconds of their creation. Verify the integration is delivering events:

```bash
laup audit siem status
```

The output shows: connection status, the timestamp of the last successfully delivered event, and the delivery lag (time between audit event creation and SIEM receipt). Delivery lag above 5 minutes warrants investigation.

### 8.3 GDPR Data Subject Requests

When a data subject (an individual developer whose personal data LAUP has processed) submits a right-of-erasure request under GDPR Article 17, LAUP supports erasure of all stored personal data associated with that user.

A GDPR erasure request removes:

- All entries in the memory layer associated with the user's identity
- The user's personal identifiers from future-facing records (the account itself)
- The user's display name and email from any LAUP-hosted configuration

The audit log is handled differently: the audit log is a compliance record and may be required to be retained for legal purposes. Rather than deleting audit log entries (which would break the tamper-evidence chain), LAUP pseudonymizes the user's identifier in the audit log, replacing it with a non-reversible hash. This preserves the audit chain's integrity and operational completeness while removing the personally identifying information.

To process a GDPR erasure request:

```bash
laup compliance gdpr-erasure \
  --user=[user_id] \
  --confirm \
  --reason="GDPR Art. 17 request received [date], ticket GDPR-2026-042"
```

The command outputs a summary of what was erased and what was pseudonymized, which should be retained as evidence that the request was processed. The processing itself is audit-logged in the management audit stream.

For subject access requests (GDPR Article 15, right of access), export all data associated with the user:

```bash
laup compliance gdpr-subject-access \
  --user=[user_id] \
  --output=./gdpr-sar-[user_id]-[date].json
```

### 8.4 PCI-DSS Considerations

If LAUP is deployed in an environment that is in scope for PCI-DSS (because AI agents governed by LAUP may interact with cardholder data environments), the following additional controls apply:

LAUP's audit log retention must be configured to compliance tier (7-year WORM retention) to satisfy PCI-DSS Requirement 10.7 (retain audit log history for at least 12 months, with at least the most recent 3 months immediately available).

All LAUP administrator accounts that can view audit logs containing cardholder data context must be considered in scope for PCI-DSS user account management requirements. This means MFA is not optional — it is required.

LAUP's mTLS requirement for adapter-to-platform communication satisfies PCI-DSS Requirement 4.2.1 (strong cryptography for transmission of cardholder data over open networks) for the channel between AI tool adapters and the LAUP policy API, provided TLS 1.3 is enforced (see Section 9).

Policy logs that record AI agent interactions with resources containing cardholder data must be retained and protected from unauthorized modification. LAUP's WORM storage and tamper-evident chaining satisfy the technical requirements of PCI-DSS Requirement 10.3 (protect audit logs from modification and unauthorized access).

Engage your QSA (Qualified Security Assessor) to determine the full scope of LAUP's PCI-DSS responsibilities in your specific environment; the above is guidance, not a definitive PCI-DSS compliance determination.

### 8.5 Cryptographic Chain Verification

Periodic manual verification of the audit log's cryptographic chain is a required operational practice, in addition to the automated daily verification. Run a manual full verification at least quarterly, and always before generating compliance reports:

```bash
laup audit verify --full
```

For large audit logs, the full verification may take several minutes. The output includes:

```text
Audit Log Integrity Verification
=================================
Organization: example-org
Verification started: 2026-02-25T10:00:00Z
Verification completed: 2026-02-25T10:03:47Z

Total entries verified: 4,827,341
Chain breaks detected: 0
Sequence gaps detected: 0
Hash verification failures: 0

Result: PASS — Audit log integrity verified. No tampering detected.
```

A `PASS` result from this command is the evidence that the audit log has not been tampered with. Retain this output alongside the SOC 2 evidence report for the corresponding period.

If the verification returns any failures, do not attempt to repair the chain. Treat it as an active security incident (Section 4.5), preserve the current state, and engage the security team for investigation.

---

## 9. Security Configuration Hardening

The following configuration settings represent the recommended security baseline for a production LAUP deployment. All settings marked as required must be in place before a production deployment is approved. Settings marked as recommended should be applied unless a documented exception exists.

### 9.1 TLS Configuration

**Required.** Enforce TLS 1.3 as the minimum protocol version for all LAUP API endpoints. TLS 1.2 must be disabled. Configure this at the ingress controller level, not within LAUP itself — LAUP's TLS policy enforcement requires the underlying infrastructure to honor the version restriction.

For NGINX ingress:

```nginx
ssl_protocols TLSv1.3;
ssl_prefer_server_ciphers off;
```

For AWS ALB, set the security policy to `ELBSecurityPolicy-TLS13-1-3-2021-06` or newer.

Verify the TLS version is enforced after any ingress configuration change:

```bash
openssl s_client -connect laup.example.com:443 -tls1_2 2>&1 | grep "no protocols available"
```

If the above command succeeds (connects using TLS 1.2), the configuration is incorrect.

### 9.2 Session Token TTL

**Required.** Configure the session token maximum lifetime to 8 hours. Shorter TTLs are acceptable and provide stronger security; longer TTLs increase the window during which a compromised token can be used.

```bash
laup admin config set \
  --key=auth.session_token_ttl_seconds \
  --value=28800 \
  --reason="Setting maximum session TTL to 8 hours per security baseline"
```

This setting affects all human user sessions. Service account tokens for automated integrations are governed by the OAuth 2.0 token TTL, which is separately configured and defaults to 1 hour (3600 seconds). Do not increase the service account token TTL; reduce it if the downstream integration supports shorter TTLs.

### 9.3 Rate Limiting

**Required.** API rate limiting must be enforced at the API gateway level (not within LAUP application code) to prevent abuse of the policy evaluation API, the authentication endpoints, and the audit export API.

Recommended rate limits per endpoint class:

| Endpoint Class                        | Rate Limit                  |
|---------------------------------------|-----------------------------|
| Policy evaluation API                 | 1,000 requests/minute per adapter |
| Authentication endpoints              | 10 requests/minute per source IP |
| Audit query API                       | 60 requests/minute per user |
| Audit export API                      | 5 requests/hour per user    |
| Administrative APIs (user management) | 30 requests/minute per user |
| Emergency control API                 | 5 requests/minute per user  |

The policy evaluation API rate limit is set per adapter to accommodate high-frequency tool use. If a single adapter is generating more than 1,000 evaluation requests per minute, investigate whether this represents legitimate use or a runaway loop.

### 9.4 Mutual TLS for Adapter-to-Platform Communication

**Required.** mTLS must be enabled for all adapter-to-platform communication. This is a foundational security control in LAUP's identity spoofing mitigation design (DOC-205 Section 10.2): the Policy Evaluation API validates the adapter's client certificate before processing any evaluation request.

Verify mTLS is enforced:

```bash
laup security mtls status
```

The output shows whether each registered adapter has a valid client certificate, its expiry date, and the last successful mTLS handshake timestamp. Adapters with certificates expiring within 30 days are flagged for renewal.

The LAUP CLI handles certificate rotation automatically via its background certificate management process. However, verify that the auto-rotation is functioning:

```bash
laup security mtls certificates --expiring-within=30d
```

Any certificate listed here must have an active auto-rotation scheduled. If not, trigger manual rotation:

```bash
laup security mtls rotate-certificate [adapter_id] \
  --reason="Pre-expiry rotation — auto-rotation not scheduled"
```

### 9.5 Fail-Closed Policy Mode

**Required.** The policy engine must be configured for fail-closed operation: when the policy store is unreachable, the policy cache is stale, or any evaluation error occurs, the default decision must be `deny`. This configuration is set in the policy engine's runtime configuration:

```bash
laup admin config set \
  --key=policy_engine.default_effect \
  --value=deny \
  --reason="Enforcing fail-closed baseline per security policy"
```

Verify the configuration is effective by simulating a policy store outage:

```bash
laup security test fail-closed
```

This command simulates a policy store connectivity failure and verifies that evaluation requests during the simulated outage return `deny` decisions. It is safe to run in a staging environment; do not run it in production during active developer sessions.

Do not configure `default_effect: allow` for any production scope. The allow default is appropriate only for sandboxed development environments where developer experience takes priority over security and where the consequences of a misfire are minimal.

### 9.6 CORS Configuration

**Required.** The LAUP Admin Web UI must restrict CORS to known origins only. Configure the allowed origins to include only the specific domains used to access the admin interface. Do not use wildcard origins (`*`) in a production deployment.

```bash
laup admin config set \
  --key=webui.cors.allowed_origins \
  --value="https://laup.example.com,https://laup-admin.example.com" \
  --reason="Restricting CORS to known admin origins"
```

The LAUP API's CORS policy is separate from the web UI's. The API should not be accessed from browser contexts directly; its CORS policy should deny all cross-origin requests:

```bash
laup admin config set \
  --key=api.cors.policy \
  --value=deny-all-browser-origins \
  --reason="API is not intended for direct browser access"
```

### 9.7 Security Headers

**Required.** The following HTTP security headers must be returned by all LAUP web endpoints. Configure these at the ingress controller or load balancer level.

**HTTP Strict Transport Security (HSTS)**: Instructs browsers to only access the site over HTTPS. Include subdomains and preload for maximum coverage:

```text
Strict-Transport-Security: max-age=63072000; includeSubDomains; preload
```

**Content Security Policy (CSP)**: Restricts the sources from which the admin web UI can load scripts, styles, and other resources. The policy should be as restrictive as the application allows:

```text
Content-Security-Policy: default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data:; connect-src 'self'; frame-ancestors 'none'
```

Adjust `connect-src` if the web UI makes API calls to a different origin (e.g., a separate API subdomain). Remove `'unsafe-inline'` from `style-src` if the application supports a nonce-based approach.

**X-Frame-Options**: Prevents the admin UI from being embedded in an iframe (clickjacking protection):

```text
X-Frame-Options: DENY
```

**X-Content-Type-Options**: Prevents MIME-type sniffing:

```text
X-Content-Type-Options: nosniff
```

**Referrer-Policy**: Limits referrer information sent when navigating away from the admin UI:

```text
Referrer-Policy: strict-origin-when-cross-origin
```

Verify headers are present after any ingress configuration change:

```bash
curl -sI https://laup.example.com | grep -E "Strict-Transport|Content-Security|X-Frame|X-Content|Referrer"
```

---

## 10. Security Review Checklist

This checklist must be completed before approving a LAUP deployment for production use. Each item must have a documented verification record. For organizations subject to formal change management, this checklist is the security sign-off gate.

The checklist is organized into functional areas. A reviewer from the security operations team must independently verify each item — self-certification by the deployment team is not sufficient for security-critical items.

### 10.1 Identity and Access Control

- [ ] **MFA enabled for all admin accounts.** Verify that every account with `org-admin` or `security-admin` role has MFA configured. Use `laup admin users list --role=org-admin` and `laup admin users list --role=security-admin`, then verify MFA status for each: `laup admin users mfa-status --email=[each_admin_email]`.
- [ ] **SSO configured and tested.** Verify that SSO is the primary authentication method and that direct password authentication is disabled. Log in using SSO from a non-privileged account to confirm the SSO flow works end to end. Verify `laup admin sso status` shows `direct_auth_enabled: false`.
- [ ] **SCIM provisioning validated.** If SCIM is configured, verify that a test user added to the IdP group appears in LAUP with the expected role within 5 minutes of provisioning.
- [ ] **Principle of least privilege confirmed.** Review the full user list (`laup admin users list`) and confirm that no user holds a more privileged role than their job function requires. Document any exceptions with justification.
- [ ] **Break-glass credentials secured and tested.** Confirm that break-glass credentials are stored in the approved secure location (not in a browser password manager, not in a shared document). Test the break-glass login procedure in a staging environment.

### 10.2 Policy Engine

- [ ] **Fail-closed mode verified.** Run `laup security test fail-closed` in a staging environment and confirm all evaluations return `deny` during the simulated outage. Review the `policy_engine.default_effect` configuration setting and confirm it is set to `deny`.
- [ ] **Org-scope baseline policies deployed.** Confirm that the organization's minimum required policies (protection of `main` and `production` branches, HITL requirements for database migrations, developer daily spend caps) are deployed and active. Run `laup policy effective --scope=org` and review the output.
- [ ] **Policy review workflow enabled for production projects.** Confirm that the review requirement is enabled for all projects designated as production. `laup admin config show --scope=project --scope-id=[prod_project_id]` should show `review_required: true`.

### 10.3 Audit Log

- [ ] **Audit log chain integrity verified.** Run `laup audit verify --full` and confirm the output shows zero chain breaks and zero hash failures. Retain the output as a pre-deployment baseline.
- [ ] **SIEM integration configured and delivering events.** Confirm `laup audit siem status` shows an active connection to the configured SIEM target and that the delivery lag is within the acceptable window (below 5 minutes).
- [ ] **Retention tier configured correctly.** Confirm that the audit log retention tier matches the organization's compliance requirements. Organizations subject to SOC 2 Type II or with 7-year retention requirements must have compliance tier configured: `laup admin config show --key=audit.retention_tier`.

### 10.4 Infrastructure Security

- [ ] **TLS 1.3 enforced.** Verify using the `openssl s_client -tls1_2` test described in Section 9.1 that TLS 1.2 connections are rejected.
- [ ] **mTLS enabled for all adapters.** Run `laup security mtls status` and confirm all registered adapters have valid client certificates with no certificates expiring within 30 days.
- [ ] **Security headers present.** Run the `curl -sI` command from Section 9.7 against the production admin UI URL and confirm all required headers are present.
- [ ] **CORS restricted to known origins.** Confirm the CORS configuration is set to a specific allowlist and not `*`.
- [ ] **Rate limiting active.** Verify rate limiting is configured at the API gateway and that the authentication endpoint rate limit is set to 10 requests/minute per source IP.

### 10.5 Backup and Recovery

- [ ] **Backup restoration tested.** Restore the LAUP configuration and audit data from backup to a staging environment and verify correctness. A backup that has not been tested is not a reliable backup. Document the restoration test result with the date and the version restored.
- [ ] **Recovery time objective verified.** Confirm that the time required to restore LAUP from backup to a fully operational state is within the organization's stated RTO for this service.

### 10.6 Security Testing

- [ ] **Penetration test completed with findings remediated.** Confirm that a penetration test meeting the scope requirements in Section 6.2 has been completed within the past 12 months and that all critical and high findings have been remediated. Medium findings should be remediated or have formal risk acceptance documentation.
- [ ] **Dependency scan passing.** Run `laup security check-updates` and `npm audit` / `pip-audit` against the deployment and confirm no high or critical CVEs are present in the running version.

### 10.7 Monitoring and Response

- [ ] **Security monitoring alerts configured and tested.** Run `laup security alerts test --severity=critical` and confirm receipt in all configured channels. Verify the alert routing configuration covers all alert categories in Section 4.
- [ ] **Incident response playbooks reviewed by SOC team.** Confirm that the SOC team has reviewed all four playbooks in Section 5 within the past 6 months and that the relevant CLI commands have been tested in a staging environment by on-call personnel.
- [ ] **Emergency control authorization tested.** Verify that the `security-admin` accounts designated for on-call duty can successfully invoke `laup policy emergency-stop` in a staging environment. Verify that `developer` role accounts receive HTTP 403 when attempting the same command.
- [ ] **Alert escalation path documented and tested.** Confirm that the PagerDuty (or equivalent) escalation policy routes critical LAUP alerts to the appropriate on-call rotation with a documented acknowledgment SLA.

---

*End of DOC-402: Security Operations Guide*

*This document is subject to annual review by the Security Operations Team. The next scheduled review date is 2027-02-25. For urgent corrections or updates, submit a change request to the security operations team with reference to this document ID.*

*Query version history: `laup docs history DOC-402`*
