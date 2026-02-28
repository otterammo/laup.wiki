# DOC-404: End-User Onboarding Guide

**Document ID:** DOC-404
**Phase:** Phase 4 — Operations
**Audience:** Individual developers
**Goal:** Get you from zero to productive with LAUP in under 30 minutes
**Last Updated:** February 2026

---

## Before You Begin

This guide is for you specifically if any of the following sounds familiar:

- You have a `CLAUDE.md` in your project, a `.cursorrules` file, a `GEMINI.md` file, and a `.windsurfrules` file — and they're all saying more or less the same thing, except that they've drifted apart over three months of edits.
- You spent an hour crafting the perfect code review prompt in Cursor's Notepads, and now you wish you could use that same prompt in Claude Code.
- You told Claude Code about an important architectural decision you made — JWT with RS256, say — and then the next day you opened Windsurf and had to explain it all over again from scratch.
- You're new to the team, and you're not sure which of the four config files in the repo is the "right" one, or whether any of them are even up to date.

LAUP — the LLM Agent Unification Provider — was built to fix exactly these problems. This guide will walk you through getting set up, migrating your existing configurations, and making your daily workflow noticeably smoother.

---

## 1. What LAUP Does For You

Here is the short version, in plain language.

**You write your project instructions once. They appear everywhere.**

Instead of maintaining a `CLAUDE.md`, a `.cursorrules`, a `GEMINI.md`, a `.windsurfrules`, and whatever other tool-specific files your stack requires, you write a single canonical instruction file. LAUP reads it and keeps all your tool-specific files in sync automatically. When you change the canonical file, LAUP propagates the change. When you open Claude Code or Cursor or Windsurf, they see the current version.

**You build a prompt skill once. You install it in any tool.**

Skills are reusable prompt templates — the kind of thing you might put in Cursor Notepads, or Claude Code's `~/.claude/skills/` directory, or a Continue.dev slash command. With LAUP, you create a skill once and install it everywhere with `/laup skill install`. In Claude Code it shows up as `/skill-name`. In Cursor it shows up as a Notepad you can reference with `@skill-name`. You don't maintain separate versions.

**Everything your AI agents learn stays in memory — across sessions and across tools.**

Claude Code automatically writes memories to `~/.claude/projects/*/memory/MEMORY.md`. That's great — but those memories only help you in Claude Code. LAUP reads those memory files and makes the same knowledge available in all your other tools. And you can add memories manually, search them, and tag them for easy retrieval.

**Your team's security policies apply to all your AI tools consistently.**

Your platform administrator sets rules at the organization level — things like "never push directly to main" or "always require a human review before deploying." LAUP enforces those rules across every registered tool, through a single policy layer. You don't have to configure it per tool, and you can't accidentally configure it away.

### The Before/After Story

Let's be concrete about what daily life looks like without LAUP, and then with it.

**Without LAUP: the four-file maintenance tax**

Imagine you're working on a TypeScript monorepo. Your team uses Claude Code, Cursor, and Windsurf — three different developers prefer three different tools. You have:

- `CLAUDE.md` — project instructions for Claude Code users
- `.cursorrules` — project instructions for Cursor users
- `.windsurfrules` — project instructions for Windsurf users

Last month you adopted Prettier with a specific config. You updated `CLAUDE.md` right away, but you forgot to update `.cursorrules` until a Cursor user on your team got confused. You still haven't updated `.windsurfrules`. The files have drifted. Different tools are giving different advice. The team has low-grade inconsistency baked into the foundation of their AI workflow.

Now you're evaluating Gemini CLI for a new service. That means a fourth file: `GEMINI.md`. And a fourth source of drift.

Meanwhile, your best code-review prompt lives in Cursor Notepads. Your Claude Code users don't have access to it. You meant to port it over months ago. You haven't.

**With LAUP: one file, automatic sync**

You have a single `laup.config.md` (or you keep your existing `CLAUDE.md` as the canonical source — LAUP can treat any of your existing files as the source of truth). When you add a line about Prettier, LAUP propagates it to all registered tools within seconds. Every tool on every team member's machine has the current instructions.

Your code-review skill lives in the LAUP skill registry. Claude Code users invoke it with `/code-review`. Cursor users reference it with `@code-review` via Notepads. The prompt is identical. You maintain it once.

When you evaluated Gemini CLI, you ran `laup adapter install` and pointed it at your existing canonical config. No new file to maintain.

That's the difference. Let's get you there.

---

## 2. Quickstart — From Zero to First Sync in 10 Minutes

### Step 1: Install the CLI

LAUP's primary interface is a command-line tool called `laup`. Install it with npm:

```text
npm install -g @laup/cli
```

If you prefer not to use npm, download the standalone binary for your platform from https://app.laup.dev/download. The binary requires no Node.js runtime and is available for macOS (Apple Silicon and Intel), Linux (x86-64 and ARM64), and Windows.

