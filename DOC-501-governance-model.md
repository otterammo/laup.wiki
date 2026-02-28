# DOC-501: Platform Governance Model

**Document ID:** DOC-501
**Status:** Active
**Version:** 1.0.0
**Effective Date:** 2026-02-25
**Owner:** Platform Steering Committee
**Review Cadence:** Annual

---

## Table of Contents

1. [Overview](#1-overview)
2. [Governance Structure](#2-governance-structure)
3. [RFC (Request for Comments) Process](#3-rfc-request-for-comments-process)
4. [Breaking Change Policy](#4-breaking-change-policy)
5. [Deprecation Policy](#5-deprecation-policy)
6. [Open Source Governance](#6-open-source-governance)
7. [Dispute Resolution](#7-dispute-resolution)
8. [Versioning and Compatibility Commitments](#8-versioning-and-compatibility-commitments)
9. [Roadmap and Prioritization Process](#9-roadmap-and-prioritization-process)
10. [Governance Review Cadence](#10-governance-review-cadence)

---

## 1. Overview

### 1.1 Why Governance Matters

The LLM Agent Unification Provider (LAUP) exists to solve a specific and serious problem: the fragmentation of the LLM agent ecosystem. Across the industry, agent frameworks, memory providers, tool registries, skill libraries, and policy enforcement layers have proliferated without coordination. Each vendor has made independent decisions about schema formats, API conventions, permission models, and orchestration protocols. The result is an ecosystem where agents cannot interoperate, adapters cannot be reused, and organizations are forced to rebuild integration logic repeatedly as they adopt new providers or frameworks.

LAUP addresses this by providing a unified abstraction layer — a canonical protocol, a standardized adapter interface, a portable skill schema, a shared memory context model, and a common policy enforcement architecture. But there is an inherent paradox in building a unification platform: without disciplined governance, the platform itself becomes a source of fragmentation. If standards drift between releases without notice, if breaking changes arrive without migration paths, if technical decisions are made without clear authority, and if the community cannot participate in shaping the platform's evolution, then LAUP will reproduce the exact problem it was designed to solve — simply one level of abstraction higher.

This document establishes the governance model that prevents that outcome. It defines who makes decisions, how those decisions are made, how the community participates in shaping the platform, how changes are communicated and managed, and how conflicts are resolved. The governance model is not aspirational. The structures, processes, timelines, and commitments described here are binding on all LAUP maintainers, contributors, and — where specified — all parties building on the platform.

### 1.2 Purpose of This Document

This document serves four concrete purposes.

First, it provides **clarity of authority**. Every significant decision about the platform has an owner. This document establishes who that owner is for different categories of decisions, eliminating ambiguity that would otherwise produce either gridlock or unilateral action.

Second, it provides **process predictability**. Developers and organizations building on LAUP need to trust that the platform will not change beneath them in disruptive ways. This document formalizes the RFC process, the breaking change policy, and the deprecation lifecycle so that all stakeholders can plan their own work against known constraints.

Third, it provides **community legitimacy**. LAUP's long-term health depends on participation from the broader developer and enterprise ecosystem. External contributors, adapter authors, enterprise customers, and open-source maintainers must trust that their input is taken seriously and that decisions are made through accountable processes. This document formalizes those pathways.

Fourth, it provides **governance accountability**. The governance model itself can fail, drift, or become outdated. This document establishes a review cadence and a change process for the governance model itself, ensuring that governance remains fit for purpose as the platform grows.

### 1.3 Applicability

This governance model applies to the entirety of the LAUP platform, including:

- The commercial LAUP product and its associated services, APIs, and tooling
- All open-source components published under the LAUP organization, including the core platform libraries, the Adapter SDK, the Skill Schema definitions, the Cedar policy integration layer, the Agent Handoff Protocol (AHP) specification, and the CLI toolchain
- Any reference implementations published by LAUP maintainers
- Any official extensions, plugins, or integrations maintained within the LAUP organization

Third-party adapters, skills, and integrations built against LAUP interfaces are not governed by this document, but they are affected by the compatibility commitments described in Section 8. Authors of third-party components are encouraged to follow the same RFC process when proposing changes that would require platform-level modifications.

---

## 2. Governance Structure

### 2.1 Platform Steering Committee (PSC)

The Platform Steering Committee is the ultimate decision-making authority for the LAUP platform. It holds final authority over platform direction, major version decisions, governance changes, and any matters that cannot be resolved within a Technical Working Group. The PSC is responsible for maintaining the coherence of the platform across all capability areas and for ensuring that LAUP's evolution serves both its commercial users and the broader developer ecosystem.

**Composition.** The PSC consists of five to seven members at any given time. The standing seats are as follows:

- **CTO or VP of Engineering** — a permanent seat held by the senior-most engineering leader within the LAUP organization. This seat cannot be delegated for extended periods; a temporary delegate may attend individual meetings but cannot hold a sustained voting seat.
- **Platform Lead** — the technical lead responsible for LAUP's overall architecture and roadmap. This is typically a Principal or Staff Engineer with cross-cutting responsibility across all capability areas.
- **Security Lead** — the engineer responsible for the platform's security architecture, including the Cedar policy integration layer, the permission model, and the coordinated disclosure process.
- **Two External Advisors** — individuals from the broader developer tooling ecosystem who are not employed by the LAUP organization. External Advisors serve two-year staggered terms, with initial terms determined by lot. They must have demonstrated expertise in at least one of: LLM infrastructure, developer platform design, distributed systems, or enterprise software governance. External Advisors are nominated by the PSC and confirmed by a two-thirds majority vote.
- **One Enterprise Customer Representative** — a rotating seat held by a representative from an enterprise customer organization. This seat rotates annually. The representative is nominated by the Customer Success organization from among customers with active enterprise agreements and significant production usage of the platform. The nomination is confirmed by a simple majority PSC vote.

The PSC may add one additional seat to accommodate specific expertise gaps, at the discretion of the standing PSC by a two-thirds vote.

**Meeting Cadence.** The PSC meets monthly. Meetings are closed to non-members unless the PSC specifically opens a session to external participants for consultation. Meeting minutes, excluding any commercially sensitive discussion, are published to the LAUP platform repository within five business days of each meeting.

**Decision Thresholds.** Routine decisions — including roadmap adjustments, RFC approvals for non-breaking changes, TWG charter updates, and personnel decisions for external seats — require a simple majority of PSC members present, provided quorum is met. Quorum is defined as four members for a six-member PSC, and five members for a seven-member PSC. Breaking changes as defined in Section 4, changes to this governance document, and changes to the platform's major version strategy require a two-thirds supermajority of the full PSC membership, regardless of attendance. Tie votes on simple majority decisions are resolved by the CTO or VP of Engineering.

**Recusal.** PSC members must recuse themselves from votes in which they have a direct commercial conflict of interest. The determination of conflict is made by the member themselves, with the remaining PSC members retaining the right to request recusal by a simple majority vote.

### 2.2 Technical Working Groups (TWGs)

Technical Working Groups carry out the detailed technical work of the platform. Each TWG is responsible for a defined capability area. TWGs make technical implementation decisions within their area, draft and review RFCs, and escalate policy or cross-cutting decisions to the PSC. TWGs do not set platform policy; that authority rests with the PSC.

The following five TWGs are established by this document. Additional TWGs may be created by PSC decision.

**Configuration and Schema TWG.** This group is responsible for the canonical instruction schema, the AHP schema, all LAUP configuration file formats, and schema evolution practices. It owns the formal definition of what valid adapter configuration looks like, how configuration is validated, and how schema versions are negotiated at runtime. It is the primary reviewer for any RFC touching field definitions, required vs. optional field distinctions, or serialization format choices.

**Skill Library and Portability TWG.** This group is responsible for the skill schema, the skill packaging format, the skill registry protocol, and the portability guarantees that make skills executable across different underlying frameworks. It defines what a compliant skill looks like, how skill metadata is structured, how skills declare their dependencies, and how the platform validates skill integrity.

**Memory and Context TWG.** This group is responsible for the memory context model, the interfaces through which agents read and write memory, the scoping rules for different memory tiers, and the integration protocols for memory providers. It owns the normalization layer between native memory representations and the LAUP canonical memory schema.

**Permission and Safety TWG.** This group is responsible for the Cedar policy integration layer, the LAUP permission model, the entity type definitions used in Cedar policies, and the runtime enforcement interfaces. It also owns the safety overlay architecture, including audit logging requirements and the deny-by-default policy evaluation semantics. This TWG coordinates with the PSC Security Lead on all matters touching the coordinated disclosure process.

**Agent Orchestration and Handoff TWG.** This group is responsible for the Agent Handoff Protocol (AHP), the orchestration interfaces through which agents spawn, delegate to, and receive results from other agents, and the state transfer mechanisms used during handoff. It owns the protocol versioning strategy for AHP and is the primary reviewer for any RFC that touches cross-agent communication or multi-agent topology.

**TWG Composition.** Each TWG consists of three to five engineers from the LAUP organization, plus a defined number of external contributor seats. External contributor seats are open to individuals with demonstrated expertise and contribution history in the TWG's area. External contributors may be from any organization, including commercial competitors, provided they agree to the TWG participation terms and any applicable CLA requirements. External seats are filled by TWG nomination with PSC confirmation. The number of external seats per TWG is set in the TWG charter, not to exceed two per TWG initially, with the ability to expand by PSC decision.

**TWG Meeting Cadence.** Each TWG meets bi-weekly. TWG meetings are open to observers by default. Meeting notes are published to the LAUP platform repository within five business days of each meeting. TWGs may hold additional working sessions as needed, with appropriate notice.

**Decision Scope.** TWGs make decisions about technical implementation within their assigned capability area. This includes: accepting or rejecting proposed approaches to solving technical problems, recommending RFC approval or rejection to the PSC for changes within their area, defining technical quality standards for contributions in their area, and assigning ownership of specific implementation tasks to contributors.

TWGs do not make decisions about: platform policy (which belongs to the PSC), cross-TWG dependencies without coordination with affected TWGs, breaking changes (which require PSC approval), or changes to the governance model itself.

**Escalation Path.** When a TWG cannot reach consensus on a technical decision after two bi-weekly meetings of active discussion, the TWG Chair may escalate to the PSC for adjudication. Escalation requires a written summary of the disagreement, the positions held by each faction, and the TWG Chair's recommendation. The PSC will respond within two weeks of a formal escalation.

---

## 3. RFC (Request for Comments) Process

### 3.1 Purpose and Scope

The RFC process is the formal mechanism through which changes to LAUP platform standards are proposed, reviewed, refined, and accepted. Any change to the canonical instruction schema, AHP protocol, skill schema, Cedar entity definitions, memory context model, Adapter SDK public interfaces, or CLI contract must go through the RFC process before implementation. This requirement applies equally to changes proposed by LAUP organization members and external contributors.

The RFC process is not a bureaucratic gate. It is a structured mechanism for capturing the full design intent behind a change, surfacing objections and alternatives before implementation begins, and creating a permanent record of why decisions were made. This record is part of the platform's institutional memory and reduces the risk of reverting mistakes that were already made and documented as mistakes.

The fast-track exception described in Section 3.8 is a narrow carve-out for genuine emergencies and does not represent a general license to bypass the process for expedient reasons.

### 3.2 Step 1: GitHub Discussion — Informal Proposal

The RFC process begins with an informal proposal posted as a GitHub Discussion in the LAUP platform repository under the "RFC Proposals" category. The proposal should describe the problem being solved, a rough sketch of the proposed solution, and any known alternatives. It does not need to be fully formed at this stage.

The purpose of the GitHub Discussion phase is to gather early signal before significant drafting effort is invested. The author should determine whether the problem is recognized by others, whether a similar proposal already exists or was previously rejected, and whether there are obvious objections or alternative framings that would substantially change the approach.

This phase lasts a minimum of two weeks from the date the Discussion is posted. The author may close the Discussion and proceed to Step 2 after two weeks if they have gathered sufficient feedback and wish to move forward. There is no requirement that the Discussion reach consensus before proceeding.

### 3.3 Step 2: RFC Draft — Formal Document

Following the GitHub Discussion phase, the author prepares a formal RFC document using the standard RFC template described in Section 3.9. The RFC is submitted as a pull request to the LAUP platform repository in the `rfcs/` directory, using the filename format `RFC-NNNN-short-title.md`, where `NNNN` is the next available RFC number assigned by a platform maintainer upon submission.

The RFC pull request is automatically tagged with the relevant TWG labels based on the capability area affected. If the RFC touches multiple capability areas, it is tagged for all relevant TWGs. The submitting author is listed as the RFC's primary contact.

Upon submission, a platform maintainer confirms that the RFC document is complete, assigns the RFC number, and posts a comment acknowledging the submission and identifying the assigned TWG reviewer(s). Incomplete submissions will be returned to the author with a list of required sections.

### 3.4 Step 3: TWG Review

Once the RFC is formally submitted and numbered, the relevant TWG takes ownership of the review. The TWG designates a shepherd — typically a TWG member who will be responsible for driving the review to completion. The shepherd is responsible for scheduling discussion of the RFC in TWG meetings, ensuring that technical objections are raised in writing as pull request comments, and communicating the TWG's position back to the RFC author.

The TWG review phase lasts a minimum of two weeks. During this period, any TWG member or external contributor may raise technical objections as pull request comments. The RFC author is expected to respond to objections, revise the RFC document accordingly, and indicate whether changes were made in response to specific feedback.

At the conclusion of the TWG review phase, the TWG takes one of four positions: recommend approval, recommend approval with required changes, request an extended review period (with written justification), or recommend rejection (with written rationale). A TWG recommendation is determined by simple majority vote of TWG members. External contributor seats have advisory votes that are recorded but do not count toward the binding majority.

If the RFC author disputes a rejection recommendation, they may request escalation to the PSC as described in Section 7.

### 3.5 Step 4: PSC Review

PSC review is required for all RFCs that propose breaking changes as defined in Section 4, and for any RFC that affects multiple capability areas and where the affected TWGs have not reached consensus. PSC review is optional but available for any RFC where the RFC author or a TWG requests it.

When PSC review is required, the PSC receives the RFC document, the TWG's written recommendation, and a summary of any unresolved objections. The PSC reviews the RFC at its next scheduled monthly meeting or, for urgent matters, in an asynchronous vote conducted over the PSC communication channel with a one-week window.

The PSC review phase lasts a maximum of one week for asynchronous review and is bounded by the next scheduled monthly meeting otherwise. The PSC may approve, approve with required changes, return to the TWG for additional work, or reject. PSC decisions are recorded in the meeting minutes or the asynchronous vote record, with written rationale.

### 3.6 Step 5: Final Comment Period

Following approval by the relevant TWG (and PSC, where required), the RFC enters a two-week Final Comment Period (FCP). The FCP is announced in the RFC pull request, in the LAUP community mailing list, and in the monthly community call announcement. During the FCP, any stakeholder — including external parties — may raise new objections.

A new objection raised during the FCP restarts the TWG review clock only if the objection introduces a substantive concern not previously raised or addressed. Minor objections, stylistic concerns, or objections that were already addressed during TWG review do not restart the clock. The TWG shepherd makes the determination of whether a new objection is substantive.

If no substantive new objections are raised during the FCP, the RFC is marked as Accepted at the conclusion of the two-week period. Acceptance is recorded as a merge of the RFC pull request into the main branch.

### 3.7 Step 6: Implementation

Following RFC acceptance, implementation is tracked in a GitHub milestone tied to the RFC number. The RFC document is updated to reference the milestone. Implementation pull requests must reference the RFC number in their description.

An RFC in the Accepted state represents a commitment by the platform to implement the described change, subject to resource constraints. If resource constraints require deferring an Accepted RFC, the PSC must acknowledge the deferral in writing and update the RFC status to "Accepted-Deferred" with an expected timeline.

An Accepted RFC may not be unilaterally reversed. If circumstances change and the platform determines that the RFC should not be implemented as written, it must be formally superseded by a new RFC that addresses the same problem differently, following the full RFC process.

### 3.8 Fast-Track Process for Security Fixes and Critical Bug Fixes

Security vulnerabilities and critical bug fixes that require immediate changes to platform interfaces bypass the standard RFC process. Fast-track changes may be implemented without prior RFC submission when:

- A change is required to address a confirmed security vulnerability reported through the coordinated disclosure process described in Section 6.6, or
- A change is required to correct behavior that is demonstrably incorrect and causing production failures in the platform or in a substantial number of deployed adapters.

Fast-track changes must be implemented under the principle of minimum necessary intervention — the change should be as small as possible to address the immediate issue. A post-hoc RFC is required within 30 days of a fast-track change shipping, documenting the change, the rationale for the fast-track designation, and any follow-up work required. The post-hoc RFC follows the standard process starting at Step 3 (TWG Review) and is a blocking requirement for the subsequent regular release.

### 3.9 RFC Template

All formal RFC documents must use the following template. Sections may not be omitted; if a section is not applicable, the author must state so explicitly with a brief explanation.

---

**RFC-NNNN: [Title]**

**Status:** Draft | Under Review | FCP | Accepted | Rejected | Superseded
**Primary Author:** [Name, affiliation]
**TWG:** [Assigned TWG(s)]
**Created:** [Date]
**Last Updated:** [Date]

**Abstract.** A concise summary of the proposed change, no longer than one paragraph. Should be understandable without reading the rest of the document.

**Motivation.** A clear description of the problem this RFC solves. Why is the status quo insufficient? What use cases are blocked or impaired? This section should make the case that the problem is real and worth solving, independent of the proposed solution.

**Detailed Design.** The complete specification of the proposed change. This section must be precise enough that a competent engineer could implement the change from this document alone, without additional design decisions. For schema changes, the full schema diff must be included. For API changes, the complete new API surface must be documented.

**Drawbacks.** An honest assessment of the downsides of this proposal. What are the costs of adopting this change? What additional complexity does it introduce? What known use cases does it make harder? Authors who claim no drawbacks will be asked to reconsider.

**Alternatives.** A description of alternative approaches considered and the reasons they were rejected. This section should demonstrate that the author has thought seriously about the problem space and has a principled reason for the chosen approach rather than simply the first approach considered.

**Unresolved Questions.** A list of questions that the RFC author acknowledges remain open. These are questions the author would like the TWG and community to help resolve during the review process. This section should be updated as questions are resolved.

**Reference Implementation.** A link to a proof-of-concept or reference implementation demonstrating that the proposed design is feasible. For early-stage proposals this may be deferred, but must be provided before an RFC can enter the Final Comment Period.

---

---

## 4. Breaking Change Policy

### 4.1 Definition

A breaking change is any change to the LAUP platform that requires existing adapter authors, skill authors, or policy authors to modify their implementations in order to maintain compatibility. This definition is intentionally inclusive. When there is doubt about whether a change is breaking, it must be treated as breaking.

The following are canonical examples of breaking changes:

- Removing a field from the AHP schema, the canonical instruction schema, or the skill schema, regardless of how frequently that field is used
- Renaming a field in any of the above schemas
- Changing the data type of an existing field in any of the above schemas
- Changing Cedar entity type names that are used in LAUP-managed policies or referenced in the permission model documentation
- Removing a required field and replacing it with an optional field with different semantics
- Changing the canonical instruction schema's required fields in any way, including adding new required fields
- Removing or renaming a public API endpoint in the LAUP platform or the Adapter SDK
- Changing the authentication or authorization requirements for an existing API endpoint
- Changing the serialization format expected or produced by an existing interface (e.g., moving from JSON to a different format for an existing endpoint without backwards compatibility)
- Modifying the error codes or error schema returned by existing endpoints in ways that would break existing error handling logic
- Changing the behavior of existing CLI commands in ways incompatible with existing scripts or automation

### 4.2 Non-Breaking Changes

The following changes are explicitly classified as non-breaking and do not require the notice period or PSC approval described in this section:

- Adding optional fields to existing schemas, provided that existing implementations that omit those fields continue to function correctly
- Adding new API endpoints that do not change existing endpoints
- Adding new Cedar entity types that do not change existing entity type names or semantics
- Adding new tool support in the adapter interface, where existing adapters are not required to implement the new tool
- Adding new CLI subcommands or new optional flags to existing CLI commands
- Fixing a bug where existing behavior was incorrect and the corrected behavior matches the documented specification; if the documented specification was wrong, this is treated as a breaking change
- Adding new error codes for new error conditions, provided that existing error handling logic does not need to be modified to handle the new codes

When a change falls in a grey area, the relevant TWG makes the initial classification. PSC may override that classification on appeal.

### 4.3 Notice Period

Breaking changes that affect adapter authors — meaning any change to the Adapter SDK public interface, the AHP schema, the canonical instruction schema, or any other interface that third-party adapter implementations depend on — require a minimum notice period of six months between the announcement of the change and its effective date.

Breaking changes that affect skill authors or policy authors, but that do not affect the adapter interface, require a minimum notice period of three months.

Notice periods begin on the date the RFC proposing the breaking change is formally accepted, not the date it is implemented. The announcement must include: a description of the change, the effective date, the RFC number, and a link to migration documentation or tooling.

The PSC may grant a shorter notice period for security-related breaking changes, but no shorter than one month, and only where a longer period would materially increase security risk to platform users.

### 4.4 Migration Support

For every breaking change, LAUP must provide at minimum one of the following before the change takes effect:

- Automated migration tooling accessible via the `laup migrate` CLI command that can transform existing configurations, schemas, or implementations to the new format without manual intervention
- Comprehensive written migration documentation that provides step-by-step instructions for updating each category of affected implementation, including code examples for each common pattern
- Both of the above, for changes affecting a large number of adapters or a complex migration path

Migration support must be available at the start of the notice period, not at the effective date of the change. The relevant TWG is responsible for reviewing migration support materials for completeness before the RFC can be accepted.

### 4.5 Version Support Policy

LAUP supports N-2 major versions at any given time, where N is the current major version. Adapters, skill packages, and policies written for version N-2 will receive security patches for any confirmed vulnerabilities in the platform that affect their compatibility. Version N-2 will not receive new features, performance improvements, or non-security bug fixes.

Support for version N-3 and earlier ends immediately upon the release of a new major version. Authors with implementations on unsupported versions are responsible for their own upgrade path. LAUP may, at its discretion, provide paid extended support for older major versions under commercial agreements, but makes no obligation to do so.

---

## 5. Deprecation Policy

### 5.1 Deprecation Announcement

When a feature, schema version, API endpoint, or platform capability is deprecated, the deprecation must be announced through three simultaneous channels:

**Release Notes.** The release notes for the version in which deprecation is announced must include a prominent section titled "Deprecation Notices" that lists each deprecated item, the reason for deprecation, the expected removal date, and the recommended replacement.

**Documentation.** All documentation pages for deprecated features must display a prominent warning banner at the top of the page, clearly stating that the feature is deprecated, identifying the version in which it will be removed, and linking to the recommended replacement.

**CLI Output.** Any CLI command that exercises deprecated functionality must print a deprecation warning to stderr at the time of invocation, including the feature name, the expected removal version, and the recommended replacement. This warning must be suppressible by a flag for use in automated pipelines, but must be on by default.

### 5.2 Deprecation Period

The standard deprecation period is a minimum of twelve months from the date of the deprecation announcement to the date of actual removal. This period may not be shortened for reasons of convenience, technical debt, or roadmap pressure.

The minimum deprecation period may be shortened to six months only where the deprecated feature poses a confirmed security risk, creates a significant obstacle to addressing a security vulnerability, or where maintaining the feature requires ongoing active effort that materially harms the security posture of the platform. Any shortened deprecation period requires PSC approval and must be documented in the RFC.

### 5.3 Deprecation Communication to Developers

To ensure that developers are aware of deprecated features they are actively using, LAUP provides automated deprecation reporting via the `laup deprecation-report` CLI command. When run in a project directory containing LAUP configuration, adapter implementations, or skill packages, this command:

- Scans the project for usage of any deprecated platform features, schema fields, API endpoints, or configuration options
- Produces a structured report listing each deprecated item found, the version in which it will be removed, and the recommended migration path
- Optionally produces this report in JSON format for integration with CI/CD pipelines

LAUP also maintains a deprecation mailing list. Developers who register their adapter or skill package in the LAUP registry will receive email notifications when a feature they are using is deprecated. Registration in the registry is voluntary but is a prerequisite for receiving these automated notifications.

### 5.4 Sunset

Actual removal of a deprecated feature — the sunset — may only occur after the full deprecation period has elapsed and only with explicit PSC approval in the release planning for the version that will perform the removal. The PSC approval must confirm that the deprecation period requirement has been met, that migration tooling or documentation remains available, and that the removal has been re-announced in the release notes for at least two consecutive releases before it takes effect.

If adoption data or community feedback suggests that a significant proportion of active users have not migrated away from a deprecated feature as the sunset date approaches, the PSC may extend the deprecation period. Such extensions must be announced through the same channels as the original deprecation announcement.

---

## 6. Open Source Governance

### 6.1 License

The core LAUP platform libraries, the Adapter SDK, the Skill Schema definitions, the AHP protocol specification, and the CLI toolchain are published under the Apache License, Version 2.0. This license is chosen deliberately for its permissiveness toward commercial use, its patent protection provisions, and its compatibility with a wide range of other open-source licenses.

Proprietary components of the commercial LAUP product — including hosted services, the commercial dashboard, advanced analytics, and enterprise-specific features — are not subject to this open-source license and are governed by commercial terms.

Any component published under a license other than Apache 2.0 must be explicitly identified as such in its repository, its release artifacts, and in LAUP's public license documentation. Changes to the license of any open-source component require a PSC supermajority vote.

### 6.2 Contributor License Agreement

All code contributions to LAUP open-source repositories require the contributor to sign the LAUP Contributor License Agreement (CLA) before their pull request can be merged. The CLA:

- Confirms that the contributor has the right to submit the code
- Grants LAUP a perpetual, irrevocable, worldwide license to use, reproduce, modify, and distribute the contribution under the Apache 2.0 license
- Does not transfer copyright ownership; contributors retain copyright in their contributions
- Is signed electronically through the CLA assistant bot on GitHub, triggered automatically on first pull request submission

Organizations contributing on behalf of their employees may sign a corporate CLA covering all employees. The corporate CLA process is managed by the LAUP legal team and is documented in the CONTRIBUTING file in each repository.

Contributions to documentation, test cases, and configuration files that do not contain code logic are exempt from the CLA requirement, but this exemption may be revoked for specific repositories by the relevant TWG if ambiguity arises.

### 6.3 Maintainer Responsibilities

Maintainers are individuals with elevated permissions in one or more LAUP open-source repositories. A maintainer's responsibilities include:

- Reviewing and merging pull requests within their area of ownership in a timely manner (target: two-week response time for initial review)
- Exercising judgment on code quality, security, and compatibility when reviewing contributions
- Participating in the RFC process for their TWG, including attending bi-weekly TWG meetings
- Triaging issues and pull requests assigned to their area
- Participating in release processes, including writing release notes for changes within their area
- Modeling the community behavior standards described in the LAUP Code of Conduct
- Proactively identifying and escalating security concerns through the appropriate channel

Maintainers hold commit rights in their assigned repositories. A maintainer who is also a TWG member holds a voting seat in that TWG as described in Section 2.2. Maintainer status does not automatically confer PSC membership.

### 6.4 Maintainer Selection

New maintainers are selected through a three-step process. First, the candidate must have an established track record of high-quality contributions in the area where maintainer rights are being granted. The minimum expected track record includes multiple merged pull requests of meaningful scope, active participation in RFC reviews, and community engagement — but these are guides, not rigid thresholds.

Second, an existing TWG member or maintainer nominates the candidate to the TWG. The nomination includes a written summary of the candidate's contributions and a statement of why they are ready for maintainer responsibilities. The TWG votes on the nomination by simple majority.

Third, the PSC confirms the appointment. PSC confirmation is normally a formality following a TWG nomination but may be withheld if the PSC has concerns about conflict of interest, security, or other matters outside the TWG's purview.

Maintainer status is not permanent. A maintainer who is inactive for more than six consecutive months — defined as no code reviews, no RFC participation, no issue triage, and no meeting attendance — will be moved to emeritus status after a written notice and a two-week response window. Emeritus maintainers may be reinstated through the same nomination process.

### 6.5 Fork Policy

The Apache 2.0 license explicitly permits forks of any LAUP open-source component. Forks are a healthy part of the open-source ecosystem, and LAUP does not impose restrictions beyond those inherent in the license.

Organizations creating forks are subject to the following:

- The fork must comply with the attribution requirements of the Apache 2.0 license, including preserving all copyright notices and the LICENSE file
- Forks may not use the LAUP name, logo, or brand in a way that implies endorsement by or affiliation with the LAUP organization, unless a trademark license has been granted
- Organizations wishing to use the LAUP name or brand for a fork or derivative product must apply for a trademark license from the LAUP organization; such licenses are granted at the discretion of the PSC, typically for compatible non-competing uses

LAUP encourages forks that experiment with approaches that do not fit the platform's scope, and maintains an open door for fork maintainers who wish to re-integrate improvements into the mainline through the RFC process.

### 6.6 Security Vulnerability Reporting

Security vulnerabilities in any LAUP open-source component or the commercial LAUP platform should be reported via email to `security@laup.dev`. This address is monitored by the Security Lead and a rotating on-call security responder. Reports should include a description of the vulnerability, a proof of concept or reproduction steps, and an assessment of potential impact.

LAUP follows a coordinated disclosure process with a standard 90-day window from the date of the initial report. Within this window:

- LAUP will acknowledge receipt of the report within two business days
- LAUP will communicate an initial assessment of the vulnerability within seven calendar days
- LAUP will work in private to develop and test a fix
- LAUP will coordinate with the reporter on the timing of public disclosure
- LAUP will credit the reporter in the security advisory unless the reporter requests anonymity

If a fix cannot be developed and shipped within the 90-day window, LAUP will communicate this to the reporter with an updated timeline and the reasons for the delay. LAUP may request an extension from the reporter; reporters are not obligated to grant extensions, but LAUP asks that they consider the impact on users.

LAUP does not pay bug bounties for open-source vulnerabilities, but does maintain a Hall of Thanks for security researchers who have contributed responsibly disclosed vulnerabilities.

---

## 7. Dispute Resolution

### 7.1 Principles

Disputes are an inevitable part of any collaborative platform. The dispute resolution process exists not to eliminate disagreement — disagreement is often productive — but to ensure that disagreements are resolved in a timely, documented, and accountable way. All parties in a dispute are expected to engage in good faith, represent their positions accurately, and accept the outcome of the resolution process.

Disputes must be distinguished from decisions. Not all decisions that a stakeholder dislikes constitute a dispute. A dispute is a situation where a stakeholder believes that the process was not followed correctly, that their legitimate interests were not considered, or that a decision was made outside the scope of the deciding body's authority. Disagreement with the outcome of a properly conducted process is not, by itself, grounds for a formal dispute.

### 7.2 Technical Disputes

Technical disputes are disagreements about technical implementation choices within a given capability area — for example, which serialization format to use, how a schema field should be typed, or what the behavior of an API should be in an edge case.

The relevant TWG is the primary decision-maker for technical disputes. When TWG members disagree, the TWG resolves the dispute by vote at a regularly scheduled meeting, with the result recorded in the meeting notes. If a TWG member believes that the vote was improperly conducted or that the decision exceeded the TWG's authority, they may appeal to the PSC in writing within two weeks of the TWG's decision.

The PSC will review the appeal at its next scheduled meeting or via asynchronous vote if the matter is urgent. The PSC's determination is final. The PSC will not re-litigate the technical merits of a decision that was made through a properly conducted TWG process; it will only intervene if the process was improper or the decision exceeded the TWG's authority.

### 7.3 Scope Disputes

Scope disputes concern what the LAUP platform should or should not do — questions of platform philosophy and strategy rather than technical implementation. Examples include: whether a proposed capability is within scope for the platform, whether LAUP should absorb a function currently handled by a category of third-party adapters, or whether a proposed integration creates an unfair competitive dynamic.

The PSC is the sole decision-maker for scope disputes. Any stakeholder — including external contributors and enterprise customers — may bring a scope dispute to the PSC by submitting a written description of the dispute and the stakeholder's position to the PSC chair. The PSC will respond with a written determination within 30 days.

### 7.4 External Contributor Disputes

Disputes involving external contributors — including disputes about whether a contribution was fairly rejected, whether a TWG decision was made in good faith, or whether a contributor was treated consistently with community standards — are handled as follows.

The TWG Chair for the relevant area mediates the dispute as a first step. The TWG Chair is expected to review the relevant pull request comments, RFC review notes, and any other communications, and to provide a written assessment of what occurred and whether the process was followed correctly. This mediation step must be completed within two weeks of the dispute being raised.

If the contributor is not satisfied with the TWG Chair's mediation, they may escalate to the PSC. The PSC will review the mediator's assessment and the contributor's response and issue a determination within two weeks. The PSC's determination may include remediation — for example, re-opening a pull request for fresh review — but will not mandate acceptance of a contribution on its merits.

### 7.5 Enterprise Customer Disputes

Disputes between enterprise customers and the LAUP organization regarding SLA commitments, commercial roadmap promises, data handling, or other matters governed by commercial agreements are handled through the commercial dispute resolution process, not through the governance process described in this document.

For disputes about platform direction or roadmap that are not governed by a commercial agreement — for example, a customer's concern that an announced breaking change will have disproportionate impact on their use case — the path is as follows. The customer raises the concern with their Customer Success contact. Customer Success escalates to the relevant TWG if the concern is technical, or to the PSC if the concern is strategic. Leadership of the LAUP organization may be engaged at the discretion of Customer Success. All such escalations must receive a substantive response within 30 calendar days of formal submission.

### 7.6 Dispute Resolution Timeline

All formal disputes must be resolved within 30 calendar days of formal escalation to the appropriate body. Formal escalation is defined as a written submission (email, GitHub issue, or equivalent) that clearly identifies the dispute, the parties, and the requested resolution. If a dispute cannot be resolved within 30 days, the resolving body must provide a written status update explaining the delay and committing to a revised resolution date.

---

## 8. Versioning and Compatibility Commitments

### 8.1 Platform Versioning

The LAUP platform uses Semantic Versioning 2.0.0 (semver). Under this scheme:

- **Major version** increments indicate breaking changes as defined in Section 4. A major version release may include multiple breaking changes from the accumulated set of accepted RFCs since the previous major release. Breaking changes are not introduced in minor or patch releases.
- **Minor version** increments indicate new features, new optional schema fields, new API endpoints, new Cedar entity types, and other backwards-compatible additions. Existing functionality must not be removed or broken in minor releases.
- **Patch version** increments indicate bug fixes, security patches, and documentation updates. Patch releases must not introduce new features or change behavior except where existing behavior was incorrect and the correction is aligned with the documented specification.

Pre-release versions (alpha, beta, release candidate) are designated by appending the appropriate pre-release identifier. Pre-release versions carry no compatibility commitments and must not be used in production deployments.

### 8.2 Adapter SDK Versioning

The Adapter SDK follows the same semver scheme as the platform. SDK major versions are aligned with platform major versions; an adapter built against SDK version 3.x will work with platform version 3.x. The N-2 support policy described in Section 4.5 applies to the SDK.

SDK minor versions may advance independently of platform minor versions to accommodate SDK-specific improvements that do not require platform changes. An adapter built against SDK version 3.2 must work with any platform version 3.x where x is greater than or equal to the SDK minor version requirement specified by the adapter.

The SDK changelog must explicitly document all public interface changes, including additions, to facilitate adapter authors in understanding what is and is not available in each version.

### 8.3 AHP Protocol Versioning

The Agent Handoff Protocol (AHP) is versioned independently of the platform. AHP versions are represented as `AHP/N.M`, where N is the major version and M is the minor version. AHP major versions may introduce breaking changes to the protocol; AHP minor versions add new optional fields or capabilities that are backwards-compatible with existing implementations.

At runtime, AHP version negotiation follows the handshake protocol defined in the AHP specification. Agents declare their supported AHP version range; the platform selects the highest mutually supported version for each session.

LAUP supports N-2 AHP major versions at any given time. AHP versions outside this range will not be accepted by the platform. Agents operating on unsupported AHP versions must upgrade before connecting to a platform instance running a current major version.

### 8.4 Skill Schema Versioning

Skill schema versions are represented in the `laup-schema-version` field of skill manifests. Backwards-compatible additions to the skill schema — new optional fields, new optional metadata — are allowed in minor platform releases and do not require a skill schema major version increment.

Breaking changes to the skill schema — removing fields, renaming fields, changing semantics, adding required fields — require a skill schema major version increment and must go through the full RFC process, including the six-month notice period applicable to adapter-impacting changes. Existing skills continue to function against the platform as long as their declared schema version is within the N-2 support window.

### 8.5 Cedar Policy Language Versioning

LAUP's permission model is implemented using Cedar. LAUP commits to supporting any version of Cedar that it ships in a platform release for a minimum of 24 months from the date of that platform release, regardless of what the upstream Cedar project does in the same period. If Cedar releases a new version that LAUP adopts in a new platform version, policies written against the previous Cedar version continue to be supported for the 24-month window.

Cedar entity type names and Cedar schema definitions that LAUP ships as part of its default policy set are subject to the breaking change policy in Section 4. Changes to Cedar entity type names require the standard notice periods and RFC process.

---

## 9. Roadmap and Prioritization Process

### 9.1 Annual Planning

Each year, the PSC and TWG leads conduct a structured annual planning process during the fourth quarter of the calendar year. This process results in the publication of a platform roadmap for the coming year, including major milestones, anticipated breaking change windows, and capability investments.

The annual planning process incorporates the following inputs:

- **Customer input**: structured interviews with a representative sample of enterprise customers, survey data from the broader developer community, and analysis of support ticket themes
- **Market analysis**: assessment of the LLM agent infrastructure landscape, competitive dynamics, and emerging standards activity in adjacent communities
- **Technical backlog**: accumulated technical debt, deferred RFC implementations, and TWG-identified capability gaps
- **Adoption data**: usage patterns from telemetry (where permitted), SDK download trends, registry growth, and community engagement metrics

The output of annual planning is a proposed roadmap document reviewed by the PSC. The roadmap is approved by PSC simple majority vote and published by January 31 of the planning year.

### 9.2 Quarterly Review

The PSC and TWG leads conduct a quarterly roadmap review at the beginning of each calendar quarter. The quarterly review assesses:

- Progress against the annual plan
- New data on developer adoption and community feedback since the last review
- Any significant changes in the technical landscape or competitive environment
- Escalated community or customer requests that merit roadmap consideration

The quarterly review may result in adjustments to roadmap priorities, timeline changes, or the addition of new items that were not anticipated in the annual plan. Significant adjustments — those that affect the timing of a major version release or that add or remove a major capability area — require PSC simple majority approval and must be reflected in an updated public roadmap within two weeks.

### 9.3 Public Roadmap

LAUP maintains a public roadmap at `https://roadmap.laup.dev`. The public roadmap is the authoritative statement of LAUP's current planning. Each item on the roadmap is tagged with one of three status designations:

- **Planned**: the item is committed to for the current annual plan but has not yet entered active development
- **In Progress**: active development is underway; a target release version is identified
- **Shipped**: the feature has been released; the roadmap entry links to the release notes

The public roadmap is updated within two weeks of any PSC-approved roadmap adjustment. Items are not added to the public roadmap until they have been approved through the quarterly review or annual planning process. Items in the RFC process that have not yet been approved are not listed on the public roadmap, though they may be tracked in the GitHub RFC backlog.

### 9.4 Community Input

Feature requests from the broader developer community are submitted via GitHub Discussions in the LAUP platform repository under the "Feature Requests" category. Maintainers are expected to respond to all feature requests with an initial acknowledgment within two weeks, even if the initial response is simply to confirm that the request has been recorded for roadmap consideration.

Feature requests that receive significant community engagement — measured by GitHub reactions, comments, and explicit votes — are escalated to the relevant TWG for assessment. The TWG assessment determines whether the request warrants RFC initiation, whether it is already addressed by existing plans, or whether it is outside the platform's scope.

LAUP hosts a monthly community call, announced via the community mailing list and the LAUP website. The community call is an opportunity for the platform team to share roadmap progress, for community members to raise concerns, and for TWG members to discuss active RFCs with the broader community. Call recordings and notes are published within five business days.

### 9.5 Enterprise Roadmap Requests

Enterprise customers with active commercial agreements may submit roadmap requests through a dedicated channel managed by Customer Success. Enterprise roadmap requests receive a written response from the relevant TWG lead or PSC member within 30 calendar days. The response indicates whether the request is: already on the roadmap, under consideration for the next planning cycle, out of scope, or available as a custom commercial engagement.

Enterprise roadmap requests do not automatically receive priority over community requests. They are factored into the annual planning process alongside all other inputs. LAUP does not accept payment for guaranteed roadmap inclusion; roadmap decisions are made through the governance process described in this section.

---

## 10. Governance Review Cadence

### 10.1 Annual Governance Review

The PSC conducts a formal review of this governance model once per calendar year, timed to coincide with the annual planning process. The annual governance review assesses:

- Whether the governance structures described in this document are functioning as intended
- Whether the decision-making bodies have the right composition and authority
- Whether the RFC process is operating at an appropriate pace and producing good outcomes
- Whether the breaking change and deprecation policies are being followed
- Whether the dispute resolution process has been effective
- Whether the versioning and compatibility commitments remain appropriate for the platform's maturity and ecosystem size

The output of the annual governance review is a written summary published to the LAUP platform repository, identifying any areas of concern and any proposed changes to the governance model.

### 10.2 Governance Changes

Changes to this governance model — including changes to the composition of decision-making bodies, changes to process steps, changes to timelines, or changes to binding commitments — require a full RFC process, beginning at Step 1 (GitHub Discussion) and including PSC review. Governance changes require PSC supermajority approval (two-thirds of full membership) rather than simple majority.

This requirement applies to all sections of this document. No part of the governance model may be amended by a unilateral decision of the PSC, a TWG, or any individual; all changes must go through the RFC process.

### 10.3 Version Control

This document is version-controlled in the LAUP platform repository at `docs/governance/DOC-501-governance-model.md`. The document version number in the header reflects the governance model version, not the platform version. All historical versions of this document are accessible through the repository's version history. The current effective version is always the version on the main branch.

The document version follows the same semver conventions as the platform: major versions for substantive changes to process, authority, or commitments; minor versions for clarifications, additions, and non-breaking updates; patch versions for corrections of errors.

### 10.4 External Advisory Board

In addition to the External Advisors who hold seats on the PSC, LAUP maintains an External Advisory Board (EAB) that meets once per year, typically in conjunction with the annual governance review. The EAB consists of five to ten individuals from the broader open-source, enterprise software, and LLM infrastructure ecosystem who are not employed by the LAUP organization and do not hold seats on the PSC.

The EAB reviews the governance model's practical health: whether the processes described here are functioning, whether the community perceives the governance as legitimate and accessible, and whether there are structural concerns about platform capture, conflicts of interest, or process erosion.

The EAB produces a written report following its annual meeting. This report is shared with the PSC and published in summary form in the LAUP platform repository. The PSC is not bound by EAB recommendations but must respond in writing to each recommendation, indicating whether it will be acted upon and, if not, why.

EAB members serve two-year staggered terms. They are nominated by the PSC and may be nominated by the community through a documented process. EAB members do not receive compensation for their service, but LAUP covers reasonable travel and accommodation expenses for in-person EAB meetings.

---

*This document is effective as of its publication date and supersedes any prior informal governance practices. All LAUP maintainers, contributors, and decision-making bodies are bound by the processes and commitments described herein.*

*Document ID: DOC-501 | Version: 1.0.0 | Effective: 2026-02-25 | Owner: Platform Steering Committee*
