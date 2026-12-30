---
name: linear-create-plan
description: Create a plan document on a Linear issue or project. Use when planning a task, or when the user tells you to "create a linear plan" with an issue or project as argument.
argument-hint: "[ENG-123|P-ENG-12|new]"
allowed-tools: Bash, Read
---

Never @mention users in plan documents or comments. The whole Linear workspace can read plans: never write secrets, credentials, or customer data into them.

Create a Linear document holding the detailed plan for the work in this conversation, attached to the issue or project in $ARGUMENTS.

**Plan location.**
- Issue ID (e.g. `ENG-123`): attach to that issue.
- Project ID or name (e.g. `P-ENG-12`): attach to that project. Use for plans that span several issues in one project.
- `new` or no argument: ask the user whether an issue already exists. If not, offer to create one with `CreateIssue` following Hornet conventions (the `hornet-linear` skill): a description with **Why** and **What** sections only, the team, and either a project (issue goes straight into the project) or none (issue enters Triage). Ask the user for team and project; don't guess.

**Guard.** One plan per issue or project. Before creating, check for an existing document titled `Plan: ...` (`RetrieveEntities` on the Issue or Project, selecting `documents`; it accepts `ENG-123` and `P-ENG-12`, but resolve a project name with `SearchEntities` first). If one exists, stop and suggest `/linear-update-plan` instead.

Do not change the issue's or project's description, state, assignee, labels, or priority; those belong to Hornet's team process. The plan document is the agent's workspace.

Title the document `Plan: <issue or project title>`.

The document should be self-contained so that a new conversation can pick up the work without additional context. Omit raw exploration and back-and-forth; only include the conclusions.

Think as a software architect first. Before writing steps, consider: What are the key abstractions? Where should boundaries be? What's the simplest design that solves the problem? What will be hard to change later? Let these decisions shape the plan structure.

When a design splits work across layers (e.g. "resolve X in layer A, resolve Y in layer B"), verify what context is available at each layer by reading the actual code. Do not assume context is unavailable without checking.

Before creating the plan, ask the user if there are related repos with similar implementations that should inform the approach. If so, review them and incorporate relevant patterns.

**Document layout** (canonical order; every other plan skill refers to this list). Each section starts with a `## heading`. Sections 1-4 and 8 are written on create; the others are added later by `/linear-update-plan` or `/linear-close-plan`.

1. **Steps**: Numbered headings (`### Step 1: ...`, `### Step 2: ...`). Each step contains checkboxes for its sub-tasks, followed by a one-line dependency note: `Depends on: 1, 2` or `Independent`. Steps tracked as their own Linear issue: `- [ ] Sub-issue: ENG-N`. Checkboxes and the dependency line only, no prose.
2. **Design**: The chosen approach only. Technical approach, key abstractions, boundaries, trade-offs. Rejected alternatives go under **Findings**.
3. **Diagram**: Mermaid in a ```` ```mermaid ```` code block (Linear renders it). `sequenceDiagram` for temporal flow (request handling, pipelines, event sequences); `flowchart` with `subgraph` and `classDef` for static structure. Caption of three sentences max, no "Caption:" prefix.
4. **Links**: Documentation, code, dashboards, related Linear issues. No PRs here. Each link is a list item with a one-line description of what it is and why it matters here: `- [title](url) - short description`. Group them under `###` headings (e.g. `### Docs`, `### Code`) when there are more than 10.
5. **Useful commands**: Added when useful commands are discovered.
6. **PRs**: Table `| PR | What | Agent session |`.
7. **Findings**: Standalone findings with lasting value, each as `### Research: ...`, `### Considered: ...`, or `### Decision: ...`.
8. **Agent sessions**: Table `| Session | Directory | Model | Last used | ID |` with this session as the first row. Last used: today (YYYY-MM-DD). Backticks for Directory and ID. Replace the home directory with `~`. Session name from the system reminder ("The user named this session"), else "unnamed". Session ID from `$CLAUDE_CODE_SESSION_ID`. Model: never guess; use the model from the system prompt as family and version without extras (e.g. "Opus 5.5").
9. **Session log**: Written only by `/linear-close-plan`.

Per-session summaries are not sections: `/linear-update-plan` writes them as comments on the document.

Create the document with `CreateDocument` (`title`, `content`, and the issue or project as `parent`; a project parent needs its UUID).

Linear rewrites content on save: bare domain names become links, issue IDs become `<issue>` tags, and table separators are shortened. Put domain-like names (e.g. `incident.io`) in backticks so they stay plain text. Any later `patch` must take its context lines from a fresh read of the document `body`, never from the text that was sent.

After creating, give the user the document URL and tell them they can use `/linear-read-plan` and `/linear-update-plan` to continue.