After installation, verify it worked:

```text
$ laup --version
laup 1.4.2 (darwin/arm64)
```

If you see a version number, you're good. If you see "command not found," your npm global bin directory may not be in your `PATH`. Run `npm config get prefix` to find out where npm installs global binaries, and add `<prefix>/bin` to your `PATH`.

### Step 2: Log In

```text
$ laup login
```

This opens a browser window where you'll authenticate through your organization's identity provider (your company's SSO, or a GitHub or Google account if your org allows it). After you authenticate in the browser, return to the terminal. You'll see:

```text
$ laup login
Opening browser for authentication...
Waiting for authentication...

Logged in as maya.chen@example.com
Organization: Acme Engineering
Role: Developer

LAUP is ready to use.
```

Your credentials are stored in `~/.laup/credentials.json`. They expire according to your organization's session policy (typically 8 hours to 30 days). If your session expires, `laup login` will renew it.

### Step 3: Register Your Tools

This is the step that connects LAUP to the AI tools you actually use. Run:

```text
$ laup adapter install
```

An interactive wizard launches. It scans your system to detect which supported tools are installed, then walks you through enabling each one:

```text
$ laup adapter install

Scanning for installed tools...

  Found: Claude Code  (~/.claude/)
  Found: Cursor       (/Applications/Cursor.app)
  Found: Windsurf     (/Applications/Windsurf.app)
  Not found: Gemini CLI
  Not found: Continue.dev
  Not found: Aider

Which tools would you like to register with LAUP?
(Use space to select, enter to confirm)

  [x] Claude Code
  [x] Cursor
  [x] Windsurf
  [ ] Gemini CLI  (not installed — skip or install first)
  [ ] Continue.dev
  [ ] Aider

Registering Claude Code adapter...  done
Registering Cursor adapter...       done
Registering Windsurf adapter...     done

3 adapters installed.

Run `laup adapter status` to check sync health.
```

An adapter is a small background process that watches for changes to your LAUP configuration and writes the appropriate tool-specific files when something changes. You don't need to think about them after setup — they run silently in the background.

If you install a new tool later, run `laup adapter install` again and select the new tool. LAUP will detect it and add the adapter.

### Step 4: Set Your First Instruction

Now let's confirm that the sync actually works. Set a simple instruction:

```text
$ laup config set "Always use TypeScript strict mode in this project"
```

You'll see:

```text
$ laup config set "Always use TypeScript strict mode in this project"

Added instruction: "Always use TypeScript strict mode in this project"
Scope: project (/path/to/acme-api)

Syncing to registered adapters...
  Claude Code   synced  (~/.claude/projects/acme-api/CLAUDE.md updated)
  Cursor        synced  (.cursorrules updated)
  Windsurf      synced  (.windsurfrules updated)

Sync complete. (0.3s)
```

Your instruction has been written to all three tool-specific files simultaneously. It took under a second.

The `--scope` flag controls where the instruction applies:

- `laup config set "..." --scope=project` — applies only in the current project (this is the default)
- `laup config set "..." --scope=global` — applies in all your projects
- `laup config set "..." --scope=org` — applies org-wide (requires admin privileges)

### Step 5: Verify the Sync

Open Claude Code in your project directory. Check the context it's using — you should see your new instruction reflected in the active `CLAUDE.md`. You can also open the file directly:

```text
$ cat CLAUDE.md
```

You'll see LAUP has written a structured file that includes your instruction, along with a header that identifies the file as LAUP-managed:

```text
<!-- LAUP-MANAGED: Do not edit directly. Run `laup config edit` to make changes. -->
<!-- Last synced: 2026-02-25T14:32:11Z -->

# Project Instructions

Always use TypeScript strict mode in this project.
```

Now open Cursor. Pull up the `.cursorrules` file (or check Settings > Rules for AI). Same instruction, different format, automatically generated.

Open Windsurf. Check `.windsurfrules`. Same story.

That's LAUP working. You wrote something once, it appeared in three places. From here, everything you add through LAUP will follow the same pattern.

---

## 3. Migrating Your Existing Configurations

If you already have `CLAUDE.md`, `.cursorrules`, `GEMINI.md`, or any other tool-specific instruction files, you don't need to rewrite them from scratch. LAUP can read your existing files and import them into its canonical store.

### Import from Claude Code

If you have a `CLAUDE.md` with meaningful content, start here. Claude Code's instruction format is the closest to LAUP's canonical format, so the import is usually very clean:

```text
$ laup config import --from=claude-code
```

LAUP reads your project's `CLAUDE.md` (and your global `~/.claude/CLAUDE.md` if you have one) and imports the content into the LAUP config store. Before it changes anything, it backs up the original:

```text
$ laup config import --from=claude-code

Reading /path/to/acme-api/CLAUDE.md...
Reading ~/.claude/CLAUDE.md (global)...

Found 847 characters of project instructions.
Found 312 characters of global instructions.

Backup created: /path/to/acme-api/.laup/backups/CLAUDE.md.2026-02-25T14-35-00Z.bak
Backup created: ~/.laup/backups/global-CLAUDE.md.2026-02-25T14-35-00Z.bak

Import complete. LAUP now manages CLAUDE.md.

Review the imported config: laup config show --scope=project
Edit if needed:            laup config edit
```

Your original `CLAUDE.md` is backed up to `.laup/backups/` before LAUP takes ownership. The backup is always there if you need to refer back to it.

### Import from Cursor

```text
$ laup config import --from=cursor
```

LAUP reads your `.cursorrules` file (the legacy single-file format) or your `.cursor/rules/*.mdc` directory (the newer multi-file format with YAML frontmatter) and merges the content into your LAUP canonical config:

```text
$ laup config import --from=cursor

Reading .cursorrules...

Found 523 characters of project instructions.

Note: 2 Cursor-specific MDC frontmatter fields (globs, alwaysApply) were
noted but are not part of the LAUP canonical format. They've been preserved
in .laup/cursor-metadata.json for reference.

Backup created: /path/to/acme-api/.laup/backups/.cursorrules.2026-02-25T14-36-00Z.bak

Import complete. LAUP now manages .cursorrules.
```

The YAML frontmatter fields that Cursor uses (`globs`, `alwaysApply`) don't have direct equivalents in the LAUP canonical format — those are Cursor-specific behavior controls. LAUP saves them to a metadata file so you don't lose the information, and when it generates your `.cursorrules` file it applies reasonable defaults. If you need fine-grained Cursor glob control, you can configure it in `laup adapter config cursor` (run `laup adapter config cursor --help` for details).

### Import from Other Tools

The pattern is the same for all supported tools:

```text
$ laup config import --from=gemini-cli
$ laup config import --from=windsurf
$ laup config import --from=opencode
$ laup config import --from=aider
$ laup config import --from=continue
```

If you've been maintaining multiple files with overlapping content, LAUP will detect duplicate instructions during import and prompt you to deduplicate:

```text
$ laup config import --from=windsurf

Reading .windsurfrules...

Warning: The following instruction appears similar to existing content:
  Existing: "Always use TypeScript strict mode in this project."
  New:      "Use TypeScript with strict mode enabled."

Keep existing, use new, or merge? [existing/new/merge]: existing

Import complete.
```

### Reviewing the Imported Config

After importing, review what LAUP has in its store:

```text
$ laup config show --scope=project

Project config for: acme-api
Path: /path/to/acme-api

Instructions (5):
  1. Always use TypeScript strict mode in this project.
  2. Use Prettier with the project's .prettierrc config — do not override formatting decisions.
  3. Follow the existing module structure: controllers/, services/, repositories/.
  4. All database queries go through the repository layer. Never query the database directly from a controller.
  5. Write tests for all new service methods using Vitest.

Source: Merged from CLAUDE.md, .cursorrules (imported 2026-02-25)
Last synced: 2026-02-25T14:38:22Z
```

This is your canonical config. From this point forward, when you add or change instructions, you do it here — not by editing the individual tool files directly.

### Editing the Canonical Config

To open the canonical config for editing:

```text
$ laup config edit
```

This opens your canonical instruction file in your `$EDITOR` (whatever you have set in your shell environment — vim, nano, VS Code, whatever you prefer). Save and close the file, and LAUP automatically syncs the changes to all registered tool files.

You can also add individual instructions from the command line without opening an editor:

```text
$ laup config set "Never use console.log in production code — use the logger service instead."
```

Or remove one:

```text
$ laup config remove
```

That command launches an interactive selector showing all current instructions. Navigate with arrow keys, press space to select one for removal, and confirm. LAUP syncs the deletion across all tools.

---

## 4. Working with Skills

Skills are reusable prompt templates — the things you'd otherwise build separately in Cursor Notepads, Claude Code's skills directory, or Continue.dev's slash command system. With LAUP, you build them once and use them everywhere.

### Discovering Skills

Browse the skill marketplace:

```text
$ laup skill search "code review"

Showing results for: "code review"

  @laup/code-review         Standard code review with security and readability focus     ★ 4.8 (2.1k installs)
  @laup/code-review-ts      TypeScript-specific code review with type safety emphasis    ★ 4.6 (891 installs)
  @acme-eng/code-review      Your org's internal code review template                    (org-only)
  @laup/pr-description      Generate detailed PR descriptions from staged changes        ★ 4.7 (1.8k installs)
  @laup/security-review     Focused security vulnerability scan                         ★ 4.5 (703 installs)

5 results. Run `laup skill show <name>` for details.
```

Get details on a specific skill before installing:

```text
$ laup skill show @laup/code-review

Name:        @laup/code-review
Version:     2.1.0
Author:      LAUP Team
License:     MIT
Description: A comprehensive code review prompt covering correctness, readability,
             security, performance, and test coverage.

Compatibility:
  Claude Code    /code-review
  Cursor         @code-review (Notepad)
  Windsurf       available via LAUP context injection
  Gemini CLI     /code-review
  Continue.dev   /code-review (slash command)
  Aider          available via LAUP context injection

Parameters:
  --focus       Optional focus area: security | performance | readability | tests
  --context     Optional context description to include in the prompt
```

### Installing a Skill

```text
$ laup skill install @laup/code-review

Installing @laup/code-review v2.1.0...

Registering in Claude Code...     done  (invoke as /code-review)
Registering in Cursor...          done  (invoke as @code-review)
Registering in Windsurf...        done  (available via context injection)

Installation complete.

Usage:
  In Claude Code:  /code-review
  In Cursor:       @code-review
```

### Using a Skill in Your Tools

In Claude Code, type `/code-review` in the chat to invoke the skill. Claude Code will use the skill's prompt template as context for the review.

In Cursor, type `@code-review` in the chat input. The skill appears as a Notepad reference. Cursor's agent will load the skill's prompt content the same way it loads any Notepad.

In tools that don't have a native slash command or Notepad system (Windsurf, some configurations of Aider), LAUP injects the skill's content into the tool's instruction context. The invocation is slightly different — you reference the skill by name in your message — but the underlying prompt template is the same.

The key point: one prompt, consistent behavior, no duplication.

### Creating Your Own Skill

If you have a prompt template you use repeatedly — a specific way you like to approach debugging, a template for writing commit messages, a scaffold for describing API changes — turn it into a LAUP skill:

```text
$ laup skill new

Skill name (e.g., my-debug-helper): commit-message
Description: Generate a detailed, conventional-commit-style commit message from staged changes
Author: Maya Chen <maya.chen@example.com>

Creating skill scaffold...

Skill created at: ~/.laup/skills/commit-message/
  skill.md       — the prompt template (edit this)
  skill.yaml     — metadata and parameters
  README.md      — documentation

Open in editor now? [Y/n]: Y
```

The wizard creates a directory with the skill files and opens the prompt template for editing. The `skill.md` file is where the actual prompt lives. Write it the same way you'd write a Cursor Notepad or a Claude Code skill — just Markdown. LAUP handles the rest.

For a complete guide to skill authoring — including parameterization, conditional sections, and testing — see DOC-303: Skill Authoring Guide.

### Sharing Skills with Your Team

Once you've created a skill and you're happy with it, publish it to your organization's private registry:

```text
$ laup skill publish --scope=org

Publishing commit-message to @acme-eng registry...

Name:    @acme-eng/commit-message
Version: 1.0.0
Scope:   org (visible only to acme-eng members)

Published. Team members can install with:
  laup skill install @acme-eng/commit-message
```

Your teammates can now find and install it with `laup skill search` — it will appear in their results with the `@acme-eng/` prefix. Only members of your organization can see org-scoped skills.

If you want to publish a skill publicly to the broader LAUP marketplace, use `--scope=public`. Public skills go through a brief review process before appearing in search results.

---

## 5. Memory and Context

One of the most frustrating things about using AI tools is telling them the same thing over and over again. You made a decision — "we're using RS256 for JWT signing because of X, Y, and Z" — and you explained it to Claude Code. Next day, you open Windsurf, and it has no idea. You explain it again. Next week, a new team member opens Cursor and gets advice that conflicts with the decision you made because the tool doesn't know the history.

LAUP's memory system is designed to fix this.

### What LAUP Remembers

Memories are structured facts that LAUP stores and makes available as context across your tools. A memory looks like this:

```text
[2026-02-20] We decided to use JWT with RS256 for token signing instead of HS256.
Rationale: RS256 allows the API gateway to verify tokens without sharing the signing
secret with downstream services. Key rotation is handled by the auth service via JWKS.
Tags: auth, jwt, architecture
Scope: project (acme-api)
```

LAUP stores three categories of information as memories:

- **Architectural decisions** — technology choices, design patterns, significant structural decisions
- **Team conventions** — coding standards, naming patterns, workflow agreements that aren't in the formal docs
- **Debugging discoveries** — root causes of hard-to-find bugs, environment quirks, integration gotchas

### Viewing Your Memories

```text
$ laup memory list --scope=project

Project memories for: acme-api (12 total)

  [mem_a1b2c3]  2026-02-20  We decided to use JWT with RS256...         tags: auth, jwt
  [mem_d4e5f6]  2026-02-18  Database connection pooling is set to 20...  tags: db, perf
  [mem_g7h8i9]  2026-02-15  The user-service uses eventual consistency... tags: arch
  [mem_j0k1l2]  2026-02-14  Redis cache TTL for session tokens is 4h...   tags: auth, cache
  ... (8 more — run with --all to show all)

Run `laup memory show <memory_id>` to see full text.
Run `laup memory search <query>` to search by content.
```

### How Claude Code Memories Sync

If you use Claude Code with its auto-memory system, you already have memories accumulating in `~/.claude/projects/*/memory/MEMORY.md`. LAUP reads these files and adds their content to the shared memory store. This means the things Claude Code has learned about your project are now available in Cursor, Windsurf, and any other tool you have registered.

This sync runs automatically whenever the LAUP adapter is active. You don't have to do anything to enable it — it just works once you've registered the Claude Code adapter.

### Manually Saving a Memory

You don't have to wait for an AI tool to discover something worth remembering. Save memories directly from the command line:

```text
$ laup memory add "We decided to use JWT with RS256 for token signing instead of HS256. RS256 allows the API gateway to verify tokens without sharing the signing secret. Key rotation is via JWKS." --scope=project --tags=auth,jwt,architecture
```

You'll see:

```text
Memory saved.
  ID:     mem_a1b2c3
  Scope:  project (acme-api)
  Tags:   auth, jwt, architecture

Syncing to registered adapters...
  Claude Code   synced
  Cursor        synced
  Windsurf      synced

This memory will now appear in context across all your registered tools.
```

You can also add memories interactively, which opens your `$EDITOR` for longer entries:

```text
$ laup memory add --edit --scope=project --tags=performance,database
```

### Memory Privacy and Access Control

LAUP has three memory scopes, and they have different privacy guarantees:

**Session memories** are private to you. They are not shared with teammates. They persist across sessions (unlike in-tool chat histories), but only you can see them. Use session scope for personal preferences, shortcuts, and anything that is specific to how you work rather than how the project works.

```text
$ laup memory add "I prefer to review diffs in split view" --scope=session
```

**Project memories** are shared with all contributors to the project. When you save a project-scope memory, your teammates with LAUP access to the same project will see it in their tools. This is intentional — project memories are for team knowledge, not personal preferences. Be thoughtful about what you save at project scope.

**Org memories** are set by platform administrators and are read-only for regular users. They represent organization-wide conventions and decisions.

You can always see who created a memory and when:

```text
$ laup memory show mem_a1b2c3

Memory ID:  mem_a1b2c3
Created by: maya.chen@example.com
Created at: 2026-02-20T09:14:33Z
Scope:      project (acme-api)
Tags:       auth, jwt, architecture

Content:
We decided to use JWT with RS256 for token signing instead of HS256.
RS256 allows the API gateway to verify tokens without sharing the signing
secret with downstream services. Key rotation is handled by the auth service
via JWKS endpoint at /auth/.well-known/jwks.json.
```

### Searching Memories

When you're trying to remember something — or when you want to pull relevant context before starting a task — search your memories:

```text
$ laup memory search "authentication"

Results for "authentication" in project: acme-api

  [mem_a1b2c3]  JWT with RS256 for token signing...                     score: 0.94
  [mem_j0k1l2]  Redis cache TTL for session tokens is 4h...              score: 0.87
  [mem_m3n4o5]  Auth middleware order: rate-limit → authenticate → ...   score: 0.81

3 results.
```

The search uses semantic matching, not just keyword matching — so searching for "auth" or "login" or "token" will find the same memories.

### Deleting Memories

To delete a specific memory:

```text
$ laup memory delete mem_a1b2c3

Are you sure you want to delete this memory?
  "We decided to use JWT with RS256..."
  Scope: project — this will affect all project contributors.

Delete? [y/N]: y

Memory deleted. Syncing...
```

To delete all your session-scope memories:

```text
$ laup memory delete --all --scope=session
```

You can only delete memories that you created, or that fall within your administrative scope. To delete a project memory created by a teammate, or any org memory, contact your platform administrator.

---

## 6. Understanding the Cost Dashboard

Running multiple AI tools is genuinely expensive — the tool fragmentation analysis that motivated LAUP found that a typical developer using three to four premium tools spends between $150 and $350 per month. LAUP gives you visibility into where that money is going, so you can make informed decisions.

### Accessing the Dashboard

From the command line:

```text
$ laup cost dashboard
```

This opens your personal cost dashboard in the browser at https://app.laup.dev/costs. You can also go there directly.

### What You'll See

The dashboard shows your personal spending (your API usage flowing through LAUP-registered tools), broken down by:

- **Tool** — how much you've spent in Claude Code vs. Cursor vs. Windsurf this month
- **Model** — Claude Sonnet vs. Claude Opus vs. GPT-4o vs. others, with cost per thousand tokens
- **Skill** — if certain skills are being invoked heavily, you'll see the associated costs
- **Time** — daily spending trend so you can see if a particularly intense coding day stands out

The dashboard does not show your teammates' individual usage unless you are an administrator. You see your own spending only.

### If You See Something Unexpected

If there's a spike in spending you don't recognize, click into the detail view for that day. You'll see a log of API calls timestamped by tool and approximate prompt size. If something looks wrong — usage from a time you weren't working, or a volume that doesn't match your activity — flag it for your platform admin. Go to the dashboard and use the "Report unexpected usage" button, or send the relevant time window to your admin directly.

Your admin can investigate at the org level and has access to more detailed audit logs.

### Setting Your Own Spending Alerts

You can set a personal alert threshold so you get notified before a runaway process or unexpectedly heavy session eats through your budget:

```text
$ laup cost alert set --threshold=20 --period=daily

Alert created.
  Trigger: daily spend exceeds $20.00
  Notification: email to maya.chen@example.com

You'll receive an alert if your AI tool usage exceeds $20 in a single day.
Run `laup cost alert list` to see all your alerts.
Run `laup cost alert delete <alert_id>` to remove an alert.
```

You can set alerts by day, week, or month, and for any dollar amount. Multiple alerts are supported — for example, a daily threshold and a monthly ceiling.

---

## 7. Troubleshooting Common Issues

Most LAUP issues fall into one of a handful of predictable categories. Here's how to handle each one.

### "My tool isn't showing the updated config"

First, check whether the adapter for that tool is running:

```text
$ laup adapter status claude-code

Adapter: Claude Code
Status:  RUNNING
PID:     48291
Last sync: 2026-02-25T14:38:22Z (12 seconds ago)
Config file: /path/to/acme-api/CLAUDE.md
Errors: none
```

If the status shows `STOPPED` or `ERROR`:

```text
$ laup adapter restart claude-code

Stopping Claude Code adapter... done
Starting Claude Code adapter... done
Running initial sync...          done

Adapter restarted. Status: RUNNING
```

If the adapter is running but the config still looks wrong, check whether the right config file is being written:

```text
$ laup config diff

Pending changes for: acme-api
  CLAUDE.md:     no changes (current)
  .cursorrules:  no changes (current)
  .windsurfrules: 1 change pending — run `laup sync` to apply
```

If there's a pending change, apply it manually:

```text
$ laup sync
```

### "Sync says successful but I don't see the change"

Some tools need to be restarted before they pick up changes to their config files. This is a tool limitation, not a LAUP issue — Claude Code, for instance, loads `CLAUDE.md` at session start and may not pick up file changes mid-session.

The fix is usually to restart the tool:

```text
$ laup adapter restart claude-code
```

This doesn't restart Claude Code itself — it tells the LAUP adapter to re-sync and optionally sends a signal to Claude Code to reload its config, if the tool supports it. For tools that require a full restart (closing and reopening the application), you'll need to do that manually after the adapter sync completes.

### "I accidentally deleted an instruction"

LAUP keeps a full history of all changes to your configuration. View the history:

```text
$ laup config history

Config history for: acme-api (project scope)

  2026-02-25T14:38:00Z  Added: "Always use TypeScript strict mode..."       [maya.chen]
  2026-02-25T14:36:00Z  Imported: .cursorrules (523 chars)                 [maya.chen]
  2026-02-25T14:35:00Z  Imported: CLAUDE.md (847 chars)                    [maya.chen]
  2026-02-24T09:12:00Z  Removed: "Use axios for HTTP requests"             [maya.chen]
  2026-02-23T16:55:00Z  Added: "Never use console.log in production code..." [maya.chen]

Showing 5 most recent. Run with --all for full history.
```

To roll back to a previous state:

```text
$ laup config rollback

Select a point to roll back to:
  2026-02-25T14:38:00Z  5 instructions
  2026-02-25T14:35:00Z  4 instructions (after import)
  2026-02-24T09:12:00Z  5 instructions

Roll back to 2026-02-24T09:12:00Z (5 instructions)? [y/N]: y

Rolling back...
  Restored: "Use axios for HTTP requests"
  Syncing to all adapters... done

Rollback complete.
```

The rollback creates a new history entry rather than deleting history — you can always roll forward again.

### "A skill I installed isn't showing up in Cursor"

Not all skills support all tools. Check the compatibility for the specific skill:

```text
$ laup skill show @laup/some-skill --compatibility

Compatibility for @laup/some-skill v1.0.0:

  Claude Code    supported    (invoke as /some-skill)
  Gemini CLI     supported    (invoke as /some-skill)
  Aider          supported    (context injection)
  Cursor         NOT SUPPORTED  — this skill uses sub-agent features
                                 not available in Cursor
  Windsurf       NOT SUPPORTED  — same reason
  Continue.dev   partial      (basic prompt works, no sub-agent features)
```

Skills that rely on Claude Code's sub-agent `Task` tool cannot be fully reproduced in tools that don't have an equivalent. In those cases, the skill author usually provides a simplified version. Check if there's a `@laup/some-skill-cursor` variant in the marketplace:

```text
$ laup skill search "some-skill"
```

If there's no Cursor-compatible version, you may need to create your own simplified variant or contact the skill author.

### "I'm getting permission denied when trying to push to main"

If you see an error like this:

```text
Error: Action blocked by LAUP policy.
  Policy: no-direct-push-main
  Enforced by: Acme Engineering (org-level)
  Action attempted: git push origin main

This restriction was set by your platform administrator.
Contact: platform-team@example.com or your LAUP admin.
```

This is not a bug and it's not something you can fix yourself. Your organization's platform team has set a policy that prevents direct pushes to the main branch — this is a security and workflow control, typically put in place to ensure code reviews happen before anything reaches main.

The intended workflow is usually to push to a feature branch and open a pull request. If you believe this restriction is incorrectly configured or blocking legitimate work, reach out to your platform administrator at the contact shown in the error message.

---

## 8. Working with Your Team

LAUP is designed for teams, not just individuals. Here's how the collaborative layer works.

### Team Instructions Set by Your Admin

Your platform administrator can set instructions at the organization level. These flow down to every registered tool for every developer in your organization, automatically. You don't configure them, and you can't remove them.

For example, your admin might set:

- "This organization requires a JIRA ticket number in every commit message."
- "All code accessing user PII must be reviewed by a security team member before merge."
- "Never hard-code API keys or secrets in source files."

These instructions appear in your CLAUDE.md, .cursorrules, and other tool files — but they're grayed out or marked as org-level when you view them through `laup config show`. Trying to edit or remove them via `laup config edit` will show a message explaining they're admin-controlled.

This is intentional. The whole point is that these rules apply consistently, regardless of which tool a developer is using or whether they remember to configure it.

### Where Your Instructions Live in the Hierarchy

LAUP uses a three-level instruction hierarchy:

1. **Org level** — set by your admin, applies to everyone, not editable by you
2. **Project level** — set by project contributors, applies in this project, you can add but cannot remove org-level rules
3. **Personal/session level** — set by you, applies to your sessions only

When your tools receive the final merged configuration, it includes all three levels. Your personal preferences sit on top of project conventions, which sit on top of org rules. The hierarchy is transparent — `laup config show --all-scopes` shows exactly where each instruction came from.

### Shared Skills

Your organization maintains a private skill registry under the `@your-org/` namespace. Skills published there are available to all team members with `laup skill install @acme-eng/skill-name`.

If your team has a standard code review template, a commit message format skill, or a standard approach to writing test descriptions, these are the right candidates for org skills. Skills are versioned, so when the team improves a skill, everyone who has it installed gets the update.

### Memory Sharing

When you add a project-scope memory, your teammates see it. When they add project-scope memories, you see them. This is how the team's collective knowledge accumulates — over time, the memory store becomes a running record of architectural decisions, debugging discoveries, and hard-won insights that would otherwise live in someone's personal notes or get lost in chat history.

This works best when the team is intentional about what to save. A good project memory is specific, self-contained, and explains the reasoning behind a decision, not just the decision itself.

---

## 9. Privacy and Your Data

It's worth being clear about what LAUP stores and what it doesn't.

### What LAUP Stores

- **Canonical instructions** — the content of your project and personal config
- **Skills** — the prompt templates you've installed or created
- **Memories** — the facts and decisions you or your tools have saved
- **Cost events** — timestamped records of API calls routed through LAUP, with token counts and model names (used for your cost dashboard)
- **Audit logs** — records of configuration changes, who made them, and when (retained per your org's policy)

### What LAUP Does NOT Store

- **Your actual code** — LAUP never reads or transmits the content of your source files
- **Conversation transcripts** — LAUP does not log or store the content of your conversations with AI tools. What you say to Claude Code or Cursor stays between you and those tools
- **Credentials or secrets** — LAUP is designed to manage instructions and memory, not secrets. Do not store API keys, passwords, or tokens in LAUP config or memory

The one caveat on conversation transcripts: if you explicitly save a memory using `laup memory add` and include content from a conversation (like a code snippet you discussed), that content is stored as a memory. You are in control of that.

### Exporting Your Data

You can export everything LAUP has stored about you at any time:

```text
$ laup my-data export

Exporting your LAUP data...
  Personal config (global scope)... done
  Skills (installed and authored)... done
  Memories (session scope)... done
  Cost history (last 12 months)... done
  Audit log (your actions)... done

Export complete: ~/.laup/exports/my-data-2026-02-25.zip

This archive contains all personal data LAUP holds for maya.chen@example.com.
```

### Deleting Your Data

To delete all your session-scope memories:

```text
$ laup memory delete --all --scope=session
```

For project-scope or org-scope data deletion, contact your platform administrator — those memories may be shared with teammates and require admin action to remove.

For GDPR right-to-erasure requests, contact your organization's LAUP administrator, or reach out to support@laup.dev if your organization is unable to fulfill the request through normal channels. Erasure requests are processed within 30 days per applicable law.

---

## 10. Quick Reference

### Essential Commands

This section is designed to be a quick-lookup reference you can come back to after you've completed the main setup.

**Platform status**

```text
$ laup status
```

Shows overall platform health: are your adapters running, is the sync service reachable, are there any errors, when was the last successful sync.

```text
$ laup status

Platform: LAUP v1.4.2
Auth: maya.chen@example.com (session valid for 6h 22m)

Adapters:
  Claude Code    RUNNING  last sync: 14s ago
  Cursor         RUNNING  last sync: 14s ago
  Windsurf       RUNNING  last sync: 14s ago

Sync service: connected (api.laup.dev)
No errors.
```

**Manual sync**

```text
$ laup sync
```

Force an immediate sync of all configurations to all adapters. Useful when you've made changes and want to confirm they've propagated without waiting for the automatic sync cycle.

**Preview pending changes**

```text
$ laup config diff
```

Shows what would change in each tool's config file if you ran `laup sync` right now. Useful for reviewing before applying, especially when you've imported config or made several edits.

**Search your memories**

```text
$ laup memory search "authentication"
$ laup memory search "database connection"
$ laup memory search "why did we decide"
```

Semantic search across all memories you have access to (session + project + org). Returns ranked results.

**List installed skills**

```text
$ laup skill list --installed

Installed skills (4):

  @laup/code-review         v2.1.0   all tools
  @laup/pr-description      v1.3.1   all tools
  @acme-eng/commit-message  v1.0.0   all tools
  @laup/security-review     v1.2.0   Claude Code, Gemini CLI only

Run `laup skill update --all` to update all installed skills to latest versions.
```

**Update all skills**

```text
$ laup skill update --all
```

Checks for newer versions of all installed skills and applies updates. Safe to run frequently.

**Check adapter health**

```text
$ laup adapter status
$ laup adapter status claude-code
$ laup adapter restart windsurf
```

**Config commands**

```text
$ laup config show                  # show current project config
$ laup config show --scope=global   # show your personal global config
$ laup config show --all-scopes     # show merged config with source annotations
$ laup config edit                  # open canonical config in $EDITOR
$ laup config set "instruction"     # add an instruction from the command line
$ laup config history               # view change history
$ laup config rollback              # interactively roll back to a previous state
$ laup config diff                  # preview pending sync changes
```

**Memory commands**

```text
$ laup memory list                             # list recent memories
$ laup memory list --scope=project             # project memories only
$ laup memory list --all                       # all memories, all scopes
$ laup memory search "query"                   # semantic search
$ laup memory add "fact" --scope=project       # save a memory
$ laup memory add --edit --scope=project       # save a longer memory in $EDITOR
$ laup memory show mem_a1b2c3                  # view full memory detail
$ laup memory delete mem_a1b2c3                # delete one memory
$ laup memory delete --all --scope=session     # delete all session memories
```

**Cost commands**

```text
$ laup cost dashboard                          # open dashboard in browser
$ laup cost summary                            # print summary in terminal
$ laup cost alert set --threshold=20 --period=daily
$ laup cost alert list
$ laup cost alert delete <alert_id>
```

### VS Code Extension

If you use VS Code (or a VS Code-based tool like Cursor or Windsurf), install the LAUP VS Code extension from the extension marketplace. Search for "LAUP" in the extensions panel.

The extension adds:

- A sidebar panel showing your sync status (green = synced, yellow = pending, red = error)
- Quick-access buttons for `laup config edit`, `laup memory add`, and `laup sync`
- Inline indicators in your CLAUDE.md, .cursorrules, and other LAUP-managed files showing which instructions are org-level (locked) vs. project-level (editable)
- A command palette entry (`Ctrl+Shift+P` → "LAUP:") for common operations without leaving the editor

The extension communicates with your already-running LAUP adapters — it doesn't require separate authentication.

---

## What's Next

You've completed the core onboarding. At this point you should have:

- LAUP installed and authenticated
- Your adapters registered for all the tools you use
- Your existing config files imported and under LAUP management
- At least one skill installed
- A basic understanding of how memory works

A few things worth exploring as you get comfortable:

- **DOC-303: Skill Authoring Guide** — the complete reference for building and publishing your own skills, including parameterization, conditional sections, and multi-tool compatibility testing
- **DOC-405: Administrator Guide** — if you're setting up LAUP for a team, or if you've been asked to manage org-level config
- **DOC-406: MCP Server Registration** — how to register shared MCP servers through LAUP so your whole team has access to the same tools without per-developer configuration

If you get stuck, `laup help <command>` is always a good starting point. For issues that the CLI can't resolve, reach out to your platform administrator or to support@laup.dev.

---

*DOC-404 | LAUP End-User Onboarding Guide | Phase 4 — Operations | February 2026*
