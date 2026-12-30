---
name: linear-read-plan
description: Read the Linear plan for an issue or project given as argument. Use when the user tells you to "read this linear plan" or "read the plan for ENG-123".
argument-hint: "[ENG-123|P-ENG-12]"
allowed-tools: Bash
---

Read the plan for the Linear issue or project in $ARGUMENTS for the work that will be started or continued in this conversation.

1. Fetch the issue or project with `RetrieveEntities`. For an Issue select `title`, `description`, `status`, `assignee`, `project`, `gitBranchName`, `documents`, `relations` and `comments`; for a Project select `name`, `description`, `content`, `status`, `documents`, `relations` and `comments`. It accepts `ENG-123` and `P-ENG-12`; resolve a project name with `SearchEntities` first.
2. Find the document titled `Plan: ...` among its documents and read it with `RetrieveEntities` (type Document, selecting `title`, `url`, `body` and `comments`). If there is none, say so and suggest `/linear-create-plan`.
3. Read the document's comments and their `replies` for `### Session:` summaries not yet compressed into the Session log.
4. Read the issue's own description (Why/What) and recent issue comments for team decisions made outside the plan.
5. For every PR in the **PRs** table, read its diff with `gh pr diff` to understand what has already been implemented.

Check for:
 * steps (checkboxes) and their dependencies
 * the design and diagram
 * links to documentation, code, and related issues
 * sub-issues listed in Steps; fetch their status

Verify from the session comments, PRs, and sub-issue states which steps have been completed and which are still pending.

Tell the user what you have learned, including the issue's current Linear state and the `gitBranchName`, and ask any clarifying questions about the work to be done.
