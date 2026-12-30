---
name: linear-close-plan
description: Finalize a Linear plan document with a summary. Use when the user tells you to "close the linear plan" or "close the plan".
argument-hint: "[ENG-123|P-ENG-12]"
allowed-tools: Bash, Read, Write, Edit
---

Never @mention users in plan documents or comments.

Close the plan for the Linear issue or project in $ARGUMENTS. If no argument is given, use the one referenced earlier in this conversation. If none can be determined, ask the user. Find the plan document as `/linear-read-plan` does.

Always fetch the document and its comments fresh before editing. Apply edits as described under **Editing** in `linear-update-plan`. Section layout is defined in `linear-create-plan`.

1. Read the document, its comments, and the issue to understand the full history of the work.
2. Check off completed steps (`- [x]`) based on the work done.
3. Verify that all steps are checked off. If any are incomplete, ask the user whether to proceed or leave the plan open.
4. Finalize **PRs** as the table `| PR | What | Agent session |`, reformatting an older format if needed. Tidy **Links** as `linear-update-plan` step 7 describes.
5. **Compress session comments**: collect every `### Session:` comment and reply on the document into a **Session log** section with dated sub-headings (`### YYYY-MM-DD`). Keep only key findings, decisions, and insights; drop sessions with nothing noteworthy. Then delete those comments with `DeleteComment`. Never delete other comments; they were written by people. If someone replied under a session comment, leave that thread in place and tell the user, since deleting its first comment also deletes the replies.
6. **Capture learnings**: review the work for non-obvious discoveries worth persisting. Ask the user "Anything worth capturing?" and propose where each belongs:
   - **Instructions file** (CLAUDE.md or similar): conventions, gotchas, build quirks
   - **Repo docs** (`docs/` or similar): architecture insights, design rationale
   - **Memory**: cross-project patterns, user preferences

   Apply confirmed items. If the user says nothing to capture, move on.
7. Add a `## Outcome` section at the top of the document summarizing:
   * What was accomplished
   * Links to the final PR(s)
   * Any follow-up work or known limitations; offer to create follow-up issues for these (headless issues enter Triage with Why/What sections).
8. **Issue state**: the plan document has no state of its own. If the issue is not Done, tell the user. A PR merged with a closing keyword (`Fixes ENG-123`) moves it automatically; otherwise ask before setting it to Done with `UpdateIssue`. For a project plan, do not change the project state; Hornet closes projects in a Ready To Close review.
