---
name: linear-implement-plan
description: Implement a Linear plan step by step with checkpoints. Use when the user asks to "implement the plan", "start working on the plan", or "execute the plan" for a Linear issue.
argument-hint: "[ENG-123|P-ENG-12]"
allowed-tools: Bash, Read, Grep, Glob, Edit, Write
---

Implement the plan for the Linear issue or project in $ARGUMENTS. If no argument is given, use the issue or project referenced earlier in this conversation. If none can be determined, ask the user.

1. **Read the plan** as `/linear-read-plan` does, and identify all steps (checkboxes in the **Steps** section). Before starting, think about the design: What abstractions are needed? Where should the boundaries be? Is there a simpler approach than what's described? Flag any design concerns to the user before coding.
2. **Prepare branch**: If on main/master, fetch the latest and create a feature branch named after the issue's `gitBranchName` from Linear, so Linear's GitHub integration links the PR to the issue. For a project plan, use the `gitBranchName` of the sub-issue the step belongs to, or ask. If already on a feature branch, continue on it.
3. **Present the steps** to the user and confirm which step to start with. If the issue is in Backlog or Todo, ask whether to move it to In Progress; do not change its state without asking.
4. **For each step**, in order:
   a. Implement the change.
   b. Stage and commit with a descriptive commit message. Do not reference the Linear issue or the plan. Write the message for a reader who has only this repo and was not in this session: no session-local shorthand, no references to other repos, other copies of a file, or tooling that does not exist in this repo. Reread it as that reader before committing.
   c. Check off the step in the plan document with `UpdateDocument` and a `patch` replacing that exact `- [ ] ...` line with `- [x] ...`. Re-read the document `body` first so the patch matches the current content.
5. **After all steps are complete**, present a summary of what was done for each step (files changed, key decisions). Tell the user to review the commits and push when ready.

Rules:
- Never commit directly to main/master; always work on a feature branch.
- Never push to remote; only stage and commit locally.
- If a step is unclear or seems wrong, stop and ask the user instead of guessing.
- If a step fails or produces unexpected results, stop and explain what happened before continuing.
