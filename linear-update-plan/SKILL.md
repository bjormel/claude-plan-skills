---
name: linear-update-plan
description: Update a Linear plan document with progress. Use when planning a task, or when the user tells you to "update the linear plan" or "update the plan".
argument-hint: "[ENG-123|P-ENG-12] [--preview] [--sessions-only]"
allowed-tools: Bash, Read, Write, Edit
---

Exit plan mode before executing this skill. You must actually call the Linear tools to update the plan; do not just describe what you would do. Do not ask for permission to update the plan document or its comments; it is expected.

Never @mention users in plan documents or comments. The whole Linear workspace can read plans: never write secrets, credentials, or customer data into them.

Update the plan for the Linear issue or project in $ARGUMENTS. If no argument is given, use the one referenced earlier in this conversation. If none can be determined, ask the user. Find the plan document as `/linear-read-plan` does. If there is none, stop and suggest `/linear-create-plan`.

**Editing.** Always fetch the document `body` fresh with `RetrieveEntities` before editing; other sessions may have changed it. Apply edits with `UpdateDocument` and `patch` operations (v4a diffs, with context and removed lines copied from that fresh read; Linear returns checked boxes as `- [X]`). Use a `replace` operation only for large restructures. Section layout and order are defined in `linear-create-plan`; keep to it.

**`--preview`**: Prepare all changes but do not save. Write the fetched content and the proposed content to a temp directory and show the diff. For new comments, show the full text. Wait for the user to approve; they may ask for edits first.

**`--sessions-only`**: Only run step 11 (Agent sessions) and step 12 (update this session's comment, if one exists). Skip all other steps.

Do not change the issue's or project's description, state, assignee, labels, or priority. If the work suggests one of those should change (e.g. the issue is done), tell the user instead.

1. Verify the plan covers the work in this conversation. If not, ask the user to confirm the right issue was given.
2. **Conformance**: lightly restructure toward the canonical layout: checkboxes for steps, missing section headings. If there is no diagram and the work would benefit from one, add it.
3. If the design changed or new key decisions were made, update **Design**. Chosen approach only; rejected alternatives go under **Findings** as `### Considered: ...`.
   - Don't restate a canonical design doc; reference it.
   - One paragraph per decision, max. Keep it scannable with lists.
4. Check off completed steps (`- [x]`) based on the work done in this conversation.
5. If there is a diagram, check that it is still accurate; update it if not.
6. If steps need rewording or new steps are needed, update **Steps**. Checkboxes and dependency lines only, no prose.
7. Update **Links** with new references, described and grouped as in `linear-create-plan`. Give any existing bare link a description. No PRs here.
8. If useful commands for testing or verifying the work were discovered, add or update **Useful commands**.
9. **PRs** (do not skip): add or update the table `| PR | What | Agent session |`. PR column: `org/repo#N` as a link. Agent session column: the shortened session name (drop everything before the first ` - `).
10. Review the document for outdated or incorrect information. Rewrite to state the correct information only (no strikethrough or revision notes; the plan is current state, not history).
11. **Agent sessions**: add or update this session's row in `| Session | Directory | Model | Last used | ID |`, as described in `linear-create-plan`. Use the full session name here. Set Last used to the most recent date on which this session did actual work on the plan, not the date of this update when that is later. If this session ID already has a row, update it. Do not duplicate rows.
12. **Session comment**: find or create a comment on the plan document headed `### Session: <session name>`. Look for it in the document's `comments` and their `replies`; if this session already has one, update it with `EditComment`. Otherwise post it with `PostComment` on the document (by UUID), with this session's ID from the **Agent sessions** table as the anchor `text`, without backticks. Save step 11 first so the ID is there.
    - First line: the date, or a date range for a session spanning several days (`2026-10-21`, or `2026-10-13 to 2026-10-21`), ending on the last date of actual work.
    - Then short bullets: what was attempted and its outcome, what was learned or surprising, open questions, what remains. One line per bullet.
    - Do not list commits, PRs, or implementation details.

    If the anchored comment is refused, write the summary straight into the **Session log** section (create it at the end if missing) under `### YYYY-MM-DD` headings, already compressed as `/linear-close-plan` would: key findings, decisions and insights only. Tell the user it went there instead of into a comment.

    Session comments are compressed into the **Session log** by `/linear-close-plan`. Do NOT put design decisions, gotchas, or important context in them; those belong in **Design** or **Findings**. The reverse also holds: routine progress ("implemented X", "tests pass") belongs in the session comment, never in **Findings**. A finding earns its place only if a future reader would want it after the session comments are compressed away. State each verified finding plainly, then the recommendation.
