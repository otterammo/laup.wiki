# DOC-102: Stakeholder & Persona Analysis

## LLM Agent Unification Provider (LAUP)

**Document ID:** DOC-102
**Series:** Phase 1 Requirements
**Status:** Draft
**Date:** February 2026
**Author:** LAUP Product Team

---

## Table of Contents

1. [Overview](#1-overview)
2. [Stakeholder Map](#2-stakeholder-map)
3. [Detailed Persona Profiles](#3-detailed-persona-profiles)
   - 3.1 Alex — Senior Software Engineer (Startup)
   - 3.2 Priya — Enterprise Security Engineer
   - 3.3 Marcus — Platform Engineer
   - 3.4 Sam — Open-Source Maintainer
   - 3.5 Jordan — Engineering Director
   - 3.6 Casey — Compliance Officer
4. [Journey Maps](#4-journey-maps)
   - 4.1 Alex: From Tool Juggler to Unified Workflow
   - 4.2 Marcus: From Configuration Maintenance to Governed Platform
   - 4.3 Casey: From Audit Anxiety to Policy Confidence
5. [Design Implications](#5-design-implications)
6. [Interview Research Notes](#6-interview-research-notes)

---

## 1. Overview

### Purpose

This document presents a structured stakeholder and persona analysis for the LLM Agent Unification Provider (LAUP). Its purpose is to anchor all subsequent product, architecture, and go-to-market decisions in a concrete, research-grounded understanding of who will use LAUP, what they are trying to accomplish, and what stands between them and success today.

Persona work serves a specific function in a platform product: it prevents the gravitational pull of building for the most vocal internal voices or the most technically interesting problems. The LLM agent ecosystem is filled with infrastructure challenges that are genuinely fascinating to engineers. Without deliberate grounding in user reality, a platform team can optimize for elegance at the expense of utility. These personas are designed to counteract that tendency by keeping the actual friction — the `.cursorrules` file that needs to be manually synchronized with `CLAUDE.md`, the audit log that does not exist, the $350/month per-developer spend that has no single dashboard — visible and concrete throughout the design process.

### How Persona Research Grounds Design Decisions

Each persona in this document is paired with explicit pain points mapped to the seven structural hurdles identified in the ecosystem analysis: configuration fragmentation, context and memory silos, skill lock-in, MCP re-configuration burden, inconsistent safety models, economic and operational overhead, and cognitive and workflow friction. This mapping is intentional. When the LAUP team debates which features to build first, the persona matrix provides a forcing function: which hurdles affect the most personas, and which personas represent the highest-value early adopters?

The journey maps in Section 4 extend this further by depicting the before-and-after workflow in enough specificity that design and engineering teams can trace requirements directly back to real user experiences. A feature like "unified instruction file synchronization" is not an abstraction; it is Alex not having to manually edit five files every time the team updates its coding conventions.

### Methodology

The personas in this document are constructed from synthesis of the ecosystem analysis documented in the LAUP source material (February 2026), which includes direct examination of nine major LLM coding tools: Claude Code, GitHub Copilot, Gemini CLI, OpenCode, Cursor, Windsurf, Aider, Continue.dev, and Devin. The structural pain points are derived from that analysis rather than from primary user interviews, which have not yet been conducted as of this writing. Section 6 of this document defines the primary research plan that would validate, refine, or challenge these hypotheses.

The personas are composites that represent real categories of users encountered in the wild — engineering teams running multi-tool AI stacks, security teams confronting agent permission gaps, compliance officers with no visibility into what AI tools are doing with company data, and open-source maintainers trying to share their workflows with contributors. The names are fictional; the problems are not.

---

## 2. Stakeholder Map

A stakeholder map for a platform product must distinguish between those who will use the platform directly, those who will decide whether it is purchased or adopted, those whose requirements must be satisfied even if they never log in, and those whose cooperation the platform depends on. LAUP has a richer stakeholder landscape than most developer tools because it sits at the intersection of engineering, security, finance, and compliance.

### 2.1 Internal Stakeholders

**Product Management.** The LAUP product team is responsible for translating the ecosystem fragmentation problem into a coherent product strategy. Product owns the roadmap, the feature prioritization framework, and the definition of success for each release. In the context of this document, product is both an author and a consumer: this analysis exists to inform product decisions, and product leadership should be held accountable to the persona insights documented here when making tradeoff calls.

**Engineering and Architecture.** The platform engineering team is building the infrastructure that LAUP depends on: the unified configuration schema, the skill portability layer, the MCP proxy, the permission enforcement engine, and the memory federation system. Engineering stakeholders have strong opinions about protocol choices, schema design, and API surface. Their interests are legitimate but must be balanced against user-facing utility. The risk here is over-engineering solutions to technically interesting problems while under-investing in the onboarding and integration experience that determines adoption.

**Security and Trust.** The internal security team sets the bar for what LAUP itself must satisfy before it can credibly offer a unified security layer to customers. If LAUP is to be the place where enterprise teams enforce consistent agent permissions, the platform must itself be auditable, operate with least-privilege principles, and meet enterprise security requirements (SOC 2, encryption at rest and in transit, RBAC, SSO). The security team's requirements for the platform are a proxy for what enterprise customers like Priya and Casey will require of it.

**Design and UX.** Developer tooling has historically underinvested in design. The persona profiles in this document are as much a brief for the design team as they are for engineering. Alex's cognitive friction, Marcus's configuration management burden, and Jordan's cost visibility needs all have design surface area. The UX team must translate these pain points into interaction patterns that reduce friction rather than adding a new coordination layer on top of an already complex stack.

**Go-to-Market (Sales and Marketing).** The GTM team needs to understand which personas represent the best early-adopter profiles, what messaging resonates with each, and what objections they will encounter. The willingness-to-pay and organizational budget authority sections of each persona profile are written specifically for the GTM audience.

### 2.2 External Stakeholders

**End Users: Individual Developers.** The people who interact with LAUP daily. Their adoption determines whether LAUP becomes a genuine part of the development workflow or an institutional mandate that gets bypassed. Developer tools live or die on whether individual contributors choose to use them when given a choice. Personas Alex, Sam, and (to a degree) Marcus represent this stakeholder class.

**End Users: Engineering Leaders.** Directors and senior managers who make tool selection decisions, hold budget authority, and define team standards. They may not use LAUP directly but will be the economic buyer and the champion for adoption. Jordan and Marcus (in his platform engineering capacity) represent this class.

**Enterprise Administrators.** The people responsible for deploying, configuring, and governing LAUP within an enterprise. This includes setting organizational permission policies, managing API key provisioning, configuring SSO, and maintaining compliance records. Priya and Casey represent adjacent versions of this role.

**Tool Vendors.** The companies building the nine tools LAUP seeks to unify: Anthropic (Claude Code), Microsoft/GitHub (Copilot), Google (Gemini CLI), Cursor, Codeium (Windsurf), Paul Gauthier (Aider), Continue.dev, Cognition (Devin). LAUP's relationship with these vendors is complex. Some will view LAUP as complementary infrastructure; others may view it as a threat to their differentiation. Vendor cooperation is necessary for deep integration but cannot be assumed. The architecture must be designed to function without vendor cooperation (through configuration-layer integration) while being designed to benefit when vendors do cooperate (through official APIs and partnerships).

**MCP Server Developers.** The open-source community building MCP servers for databases, APIs, file systems, and specialized tools. These developers are a critical ecosystem constituency. If LAUP's MCP proxy makes MCP servers more accessible (by solving the per-tool re-registration problem), the MCP developer community becomes a natural LAUP advocate. If LAUP breaks or fragments the MCP ecosystem, those same developers become critics.

**Open-Source Community.** The broader developer community that uses, contributes to, and publishes opinions about developer tooling. This community includes the maintainers of tools like Aider and Continue.dev, the engineers who write blog posts comparing AI coding tools, and the developers who build opinion on Twitter, Hacker News, and Reddit. LAUP's reputation in this community will significantly shape individual developer adoption, which in turn creates bottom-up pressure on enterprise purchasing decisions.

**Enterprise Security and Compliance Reviewers.** The InfoSec, GRC (Governance, Risk, and Compliance), and legal teams at prospective enterprise customers who conduct security reviews before approving new tools. These are not daily users, but their approval is a prerequisite for enterprise sales. They are implicitly represented by personas Priya and Casey.

---

## 3. Detailed Persona Profiles

### 3.1 Alex — Senior Software Engineer, Startup

**Role and Context**

Alex is a senior software engineer at a fifty-person B2B SaaS startup building a data pipeline product in TypeScript and Python. The company is Series A and growing fast. There is no dedicated platform engineering team; Alex and two senior colleagues effectively set the engineering standards for the whole organization. The team has adopted AI coding tools aggressively because the competitive pressure of a small team building against larger competitors demands it.

**Background and Technical Depth**

Alex has eight years of professional software development experience and is deeply comfortable in the terminal, in configuration files, and in thinking about system design. Alex adopted Claude Code when it launched and has spent significant time understanding its `CLAUDE.md` hierarchy, its hook system, and its skill invocation model. Alex is technically sophisticated enough to write custom hooks in shell scripts and to maintain a library of skills in `~/.claude/skills/`. This is not a casual user; Alex has invested meaningfully in optimizing the AI development workflow.

**Current Workflow: The Multi-Tool Reality**

Alex runs three AI tools simultaneously on a daily basis. Claude Code is the primary agentic tool for complex, multi-step tasks — refactoring a module, implementing a feature from a ticket, debugging a subtle race condition. Cursor is the IDE-layer tool for in-context, file-level completions and quick edits where switching to the terminal would break flow. Aider is used specifically for its two-model architect-plus-editor architecture on tasks where Alex wants high-quality planning separated from code generation — typically when designing a new API surface or making architectural changes to an existing module.

This combination is deliberate and reflects genuine capability differences between the tools. Claude Code's sub-agent `Task` system enables the kind of parallel workstreams that Cursor and Aider cannot match. Cursor's IDE integration provides inline completions that Claude Code's terminal UX cannot. Aider's architect model produces planning output that feels qualitatively different from a single-model approach.

**Pain Points Mapped to Structural Hurdles**

The sophistication of Alex's setup comes with a significant maintenance burden that is disproportionate to the value it provides.

The configuration fragmentation problem is Alex's most acute daily friction. The project has a `CLAUDE.md`, a `.cursorrules` file (migrating to `.cursor/rules/*.mdc`), and an `.aider.conf.yml` with a supplementary `CONVENTIONS.md` injected via the `--read` flag. All three encode the same core project context: the stack (TypeScript/Python), the testing conventions (Jest for unit tests, pytest for integration tests), the Git workflow (feature branches, squash merges to main), the API naming conventions, and the prohibition on certain patterns. When a team decision changes any of these conventions — which happens regularly in a fast-moving startup — Alex must manually update three or more files. There is no synchronization mechanism, no import model, no inheritance. This is purely manual work that creates meaningful risk of drift. In practice, the `.cursorrules` file is six weeks out of date with the `CLAUDE.md` because Alex forgot to update it after the team switched from Prettier to Biome.

The context and memory silo problem compounds this. Alex has built up significant context in Claude Code's `MEMORY.md` — architectural decisions, known bugs in specific modules, the reasoning behind certain patterns. None of this is accessible to Cursor or Aider. When Alex switches to Aider for an architectural planning session, Aider knows nothing about the context Claude Code has accumulated. The two-model architect session in Aider starts from zero every time. The knowledge Alex has accumulated is siloed in a single tool's memory system, which means the choice of tool for any given task is partly constrained by which tool holds the relevant context.

Skill lock-in affects Alex's prompt library. Alex has a library of Claude Code skills — slash commands invoked as `/skill-name` — for common operations: generating TypeScript interfaces from JSON schemas, producing test stubs in the team's specific pattern, formatting commit messages per the team's convention. These are stored as Markdown files in `~/.claude/skills/`. None of them are usable in Cursor or Aider. Alex has partially replicated some of these as Cursor Notepads (`@NotepadName`), but the duplication is imperfect and maintaining two versions is another form of manual overhead.

The MCP re-configuration burden is felt acutely. The team uses MCP servers for their internal data pipeline API and for their PostgreSQL database. Both MCP servers are registered in Claude Code's `settings.json`. When Alex tried using Cursor's MCP support, the same servers had to be registered again in Cursor's configuration. OpenCode, which Alex experiments with occasionally, requires a third registration in `~/.config/opencode/config.toml`. Three tools, three registration records, no shared configuration.

**What Success Looks Like**

For Alex, the ideal outcome is a single source of truth for project configuration that propagates automatically to all three tools. A change to the team's conventions should require editing one file, and that edit should flow to Claude Code's `CLAUDE.md`, Cursor's `.cursor/rules/`, and Aider's configuration without manual intervention. Beyond configuration sync, Alex wants a shared memory store that all three tools can read from and write to — so that context accumulated in Claude Code's long agentic sessions is available when Alex switches to Aider for planning. Alex also wants MCP servers registered once and available everywhere.

**Willingness to Pay and Budget Authority**

Alex currently spends approximately $200/month across the three-tool stack: Claude Code at a usage-based rate, Cursor Pro at $20/month, and Aider via direct Anthropic and OpenAI API costs. Alex is an individual contributor without formal budget authority, but in a fifty-person startup, senior engineers substantially influence tool adoption decisions. If LAUP's monthly cost for an individual license is below $50, Alex would adopt it on personal card and advocate for a team license. If the value proposition is clear and Alex's advocacy is sustained, the CEO or CTO will ratify the purchase.

**Adoption Barriers and Objections**

Alex's primary objection will be about trust and control. A platform that mediates between Alex's tools and the tools themselves introduces a new failure mode: if LAUP goes down, does Alex lose access to Claude Code? If LAUP's configuration sync is wrong, does it push a malformed `CLAUDE.md` that corrupts an active agentic session? Alex will also resist any solution that requires abandoning the current tool stack in favor of LAUP-native interfaces. Alex wants to keep using Claude Code, Cursor, and Aider exactly as they are today, with LAUP operating transparently underneath. Any friction in the "configure LAUP" step, or any requirement to change existing workflows significantly, will cause Alex to abandon the evaluation.

**Quote**

> "I've basically built my own platform on top of three tools that have no idea the others exist. The config drift alone would give a senior DevOps engineer nightmares. I'm duplicating my brain across three different file formats, and whenever I actually remember to update all of them I feel like I deserve a medal. The tools are individually incredible. The combinatorial overhead is a full-time job."

---

### 3.2 Priya — Enterprise Security Engineer

**Role and Context**

Priya is a senior security engineer at a two-thousand-person enterprise software company in the financial services sector. The company builds enterprise resource planning software and sells it to mid-market and enterprise customers in regulated industries. Priya's team of eight is responsible for application security, tooling security policy, and internal security architecture reviews for new technologies. Over the past eighteen months, Priya has become the company's de facto AI tools security lead — a title that exists nowhere in the org chart but has been forced into existence by the rapid proliferation of AI coding tools across the engineering organization.

**Background and Technical Depth**

Priya has eleven years of experience across application security, penetration testing, and security architecture. She holds a CISSP and is deeply familiar with threat modeling, data flow analysis, and enterprise security standards including SOC 2, ISO 27001, and the NIST Cybersecurity Framework. She is technically capable — she can read configuration files, understand API authentication models, and reason about data residency — but she is not a daily software developer and does not use AI coding tools herself.

**Current Workflow: The Policy Without Infrastructure Problem**

Priya's relationship with AI coding tools is governance-oriented rather than hands-on. The engineering organization at her company has adopted at least six AI tools organically: GitHub Copilot (approved and enterprise-licensed), Claude Code (used by approximately sixty engineers who have configured personal API keys with Anthropic), Cursor (used by approximately forty engineers, some with enterprise licenses, some on personal accounts), and smaller populations using Aider, Continue.dev, and Windsurf. Priya knows about these tools because she approved Copilot, discovered the others during a security audit that found unexpected API credentials in CI/CD pipelines and developer laptops.

Her current workflow is reactive and manual. When she discovers a new tool in use, she conducts a security review: reviewing the tool's data handling documentation, its privacy policy, whether data is sent to third-party model providers, whether the tool supports SSO, whether it logs actions taken, and whether any data residency restrictions are violated. She has no automated visibility into which tools are in use or what data they are accessing. Her "monitoring" is essentially periodic audits and reports from developers who choose to be transparent.

**Pain Points Mapped to Structural Hurdles**

The inconsistent safety models across tools represent Priya's primary professional problem. She has approved GitHub Copilot at the enterprise tier because it offers SSO, audit logs through GitHub's enterprise reporting, and clear data handling commitments. She cannot offer the same assurance about Claude Code, because Claude Code's permission model — `allowedTools`, `deniedTools`, `PreToolUse` and `PostToolUse` hooks — is configured per-developer in their local `~/.claude/settings.json`. There is no organization-wide enforcement layer. In theory, a developer could configure Claude Code to allow arbitrary shell execution with no pre-approval hooks. In practice, Priya has no way to audit what configurations are in place. Cursor, Windsurf, and Aider offer no meaningful permission infrastructure at all.

Configuration fragmentation compounds the governance problem. Because each tool uses a different configuration format — `settings.json` for Claude Code, Settings GUI for Cursor, `.aider.conf.yml` for Aider — Priya cannot write a single policy document that translates into enforceable controls across the tool stack. She can write a security policy document, but she cannot enforce it. She must translate her requirements into tool-specific configurations for each tool separately, communicate those configurations to developers, and then verify through spot audits that configurations are actually in place. This is a process built entirely on trust and goodwill.

The economic and operational overhead is felt differently by Priya than by Alex. Her concern is not personal cost but organizational risk surface. API keys scattered across developer laptops, stored in tool configuration files like `~/.claude/settings.json`, `~/.config/opencode/config.toml`, and `.aider.conf.yml`, represent credential management risk. When a developer leaves the company, key rotation is manual and not systematically tracked. When a tool sends a request to an external model API, it uses the developer's personal key — which means the company has no centralized audit trail of what data was sent to external services.

**What Success Looks Like**

Priya wants a single policy enforcement layer that sits between the engineering organization's AI tools and the underlying model providers. She wants to define, in one place, what tools each agent is allowed to use, what data agents are allowed to access, which model providers are approved, and what actions require human approval. She wants these policies to be enforced at the infrastructure level — not just communicated in a security memo that developers may or may not read — and she wants a centralized audit log that shows every consequential action taken by any AI tool across the organization. She also wants API key management centralized in a secrets manager that rotates credentials automatically and revokes them when an employee offboards.

**Willingness to Pay and Budget Authority**

Priya does not hold direct budget authority for tooling purchases, but her sign-off is a prerequisite for any tool to be approved for use in the enterprise. She has indirect power that exceeds her formal authority: tools she does not approve cannot be used, and tools she approves receive organizational support. She has influence over an information security budget of approximately $2 million annually, and enterprise security tooling at a two-thousand-person company routinely costs six figures per year. If LAUP can credibly satisfy the security requirements that currently prevent centralized AI tool governance, the business case she could make internally would be substantial.

**Adoption Barriers and Objections**

Priya's primary concern is the security posture of LAUP itself. A platform that intermediates between all AI tools and model providers becomes a high-value target. She will require LAUP to have completed a SOC 2 Type II audit, support SSO and SCIM provisioning, operate with least-privilege principles, provide data residency guarantees, and have a clear incident response process. A self-hosted deployment option would significantly reduce her objections, because it removes the concern about sending proprietary code through an external SaaS platform. She will also push back on any architecture where LAUP holds model API keys in its own credential store rather than delegating to an enterprise-approved secrets manager.

**Quote**

> "I approved Copilot because I could point to audit logs, SSO, and data processing agreements. For everything else, I'm writing security memos that go into a Confluence page nobody reads. I have engineers with Anthropic API keys in their shell dotfiles. I have no idea what data they're sending to these models. If we ever have to respond to a regulatory inquiry about our AI use, we are not prepared. Someone needs to build the compliance layer that the tools themselves refuse to provide."

---

### 3.3 Marcus — Platform Engineer

**Role and Context**

Marcus is a platform engineer at a two-hundred-person Series B company building a developer productivity platform. The company is itself a developer tools company — a useful detail, because it means Marcus's internal users are opinionated, technically sophisticated, and vocal about what they want from their tooling. Marcus manages internal developer experience for an engineering organization of approximately forty-five people. His responsibilities include CI/CD infrastructure, internal tooling, and increasingly, the AI tool stack that the engineering team depends on.

**Background and Technical Depth**

Marcus has seven years of experience in DevOps and platform engineering. He is fluent in Kubernetes, Terraform, GitHub Actions, and TypeScript, and he thinks naturally in infrastructure-as-code patterns. He adopted the platform engineering mindset before it had a name: his instinct is to build self-service infrastructure that empowers individual engineers while maintaining organizational standards and visibility. He has read the Model Context Protocol specification and understands the technical architecture of MCP at a level that most users do not.

**Current Workflow: Managing a Distributed Configuration Estate**

Marcus manages AI tool adoption for forty-five engineers who have collectively adopted five tools: GitHub Copilot (enterprise-licensed, managed centrally), Claude Code (adopted organically by about thirty engineers, using personal API keys or company cards depending on who you ask), Cursor (twenty-five engineers, mix of personal and team licenses), Continue.dev (ten engineers who prefer IDE integration with model choice flexibility), and Aider (five engineers who use it specifically for its two-model workflow). No two engineers use exactly the same configuration.

Marcus has attempted to standardize configurations by placing project-level configuration files in the company's monorepo: a `CLAUDE.md` in the repo root, a `.github/copilot-instructions.md`, a `.cursor/rules/` directory with four `.mdc` files defining team standards, and a `.continue/config.json`. He reviews and updates these files through a standard pull request process. The problem is that the files are not actually the same configuration — each tool's format encodes slightly different information, and maintaining parity across them is a continuous manual effort. The `.cursor/rules/*.mdc` files use YAML frontmatter with `globs` fields that have no equivalent in `CLAUDE.md`, meaning Cursor-specific rule targeting cannot be expressed in the Claude Code configuration. The `.continue/config.json` includes model selection and context provider configuration that is entirely absent from the Markdown files, because those tools don't support equivalent concepts in the same format.

Marcus also manages nine MCP servers that the team has developed or adopted: connections to the company's internal API, two PostgreSQL databases, a Jira instance, a GitHub repository index, a documentation site, a Slack integration, an observability platform, and a feature flag service. Every MCP-capable tool requires its own registration of these servers. Claude Code registers them in `settings.json`. Cursor registers them in Cursor's MCP configuration. OpenCode, which two engineers use, registers them in `~/.config/opencode/config.toml`. Marcus has written a shell script that generates tool-specific MCP configuration from a canonical YAML source file, but it is brittle, requires manual execution, and breaks when any of the tool vendors changes their configuration schema — which Cursor did twice in the past year during the migration from `.cursorrules` to `.cursor/rules/*.mdc`.

**Pain Points Mapped to Structural Hurdles**

The MCP re-configuration burden is Marcus's largest operational headache. Nine servers across four tools means thirty-six registration records that must be kept in sync. When the internal API server's endpoint changes, Marcus must update four files. When he adds a new MCP server, he must add it to four files. His shell script helps but does not eliminate the problem.

Configuration fragmentation affects Marcus at a team scale. He is not just maintaining his own configuration files; he is responsible for the canonical configuration files that forty-five engineers depend on. When a configuration file has a bug or falls out of sync, every engineer using that tool is affected. The lack of an inheritance or import model means he cannot define a canonical set of conventions once and have tool-specific files reference it.

The inconsistent safety model is a concern Marcus shares with Priya, but his perspective is operational rather than compliance-oriented. He wants to set guardrails that prevent engineers from accidentally doing destructive things with AI tools — pushing directly to main, running migrations in production environments, deleting files without confirmation. Claude Code's hook system gives him some purchase here: he can write `PreToolUse` hooks that enforce these guardrails for engineers using Claude Code. But those hooks do nothing for engineers using Cursor, Windsurf, or Continue.dev, which have no equivalent permission infrastructure. He is solving the same problem with entirely different tools for different subsets of the engineering organization.

Cognitive and workflow friction affects Marcus at the organizational level. Onboarding a new engineer to the team currently requires explaining five tools' configuration models, pointing them to five different configuration files in the monorepo, and hoping they read the documentation Marcus wrote in Confluence (they don't, consistently). New engineers start using tools with default configurations and then discover team conventions months into their tenure.

**What Success Looks Like**

Marcus wants to manage one canonical configuration for AI tools and have it propagate automatically to all five tools his team uses. He wants to define MCP servers once and have them available in every MCP-capable tool. He wants to write permission policies once and have them enforced across the full tool stack, not just in Claude Code. He wants a dashboard showing which tools which engineers are using, what their configurations look like, and — ideally — aggregate usage data that helps him understand which tools are actually providing value versus which ones are collecting subscription fees.

**Willingness to Pay and Budget Authority**

Marcus has direct budget authority for internal tooling up to approximately $5,000/month without additional approval. The current AI tool spend for the team is approximately $8,000-$10,000/month when combining enterprise licenses, personal API costs that get reimbursed, and the engineering time Marcus and one other person spend managing configurations. A LAUP license that reduces operational overhead and provides centralized management would be defensible at $2,000-$4,000/month for the team. Above that threshold, Marcus needs to build a business case for his VP of Engineering.

**Adoption Barriers and Objections**

Marcus's primary objection is reliability and vendor risk. His engineering team's productivity depends on these tools; a LAUP layer that introduces a new failure mode requires a strong reliability and uptime guarantee. He will ask about the self-hosting option immediately — not because cost is the driver, but because self-hosting eliminates the external dependency risk. His second objection is the migration effort: he has invested significant engineering time in his existing configuration management approach, and migrating to a new system has a real cost. The business case for LAUP must account for transition cost, not just steady-state benefit.

**Quote**

> "I maintain thirty-six MCP server registrations across four tools with a shell script held together with hope and string. Every time Cursor changes their config schema, my script breaks and I spend two hours debugging configuration YAML while my team files tickets asking why their database MCP isn't working. I don't want to be a configuration manager. I want to be a platform engineer."

---

### 3.4 Sam — Open-Source Maintainer

**Role and Context**

Sam is the primary maintainer of a widely-used open-source data validation library with 28,000 GitHub stars and approximately 150 active contributors. The library is written in Python and has a comprehensive test suite, a documentation site, and a plugin system that has spawned a minor ecosystem of third-party extensions. Sam maintains the library as a side project alongside a full-time job as a staff engineer at a mid-sized tech company. The maintenance work occupies fifteen to twenty hours per week.

**Background and Technical Depth**

Sam is a Python expert with twelve years of professional experience. Sam is deeply familiar with the library's codebase and has strong opinions about code quality, documentation standards, and contributor experience. Sam adopted AI coding tools specifically in the context of open-source maintenance, where the leverage of AI assistance — reviewing PRs, generating documentation, writing test stubs — is particularly high given the time constraints.

**Current Workflow: Asymmetric Knowledge and No Shareable Config**

Sam uses Claude Code as the primary tool for long-form tasks: reviewing large pull requests, implementing complex new features, and conducting refactoring sessions that span multiple files. Sam has built a sophisticated Claude Code configuration over two years: a hierarchical `CLAUDE.md` that encodes the library's conventions, a skill library in `~/.claude/skills/` with twelve custom slash commands (including a `/review-pr` skill that loads a PR's diff and produces structured feedback in the library's specific review format), and a detailed `MEMORY.md` that captures architectural decisions and known quirks in the codebase. Sam also uses Continue.dev for within-IDE tasks, leveraging its TypeScript slash commands to encode library-specific patterns that IDE contributors can also use.

The problem Sam faces is that this configuration exists entirely on Sam's machine. When a new contributor joins the project and wants to use AI tools to help, they start from scratch with default tool configurations. Sam's `CLAUDE.md` is committed to the repo — contributors can benefit from the project instructions. But Sam's skill library, memory, and Continue.dev slash commands are entirely local. A contributor using Claude Code has access to `CLAUDE.md` but not to Sam's twelve skills. A contributor using Continue.dev has access to the config committed to the `.continue/` directory, but the slash commands are defined as TypeScript functions in Sam's local environment, not in the repository.

**Pain Points Mapped to Structural Hurdles**

Skill lock-in is Sam's dominant pain point, and it manifests in an open-source context as a collaboration problem rather than a personal productivity problem. The `/review-pr` skill Sam uses daily — which produces structured, library-specific PR feedback — cannot be shared with contributors using different tools. A contributor using Cursor would need to replicate this as a Cursor Notepad with manually synchronized content. A contributor using Aider has no equivalent mechanism. Sam has documented the review format in a `CONTRIBUTING.md` file, but asking contributors to manually construct prompts from documentation defeats the purpose of having a skill library.

Configuration fragmentation limits Sam's ability to define a contributor AI experience. Sam can commit a `CLAUDE.md`, a `.github/copilot-instructions.md`, a `.cursorrules` (or `.cursor/rules/`), and a `.continue/config.json` to the repository. But maintaining four instruction files with synchronized content is a maintenance burden that compounds with every convention change. Sam has defaulted to maintaining only the `CLAUDE.md` comprehensively and letting the others fall behind, which means contributors using Cursor or Copilot are working with stale project context.

Context and memory silos mean Sam's accumulated project knowledge lives in `~/.claude/projects/*/memory/MEMORY.md` on Sam's personal machine. Contributors who begin a session with Claude Code on their own machine start with only the `CLAUDE.md` — they don't have Sam's memory of why the type system is structured the way it is, what the failed approaches to the current architecture looked like, or which edge cases have historically caused regressions. Sam has tried compensating by writing extensive code comments and documentation, but the dynamic, conversational context that lives in MEMORY.md has no equivalent shareable format.

**What Success Looks Like**

Sam wants a shareable configuration bundle: a single artifact that any contributor can adopt, regardless of which AI tool they use, that gives them access to the same project context, skill library, and conventions that Sam has. This bundle should live in the repository — version-controlled, reviewed through the PR process, and automatically available to anyone who clones the repo. Sam is also interested in a shared memory store that contributors can populate collaboratively: architectural decisions made during a session become available to all future contributors' sessions, not just stored on the session author's machine.

**Willingness to Pay and Budget Authority**

Sam's personal willingness to pay for tooling is moderate. As an open-source maintainer, Sam is cost-sensitive by habit. Sam would pay $20-$40/month for a personal LAUP account if it provided meaningful quality-of-life improvements. The more compelling value proposition for Sam is a free or deeply discounted tier for open-source projects — analogous to GitHub's free tier for public repositories. Sam's advocacy in the open-source community is disproportionately valuable relative to the revenue a single account generates; this is a standard open-source community investment calculation.

**Adoption Barriers and Objections**

Sam's primary concern is that LAUP must not require contributors to sign up for or configure anything to benefit from shared project context. The contributor experience must be seamless: clone the repo, open their AI tool of choice, and receive the benefit of the project's configured context automatically. Any friction in the contributor path will eliminate adoption among the casual contributor base. Sam is also concerned about vendor lock-in at the platform level — replacing tool-specific lock-in with LAUP-specific lock-in is not an improvement. The shared configuration format must be open, documented, and exportable.

**Quote**

> "I have twelve slash commands that make PR review actually useful for this library. They encode two years of learning about what makes a good contribution here. They live on my laptop. Every contributor who wants to help starts from a blank prompt. I've tried to document the review format, but 'here's a markdown file explaining how to prompt an AI' is not the same as 'here's the thing that actually works.' I can't share what I know in a way that other tools can consume."

---

### 3.5 Jordan — Engineering Director

**Role and Context**

Jordan is the Director of Engineering at a three-hundred-person SaaS company building a B2B analytics platform. Jordan manages four engineering teams totaling thirty software engineers, and is responsible for engineering culture, team performance, and tooling strategy. Jordan reports to the CTO and has a seat at the senior leadership table. AI tool adoption has become a significant leadership topic over the past year — the CTO has made "AI-augmented engineering" a stated organizational priority, and Jordan is accountable for translating that priority into actual productivity improvements.

**Background and Technical Depth**

Jordan was a software engineer for nine years before moving into engineering management. Jordan still reads code regularly, participates in architecture reviews, and has a working understanding of how AI coding tools function technically. Jordan is not configuring `CLAUDE.md` files personally, but could if needed. The technical depth matters here because Jordan is skeptical of vendor claims and can evaluate them with more sophistication than a purely business-oriented buyer.

**Current Workflow: Visibility Without Control**

Jordan's team collectively spends approximately $350/month per developer on AI tools — approximately $10,500/month for the thirty-person team, or $126,000 annually. This figure is an estimate, not a measured number. It is assembled from GitHub Copilot enterprise invoices (clean and centralized), Cursor invoices from team leads who expense personal accounts (inconsistent and irregular), and rough estimates of Anthropic API costs that engineers incur through Claude Code (largely invisible, paid on personal cards and reimbursed on expense reports with varying degrees of accuracy).

Jordan's visibility into what the team is getting for this investment is minimal. GitHub Copilot provides acceptance rate metrics through the GitHub dashboard — Jordan can see that Copilot suggestions are accepted approximately forty-two percent of the time, but has limited ability to connect this to business outcomes. Claude Code and Cursor produce no centralized usage analytics. Jordan cannot answer a reasonable CFO question — "What is our AI tools ROI?" — with anything more precise than anecdote and proxy metrics.

Jordan also faces a tooling standardization problem. Different teams use different tools, which means onboarding a new engineer requires them to learn the tooling conventions of their specific team. An engineer transferring between teams must adapt to different tool configurations and different conventions for how AI tools are integrated into the development process. The cognitive overhead of inter-team transfers is higher than it would be if there were organizational standards.

**Pain Points Mapped to Structural Hurdles**

Economic and operational overhead is Jordan's primary concern, and it manifests in three dimensions. First, the absolute cost is significant and growing — $126,000/year is a meaningful line item that requires justification. Second, the cost is not centrally visible, which makes it impossible to optimize or allocate. Third, the spend is fragmented across multiple billing relationships, making total cost of ownership analysis a manual exercise. Jordan believes the team is likely paying for duplicate capabilities — tools that overlap significantly in what they provide — but lacks the usage data to confirm this or rationalize the stack.

Cognitive and workflow friction affects Jordan at an organizational level. The diversity of tool configurations and conventions across teams creates onboarding friction, makes cross-team knowledge transfer harder, and means that Jordan cannot define organizational AI tool standards that translate into consistent engineering behavior. When Jordan says "we use AI-assisted code review," that means five different things to five different teams.

The inconsistent safety model is a latent concern that became more acute after a near-miss incident: an engineer running an autonomous Claude Code session accidentally deleted a set of database migration files that were under active development by another engineer. The deletion was caught before it caused a production issue, but the incident raised questions about what guardrails were in place. The answer, it turned out, was: almost none, and entirely dependent on individual engineers' local configurations.

**What Success Looks Like**

Jordan wants two things. First, a unified cost dashboard: a single view of total AI tool spend, broken down by team, by tool, and by individual contributor, with trend lines and anomaly detection. This is a CFO conversation enabler — it transforms an estimate into a number. Second, organizational configuration standards: the ability to define team-level or organization-level AI tool conventions that propagate automatically to engineers' tool configurations, replacing the current system where each team maintains its own idiosyncratic configuration files.

**Willingness to Pay and Budget Authority**

Jordan has full budget authority for tooling decisions up to $15,000/month. Above that threshold, Jordan needs CTO approval. The current AI tool spend of approximately $10,500/month is already approved implicitly, because it has accumulated gradually through individual expensing. A consolidated LAUP invoice at $8,000-$10,000/month that replaced the current distributed spending would not require additional budget — it would be a rationalization of existing spend, potentially with cost savings. Jordan's primary economic argument to the CTO would not be cost reduction but cost visibility and ROI measurement capability.

**Adoption Barriers and Objections**

Jordan's primary objection is implementation risk. Changing the tooling for thirty engineers simultaneously is a large operational change. If LAUP's rollout disrupts developer workflows — even temporarily — it will generate significant pushback from engineering team leads and could damage Jordan's relationship with the teams. Jordan will require a phased rollout strategy, the ability to pilot with one team before expanding, and clear rollback procedures. Jordan will also push back on any pricing model that is not predictably structured — variable per-seat pricing that fluctuates with usage creates CFO problems. A flat per-seat monthly fee is strongly preferred.

**Quote**

> "I am spending something like a hundred and twenty-five thousand dollars a year on AI tools and I cannot tell the CFO what we got for it. I cannot tell you which tools my teams actually use versus which ones they're subscribed to. I cannot tell you whether we're paying for five different things that do the same thing. I know we have a near-miss because someone's AI tool deleted migration files, and when I asked what safety controls were in place the answer was 'none that we know of.' I need visibility and I need standards. Right now I have neither."

---

### 3.6 Casey — Compliance Officer, Fintech

**Role and Context**

Casey is a Compliance Officer at a four-hundred-person fintech company that provides payment processing infrastructure to e-commerce businesses. The company is licensed as a money services business in thirty-two US states and operates under GDPR for European customers. Casey's team of six is responsible for regulatory compliance, data governance, vendor due diligence, and audit readiness. Casey does not have an engineering background but works closely with the engineering leadership team and has developed functional literacy in software systems through years of conducting technical compliance reviews.

**Background and Technical Depth**

Casey has twelve years of compliance and regulatory experience, with specific depth in GDPR, PCI DSS, and US financial services regulation. Casey understands data flows, data residency requirements, encryption standards, and audit trail requirements well enough to conduct vendor assessments without relying entirely on engineering interpretation. Casey is currently conducting a formal assessment of the company's AI tool landscape after a question from the company's external auditors during the most recent SOC 2 audit: "What controls do you have over AI tool access to cardholder data?"

**Current Workflow: Compliance Inventory in a Moving Landscape**

Casey's current workflow for AI tool compliance is a vendor assessment process: for each tool in use, Casey or a team member reviews the vendor's privacy policy, data processing agreement, and security documentation; maps data flows to identify whether regulated data categories could flow through the tool; assesses whether the tool meets data residency requirements; and determines whether the tool provides the audit trail evidence necessary for regulatory examination.

The problem is that this process was designed for a world where the company made deliberate, top-down decisions about which tools to use. AI coding tools have been adopted bottom-up, by individual engineers who downloaded a tool, configured an API key, and began using it. Casey discovered during a recent internal audit that engineers using Claude Code were, in some cases, loading code files that included configuration values — which in some edge cases included environment variables with payment API credentials — into the AI tool's context. Whether this data was transmitted to Anthropic's API is unknown, because there is no logging of what data was sent to external AI providers. Casey also has no systematic way to know which tools are in use, because adoption has been organic rather than governed.

**Pain Points Mapped to Structural Hurdles**

The inconsistent safety model is Casey's central concern, but the framing is different from Priya's security focus. Casey is concerned specifically with auditability. When an external auditor asks "what AI tools had access to cardholder data?" Casey needs an answer that is specific, documented, and defensible. The current answer is: "We believe the following tools are in use, based on incomplete inventory. We do not have centralized logs of what data was sent to these tools." This answer is not acceptable to regulators.

Context and memory silos create a specific compliance risk that is not immediately obvious. When Claude Code writes facts to `MEMORY.md` — which could include information about database schemas, API structures, or system architecture that is considered sensitive — that memory file persists across sessions and potentially accumulates regulated information over time. The location of this file (`~/.claude/projects/*/memory/MEMORY.md`) is on the engineer's local machine, outside of any enterprise data management framework. Casey has no visibility into what is in these memory files, no ability to enforce data retention policies on them, and no mechanism to purge them if a data subject exercises a right-to-erasure request.

Configuration fragmentation creates a secondary compliance problem: because each tool uses its own configuration format, there is no central point where Casey can review what data categories each tool has access to. Claude Code's `allowedTools` in `settings.json`, Cursor's configuration through its Settings GUI, and Aider's `.aider.conf.yml` are all different, non-standardized formats. Generating a compliance inventory requires tool-specific knowledge to parse each format.

Economic and operational overhead manifests for Casey as vendor management overhead. Each tool represents a separate vendor relationship that requires its own data processing agreement (DPA), privacy assessment, and periodic review. Six tools means six DPAs, six annual security questionnaires, six sets of documentation to maintain. As the number of tools grows, the compliance overhead grows proportionally.

**What Success Looks Like**

Casey wants two core capabilities. First, a complete, real-time inventory of which AI tools are in use across the engineering organization, along with a log of what data categories each tool accessed during each session. This provides the audit trail evidence that external auditors require. Second, a unified vendor relationship: rather than maintaining separate DPAs with six AI tool vendors, Casey wants to maintain a DPA with LAUP, with LAUP acting as a data processor that manages the downstream tool relationships through its own vendor program. This reduces the vendor management overhead to a single relationship.

Casey also wants data residency controls — the ability to configure LAUP to route model API calls only through providers and infrastructure in approved geographic regions — and a data classification layer that prevents certain categories of data from being included in AI tool context based on regulatory classification.

**Willingness to Pay and Budget Authority**

Casey does not make tooling purchase decisions but has significant blocking authority — a compliance hold can prevent a tool from being approved for use or require remediation before continued use is permitted. Casey's implicit power is over the roughly $10,000-$15,000/month the company spends on AI tools; if Casey issues a compliance hold on tools that lack adequate audit trails, that spend would either stop or migrate to a LAUP-mediated solution. Casey can initiate a vendor assessment for LAUP and, if approved, advocate to the COO for adoption. The economic buyer would be the VP of Engineering, but the compliance hold risk gives Casey significant leverage.

**Adoption Barriers and Objections**

Casey's primary objection is the standard compliance reviewer's concern: LAUP as a data intermediary introduces a new point of data exposure. If LAUP itself has a security incident, a much larger volume of sensitive data is at risk than in the current fragmented arrangement. Casey will require evidence of LAUP's security posture before recommending it: SOC 2 Type II report, penetration test results, a clear data processing agreement, and evidence of data minimization practices. Casey will also push for a self-hosted deployment option and will be skeptical of any architecture where LAUP retains copies of AI tool session content.

**Quote**

> "An auditor asked me last quarter what AI tools have had access to cardholder data. I could not answer the question. I still cannot answer the question. I know we use six tools. I know engineers paste code into them. I know some of that code includes configuration files. Beyond that, I have privacy policies and vendor documentation and nothing that resembles an actual audit trail. If we ever face a regulatory inquiry, 'we weren't sure which tools had access to what data' is not a compliance posture. It is a liability."

---

## 4. Journey Maps

Journey maps trace the full sequence of actions, thoughts, and friction points that a persona experiences when pursuing a specific goal. The maps presented here follow a before/after structure: the current fragmented experience, then the LAUP-enabled future state. Both are grounded in the specific tools, file formats, and pain points documented in the ecosystem analysis.

---

### 4.1 Alex: From Tool Juggler to Unified Workflow

**Goal:** Update the team's coding conventions after a decision to switch from Prettier to Biome for JavaScript/TypeScript formatting, and ensure all AI tools reflect the new standard.

**Before LAUP — Current Fragmented Workflow**

Alex begins by opening `CLAUDE.md` in the text editor. The file is approximately two hundred lines and includes a section on formatting conventions that references Prettier. Alex updates this section to reference Biome, updates the command examples accordingly, and commits the change. This part takes roughly fifteen minutes, including the time to recall the exact Biome configuration flags the team is using.

Alex then needs to update `.cursorrules` — or rather, the team is mid-migration to `.cursor/rules/*.mdc`, so there are two places to check. The legacy `.cursorrules` file has a formatting section that references Prettier. The `.cursor/rules/typescript.mdc` file — created during the partial migration — also has a formatting reference. Alex updates both. The `.mdc` format requires careful handling of the YAML frontmatter; Alex accidentally introduces a formatting error on the first attempt that causes Cursor to silently ignore the file, requiring a debugging session of approximately twenty minutes to diagnose.

Next is `.aider.conf.yml`. Aider does not directly encode formatting conventions in its YAML config, but Alex has a supplementary `CONVENTIONS.md` that is loaded via the `--read` flag. This file also references Prettier. Alex updates it. Fifteen minutes, straightforward.

Alex then updates Continue.dev's `.continue/config.json`. The context providers are fine, but the slash command that generates component scaffolding includes a comment about Prettier. Alex updates the comment in the TypeScript function definition, rebuilds, and verifies the change. Twenty minutes, including the TypeScript toolchain warm-up time.

Aider's `.aider.conf.yml` also has a global configuration at `~/.aider.conf.yml` that includes some formatting notes. Alex updates this as well. Ten minutes.

The MCP servers do not need to change. The skill library in `~/.claude/skills/` has three skills that mention Prettier in example code. Alex updates two of them but misses one. This will cause a confusing interaction six weeks from now when Alex runs the `/scaffold-component` skill and it generates a Prettier configuration comment.

Total elapsed time for the convention update: approximately ninety minutes. Time that was directly productive work: approximately thirty minutes. The remainder was navigating between files, remembering which file encodes what, debugging a Cursor configuration error, and locating all the places where the old convention was referenced.

**After LAUP — Unified Workflow**

Alex opens LAUP's configuration interface — either a web UI or a CLI command — and navigates to the project convention file. This is a single, tool-agnostic configuration document written in a shared schema. Alex updates the formatting convention section: one change, one location. Alex commits the change through LAUP's interface (or it integrates with the existing Git workflow).

LAUP synchronizes the change to all connected tools. The `CLAUDE.md` in the repository is regenerated with the updated convention. The `.cursor/rules/typescript.mdc` file is regenerated. The `CONVENTIONS.md` injected into Aider sessions is regenerated. The Continue.dev configuration is updated. The process takes a few seconds in the background. Alex receives a notification that synchronization is complete and all tools are current.

LAUP also scans the skill library for references to the updated convention and flags potential inconsistencies. Alex reviews the flag, confirms the `/scaffold-component` skill needs updating, edits it in the skill library interface, and LAUP propagates the update.

Total elapsed time: approximately fifteen minutes. Actively productive work: fifteen minutes.

**Friction Points Eliminated**

The Cursor `.mdc` YAML frontmatter debugging session is eliminated — LAUP owns the format translation layer and handles tool-specific format nuances. The risk of missed updates in locally stored skill files is reduced by LAUP's consistency checking. The cognitive overhead of maintaining a mental map of which tool stores which configuration is replaced by a single interface.

---

### 4.2 Marcus: From Configuration Maintenance to Governed Platform

**Goal:** Add a new MCP server for the team's internal feature flag service, and enforce a new organizational policy that prevents AI agents from running database migration scripts without human approval.

**Before LAUP — Current Fragmented Workflow**

Marcus begins with the MCP server addition. He writes the MCP server configuration entry: a JSON object with the server name, command, arguments, and environment variables. He must add this entry to four places.

First, the Claude Code configuration in `~/.claude/settings.json` — or rather, in the project-level settings file, since Marcus wants this to be a project-scoped configuration available to all engineers. This means the `settings.json` at the repository root. He adds the `mcpServers` entry. Claude Code uses a specific JSON schema for this; Marcus references the documentation.

Second, the Cursor MCP configuration. Cursor stores MCP configuration in a different location and a slightly different format — the same semantic content but with different key names. Marcus adds the entry, tests it, and realizes the environment variable handling is different from Claude Code's. Claude Code interpolates environment variables in MCP config; Cursor requires them to be defined differently. He spends twenty minutes resolving this.

Third, OpenCode's `~/.config/opencode/config.toml`. This is a TOML format, not JSON. Marcus must translate the configuration to TOML syntax. The semantics are the same; the format is different. Fifteen minutes.

Fourth, Marcus wants to add the server to his shell script that generates tool-specific MCP configuration from a canonical source. He updates the canonical YAML file and regenerates. The script works, but this is the fourth configuration it maintains, and each time a vendor changes their schema, the script breaks.

For the permission policy, Marcus faces a more fundamental problem. Claude Code supports `PreToolUse` hooks — Marcus can write a hook that intercepts `Bash` tool calls, checks the command for migration patterns (e.g., commands matching `alembic upgrade` or `python manage.py migrate`), and returns exit code 2 if not in an approved workflow context. He writes this hook, tests it, and deploys it via the Claude Code configuration. This takes approximately three hours including testing.

But the hook only works for Claude Code. Engineers using Cursor, Windsurf, or Continue.dev for similar tasks have no equivalent control. Marcus cannot write a Cursor or Windsurf hook — those tools don't have hook systems. He writes a documentation policy instead, but he knows from experience that documentation policies without technical enforcement are unreliable.

Total time for the MCP addition: approximately two hours. Total time for the permission policy: approximately three hours, with known gaps in enforcement coverage.

**After LAUP — Governed Platform**

Marcus opens LAUP's MCP server registry. He adds the feature flag MCP server once: name, command, arguments, environment variable handling. He marks it as available to all tools in the project configuration. LAUP propagates the registration to Claude Code's `settings.json`, Cursor's MCP configuration, and OpenCode's `config.toml` automatically, handling the format translation internally. Total time: fifteen minutes.

For the permission policy, Marcus opens LAUP's policy configuration interface. He creates a new policy rule: "Before any agent executes a command matching the pattern `(alembic|manage.py migrate|flyway|liquibase)`, require human approval." He sets the scope to the production environment context and enables the rule for all connected tools. LAUP implements this at the infrastructure level — when a tool attempts to execute a matching command through LAUP's permission layer, the request is intercepted, a notification is sent to the designated approver, and execution is blocked pending approval.

This policy applies across Claude Code, Cursor, Windsurf, and any other connected tool — not because each tool implements a hook, but because LAUP mediates at a level below the individual tools. Total time for the policy: thirty minutes.

**Friction Points Eliminated**

The format translation overhead between JSON, TOML, and tool-specific schema variants is eliminated. The manual synchronization step in the shell script is replaced by automatic propagation. The incomplete permission enforcement — hooks for Claude Code only — becomes complete coverage across all tools.

---

### 4.3 Casey: From Audit Anxiety to Policy Confidence

**Goal:** Respond to an auditor's question about AI tool access to cardholder data with documented, defensible evidence.

**Before LAUP — Current Fragmented Workflow**

Casey begins by attempting to construct an inventory of AI tools in use. Casey emails five engineering team leads asking them to list the AI tools their team members use. Responses come back over three days and are inconsistent: some team leads list tools they believe are in use, others list only approved tools, and one team lead lists tools they personally use without accounting for team members. Casey triangulates this with expense reports (to identify tool subscription reimbursements), the GitHub organization's installed apps, and a prior security audit report that Priya's team conducted six months ago.

The resulting inventory is a spreadsheet with nine rows — each tool, with a confidence level (high, medium, low) indicating how certain Casey is that the inventory is complete. Medium confidence on four tools. Low confidence on two. Casey notes that confidence is fundamentally limited by the absence of automated visibility.

Casey then attempts to assess data flow risks for each tool. For GitHub Copilot, this is straightforward — the enterprise tier has a data processing agreement, data residency options, and clear documentation on what data is transmitted. Casey spends two hours on this and produces a defensible assessment.

For Claude Code, the assessment is more complex. Code files are loaded into context. Memory files in `~/.claude/projects/*/memory/MEMORY.md` may accumulate information about the codebase. Whether any of this includes cardholder data depends entirely on individual engineer behavior, which Casey cannot audit. Casey documents a "cannot confirm" status for cardholder data access by Claude Code, which is a regulatory problem.

For Cursor and Windsurf, similar "cannot confirm" assessments apply. For Aider, the assessment is complicated by the two-model architecture — the architect model and the editor model use different API endpoints, potentially different providers, and the configuration varies by individual engineer's `.aider.conf.yml`.

Casey compiles a twenty-page compliance report and submits it to the auditors. The report documents known tool inventory with confidence levels, identifies gaps in audit trail evidence, and recommends a remediation plan. The auditors accept the report but flag the audit trail gap as a finding requiring remediation within ninety days.

Total time for the assessment: approximately thirty hours over two weeks.

**After LAUP — Policy Confidence**

Casey opens LAUP's compliance dashboard. The dashboard shows a real-time inventory of all AI tools connected to LAUP — every tool configured by every engineer in the organization that routes through LAUP's permission and proxy layer. Casey can see tool names, user counts, and last-active timestamps. The inventory is complete by construction: tools that are not connected to LAUP are not in use under the organizational policy (which requires all AI tool usage to go through LAUP).

Casey navigates to the audit log. The log shows every agent session, every tool call made by an AI agent, and the context categories associated with each session. LAUP's data classification layer has been configured to flag sessions that include files matching patterns associated with payment processing (e.g., files containing PAN data patterns, files in directories labeled as payment-related in the repository configuration). Casey can filter the log to show only sessions involving potentially regulated data categories.

Casey exports the audit log for the relevant period, generates a compliance report from the LAUP dashboard, and reviews the data flow summary: which tools accessed which data categories, which sessions involved potentially regulated data, and what actions were taken. The report is automatically formatted with the evidence the auditor requires.

Total time for the compliance response: approximately four hours, with higher confidence in the result than the thirty-hour manual effort produced.

**Friction Points Eliminated**

The reliance on manual email surveys and expense report analysis for tool inventory is replaced by automated, real-time visibility. The "cannot confirm" status on data access risk is replaced by actual session logging with data classification. The auditor finding on audit trail gaps is remediated.

---

## 5. Design Implications

The six personas and three journey maps reveal specific requirements that must shape LAUP's product strategy and technical architecture. This section consolidates those implications into actionable design guidance.

### 5.1 The Synchronization Layer Must Be Transparent

Alex's journey map makes the primary design requirement clear: configuration synchronization must be automatic, bidirectional, and transparent. It cannot require engineers to learn a new primary workflow — they must continue using their existing tools (Claude Code, Cursor, Aider) exactly as they do today. LAUP operates beneath the tools, not instead of them. The practical implication is that LAUP must write tool-specific configuration files in the formats those tools expect — not ask engineers to migrate to a LAUP-native format. LAUP owns the format translation layer. Engineers should be able to opt into LAUP configuration management for an existing project and see their existing tool configurations brought into sync, without a migration that requires rewriting configuration from scratch.

### 5.2 MCP Registry Is a High-Value, Low-Effort Win

Marcus's journey map demonstrates that a unified MCP server registry — where servers are registered once and propagated to all MCP-capable tools — is a clearly bounded, high-value feature. The pain is acute (thirty-six registrations maintained by a shell script), the solution is well-defined (a registry with format-specific exporters for Claude Code JSON, Cursor JSON, OpenCode TOML), and the benefit is immediate and measurable. This should be among the first features available in LAUP's early access program. The MCP registry also serves as an onboarding hook: the first time an engineer connects LAUP to their project, the MCP registration benefit is immediately visible and tangible.

### 5.3 Permission Enforcement Must Operate Below the Tool Layer

Priya, Marcus, and Casey all require permission enforcement that applies consistently across all tools, not just those that have hook systems. Claude Code's `PreToolUse` hooks are an excellent model — but they only work for Claude Code. The design implication is that LAUP cannot implement permissions by writing hooks into individual tools; it must implement permissions at the infrastructure layer. For tools that route API calls through LAUP's proxy, permissions can be enforced by the proxy. For tools that make direct API calls (Aider, some Cursor configurations), a different enforcement mechanism — potentially a local daemon that mediates tool execution — may be required. This is a significant architectural constraint that must be addressed in the platform's foundational design, not as a feature addition.

### 5.4 Skill Portability Requires a Canonical Format, Not a Lowest-Common-Denominator Format

Sam's pain points highlight that skill portability cannot mean reducing all skills to what the least-capable tool can represent. Claude Code's skills are rich: they can invoke sub-agents, chain tools, and produce structured output. Continue.dev's slash commands are TypeScript functions with full programmatic capability. Cursor's Notepads are static Markdown documents. A skill portability format that exports to Cursor Notepads will be a lowest-common-denominator format that destroys the value of sophisticated skills.

The design implication is that the skill portability layer must support capability-level targeting: a skill author defines the skill's intent and behavior, and the portability layer generates tool-specific implementations that match each tool's capability level. A skill exported to Claude Code might use sub-agents; the same skill exported to Cursor might be a Notepad with a simplified workflow; the same skill exported to GitHub Copilot might be a custom instructions addendum. This is complex, but the alternative — forcing all skills to Notepad-level capability — eliminates the value proposition for power users like Alex and Sam.

### 5.5 The Cost Dashboard Is Jordan's Primary Interface

Jordan does not need to understand LAUP's configuration synchronization architecture or skill portability model. Jordan's interface to LAUP is an executive dashboard: total AI tool spend, breakdown by team and by tool, trend lines, and anomaly detection. This dashboard should be designed as a first-class product surface, not as an administrative reporting screen. The data that populates it — API call logs routed through LAUP's proxy, per-seat subscription management, model cost attribution — is a natural output of LAUP's infrastructure role. But turning that data into a compelling executive interface requires deliberate design investment. The CFO conversation Jordan needs to have should be achievable by exporting a single PDF from the LAUP dashboard.

### 5.6 Compliance Must Be Designed In, Not Added On

Casey's requirements are not features that can be bolted on after the core platform is built — they are architectural constraints. The audit log must be comprehensive and tamper-evident from day one. Data classification must be configurable before the platform is deployed in regulated environments. The data processing agreement and vendor security documentation must be available before enterprise sales conversations begin. LAUP's relationship with regulated-industry customers depends on being able to answer Casey's question — "What AI tools had access to what data during this period?" — with documented evidence, not approximation. This means the logging architecture, data residency controls, and DPA must be part of the platform's initial launch scope, not a roadmap item.

### 5.7 The Self-Hosting Option Is an Enterprise Table-Stakes Requirement

Three of the six personas — Priya, Marcus, and Casey — express explicit preference for or requirement of a self-hosted deployment option. The reasoning differs across personas: Priya wants to eliminate the concern about code traversing an external SaaS platform; Marcus wants to eliminate the external dependency risk; Casey wants to maintain data residency guarantees within the company's own infrastructure. The self-hosting option should be prioritized in the enterprise deployment roadmap. It does not need to be available at launch, but it should be a credible commitment on the roadmap, with a defined architecture (containerized deployment, Helm chart, documented integration with enterprise secrets managers) available before major enterprise sales conversations close.

### 5.8 Onboarding Must Deliver Value Within the First Session

Sam's requirements for the contributor experience, and Alex's likely reaction to onboarding complexity, both point to the same design constraint: LAUP must deliver visible, immediate value within the first session. For an individual engineer like Alex, this means: connect LAUP to a project, and within minutes, the MCP servers registered in Claude Code are also available in Cursor, the `CLAUDE.md` and `.cursorrules` are synchronized, and the configuration management problem is visibly, tangibly reduced. For a platform engineer like Marcus, this means: connect LAUP to the monorepo, define the canonical MCP registry, and watch it propagate to all tools immediately. The first-session experience is the primary driver of individual adoption and internal advocacy. Long-term retention follows from genuine configuration value; initial adoption requires immediate gratification.

### 5.9 Open-Source Community Investment Is a Growth Strategy

Sam's persona represents a specific go-to-market opportunity: open-source projects as early-adopter and community-building vehicles. A free or significantly discounted tier for public open-source repositories — with the requirement that the LAUP configuration is committed to the repository and visible to contributors — creates a distribution mechanism. Every contributor who clones a LAUP-configured open-source project and benefits from the shared configuration is a potential personal user. The open-source community's endorsement or criticism will substantially shape individual developer adoption, which in turn drives bottom-up enterprise purchasing. This is a standard developer tools go-to-market pattern, and LAUP should execute it deliberately.

---

## 6. Interview Research Notes

The persona profiles in this document are synthesized from the ecosystem analysis and represent well-grounded hypotheses about user needs, pain points, and priorities. They are not, however, validated by primary research. This section frames the interview program that would confirm, challenge, or materially revise these hypotheses before the product enters active development.

### 6.1 Primary Research Objectives

The interview program has three objectives. First, to validate that the seven structural hurdles identified in the ecosystem analysis are actually experienced as pain by the target user segments — that they are not theoretical problems but felt friction in daily work. Second, to prioritize those hurdles by severity and frequency, which the secondary research cannot do: the ecosystem analysis identifies that all seven hurdles exist, but does not tell us which ones drive the most frustration or the most willingness to pay. Third, to surface needs and use cases that the persona hypotheses miss — problems that real users have that the ecosystem analysis did not reveal.

### 6.2 Participant Recruitment Criteria

The interview program should target twenty to twenty-five participants across six segments that map to the persona profiles:

Individual engineers at startups (three to five participants) who use two or more AI coding tools simultaneously, analogous to Alex. These participants are best recruited through developer communities — Hacker News, Reddit's r/programming, and AI coding tool Discord servers. The screening criterion is daily use of at least two AI coding tools with different configuration file formats.

Platform or DevEx engineers at companies with ten or more developers using AI tools (three to five participants), analogous to Marcus. These participants are accessible through DevEx engineering communities and conference networks.

Engineering directors or VPs responsible for AI tool purchasing decisions (three to five participants), analogous to Jordan. These are best recruited through warm introductions from investors or advisors, as they are unlikely to respond to cold outreach.

Security engineers with responsibility for AI tool policy (two to three participants), analogous to Priya. These participants are accessible through CISO networks and security conference communities.

Compliance officers or GRC professionals at companies in regulated industries using AI tools (two to three participants), analogous to Casey. These are the hardest participants to recruit; warm introductions from legal or compliance professional networks are necessary.

Open-source maintainers who use AI tools in their maintenance work (two to three participants), analogous to Sam. These are most effectively recruited by reaching out directly to maintainers of active open-source projects visible on GitHub.

### 6.3 Interview Guide Themes

Interviews should be structured as sixty-minute, semi-structured conversations with the following thematic areas, roughly in order:

**Current tool landscape (fifteen minutes).** Which AI tools do participants use, and in what combination? What workflow does each tool serve? How did they arrive at this combination? This section establishes the baseline and often reveals tool combinations the research has not anticipated.

**Configuration and maintenance burden (fifteen minutes).** How do participants manage configuration files across tools? How often do configurations fall out of sync? What triggers synchronization work? This section is designed to surface the configuration fragmentation experience in concrete, specific terms rather than abstract acknowledgment.

**Cross-tool knowledge and context (ten minutes).** What happens to context accumulated in one tool when participants switch to another? How do they currently address this? Are there specific instances they can recall where context loss caused problems? This section probes the memory silo experience.

**Permission and safety concerns (ten minutes).** What guardrails, if any, do participants have in place for AI tool usage? Have there been incidents or near-misses? What would they want to prevent that they cannot currently prevent? This section is particularly important for platform engineers and security personas.

**Willingness to invest in a solution (ten minutes).** Presented with a description of LAUP's core value proposition — unified configuration management, MCP registry, unified skill library, centralized cost visibility — how do participants react? What would they pay? What would prevent them from adopting? This section tests the value proposition hypothesis and surfaces objections.

### 6.4 Hypotheses to Validate or Challenge

Several specific hypotheses from the persona profiles should be explicitly tested in interviews:

**The configuration drift hypothesis.** Alex's profile assumes that engineers regularly allow tool-specific configuration files to fall out of sync with each other. If interviews reveal that most engineers maintain only one primary configuration file (typically `CLAUDE.md` or `.github/copilot-instructions.md`) and use other tools without tool-specific configuration, the synchronization feature is less urgent than the profile suggests.

**The MCP re-registration burden hypothesis.** Marcus's profile treats the MCP registration overhead as a primary pain point. This hypothesis would be challenged if interviews reveal that most teams use only one or two MCP servers, or that MCP adoption is less widespread than the ecosystem analysis suggests. The ecosystem analysis documents MCP support in six of nine tools, but support for a standard is not the same as widespread enterprise adoption.

**The bottom-up versus top-down adoption pattern.** Jordan's profile assumes AI tool adoption has been largely organic and bottom-up, creating cost visibility problems. This hypothesis would be challenged if interviews reveal that most enterprise engineering leaders have already implemented centralized purchasing and visibility mechanisms, making LAUP's cost dashboard less differentiated.

**The compliance urgency hypothesis.** Casey's profile frames compliance concerns as urgent and near-term, driven by auditor questions. This hypothesis would be challenged if interviews reveal that most compliance officers have not yet focused on AI tool governance, making the market timing earlier than anticipated — which could mean earlier opportunity or a longer sales cycle.

**The self-hosting requirement.** Multiple personas express preference for self-hosting. Interviews should probe whether self-hosting is a must-have requirement for enterprise deals or a nice-to-have preference. If it is consistently described as a procurement prerequisite, it accelerates its priority on the roadmap. If it is a preference that does not block deals, it can be a follow-on release.

### 6.5 Research Artifacts and Next Steps

The interview program should produce four artifacts: interview recordings and transcripts (with participant consent), a synthesized findings report organized around the seven structural hurdles and the LAUP value proposition hypotheses, a revised and refined version of this persona document incorporating primary research findings, and a prioritized feature matrix that maps persona needs to LAUP capabilities with confidence levels updated from "hypothesis" to "validated" or "revised."

The findings from primary research should directly inform the Phase 1 feature prioritization decisions documented in DOC-103. The persona document should be treated as a living artifact: updated after the interview program, and revisited as LAUP's early-access cohort begins providing behavioral data that either confirms the persona hypotheses or reveals that real users are different from predicted users in consequential ways.

---

*Document ID: DOC-102 | Series: Phase 1 Requirements | LAUP Product Team | February 2026*

*This document is based on ecosystem analysis from February 2026 covering Claude Code, GitHub Copilot, Gemini CLI, OpenCode, Cursor, Windsurf, Aider, Continue.dev, and Devin. All persona names are fictional. Pain points and structural hurdles are derived from direct analysis of tool configurations, documentation, and behavioral patterns documented in the source material.*
